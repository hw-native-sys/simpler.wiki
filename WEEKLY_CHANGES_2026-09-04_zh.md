# simpler 每周对外变更（2026-09-04 ~ 2026-09-10）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1. bind 阶段耗时改由 `[STRACE]` 统一承载 — [#2128](https://github.com/hw-native-sys/simpler/pull/2128)

**Why：** 主机侧本来有一套统一的时间线格式 `[STRACE]`，一行一个区间：

```text
[STRACE] v=1 pid=31847 tid=31851 inv=7 hid=a3f1c2 depth=1 name=chip.run.bind ts=1234567890 dur=5200000
```

但 `host_build_graph` 的 bind 内部十个 segment 走的是*另一套* `LOG_TIMING` 行：

```text
bind phase=host_orch start_ns=1234567890 dur_ns=2600000 minflt=12 cpu_ns=2410000
```

两者差的是 **`pid` 和 `inv`**——也就是"这一行属于哪一次 bind"。而一次运行里 bind
从来不止一次：`--rounds N` 就是 N 次，多 rank 时还有若干进程**并发写同一条日志流
且没有锁**。缺了这个 key，下游只能靠启发式还原分组，于是有两处错：

1. **分堆靠猜。** 规则是"某个 segment 名第二次出现即上一次 bind 结束"。两个 rank
   交错写时就会切错：一堆丢掉 `arena_h2d`，另一堆把两个 rank 的都算了进去——而控制
   面总时长正是在一堆*内部*先求和的。工具只警告"不是每堆 segment 都一样"，数字照
   报。日志前缀里的线程号救不了：那是 pthread handle，各 rank 的 bind 都跑在自己进
   程的主线程上，取值完全一样。
2. **预热该丢几次得手填。** 工具不知道有几个 rank，只能由使用者给 `--rounds` 再去
   除总数来推断，填错不报错——而首轮冷得离谱：dsv4 首次 bind 的 `static_arena` 花
   97.8 ms 分配 2 GiB 堆，之后每次只要 0.002 ms。

**How：** 让 `[STRACE]` 接手。每个 segment 改为 `chip.run.bind.<segment>` span，从
外层 `STRACE("chip.run.bind")` 作用域内部、同一线程上以 depth 2 发出——于是一次
bind 由 `(pid, inv)` **精确**标识：多 rank 按 pid 天然分开，预热按每个 pid 丢最早
一次，两个计数参数都不再需要。第二套格式连同它的正则和配套的 span 合成代码一并删
除；segment 从此直接出现在 `--tree` 和 TPOT 表里，无需开关、无需产物。

```diff
  # 日志行
- bind phase=host_orch start_ns=1234567890 dur_ns=2600000 minflt=12 cpu_ns=2410000
+ [STRACE] v=1 pid=31847 tid=31851 inv=7 hid=a3f1c2 depth=2 \
+          name=chip.run.bind.host_orch ts=1234567890 dur=2600000 minflt=12 cpu_ns=2410000

  # 命令
- python -m simpler_setup.tools.hbg_bind_phases path/to/log --rounds 6
+ python -m simpler_setup.tools.hbg_bind_phases path/to/log
+ python -m simpler_setup.tools.hbg_bind_phases outputs/<case>_<ts>/   # 也可直接给目录

  # "有没有输出"的检查
- grep -c 'bind phase=' "$LOG"
+ grep -c 'name=chip.run.bind\.' "$LOG"
```

`SIMPLER_HBG_BIND_BREAKDOWN_ENABLE` 不变、仍默认关闭——改的是*格式*，不是默认值。
`--rounds` / `--ranks` 移除，`--keep-first` 改为保留每个 pid 的冷 bind。
`phase_time_split` 顺带修好了一处静默丢数：它的 `[a-z_]+` 段名正则不匹配数字，
`arena_h2d` 从来没被它统计过。另有两个无发出点的 `HostPhaseKind`
（`BindRelocate` / `BindSmH2d`）一并移除，现发出十种。

