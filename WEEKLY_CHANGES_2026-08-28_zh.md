# simpler 每周对外变更（2026-08-28 ~ 2026-09-03）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1. 主机日志改为非阻塞，记录可能丢失且丢失被计量 — [#2029](https://github.com/hw-native-sys/simpler/pull/2029) [#2061](https://github.com/hw-native-sys/simpler/pull/2061)

**动机：**

1. 过去写一条主机日志记录，是由**调用线程自己**完成输出的。这就把一次
   `write(2)` 放在了派发路径上：任何通过管道捕获本进程 stderr 而又没有及时
   排空的消费者，都会把管道写满，于是发起写入的线程就阻塞在 write 里。
   #1851 已经修过一次完全相同形态的死锁，但这个形态本身还在——任何一个慢
   读者都可能拖停任务派发，而日志里对此只字不提。
2. 仿真侧为它的「device」保留了**第二套**并行日志栈：自己的等级标志、自己的
   信封格式、自己重新推导的 `<= PIPE_BUF` 单次写规则（而且是按 Linux 的 4096
   推的，不是 macOS 用的可移植下限 512）。两套实现写同一个 stderr，任何一侧
   漂移都会撕裂记录，而撕裂的记录会被 `parse_spans` 静默丢弃——所以一次仿真
   运行可能丢掉 device 日志行而无人报告。运行中调用 `set_level()` 也传不到
   仿真侧，而 `dlclose()` 一个模块会把该模块缓冲区里的 DEBUG/INFO/TIMING
   尾部原样丢掉、不刷盘。

**方案：**

1. 输出改由一个专用写线程承担，前面挡着固定 4096 槽位的 MPSC 队列（每进程
   约 2 MiB）。生产者现在只有三条**有界**出口、没有无界出口：抢到槽位；队列
   满则立即返回；或者 1024 次抢占预算耗尽。于是写一条记录**不可能再阻塞**
   ——但**可能丢弃**，这就是需要知道的新契约。丢失是被计量的，而不只是被
   规避：每次丢弃都会累加总数，并且恰好落在 `queue_full`、`claim_exhausted`、
   `output_failed`、`not_admitted` 四者之一；在静默边界处会把明细以
   `[HOSTLOG_DROPS]` 写进日志，这样只拿到 `host.<pid>.log` 的读者也能看出
   记录缺失。绑定的日志目录现在是**目的地**而非偏好——文件收不下的记录会被
   丢弃并计数，而不是改投 stderr，从而让「日志是完整的」和「丢弃计数为零」
   保持同一句话。记录上限 512 字节，被截断时以 `~\n` 结尾。
2. 仿真 AICPU 目标现在编译 `host_log.cpp` 并绑定到进程所有的状态，因此仿真
   device 记录共享主机信封、实时阈值和已配置的目的地；`dev_vlog_*` 退化为
   `va_list` 转发器。仿真侧每条记录都查实时共享阈值，所以运行中的
   `set_level()` 现在能生效。文件 sink 增加了析构函数，`dlclose()` 不再丢掉
   该模块的缓冲尾部。只有真实硅上的 AICPU 仍保留独立后端，因为它的记录走
   CANN dlog。

```text
# 有记录丢失时主机日志中的新输出行——此前没有任何类似信息：
[HOSTLOG_DROPS] v=1 pid=31427 new=12 total=12 queue_full=12 claim_exhausted=0 output_failed=0 not_admitted=0
```