---

### 2. 泳道的 host↔device 定位改用包含关系，多 Rank 合并解除 level-4 限制 — [#2152](https://github.com/hw-native-sys/simpler/pull/2152)

**Why：** host↔device 对齐历史上是 **HBG 独有**的问题：只有它在 host 上编排，一份
capture 里才同时装着 host 时钟和 device 时钟两个域，中间需要一道接缝。解法是**时钟
锚点**——同一时刻采两边的时钟、采两次，标定出偏移和频率，再把 device 记录线性映射
过去。

多 Rank 合并要的其实是另一件事：把每个 Rank 的 device 工作放到一条公共 Host 轴上。
这跟谁在编排无关，TMR 的 Rank 同样要放。但它没有自己的机制，直接借用了 HBG 那套，
于是继承了两处后果：

1. **继承了两个前提。** 目录模式加载每个 Rank 时，`chip_swimlane_level != 4` 或
   `alignment.status != "calibrated"` 任一命中就直接 raise 拒绝合并。等级那道门是
   HBG 编排记录出现的等级，跟"把 device 放到 Host 轴上"根本没有关系；标定那道门则
   是因为**标定本来就是估计，而估计可以失败**。
2. **继承了估计的误差。** 标定成功时误差也没有上界：两对锚点隐含出的"频率"与标称
   值偏差达 −813 ~ +2105 ppm，在 ~10 ms 的基线上纯属端点噪声，外推只会放大。而合
   一图的意义恰恰是读跨域的量——"device 上这个 task 在 Host 这次调用之后多少 µs"。
   接缝无界，这个读数就不可信，**而且图上看不出来**。

**How：** 改用**包含关系**——每一层本来就把下一层包在一个 Host span 里，这句话不需
要标定就成立：

```text
chip.run.runner_run                     Host CLOCK_MONOTONIC
  └─ chip.run.runner_run.device_wall    设备相位时间，ts = 0
       └─ capture 里的记录               设备周期，绝对值
```

1. 这条链上的 span 由**平台**发出，不是 runtime 发出的，所以两个 runtime 一视同仁
   ——"Rank 到 Host 轴"终于有了不借道 HBG 的解法，两道门一起删：任意采集等级都能
   合，标定也不再是前提。多 Rank 随之成为**免费推论**：同主机各进程的 Host 时钟本
   来可比，每个 Rank 各自和 Host 对齐之后，全部 Rank 自动同轴。
2. 位置是被**夹**出来而不是算出来的：`device_wall` 窗口在两份产物里分别以相对相位
   时间和绝对周期记录，夹出零点；`runner_run` 包住全部要画的内容。接缝误差 = 窗口
   比它包住的活儿宽出多少，以 `slack_ns` 发布——**实测值，可能松，但不可能错**。

```diff
  python -m simpler_setup.tools.swimlane_converter <dfx_outputs> --dispatch-id 17:5 -o l3.json

- # 要求：每个 Rank 都是 level-4 采集，且时钟标定成功，否则直接报错
+ # 任意采集等级；改为读取 capture 旁边的 Host [STRACE] 日志
+ #   --host-log <path>       覆盖默认的"输入目录下所有 host.*.log"
+ #   --rank-pid 0=12345:1    为 device 窗口无法区分的 Rank 指定其 Host 调用
```

**HBG 原来那道接缝被显式挂起，而不是解决。** 包含关系要有 Host 窗口才能用，而单文
件路径旁边没有 Host 日志，于是 HBG 的单文件 capture 从 `clock_aligned` 退到
`causal_composite`：接缝不再定位，显式标 `cross_domain_gap_unknown`。两个时钟域内
部的区间不变。这是刻意的——宁可说"不知道"，也不给一个误差无界的位置。

`--rank-pid` 是新机制的配套而非旧账：包含关系得先知道 capture 属于哪次 Host 调用，
锚点则不问。配对先用 `dispatch_identity.json`（新增 `host_pid`）与 `chip.run` span
共有的字段锁定调用，再靠 device 窗口区分 Rank；两个 Rank 跑同样 shape 时转换器明说
分不开而不猜。跨两台 Host 的 Rank 仍被拒绝。

---

### 3. `Buffer.tensor()` 接受任意可迭代对象，且溢出的连续 stride 会被拒绝 — [#2149](https://github.com/hw-native-sys/simpler/pull/2149)

**Why：**

1. 一次 L3 dispatch 的主机开销按参数个数增长，而不是按检查本身实际做的事增长。
   每次本地 `add_tensor` 都要拿进程级存储锁并做一次 `WeakKeyDictionary` 查找，而
   这份 remote-sidecar 记账只跟携带 `RemoteTensorRef` 的帧有关；每次 provenance
   比对都要通过 nanobind 重新构造一个 `BufferDescriptor`，而这个值根本不可能变；
   `Buffer.tensor()` 为了一个 view 要四次跨入扩展；每次 `NEXT_LEVEL` submit 都要
   从 Python 侧把整个参数列表走三遍。
2. 推导默认 stride 时后缀乘积用 `uint32` 累加，于是 `shapes=(2, 65537, 65537)`
   回绕成 `131073` 而不是报错——回绕后的值还能同时通过 `validate_tensor` 的
   `stride > 0` 检查和 4 GiB 以上后备内存上的范围检查，于是放行了一个实际跨度是
   其声明两倍的 view。

**How：**

1. sidecar 列表只覆盖参数列表的*前缀*，本地 `add_tensor` 变成纯直通；已注册
   allocation 的 descriptor 在注册时冻结一次；新增的 `BufferDescriptor.tensor()`
   在一次跨界内完成连续 stride 推导、wire `Tensor` 构造与校验，`Buffer.tensor()`
   和 `remote_sidecar_tensor()` 都委托给它；三趟 Python 遍历合并为一次原生的
   `ProvenanceTable.check_dispatch()`。拒绝时仍返回 `(arg_index, reason)`，所以
   Python 侧点名的参数和抛出的消息完全不变。
2. 累加器改为 `uint64`，且每次继续相乘前都做上界检查，溢出的连续 stride 会抛错而
   不是回绕。

```diff
- def tensor(self, shapes: tuple[int, ...], dtype: int | DataType,
-            strides: tuple[int, ...] | None = None, byte_offset: int = 0) -> Tensor
+ def tensor(self, shapes: Iterable[int], dtype: int | DataType,
+            strides: Iterable[int] | None = None, byte_offset: int = 0) -> Tensor

+ # 新增，也是 Buffer.tensor() 现在委托的目标：
+ descriptor.tensor(shapes, dtype, strides=None, byte_offset=0)
```

`shapes` 与 `strides` 各只消费一次，因此任意 int 可迭代对象均可。后缀乘积超过
`uint32` 的 shape 现在会抛出
`Tensor contiguous stride does not fit in uint32: prod(shapes[i:]) is …`。

---

## 二、新特性

### 1. `simpler.trace` —— 把调用方自己的 span 放到主机时间线上 — [#2131](https://github.com/hw-native-sys/simpler/pull/2131)

**Why：** 此前调用方要往主机时间线上放一个 span，唯一入口是
`_task_interface._emit_host_span`：七个参数，其中三个（`invocation_id`、
`callable_hash`、`depth`）是 simpler 内部的关联 key，调用方只能填 0；时间戳还得
自己取。实际后果是，pypto-lib 去解析 simpler 的 `[STRACE]` 输出，然后用*第二套*
格式打印自己的阶段耗时，而不是写进 simpler 的格式里——同一次运行的两半时间线因此
永远不在同一条轴上。