`simpler_setup.tools.strace_timing` 会解析这些记录并在打印任何时序前告警，
于是被截断的 span 表不会再被当成真实测量。读取捕获 span 的测试现在必须先排空
写线程——`tests/st/conftest.py` 为此提供了 `drain_host_log` fixture
（[#2118](https://github.com/hw-native-sys/simpler/pull/2118)）。

---

### 2. host_build_graph 拒绝对「有生产者的张量」做标量访问 — [#2080](https://github.com/hw-native-sys/simpler/pull/2080)

**动机：** 在 `host_build_graph` 下，对某个任务产出的张量调用
`get_tensor_data` / `set_tensor_data` 从来就不可能被满足：编排在 device 调度器
启动之前就已完成，所以 `wait_for_tensor_ready` 既观察不到生产者完成，也观察
不到消费者退休。它的消费者分支拿主机镜像的 `completed_watermark`（只有
**device** 会在自己那份副本里推进它）去比 `last_consumer_local_id`，而后者被
初始化成任务自己的 id，于是该比较恒为真。这个调用因此只有一种结局：挂 15 秒，
然后返回 `SIMPLER_ERROR_TENSOR_WAIT_TIMEOUT`。编排代码一旦写错，每次调用付出
15 秒，换回一个指向不了任何东西的超时码。

**方案：** 两个入口现在都立即以 `SIMPLER_ERROR_INVALID_ARGS` 失败，并指名生产
者——通过张量的 `owner_task_id`，或通过一条重叠的 TensorMap 条目找到。三种情况
被拒绝：已提交任务的输出、任务写入的外部张量、以及 `alloc_tensors` 的输出（它的
创建者在主机侧完成，但缓冲区未初始化且没有主机视图）。那个不可满足的等待，以及
支撑它的 `last_consumer_local_id` 与 `completed_watermark` 一并移除，这也顺带把
`update_completed_watermark()` 的每次完成一次的 CAS 前缀遍历从调度器完成路径上
拿掉了。

```diff
  TaskOutputTensors outs = rt_submit_aiv_task(FUNC_NOOP_AIV0, args);
  uint32_t index[1] = {0};
- // 挂 15 秒，然后 SIMPLER_ERROR_TENSOR_WAIT_TIMEOUT，且没有指出生产者
+ // 立即返回 SIMPLER_ERROR_INVALID_ARGS，并指名生产任务
  get_tensor_data<int32_t>(outs.get_ref(0), 1, index);
```

`SIMPLER_ERROR_TENSOR_WAIT_TIMEOUT`（8）现在只由 `tensormap_and_ringbuffer`
抛出；该编号在各 runtime 之间仍保留。Device 侧 fanin 就绪判断不受影响——它读的
是 `completion_flags[]`。

---

### 3. Qwen3-14B decode 改为通过独立 `main.py` 驱动运行 — [#2041](https://github.com/hw-native-sys/simpler/pull/2041)

**动机：**

1. 该用例完全活在 `test_qwen3_14b_decode.py` 里、作为一个 `SceneTestCase`，
   所以每次运行都要过 pytest 和 scene-test 的运行路径。而性能或 bind 路径的
   分析需要一个能直接塞进 `task-submit` 和 profiler、且画面里没有 pytest 的
   入口，此前并不存在。
2. Decode 的入口参数每轮都会重新上传，于是对 Graph replay 路径的测量里混进了
   它并不打算测的 fixture 上传开销。

**方案：**

1. 用例被拆开：`main.py` 是四个 arch/runtime 组合上的规范直接入口，pytest
   文件退化为薄封装。`simpler_setup.scene_test` 增加了独立驱动要表现得像
   SceneTest 所需的三个公开辅助函数——`standalone_pytest_options(request)`
   转发共享的 CLI 面，`log_torch_backend_autoload_once()` 写出跨 commit 对比
   所需的 autoload 状态记录，`finalize_diagnostic_outputs(...)` 运行
   swimlane / dep-gen / scope-stats 后处理器。
2. 驱动把每个入口参数在 device 内存里只分配一次，在第一轮之前流式上传一份
   有效 fixture，之后每次 Graph replay 都复用同样的地址。`--skip-golden`
   现在只跳过 torch 计算和显式 D2H 比对。

```diff
  task-submit --device auto --device-num 1 --run \
-   ".venv/bin/python -m pytest \
-   examples/a2a3/host_build_graph/qwen3_14b_decode \
-   --platform a2a3 --device \$TASK_DEVICE --manual include"
+   ".claude/skills/onboard-arch-precheck/check.sh a2a3 && \
+    .venv/bin/python examples/a2a3/host_build_graph/qwen3_14b_decode/main.py \
+    -p a2a3 -d \"\$TASK_DEVICE\" --rounds 100 --skip-golden"
```

这里 arch precheck 放进了 `task-submit --run` **内部**，因为它只对硅做门禁、
不占卡；薄 pytest 封装仍是 manual，所以该用例依旧只在每日全量 sweep 里跑。

---

### 4. 固定的 PTO-ISA 版本本周推进了两次 — [#2085](https://github.com/hw-native-sys/simpler/pull/2085) [#2111](https://github.com/hw-native-sys/simpler/pull/2111)

**动机：** 仓库根目录的 `pto_isa.pin` 是 PTO-ISA 版本的**唯一真源**，本仓库所有
kernel 都是对着这个版本编译的——`ensure_pto_isa_root()` 会读它、校验本地 PTO-ISA
clone 的 `HEAD` 是否匹配，不匹配（或那个工作树是脏的）就重新 clone。所以 pin 的
变更并不是一个内部 CI 细节：拉取本周的提交之后，你本地的 PTO-ISA checkout 和
`build/lib` 下的产物**都已相对它过期**。

**方案：** 本周 pin 推进了两次，经由 `96ba706c`（#2085）到达 `c0e28cfb`（#2111）：

```diff
  # pto_isa.pin
- be5ccb765a4ce5d14ca5da8b0e2f182d7f003369
+ c0e28cfb2a293e87161edcb64bed26e31301dd9c
```

该 pin 被计入 cmake cache stamp 与 `host_runtime` 的 ccache key（a2a3 onboard，
以及开启 SDMA overlay 的 a5 onboard），因此一次 bump 会自动让陈旧的 runtime 目标
文件失效——但前提是你重新构建：

```bash
source .venv/bin/activate
pip install --no-build-isolation -e .
```

两个 PR 的说明均为空，所以 pin 文件只记录了版本号、没有记录 PTO-ISA 内部改了
什么；若有 kernel 编译不过，请查阅该仓库这两个 commit 之间的日志。

---

## 二、新功能

### 1. host_build_graph 早派发 — [#2095](https://github.com/hw-native-sys/simpler/pull/2095)

**动机：** `host_build_graph` 其实早已带着整套早派发执行机构——暂存队列、门铃
表、门控核、sync_start rendezvous、AICore 的 `src_payload` 等待——但自从改用
轮询式依赖解析、移除 TMR 式的生产者推送探测器之后，这套机构一直处于休眠。
于是 `set_allow_early_resolve(true)` 在这个 runtime 下能编译、但什么也不做：
生产者全部开了标志的消费者，仍要等到完全完成才可能被暂存，这个标志本该隐藏的
时延照样付了。

**方案：** 做一个契合轮询模型的探测器，而不是把 fanout 遍历重新装回来。在 bind
时（按 Definition 形状缓存）判定 ED 候选：至少有一个生产者、每个生产者都带
`allow_early_resolve` 且都不是 Graph shell、没有派发谓词、形状可派发。运行时靠
一张 **ED 发布表**（唤醒表的对偶，以「发布」而非「完成」为键）把每个候选挂在它
最晚提交的、尚未发布的生产者上；当该生产者的最后一个 block 发布时，派发路径封
住这条链表并把等待者交给排空队列，全部已发布的判定则把候选暂存。派发路径上的
发布信号是 O(1)，与 fanout 无关；一张不用任何标志的图，调度行为与此前完全一致。

```cpp
CoreTaskArgsWithDeps<2> args;
args.add_inout(out);
args.launch_spec.set_block_num(BLOCKS);
args.set_allow_early_resolve(true);   // host_build_graph 现在会真正采纳
args.add_dep(producer);
rt_submit_aic_task(FUNC_WRITE_AIC, args);
```

两个新增的 hbg 场景测试覆盖了它（`chained_early_dispatch`、
`spmd_sync_start_early_dispatch`）。失败是回退而非错误：排空队列满时只会丢弃
链表，候选照常从普通就绪队列派发。只有候选任务才多付一次以上的热行标志测试。

---

### 2. A5 host_build_graph 把调度搬到常驻 AICore worker 上 — [#2056](https://github.com/hw-native-sys/simpler/pull/2056) [#2063](https://github.com/hw-native-sys/simpler/pull/2063) [#2062](https://github.com/hw-native-sys/simpler/pull/2062) [#2077](https://github.com/hw-native-sys/simpler/pull/2077) [#2072](https://github.com/hw-native-sys/simpler/pull/2072) [#2090](https://github.com/hw-native-sys/simpler/pull/2090)

**动机：** 在 A5 上，`host_build_graph` 的普通 DAG 依赖解析和派发都在 AICPU
调度器里做，形态与 a2a3 相同。A5 的 AICore worker 本可以常驻承担这部分工作，
从而把 AICPU 往返从依赖解析路径上去掉——但 AICore 侧当时既没有调度器状态布局、
没有 graph view、没有 GM 原语集合，也没有 worker 拓扑映射可以搭，工作无从开始。

**方案：** 六个层叠 PR，自底向上落地、最后才开开关：

- **#2056** 定义共享调度器状态布局、graph view、GM 原语与 worker 拓扑映射，
  cache line 布局由测试锁定，旧 AICPU 调度器仍可构建。
- **#2063** 加入 Ready 路由：引导期依赖分类、唤醒表迁移、owner 管理的 FIFO
  收件箱、分片 Ready 发现与受约束的窃取。
- **#2062** 把共享辅助函数改用仓库自己的 `__aicore__` 回退，使 AIC 和 AIV
  两种构建都能编译这些契约。
- **#2077** 加固契约——Ready 目录操作以 resolver 容量为界，畸形的派发/完成
  元数据在索引之前就被拒绝。
- **#2072** 补齐单车道调度：完成代次、核槽位补充、普通 AIC/AIV 派发并延后
  Resolver AIV 预留。
- **#2090** 正式开启，普通 DAG 解析与派发跑在常驻 AICore worker 上。

切换是保守的：**整次运行**只要含有有效的 MIX、SPMD 或 sync-start 工作就整体
回退到旧调度器，Graph replay 仍留在其显式的兼容执行器上，调度器超时上报在常驻
等待期间被保留。Profiling 请求留在常驻路径上、诊断尽力而为。a2a3 不受影响。

---

### 3. HBG 解析线程阶段出现在 chip-swimlane trace 中 — [#2031](https://github.com/hw-native-sys/simpler/pull/2031) [#2069](https://github.com/hw-native-sys/simpler/pull/2069)

**动机：**

1. Chip swimlane 能显示 HBG 的调度器泳道，却看不到它的**解析**线程在做什么，
   于是这些线程轮询依赖就绪所花的时间是不可见的——而这恰恰是区分「解析瓶颈」
   和「派发瓶颈」唯一要看的那条泳道。
2. HBG 的外层 resolve 工作和它下面嵌套的 TMR resolve 工作落在同一批记录里，
   开销分析无法把两者分开，还可能把嵌套的 Resolve 重复计成独立的一段。

**方案：**

1. 在 a2a3 和 a5 上都把解析线程的调度器阶段暴露到 chip-swimlane trace 里，并把
   异步轮询在空闲调度迭代之间做聚合，避免空闲线程刷屏。Trace 转换与开销分析都
   认识了 P 线程阶段，阶段语义也写进了文档。
2. 用一个判别位把 HBG 外层 resolve 记录与嵌套 TMR resolve 工作区分开，并共享
   调度器阶段分类与队列深度采样。对判别位出现之前的旧采集，包含关系回退只在
   末端严格——TMR 给 Dummy 条的起点和第一个 dummy 的 Resolve 打的两次 sys-cnt
   读取靠得很近，经常落在 a2a3 的同一个 20 ns tick 上，若在**起点**上严格，
   就会把嵌套工作报成独立的。

```bash
python -m pytest <case> --platform a2a3 --device $TASK_DEVICE \
    --enable-chip-swimlane 1 --enable-swimlane-overhead
```

---

### 4. Graph 张量分类开销降低 30–40%，bind 因此更快 — [#2110](https://github.com/hw-native-sys/simpler/pull/2110)

**动机：**

记录一个 Graph body 时，要给每个 in-graph 任务的每个张量参数做**分类**——回答
「这个张量的存储从哪来」。答案是四种 kind 之一，写进 Definition，之后 replay
时据此把张量重新绑定到另一份边界上（`graph_rebind_tensor`）：

| kind | 该张量是… | `source_index` 索引什么 | `packed_offset` 加到哪 | 单位 |
| --- | --- | --- | --- | --- |
| `BOUNDARY_EXACT` | 边界张量本身 | boundary tensors | 无（必须为 0） | — |
| `BOUNDARY_VIEW` | 边界张量的一个 view | boundary tensors | `rebound.start_offset` | 元素 |
| `INTERNAL` | 更早某个 in-graph 任务的输出 | in-graph tasks | `rebound.buffer_addr` | 字节 |
| `OWN_OUTPUT` | 本任务自己的输出 | 消费任务自身 | `rebound.buffer_addr` | 字节 |

它按「每任务每张量参数一次」执行，且长在 bind 路径上，所以在 qwen 上是 198 µs
的 `host_orch` 里的 64 µs。有三件事让它的开销超出答案所需——每条查找路径各一件：

1. **哪些 kind 有可能匹配，其实地址已经决定了，而实现根本不看。** 三个地址窗口
   互不相交：只有录制会发放 `GRAPH_RECORD_VIRTUAL_BASE`（`1<<63`）及以上的地址，
   而边界张量永远指向它以下的 graph-heap 或 device 地址。所以一个 `INTERNAL` /
   `OWN_OUTPUT` 张量**可证明**不可能是边界张量——但分类器仍然要把整个边界扫
   **两遍**，才落到内部路径上。
2. **两种 `BOUNDARY_*` 分两趟找，而且扫的是 128 字节的结构体。** 两者都要求边界
   张量的**整块 buffer**（正是这块 buffer 被 `graph_tensor_wire_valid` 用来 bound
   那个 view），所以前提完全相同——却一趟找精确匹配、另一趟找 view。而且每一趟
   都在遍历 `simpler::hbg::Tensor`，每个 128 字节，只为比较其中 8 字节的
   `buffer.addr`：扫边界实际上成了扫内存。
3. **`INTERNAL` 要靠 recorder 额外维护的第二个数组来找。** `output_ranges` 每个
   任务存一条 `{begin, end, task_index}`，靠「heap 是纯 bump 分配」保持有序且不
   相交，从而支持二分查找。代价是每个 recorder 线程预留 20 KB、每个任务都要对
   有序性做一次 `always_assert`、外加维护本身——而这个信息其实已经在张量里了，
   `owner_task_id` 就指名了创建它的任务。

**方案：** 每个问题都在它出现的那条路径上解决。没有任何 kind 的含义改变，所以
录出的 Definition 逐字节一致。

1. **先问地址。** `is_graph_record_address(addr)` 只是一次比较，却把分类器劈成
   两半：低于该基址，只有边界路径可能匹配，直接走它；等于或高于，则边界一次都
   不碰。
2. **一趟，且只走同一地址的那几条。** 共同的 `addr`+`size` 前提只测一次，然后
   再问这一条是哪种 kind。边界另外获得一个在绑定时建好的瘦索引——
   `{uint64_t addr; uint32_t index;}`，12 字节而非 128——于是查找可以二分直达
   共享该地址的那几条，别的一概不读。
3. **顺着 `owner_task_id` 走，但只当线索。** 它无需查找即可直达生产者，但它
   **不做判定**：窗口仍然要拿地址来校验，而一个从裸地址构造的 Tensor 没有
   owner，会落回扫描。这就保住了「录出的分类只依据地址」这条不变式——同时让
   `output_ranges`、它的二分查找、它的断言和那 20 KB 全都无事可做，于是整套
   删除。

重写后的边界遍历里有两条性质是承重的。在同一地址的若干条目内，精确匹配一见到
就返回，但 view 不能——前面可能还有精确匹配——所以要把**最早的那个 view** 一直
带到本段末尾，只有确实没找到精确匹配时才用它。而瘦索引是用 `stable_sort` 建的
而非 `sort`，因此同地址的条目保持边界原序，「最早的 view」指的就是遍历整个边界
时会选中的那一个。

```text
qwen3-14b   record_in_graph_task   64.1-66.0 us -> 44.2-46.7 us   -30%
            host_orch             198.1-205.0 us -> 179.1 us      -10%
dsv4 flash  record_in_graph_task     559 ns/task -> 370 ns/task   -34%
            recording_wait          86-95 us -> 0.5-31 us
```

无需开启开关——每一次 `host_build_graph` bind 都受益。测量在 a2a3 上、跳过
device 运行、对稳态 bind 做 base 与 measure 交错进行。两个用例的 `graph_upload`、
`arena_h2d` 及其余五个 bind 阶段均无变化。`GraphTensorSource` / `source` 更名为
`GraphTensorSourceKind` / `source_kind`，且上面那张表现在就落在 wire 结构体上
——读 `graph_rebind_tensor` 的人正需要它。

---

### 5. DeepSeek-V4 decode 驱动新增 `--log-level`，bind 阶段分组被修正 — [#2079](https://github.com/hw-native-sys/simpler/pull/2079) [#2081](https://github.com/hw-native-sys/simpler/pull/2081)

**动机：**

1. DeepSeek-V4 FLASH decode 驱动从不调用 `configure_logging()`，因此被钉死在
   TIMING：无论主机侧还是 device 侧，既不能升到 `debug` 去追问题，也不能降到
   `warn` 去减噪。文档里的 `hbg-bind-phases` 配方撞的正是这一点——
   `unrecognized arguments: --log-level info`，而且是在 `task-submit` 已经把
   两块 die 都占下之后才撞上。
2. 同一个驱动也从不调用 `log_torch_backend_autoload_once()` 和
   `finalize_diagnostic_outputs()`。于是它声明了 `--enable-dep-gen` 和
   `--enable-scope-stats`、把它们转发进 `CallConfig`、写出了原始采集——然后
   没有任何东西把它变成依赖图或 scope-stats 报告。没有报错；这些标志看起来
   像是生效了。
3. `BIND_CLOSING_PHASE = "arena_h2d"` 自称是一次 bind 的最后一段。它不是——
   在被测量的全部 46 次 bind 上，`host_view_close` 都排在它后面。于是每次
   bind 的 `host_view_close` 都被算到了**下一**组里，报告出的统计覆盖的其实
   是 bind 0..N-2、却被标成热 bind 1..N-1，既包含了冷 bind 又漏掉了最后一次
   热 bind。

**方案：**

1. `--log-level` 在 Qwen 声明它的位置一并声明，`configure_logging()` 作为
   `main()` 的第一条语句执行，于是 `Worker` 抓取的快照反映 CLI。默认仍为
   `timing`，不带参数的运行行为不变。
2. 两个漏掉的调用都补上，`finalize_diagnostic_outputs()` 放在 `worker.close()`
   之后的 `finally` 里——Qwen 驱动和 SceneTest 都放在那里，因为抛异常的那次
   运行恰恰是最值得拿到依赖图的一次。
3. 分组改为以**重复出现的段名**为键，而不是某个指定的收尾段：一次 bind 里每个
   段只打印一次，所以某段重复出现就意味着下一次 bind 开始了。这不需要任何关于
   段顺序的知识，因此不会再以同样的方式出错；剩下两个未被强制的假设一旦被破坏，
   `warn_on_ragged_binds` 会指出来。

```bash
python examples/a2a3/host_build_graph/deepseek_v4_flash_decode/main.py \
    -p a2a3 -d "$TASK_DEVICE" --log-level info --enable-dep-gen
```

`hbg-bind-phases` 配方现在也真的可以填了：`NAME`、`DEVICES`、`TIMEOUT`、`RUN`
都成了字段而非字面量，并且遇到已存在的日志路径会拒绝，于是忘记递增会大声失败，
而不是静默毁掉上一次重复运行的日志。

---

### 6. dep_gen 图现在能区分 `wait` 边与 `wait+retain` 边 — [#2057](https://github.com/hw-native-sys/simpler/pull/2057)

**动机：**

1. 一条显式依赖带有 `DepFlags` 类别：`wait` 只表示顺序（消费者等待就绪），
   `wait+retain` 还额外把生产者的生命周期保持到消费者释放为止。
   `CoreTaskArgsWithDeps::add_dep_wait()` 存在的意义就是表达「只要顺序」这一
   形态。但 `DepGenRecord` 此前不携带逐依赖的类别，于是 replay 把**每一条**
   显式边都写成 `["wait","retain"]`——你精心表达出来的这个区分，在
   `deps.json` 里根本不存在。`dep-gen.md` 当时把它记为「一个已知的 replay
   限制」：图能告诉你两个任务之间有顺序，却从不告诉你其中一个是否还钉住了
   另一个的生命周期。
2. 另一个独立问题：已发布的 DFX 缓冲命中 30 秒 gate 超时时会上报失败——但
   push gate 跑在 writer 发布 ready 条目、推进队列尾**之后**，而这次尾推进已
   经把所有权移交给主机且无法回滚。在那里报失败，会让调用方去清空并复用一块
   主机已经拥有的缓冲。

**方案：**

1. 两种记录形态都增加了一个与 `deps[]` 逐字节并行的 `kinds[]` 数组——base
   记录内联至多 64 条，每个 overflow 槽 524 条。显式边现在携带提交时捕获的
   类别。当同一个生产者同时又是某个输入的 creator 时，replay 会把 creator 的
   flags **按位或**累加到这条显式边上，这正是运行时 fanin 去重的做法。记录中
   出现未知 flag 位时，以一个专门的 replay 错误拒绝，而不是静默解码。
2. push gate 现在结束 park、但保持入队成功。只有在所有权仍然在 device 一侧时
   才返回 `false`——发布之前 ready 队列已满，或认领替换缓冲时 free 队列为空。

```cpp
CoreTaskArgsWithDeps<2> args;
args.add_dep(producer_a);        // deps.json → flags ["wait","retain"]
args.add_dep_wait(producer_b);   // deps.json → flags ["wait"]   （此前也是 ["wait","retain"]）
```

为承载这些类别，wire 记录由 4672 字节增至 4736 字节（+1.37%），因此一个
overflow 槽现在放 524 条依赖而非 582 条，chain 表随之平移（`65 ≤ dc ≤ 588`
对应 base + 1 个 overflow）；截断上限由 595450 条降至 536116 条。
`dfx-buffer-capacity-audit.md` 中的缓冲 sizing 结论不变。

两条限制值得知道。`flags` 字段目前**只有** `tensormap_and_ringbuffer` 会发出
——`host_build_graph` 的 writer 尚未写它。另外，差分门无法独立校验记录下来的
类别字节，因为显式依赖是它**两条 pass 的共同输入**；真正钉住 capture/replay
往返（覆盖内联与 overflow 两种记录）的是 a2a3/a5 的 dep_gen chain 场景测试。

---

## 三、用户可见的缺陷修复

| PR | 修复说明 |
| ----------- | ---------------------------------------------------------------- |
| [#2100](https://github.com/hw-native-sys/simpler/pull/2100) | 仿真运行明明在正常推进，却仍可能以 `SIMPLER_ERROR_SCHEDULER_TIMEOUT` 中止；该预算现在是横跨 sim 与 onboard 的单一 20 秒常量，且 a5sim `host_build_graph` 不再静默使用 onboard 的预算 |
| [#2082](https://github.com/hw-native-sys/simpler/pull/2082) | a5 `host_build_graph` 上的 `--enable-dep-gen` 写出的是空 `deps.json`，还为一条不产生记录的流分配了每线程 19.4 MiB 的 ring 和一个排空线程 |