**How：** `simpler.trace` 是覆盖同一入口的三个名字的接口——`span`、`enabled`、
`producer`——每个名字堵住上述缺口的一部分。包装层自己通过新增的
`_monotonic_now_ns` 绑定读时钟（就是每条主机记录前缀和每个 C++ span 已在用的那个
`steady_clock`，而且在这里比 Python 更便宜：每次调用 85 ns 对 134 ns），调用方
完全不用碰时间戳。所有名字都带 `ext.<producer>.` 前缀，调用方的 span 落在自己的
泳道上、够不到 simpler 的族群，同一进程内的两个应用也彼此分开。而
`trace.enabled()` *就是* `unified_log_host_span_enabled()`——C++ 发出点读的同一个
查询，没有第二套"开启"的概念，没有新的环境变量、宏或 verbosity 等级。

```python
from simpler import trace

with trace.span("my_phase", batch=16, layer=3):    # 发出 ext.app.my_phase
    ...

@trace.span("my_func")               # sync 或 async def；协程按其 await 计时
def f(): ...

p = trace.producer("pypto")          # 发出 ext.pypto.<name>
with p.span("node.dispatch"):
    ...

if trace.enabled():                  # 确认开启后再去构造昂贵的属性
    ...
```

在这台 aarch64 机器上，一次 `with trace.span(...)` 在门关闭时约 1.0 µs、实际发出
时约 9.0 µs，所以真正的热循环应当只问一次 `trace.enabled()`，而不是每轮开一个
span——这正是这个公开查询存在的意义。刻意不提供 `instant()`：打点写作
`with trace.span("checkpoint"): pass`。记录格式尚未被声明为受支持的对外契约。

---

### 2. 同主机多 rank 泳道时间线 — [#2099](https://github.com/hw-native-sys/simpler/pull/2099)

**Why：** 一次 Chip Swimlane 采集只覆盖一个 Rank，同主机 L3 dispatch 无法把它的
各个 Rank 放到同一条时间线上。

1. 写在 `output_prefix` 下的每个诊断项文件名都是固定的，所以共用同一 prefix 的 N
   个 ChipWorker 子进程会互相覆盖。
2. 没有任何东西把父 dispatch 的身份传到子进程，采集之间只能靠偶然一致的本地 `dN`
   序号配对。
3. L3 资源子进程的 argv 是从零重建的（以便收窄到单个 nodeid），父进程的诊断项选择
   从未传到它——于是一次 L3 chip-swimlane 运行会*通过*，却什么产物都没写；而且这
   完全不可见，因为丢掉一个诊断项不会改变任何断言。

**How：**

1. 每次 dispatch 拿到自己的 `rank<chip-worker>/d<local-capture>/` 目录，覆盖所有
   诊断项而不只是泳道；写目录失败会被报为该 task 自身的错误，因此一个写满或只读的
   `output_prefix` 不会让父进程卡在一个永不发布 `TASK_DONE` 的运行上。
2. 父运行、task-slot 与 group 身份经由 L3 mailbox 传递并落到
   `dispatch_identity.json` sidecar 里，因此同一个 `submit_next_level_group` 的成员
   即使 `dN` 后缀不同，也能靠共同的 `(run_id, task_slot)` 配对。
   `swimlane_converter` 新增目录模式，带 `--dispatch` 与 `--dispatch-id`。
3. 父进程的 case、诊断项与 round 选择会转发给资源子进程。

```bash
# 合并一次按 rankN/dN/chip_swimlane_records.json 布局的同主机 L3 dispatch
python -m simpler_setup.tools.swimlane_converter build_output/<case>/dfx_outputs \
    --dispatch-id 17:5 -o build_output/<case>/dfx_outputs/l3_swimlane.json

# 当所有 Rank 用的是同一个 dN 时，也可以按本地采集目录合并
python -m simpler_setup.tools.swimlane_converter build_output/<case>/dfx_outputs \
    --dispatch d0 -o build_output/<case>/dfx_outputs/l3_swimlane.json
```

时钟锚点现在通过显式的 `CallConfig.capture_clock_anchors` 字段请求，而不再靠解析
输出目录推断。旧采集与单独提交的 per-Rank task 退回对称 `dN` 配对，并记录
`dispatch_pairing: local_capture_index`。目录模式下拒绝 `--kernel-config` /
`--func-names` / `--deps-json`，因为每个 Rank 加载自己的同级文件。本 PR 附带的
level-4 要求在几天后被
[#2152](https://github.com/hw-native-sys/simpler/pull/2152) 解除——见第一节第 2 条。

---

### 3. A5 `host_build_graph` AICore Scheduler 可被 profiling，且统一到一套 scheduler schema — [#2104](https://github.com/hw-native-sys/simpler/pull/2104) [#2127](https://github.com/hw-native-sys/simpler/pull/2127)

**Why：**

1. A5 HBG 把单泳道调度搬到了 AICore 上，而那个 Scheduler 根本不发布任何计时。它
   自己的 profiling 文档也这么写着：普通 DAG 的 chip-swimlane、PMU 与参数 dump
   采集都是尽力而为，产物可能缺失或不完整，并明确不得作为 AICore Scheduler 行为的
   证据、也不得作为 profiling 开启时的性能基线。
2. A2/A3 与 A5 的 Scheduler 记录 ABI 是分开的，泳道产物把它的流命名为
   `aicpu_scheduler_phases[]`——一旦出现第二种 Scheduler 产出记录，这个名字就是错
   的，而且会诱导工具把 AICPU 的调度假设套到 AICore 的区间上。

**How：**

1. AICore Scheduler 通过既有的 chip-swimlane 扩展契约发布 task 计时与 phase 记录，
   按 profiling 等级门控，使低等级不承担 phase 开销：主机把等级复制进
   `SchedulerRunControl`，Scheduler 读取一次，并独立门控 task 计时、per-task 调度
   计时与 phase 计时。它记录的 per-task 契约与 AICPU Scheduler 一致——`dispatch_time`
   是 dispatch 发布结束的时刻，`finish_time` 是 Scheduler 开始处理完成的时刻。
2. 两种产出方导出同一套 `scheduler_records` schema（仍为版本 1），每条流的
   `producer` 字段标明时间戳由哪个 Scheduler 打上。

```diff
  // chip_swimlane_records.json
- "aicpu_scheduler_phases": [ ... ]
+ "scheduler_records": { "streams": [ { "producer": "aicore" | "aicpu", ... } ] }
```

level 2 及以上，A5 HBG 还会导出 AICPU 生命周期时间戳（握手、拓扑/配置、上下文发布、
bootstrap 等待、寄存器释放、退出），作为补充的控制面记录。level 3 及以上，连续的
无 task 调度循环迭代会被合并为一个 `idle` 区间，存入每个 Scheduler 一份的定容、不
回绕缓冲区；溢出会递增 `capture.dropped` 并置位 `capture.truncated`，该缓冲区在
level 3 以下不分配。`swimlane_converter` 仍能读取旧版与部分 Scheduler 产物；严格的
Scheduler 开销分析建议使用单独的采集。

---

### 4. 独立的 Qwen3-14B decode 基准，两个运行时各一份 — [#2139](https://github.com/hw-native-sys/simpler/pull/2139) [#2129](https://github.com/hw-native-sys/simpler/pull/2129)

**Why：** 要在 simpler 上测一次 Qwen3-14B decode，得先把跨仓的 pypto-serving /
pypto-lib 栈搭起来。既无法只靠本仓复现一个 decode 数字，也无法在外部 runner 挡在
中间的情况下把每 token 时间归因到 simpler 自己的各层。

**How：** 两个自包含的 example 目录，每个运行时一份，各自携带 KV fixture、权重加载、
单槽与双槽基准驱动、带几何与产物完整性校验的严格 golden 验证，以及基于本次运行自身
`[STRACE]` 日志构建的 Perfetto 导出。HBG 那份还会把生成的 40 层 decode 循环外提为
一个有界的 per-layer HBG `Definition`，保留 in-core 二进制并从生成代码推导 task 数。

```bash
examples/a2a3/host_build_graph/qwen3_14b_serving_effective/            # HBG  (#2139)
examples/a2a3/tensormap_and_ringbuffer/qwen3_14b_serving_effective/    # TMR  (#2129)

# 仅 HBG：把生成的 Qwen decode 产物适配为有界 Definition 形态
python build_hbg_artifact.py --artifact-source <qualification-dir> \
    --output-dir <hbg_decode_artifact> --platform a2a3

bash run_standalone_0p1.sh          # 由环境变量驱动：fixture、模型、产物
python benchmark_dual.py            # 双槽回放 prefill KV fixture
python export_strace_timeline.py    # 从本次运行的 [STRACE] 日志生成 Perfetto 时间线
```

每个目录都带 `selftest.py`，且两者都有纯 CPU 单元测试覆盖
（`tests/ut/py/test_qwen3_14b_hbg_serving_effective.py`、
`tests/ut/py/test_qwen3_14b_serving_effective.py`），因此无需 NPU 即可校验入口。
25 参数的兼容 ABI 与当前带 `sampled_ids_host` 的 26 参数 ABI 都被接受。

---

### 5. `sliding_window_deps` —— 一个稠密 fanin 的场景测试与基准用例 — [#2142](https://github.com/hw-native-sys/simpler/pull/2142)

**Why：** 场景测试语料清一色是稀疏的。用 `--enable-dep-gen` 在 a2a3
`tensormap_and_ringbuffer` 基准列表上实测的每 task fanin 度是 0.00 / 0.75 / 1.00 /
1.22 / 1.49——每个用例都近似一条链，其中两个甚至完全不含可传递约简的边。整个套件里
没有任何东西能在"O(fanout) 回归看得见"的度数上压到 wiring、依赖池分配或完成时的
fanout 遍历，fanin 溢出池更是从未被触及。

**How：** `sliding_window_deps` 计算
`out[i] = mean(base[i], out[i-1], …, out[i-16])`，于是每个 task 带 16 条生产者边、
每个生产者喂 16 个消费者——完成时的 fanout 遍历是 O(16) 而非 O(1)。每个 `out[i]`
都是运行时分配的 OUTPUT，后续 task 读它时会从 `owner_task_id` 取得一条 creator 边：
整张图完全来自依赖发现，没有添加任何显式依赖。用取均值而非求和，使该递推成为一个
压缩映射，因此上千步之后数值仍然有界、golden 精确。

```bash
examples/a2a3/tensormap_and_ringbuffer/sliding_window_deps/     # 以及 a5 的镜像
pytest examples/a2a3/tensormap_and_ringbuffer/sliding_window_deps --platform a2a3sim
```

`default`（24 步）在 a2a3sim/a2a3 与 a5sim/a5 上进 CI；`Dense16`（1000 步）为手动
用例，只加入基准列表。这也是 #2009 的 WAIT 边约简第一次显现出可测收益的负载——在
a2a3 上 Orch −20.47%、Effective −2.59%，dep_gen 报出 15,865 条 WAIT 边、其中 14,865
条冗余——从而修正了当初为它记录的"端到端中性"结论。

---

### 6. `tensormap_and_ringbuffer` 的有界位图 WAIT 边约简 — [#2009](https://github.com/hw-native-sys/simpler/pull/2009)

**Why：** TMR 会把一个 task 的操作数所隐含的每一条直接 WAIT 边都接上，包括那些已被
另一个直接前驱的传递 WAIT 路径覆盖的边。每条冗余边都要在 submit 时于
`wire_fanin_task` 内部付出一次 `lock_fanout` 往返和一次 `dep_pool.prepend`——各约
26 ns——并在该 task 的整个生命周期内占用一个依赖池条目。在稀疏图上这看不出来；在稠密
图上它主导了每次 submit 的开销，而当时没有任何手段能测出其中多少是可移除的。

**How：** 每个提交的 task 发布一个冻结的 64 位近期可达 WAIT 祖先位图，在 task 准备
阶段与其 sequence 一并打上；当位图证明另一个直接前驱已提供该路径时，窗口内的直接
WAIT 候选边被丢弃。约简精确保持 WAIT 可达性，因此没有任何 task 的最早开始时间会移动；
窗口之外的边保守保留。条目本身两种情况下都保留，因此保留与 pin 释放的记账完全不变
——冗余的 `WAIT|RETAIN` 边降级为 RETAIN-only，冗余的 `WAIT`-only 边降为 `DEP_NONE`。
两个架构都已上线。

```bash
# 先采集一次，再离线回放约简并测量其覆盖率
pytest examples/a5/tensormap_and_ringbuffer/qwen3_14b_decode --platform a5 --enable-dep-gen
python -m simpler_setup.tools.wait_reduction_sim outputs/<case>_<ts>/deps.json
python -m simpler_setup.tools.wait_reduction_sim deps_a.json deps_b.json --json report.json
```

代价是每 slot 16 B 的可达性存储——默认 ring 与 window 下为 1 MiB，随
`runtime_env.ring_task_window` 线性增长；两份运行时指南都已记录。`deps.json` 记录的
仍是**约简前**的边集，所以约简在那里改变的是边的 `flags`，不是边的有无。BL=128/256
暂缓；窗口选型的实测数据，以及"模拟器的 `estimated_*_removed` 列是边数上界、比实测
收益高估约 10 倍"这一说明，都在
`docs/investigations/2026-09-wait-reduction-bitmap-window-sizing.md` 中。

---

## 三、用户可见的缺陷修复

| PR | 修复描述 |
| --- | --- |
| [#2137](https://github.com/hw-native-sys/simpler/pull/2137) | 在 A2/A3 上，AICore 可能在 AICPU 尚未关完其寄存器窗口时就从一次 launch 返回；被这条时序落下的核会一直阻塞，直到主机复位设备。 |
| [#2124](https://github.com/hw-native-sys/simpler/pull/2124) | `host_build_graph` 运行在 resolution 线程上 SIGSEGV 崩溃——a2a3sim 上 `tests/st/a2a3/host_build_graph` 约 90 轮扫测崩 4 次，修复后 120 轮 0 次。 |
| [#2166](https://github.com/hw-native-sys/simpler/pull/2166) | A2/A3 onboard 上，CANN worker 的持续 FIFO 轮询耗尽实时 CPU 预算，在双槽 decode 期间产生周期性卡顿。 |
| [#2115](https://github.com/hw-native-sys/simpler/pull/2115) | 需要 SDMA workspace 的通信工作在模拟器上失败，因为模拟器根本不受理 workspace 请求。 |
| [#2135](https://github.com/hw-native-sys/simpler/pull/2135) | 一次 `host_build_graph` 运行若由提交它之外的线程 drain，在 `--enable-dep-gen` 下会静默地不写 `deps.json`；经普通的 `Worker.submit()` 并发即可触及。 |
| [#2154](https://github.com/hw-native-sys/simpler/pull/2154) | 单个 DFX lane 缓冲耗尽会冻结所有 lane，于是一次卡顿会把泳道采集的每一行都清空，而不是只影响真正卡住的那一行。 |
| [#2153](https://github.com/hw-native-sys/simpler/pull/2153) | 开启 profiling 时，每个运行边界要等一个 tick 才会被 collector 察觉 quiesce 或 stop，最多停顿 100 ms。 |
