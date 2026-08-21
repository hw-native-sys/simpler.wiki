# simpler 每周对外变更（2026-08-14 ~ 2026-08-20）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1. 每个 span 层级词现在都表示拓扑位置 — [#1877](https://github.com/hw-native-sys/simpler/pull/1877) [#1880](https://github.com/hw-native-sys/simpler/pull/1880) [#1893](https://github.com/hw-native-sys/simpler/pull/1893) [#1886](https://github.com/hw-native-sys/simpler/pull/1886)

**改了什么：** 每一行 `[STRACE]` 计时日志的 `name=` 字段，除此之外这一行的其它
部分都没变。分两个家族，只有第二个不止是改名。

**chip 家族**是纯粹的字符串替换 —— L2 永远是 chip，所以这些名字是静态的：

| 之前 | 现在 |
| ---- | ---- |
| `simpler_run` | `chip.run` |
| `simpler_run.bind` `.args` `.prebuilt` `.compatibility` | `chip.run.bind` `.args` `.prebuilt` `.compatibility` |
| `simpler_run.runner_run` | `chip.run.runner_run` |
| `simpler_run.runner_run.device_wall.*` | `chip.run.runner_run.device_wall.*` |
| `simpler_run.validate` | `chip.run.validate` |
| `simpler_prewarm.build` | `chip.prewarm.build` |

**node 家族**才是真正的改动：开头那个词不再是字面量，而是由发出它的进程自身的
level 解析得到。

| 之前（各层都硬编码 `l3.`） | L3 进程中 | L4 进程中 |
| -------------------------- | --------- | --------- |
| `l3.graph_build` | `node.graph_build` | `network1.graph_build` |
| `l3.submit` | `node.submit` | `network1.submit` |
| `l3.dispatch` | `node.dispatch` | `network1.dispatch` |
| `l3.frame_submit` | `node.frame_submit` | `network1.frame_submit` |
| `l3.activate` | `node.activate` | `network1.activate` |
| `l3.complete` | `node.complete` | `network1.complete` |

三个 Python 常量随词表一起改名，解析器改了一个函数名：

```diff
-level = WorkerLevel.host                      # 3
+level = WorkerLevel.node                      # 3
 
-@scene_level(SceneTestLevel.HOST)             # 3
+@scene_level(SceneTestLevel.NODE)             # 3
-@scene_level(SceneTestLevel.POD)              # 4
+@scene_level(SceneTestLevel.NETWORK1)         # 4
 
-spans = _strace_timing.legacy_spans(spans)
+spans = _strace_timing.invocation_spans(spans)
```

`SceneTestLevel` 现在是 `CHIP = 2` / `NODE = 3` / `NETWORK1 = 4`。

**Why：** `l3.` 是硬编码字符串，但发出它的代码 —— `Orchestrator`、
`WorkerThread`、`worker.py` —— 与层级无关，chip 之上每一层都用同一份代码驱动下一
层子节点。于是一个 L4 进程也把自己的 span 标成 `l3.`，读日志的人无法判断某一行由
哪一层产生。`simpler_run*` 则根本不含层级信息。

**How：** `python/simpler/worker_level.py` 成为"每层一个词"的唯一真相源，遇到未
映射的层级直接报错而不是臆造。Python 在 `Worker` init 时解析出该词并下推给
`common/host_span_names.h`，后者一次性拼出 7 个完整名字并持有到进程结束 —— 名字
必须活得比每个 `SpanScope` 都久，而每个 span 现构造一个名字会在分发路径上产生
分配。

词表背后的三项命名决策，各由一个 PR 定下：

- **L3 叫 `node` 而不是 `host`**（#1893）。`host` 命名的是**处理器** ——
  `HostLogger`、`host_span`、`host_runtime.so` 所属的那颗 CPU，与 `device` 相对
  —— L3 只是恰好跑在那里，L4 和 chip 运行时的一部分也是。450+ 个处理器语义的
  标识符原样不动。
- **L4 及以上按网络跳数计数**（#1880）。一个 node 有时挂在 pod 下，有时直接挂在
  supernode 下，所以改为数跳数：`SceneTestLevel.POD = 4` → `NETWORK1 = 4`，连同
  `.github/actions/pod-*` action、`_st-pod.yml`、`tests/st/.../l4_pod/`、
  `st_pod_peer` fixture 系列以及 job 名一并改。runner 的 `.env` 文件不在本仓库，
  因此读取端仍接受 `POD_*` 键并逐个以 `NETWORK1_*` 导出。
- **`ext.<producer>.<span>` 保留给 simpler 之外的生产者**（#1886），我们的视图
  只从我们自己的 span 推断我们自己的结构 —— 外部 span 不能再通过 `role` 改名泳道、
  通过 `slot_id`/`depth` 拆分线程，或让其所在进程自称是我们的。

硬编码旧字面量的下游会受影响：pypto-serving 的 `render_8lane.py`，以及 pypto 的
`hasattr(_strace_timing, "legacy_spans")` 探测 —— 它现在会退回到一个休眠的 `l3.`
过滤器，把 node family 的 span 混进来且不报错。读取归档日志的能力被移除 ——
retired 拼写映射和 wall-clock 记录前缀都已删掉。

---

### 2. host 日志记录改用单调时钟，每进程发一条 wall-clock 锚点 — [#1824](https://github.com/hw-native-sys/simpler/pull/1824)

**改了什么：** host 日志记录的前缀 —— 每行开头那个 `[…]`，包括 `[STRACE]` 行。

```diff
-[2026-08-14 09:12:33.481920][T0x7f2a][TIMING] emit_host_span: [STRACE] v=1 … ts=100 dur=20
+[mono_ns=1000002][T0x7f2a][TIMING] emit_host_span: [STRACE] v=1 … ts=100 dur=20
+
+# 每进程一条，在首次启用 TIMING 的 logger 初始化时发出：
+[mono_ns=999900][T0x7f2a][TIMING] clock_anchor: [CLOCK_ANCHOR] v=1 pid=1234 mono_ns=999900 wall_ns=1786…
```

**Why：** 同一行日志里有**两个时钟**。前缀是本地墙上时间
（`system_clock::now()` → `localtime_r` → `strftime`），而同一行 `[STRACE]`
payload 里的 `ts` / `dur` 是 `steady_clock`（即 `CLOCK_MONOTONIC`）纳秒。绝大多数
诊断行（`bind phase=…`、`Registering 3 kernel(s)`）只有前缀、没有 span，要把这样
一行定位到某个 span 的 `[ts, ts+dur)` 区间里就必须在两个时钟间换算 —— 而两者的
差值**不是常数**：NTP 校时和手动改钟只动墙上时间，不动单调时钟。同一性质也让墙上
时间前缀无法用于定序，因为一次回拨就能让后发生的行带上更早的时间戳。另外，
`[STRACE]` 语法是在 `strace.h` 里手工拼的，而它是被 inline 进每个消费方的头文件，
其中 `inv` 按 `%u` 打印，而 ABI 结构体的 `invocation_id` 是 `uint64_t`。

**How：** 前缀改成 `[mono_ns=…]`，与 span 时间戳同一时钟，整份日志落在一个时钟域
里。绝对时间并未丢失 —— 它从"每条记录格式化一次"变成"每进程一条
`[CLOCK_ANCHOR]`"，任意记录的近似绝对时间为 `wall_ns + record_ns - mono_ns`
（`fork()` 出的进程按 pid 各发各的）。
`simpler_setup.tools.strace_timing.parse_clock_anchors()` 把它读成 `ClockAnchor`，
由其 `to_wall_ns()` 完成换算。结构化 span 改走
`HostLogger::log_host_span(const SimplerHostSpan *)`，`HostLogger` 成为该语法的
唯一属主，`inv` 全程保持 64 位。

[#1886](https://github.com/hw-native-sys/simpler/pull/1886) 随后移除了解析器对
旧 wall-clock 前缀的兼容，因此本次变更之前采集的日志当前工具已无法解析。

---

### 3. Graph 边界参数改用 `GraphTaskArgs`，不再是 `CoreTaskArgs` — [#1900](https://github.com/hw-native-sys/simpler/pull/1900)

**Why：** Graph 边界最多只能携带 32 个 tensor 和 16 个 scalar，因为它**就是**一个
`CoreTaskArgs`，而每个 task 的 payload 容量都继承自该类型。真实的 decoder layer
两边都不够用：DeepSeek-V4 的 attention block 单独就需要 47 个 tensor；又因为
Graph body 是自由函数，既够不着调用者栈帧也够不着循环变量，所有循环不变的局部量
也必须跨越边界 —— 一个 decoder layer 就要 31 个 scalar。直接把 `CoreTaskArgs`
撑大会让 `PTO2TaskPayload` 从 4864 字节涨到 17152 字节，并连带放大发往 device 的
每一字节 payload —— 对跨越一个 decoder layer 的图而言是数百 MB。

**How：** 边界拿到自己的类型 `GraphTaskArgs`，容纳 128 个 tensor 和 64 个 scalar。
这层耦合本来就不必要：`graph_reset_outer_payload` 会把外层 GRAPH task 的
`tensor_count` 清零，边界根本到不了 payload，只在 host 侧被读取。
`PTO2TaskPayload` 大小不变，device 看到的字节也不变，代价只落在编排侧栈上 ——
唯一那个边界占 2888 字节。所有 Graph body 签名和 submit 处的边界局部变量随之改
类型。

```diff
-void decoder_layer(const CoreTaskArgs &args) {
+void decoder_layer(const GraphTaskArgs &args) {
     // body 内部的 node args 仍然是 CoreTaskArgs
     CoreTaskArgs node_args;
     node_args.add_input(args.tensor(0).ref());
     rt_submit_aic_task(FUNC_MM, node_args);
 }
-void submit_layer(const CoreTaskArgs &args) { rt_submit_graph(&decoder_layer, args); }
+void submit_layer(const GraphTaskArgs &args) { rt_submit_graph(&decoder_layer, args); }
 
-    CoreTaskArgs layer_args;
+    GraphTaskArgs layer_args;
     layer_args.add_input(weight);
     layer_args.add_scalar(layer_idx);
```

`GRAPH_MAX_TENSOR_ARGS` 从共享的 `graph_cache.h` 移到各架构的 `pto_types.h`，与它
所约束的类型放在一起。

---

### 4. host_build_graph 上不再有 `set_initial_value` — [#1930](https://github.com/hw-native-sys/simpler/pull/1930) [#1922](https://github.com/hw-native-sys/simpler/pull/1922)

**Why：** `TensorCreateInfo::set_initial_value` 是从 `tensormap_and_ringbuffer`
逐字拷贝过来的，拷贝保留了那次存储，却丢掉了它成立的前提。
`fill_tensor_initial_value` 会 memcpy 到 `ChipTensor::buffer.addr`，而在本运行时
这是一个编排侧 host 无法访问的 GM heap **device** 地址 —— 于是每一次调用都会在
所有 host_build_graph 路径上把编排器打挂。就算让它能写，也仍然解决不了它本来
要服务的场景：初值无法在 Graph Execution 下存活，因为每次提交都会把输出物化到
它自行推导的地址上，所在 heap 块的旧内容从不被读取，录制期写一次的值到不了任何
一次回放。

**How：** 直接删掉该方法，而不是让它在运行期失败 —— 于是使用它的编排在
host_build_graph 上**编译不过**，而不是编过之后在 device 上崩。要让运行时分配的
buffer 有确定初值，就让一个 task 去写；#1922 对 DeepSeek-V4 用例就是这么做的：
新增 `hc_head_mixes_zero` AIV kernel 清零 split-K 目的地，并用显式依赖保证每个
`hc_head_linear` 的 AtomicAdd 排在它之后。

```diff
-            TensorCreateInfo h_tile_i8_ci(2, h_tile_shapes, DType::INT8);
-            h_tile_i8_ci.set_initial_value(0);
-            TaskOutputTensors alloc_144 = alloc_tensors(mixes_raw_ci);
+            TensorCreateInfo h_tile_i8_ci(2, h_tile_shapes, DType::INT8);
+            CoreTaskArgs params_zero;
+            params_zero.add_output(mixes_raw_ci);
+            params_zero.launch_spec.set_block_num((t_linear + 15) / 16);
+            TaskOutputTensors zero_outs = rt_submit_aiv_task(367, params_zero);
+            PTO2TaskId zero_tid = zero_outs.task_id();
```

`tensormap_and_ringbuffer` 保留该填充 —— 它的编排器跑在 AICPU 上，可以直接寻址
GM heap —— 所以它的 `scalar_data` 示例与 golden 不受影响。两个运行时各自持有一份
该头文件。

---

### 5. Graph 录制与外层提交并行，遇到不支持的构造改为直接 latch 致命错误 — [#1897](https://github.com/hw-native-sys/simpler/pull/1897) [#1929](https://github.com/hw-native-sys/simpler/pull/1929)

**Why：**

1. `graph_begin` 在原地录制 body，提交线程在整个录制期间被阻塞，其间无法提交任何
   其它东西。
2. 整个编排只有一个录制槽位，key 与在飞录制不同的 Graph 会被**静默降级**成普通
   提交。连续提交四个不同 key 时大约只有一半被录上，每个被降级的提交都按普通
   task 全价支付其节点开销 —— 实测 82 次预期提交只录了 79 次，host 侧提交 task
   数 1131 → 1486。

**How：**

1. `graph_begin` 一旦算出身份哈希就发布一个 zero-heap 外层 shell 并返回；一个常驻
   worker 从边界参数的深拷贝中录制内部节点，其输出寻址落在以
   `GRAPH_RECORD_VIRTUAL_BASE` 为基址的私有区间，因此录制不触碰任何共享分配器
   状态。下一次非 Graph 操作 join 该 worker 并回填所有延迟 shell。
2. 不同 Graph 身份可并发录制 —— 常见的四录制器场景被预热，并可增长到 Definition
   上限 —— 延迟 shell 在下一个 barrier 或编排结束时按程序序 finalize，于是"第二个
   到达的不同 key"不再被降级。

由于 shell 在 body 录制之前就已发布，它的 task id 和 TensorMap producer 已经进入
序列，因此遇到不支持的构造不能再靠"在普通路径上重跑 body"来兜底：`graph_end()`
拒绝发布，commit latch 一个 `PTO2_ERROR_INVALID_ARGS`。在 shell 被接受**之前**
即可检测出的条件仍然走 fallback。`PTO2TaskAllocator::init()` 现在会断言所配置的
heap 位于 `GRAPH_RECORD_VIRTUAL_BASE` 之下。

---

### 6. DFX 诊断开关：统一的多轮契约，并拒绝不可能的组合 — [#1891](https://github.com/hw-native-sys/simpler/pull/1891) [#1907](https://github.com/hw-native-sys/simpler/pull/1907)

**改了什么：** 六个诊断开关中哪些真正生效、以及在哪个前端上生效。这六个是
`--enable-chip-swimlane`、`--dump-args`、`--enable-pmu`、`--enable-dep-gen`、
`--enable-scope-stats`、`--enable-swimlane-overhead`；而 `--rounds N` 用于重复跑
一个用例来测时延，必须把这六个全部强制关掉：采集本身有开销（污染被测的时延），
且每一轮都会覆盖上一轮的产物。

**Why：** 这一条规则被写了三遍且彼此不一致，还有第四处直接把一个开关丢了。

| 开关 | pytest `test_run` | standalone `run_module` |
| ---- | :---------------: | :---------------------: |
| `--enable-chip-swimlane` | 关 | 关 |
| `--dump-args` | 关 | 关 |
| `--enable-dep-gen` | 关 | 关 |
| `--enable-scope-stats` | 关 | 关 |
| `--enable-pmu` | **关** | **没关** |
| `--enable-swimlane-overhead` | **没关** | **没关** |

更糟的是，standalone 的多设备分发从不把 `--enable-pmu` 透传给真正干活的子进程 ——
另外五个都传了 —— 于是 `python test_x.py --enable-pmu` 在这条路径上会跑完、报
PASS、没有任何 PMU 数据，且不给任何提示。还有两个洞：两个前端都不拒绝"只给
`--enable-swimlane-overhead` 不给 `--enable-chip-swimlane`"这种永远产不出 overhead
轨道的组合（而且该开关连 `diagnostics_on` 都没算进去，所以根本不会分配输出目录）；
以及只要传了 `--enable-chip-swimlane`，pytest 就拒收 L3 用例 —— 这道防线本是为了
避免 L3 的多个 chip 子进程互相覆盖 `chip_swimlane_records_<ts>.json` —— 连
`--rounds > 1` 下也拒，而那时 swimlane 已被关闭、根本不会产生该文件。

**How：** 两个入口都通过唯一的 `_effective_diagnostic_options` 解析全部六个开关，
不可能再漂移；`--enable-pmu` 补进子进程透传集合，`enable_swimlane_overhead` 补进
`diagnostics_on`。`_validate_diagnostic_flags` 只保存一次组合规则，各前端翻译成
自己的用法错误 —— standalone 用 `parser.error`，pytest 用 `pytest.UsageError`，
后者让这次调用失败而不是让每一个被收集的 scene test 失败。standalone 的检查跑在
PTO-ISA 提前 checkout 之前，因此被拒的组合不产生任何 clone 开销。#1907 随后把 L3
的拒绝收窄到单轮运行：

```diff
-    if config.getoption("--enable-chip-swimlane", default=0):
+    if config.getoption("--enable-chip-swimlane", default=0) and config.getoption("--rounds", default=1) <= 1:
```

```console
$ python tests/st/a2a3/host_build_graph/graph_execution/test_graph_execution.py \
      -p a2a3 --enable-swimlane-overhead
error: --enable-swimlane-overhead requires --enable-chip-swimlane
```

---

## 二、新特性

### 1. DeepSeek-V4 FLASH 43 层 decode，两个运行时都可跑 — [#1838](https://github.com/hw-native-sys/simpler/pull/1838) [#1900](https://github.com/hw-native-sys/simpler/pull/1900) [#1921](https://github.com/hw-native-sys/simpler/pull/1921) [#1922](https://github.com/hw-native-sys/simpler/pull/1922) [#1926](https://github.com/hw-native-sys/simpler/pull/1926)

**Why：**

1. 仓库里没有任何从 pypto-lib 采下来的分布式整网示例 —— 所有 scene test 要么是
   手写 kernel，要么是单层切片，因此没有任何用例覆盖专家并行 MoE 的
   dispatch/combine、经由 comm domain 的 TP2 LM head，或一张真实 decode forward
   规模的图。
2. 移植过来之后，该用例在 `host_build_graph` 上无法原样运行。编排会读取 task 产出
   的 tensor（`recv_count_out`、`hc_attn_scale_*`）来驱动自己的循环，而该运行时在
   device 执行任何东西之前就构建完整张图，这些读取没有值可返回；在
   `tensormap_and_ringbuffer` 上它们则会让 AICPU 编排器卡在 producer 等待上。

**How：**

1. `examples/a2a3/tensormap_and_ringbuffer/deepseek_v4_flash_decode/` 把完整的
   DSv4 FLASH decode forward 移植为 2 die 上的 level-3 scene test：7.8k 行采集来的
   chip 编排、367 个 incore kernel、一个 comm domain（12 个 window buffer、约
   6.6 MiB）、每 rank 92 个 tensor 与 13 个 scalar，以及覆盖 80 个网络参数的确定性
   fixture。#1900 增加了 Graph 形态的 `host_build_graph` 版本：把 20 次迭代的
   decoder layer 循环改写成每次迭代一个 `rt_submit_graph` —— 只录制一次 744 节点的
   Definition，启动时 host 侧提交 1131 个 task，而不是把 15991 个交给 device
   scheduler。
2. 这些读取按角色从编排器上移走：30 处 scale 读取变成每个 kernel 自己从 GM 解包的
   额外 tensor 输入（#1921）；10 处 MoE tile 循环的 trip count 变成由 scheduler 在
   分发点求值的 **dispatch predicate**（#1926）；6 处 `set_initial_value(0)` 变成
   device 侧的清零 kernel（#1922）。于是 `decode_fwd_graph.cpp` 不再含任何运行时
   特有的改写 —— 它就是 TMR 编排的 Graph 形态。

```diff
-                    uint32_t indices_n_rows[2] = {static_cast<uint32_t>(expert), 0};
-                    int32_t n_rows = get_tensor_data<int32_t>(recv_count_out, 2, indices_n_rows);
+                    int32_t n_rows = EXPERT_ROWS_BUDGET;   // 静态的 per-expert tile 网格
                     int64_t n_tiles = ((static_cast<int64_t>(n_rows) + 15) / 16);
                     for (int64_t t = 0; t < n_tiles; t += 1) {
                         int64_t t0 = (t * 16);
-                        int64_t valid_rows = std::min<int64_t>(n_rows - t0, 16);
+                        CoreTaskPredicate expert_rows_pred;
+                        expert_rows_pred.operand.tensor = &recv_count_out;
+                        expert_rows_pred.operand.ndims = 2;
+                        expert_rows_pred.operand.indices[0] = static_cast<uint32_t>(expert);
+                        expert_rows_pred.operand.indices[1] = 0;
+                        expert_rows_pred.op = PredicateOp::GT;
+                        expert_rows_pred.target = t0;
                         …
+                        params_t51.set_predicate(expert_rows_pred);
                         rt_submit_aic_task(53, params_t51);
```

两个 DSv4 用例都是 `manual`（368 个 kernel 编译要几分钟）且 `skip_golden` ——
上游用同一 fixture 跑 `golden_fn=None`，数值覆盖由 pypto-lib 里的独立 kernel
harness 承担。TMR 的 ring heap 增至 2 GiB 与 HBG 对齐，因为无论实际路由如何，
每个 MoE layer 的 32 个专家现在都会分配 tile scratch。

---

### 2. Graph body 内部支持 dispatch predicate — [#1912](https://github.com/hw-native-sys/simpler/pull/1912)

**Why：** 带 predicate 的 task 一旦被录进 Graph，整次录制就被标记为不支持，于是
编排在外层 shell 已进入 task 序列之后才失败。障碍是表示层面的：`submit` 会把
predicate 解析成一个绝对 GM 地址，而 Definition 是在每次调用都会移动的 buffer 上
回放的。任何想做数据相关分发的编排 —— 上面的 DSv4 MoE tile 循环正是如此 ——
因此完全用不了 Graph Execution。

**How：** operand 改用与 tensor arg 相同的方式录制 —— 分类后的来源加上其内部的
元素索引 —— 由 `materialize` 为本次执行重绑定该 tensor，并把两者组合成地址。
`GraphPredicate` 承载它上线，`GraphNodeDefinition` 用它本来就在补位的两个字节指向
它，采用 1 起始的槽位号，因此全零的节点定义天然就是无 predicate 的。分发侧毫无
变化：predicate 不成立的 task 落入 dummy 队列、就地退休，并照常解析其 fanout。

```cpp
CoreTaskArgs clobber_args;
clobber_args.add_inout(x);

CoreTaskPredicate pred;
pred.operand.tensor = &gate;   // boundary / internal / external 三种来源均可
pred.operand.ndims  = 1;
pred.operand.indices[0] = 1;
pred.op     = PredicateOp::GT;
pred.target = 0;
clobber_args.set_predicate(pred);

rt_submit_aic_task(FUNC_CLOBBER, clobber_args);
```

predicate 是条件而非依赖 —— 调用方仍需自行对 operand 的 producer 声明依赖。录制
阶段会在 host 侧以具名的"不支持构造"拒绝回放无法兑现的情况（operand 分类为节点
自身的输出、或根本无法分类；索引越出 operand 范围）。新增 scene test
`graph_predicated_dispatch`（a2a3 与 a5）；`predicated_dispatch` 也补了 a5 版本 ——
此前 a5 scheduler 的 predicate 求值完全没有覆盖。

---

### 3. 度量 host bind 路径：phase 记录、传输泳道，以及免 device 运行 — [#1868](https://github.com/hw-native-sys/simpler/pull/1868) [#1846](https://github.com/hw-native-sys/simpler/pull/1846) [#1900](https://github.com/hw-native-sys/simpler/pull/1900) [#1935](https://github.com/hw-native-sys/simpler/pull/1935) [#1934](https://github.com/hw-native-sys/simpler/pull/1934)

**Why：** host_build_graph 的 bind 阶段全部计时手段，就是 `runtime_maker.cpp` 里
的六行日志：

```cpp
LOG_INFO("TIMING: args_malloc_copy       = %" PRId64 "ms", ...);
LOG_INFO("TIMING: static_arena_setup     = %" PRId64 "ms", ...);
LOG_INFO("TIMING: gm_heap_acquire        = %" PRId64 "ms", ...);
LOG_INFO("TIMING: shared_mem_acquire     = %" PRId64 "ms", ...);
LOG_INFO("TIMING: prebuilt_runtime_arena = %" PRId64 "ms", ...);
LOG_INFO("TIMING: total_init_runtime_impl= %" PRId64 "ms", ...);
```

四个问题都在这六行里：

1. **毫秒精度，而预算是亚毫秒级。** 它们来自 `gettimeofday`，单位与被测量同一量
   级；而且是 `LOG_INFO`，没有开关可关。
2. **三个 H2D 传输段根本没有被计时。** 没有 `graph_upload`、没有 `sm_h2d`、没有
   `arena_h2d` —— 而这恰恰是本周 #1884、#1894、#1895 所优化的那几段
   （`arena_h2d` 2,242,048 → 704 字节）。此前根本无从测量这些优化是否奏效。
3. **submit 级操作走另一套不相干的机制，且时钟是第三个。**
   `HostOrchestratorProfileBinding` 只在 `--enable-chip-swimlane 4` 时绑定，把记录
   路由进 chip swimlane collector，时间戳取自 profiling counter 的 tick 域再经
   `host_fallback_cycles_to_ns()` 换算。于是同一条 prepare 路径上有三个时钟 ——
   `gettimeofday`、该 tick 域、以及 `[STRACE]` span 用的单调时钟 —— 互相对不上。
4. **device 一 stall，host 侧数据也一起没了。** 想从 DSv4 HBG 用例拿到 prepare
   计时，就得真跑 device 并干等 45 秒的 scheduler 超时。

（#1846 补上第五个：L4 泳道的 host 与 device 两侧处在不同时钟域，画在一起对不齐。）

**How：** 一个带 kind 标签、跑在 host 单调时钟上的 `HostPhaseRecord`
池，含 **17 个 kind** —— 12 个 bind 段（`BindArgs`、`BindArenaBuild`、
`BindStaticArena`、`BindGmHeap`、`BindSharedMem`、`BindRuntimeInit`、
**`BindHostOrch`、`BindGraphUpload`、`BindRelocate`、`BindSmH2d`、
`BindArenaH2d`**、`BindHostViewClose`）和 5 个 submit 级（`OrchSubmitTask`、
`OrchAllocTensors`、`OrchRecordNode`、`OrchGraphSubmit`、`OrchBuildDefinition`）。
三个消费方共用这一个池：

| 视图 | 形式 | 开关 |
| ---- | ---- | ---- |
| `LOG_TIMING` 汇总 | 每 kind 一行 `bind phase=<name> start_ns=… dur_ns=…` | `SIMPLER_HBG_BIND_BREAKDOWN_ENABLE` |
| chip 泳道的 host lane | 三个 H2D 段各有 lane 并带字节数，与等待它们的 device 执行并排 | `--enable-chip-swimlane 4` |
| 逐事件产物 | `host_phase_records.jsonl`，每 pass 一个 JSON Lines 对象 | 上述两者任一 |

per-kind 计数器无论是否保留记录都是精确的，因此汇总在 `--rounds > 1`（所有产物
采集器关闭）下依然可用。#1846 用 endpoint anchor group 与最小 RTT 采样做
host/device 时钟关联，支持 A3 与 A5 的计数器频率，并在创建输出文件之前就拒绝混合
时钟域。`SIMPLER_SKIP_DEVICE_RUN`（#1900）让 `simpler_launch_run` 在 prepare 之后
立即返回 —— 编排、构图、重定位和 SM H2D 都会跑，kernel 下发及其完成等待不跑 ——
#1935 则把产物写入挪出 device-run 路径，使 skip 分支同样产出它。

```bash
SIMPLER_HBG_BIND_BREAKDOWN_ENABLE=1 SIMPLER_SKIP_DEVICE_RUN=1 \
    python tests/st/a2a3/host_build_graph/qwen3_14b_decode/test_qwen3_14b_decode.py -p a2a3
# → outputs/<case>_<ts>/host_phase_records.jsonl（每 pass 一个 JSON Lines 对象）
python -m simpler_setup.tools.strace_timing <log> --swimlane out.json
```

#1934 定死了 < 1 ms 控制面目标究竟覆盖哪几段 ——
`host_orch + graph_upload + relocate + sm_h2d + arena_h2d` —— 并指出它是**成本份额
之和而非一段区间**：`arena_h2d` 在 `host_view_close` 之后约 250 ms 才跑，拿两个
时间戳相减会高估两个数量级。`--rounds > 1` 仍是该产物的真正门禁：它强制关闭所有
诊断开关，于是没有输出目录可写。`SIMPLER_SKIP_DEVICE_RUN` 是"存在即生效"的 ——
写 `=0` 也照样跳过 —— 且不产出任何输出，所以在该变量下的运行是计时工具，不是
测试。

---

### 4. 从已有 trace 证明 native decode 的重叠 — [#1811](https://github.com/hw-native-sys/simpler/pull/1811)

**背景：** 一次运行按阶段执行 —— `prepare`（其中 `bind` 是最贵的一段）、
`launch`、`wait`、`finalize`。preparation 是 host 工作，所以分阶段 native lane 的
全部意义就在于：第 N+1 次运行的 preparation 与第 N 次运行的 device 执行**同时**
进行。一旦这个重叠没了，每个 token 都要串行支付一次本该被藏起来的 preparation。

**Why：** 没有任何东西检查过它。一个把流水线串行化的回归，只会表现为一个时延
数字，且没有任何信号指出是哪一段退化了。肉眼也看不出来：K 级流水并不等于 K 个
线程 —— direct-chip lane 用**一个** OS 线程同时驱动 `prepare(N+1)` 和
`finalize(N)`，于是一次 40 轮的 K=2 压测把 40 个重叠的运行生命周期全放在同一个
tid 上。Perfetto 在一条 track 内按时间戳包含关系嵌套 slice，因此 `--swimlane` 把
第 N+1 次运行的 span 画进了第 N 次的根 span **里面** —— 把重叠渲染成了嵌套，恰好
藏起了该视图存在的意义。

**How：** `--assert-native-overlap` 把它变成可机器校验的断言。对同一子进程上每一
对相邻运行，它要求：

1. `bind(N+1)` 与 `runner_run(N)` 相交 —— preparation 确实与前一次的 device 窗口
   重叠；
2. `runner_run(N+1)` 不早于 `claim_release(N)` 开始 —— 下发保持 FIFO。

每行 `[STRACE]` 本来就带 `ts` 和 `dur`，所以判据 1 就是对其中两个区间做一次相交
测试：

```text
并行（通过）
  run N    runner_run  [1000 ─────────────────── 5000)
  run N+1  bind                   [3000 ── 4200)

串行（失败）
  run N    runner_run  [1000 ─────────────────── 5000)
  run N+1  bind                                    [5100 ── 6300)

  NativeOverlapError: preparation did not overlap: sequence=7
      prepare=[5100,6300] predecessor_device=[1000,5000]
```

"相邻"的定义是：先按 pid 分桶 —— L3 父进程与每个 L2 子进程各成一条 lane —— 再在
每条 lane 内按 `runner_run.ts` 排序，因此一对就是在 **device 上**前后相继的两次
运行。缺 span、下发顺序非单调、一条 lane 上不足两次完整运行，这三种情况都算错误
而不是静默通过。

`chip.run.claim_release` 是为此新增的唯一一个 span：它包住 finalize 里的
`release_native_run`，即后继运行的 launch 变为可下发的那一刻，此前没有任何 span
标记这个边界（`node.post_fence_retirement` 对 L3 尾部起同样作用）。读 `bind` 而不是
整个 prepare 是刻意保守的 —— `bind` 位于 prepare 之内，所以它报出的重叠必定也是
prepare 有的重叠。视图一侧，depth-0 span 互相重叠的线程现在按 pipeline slot 拆成
多条 lane，重叠因此跨 lane 可读，而不再坍缩成虚假嵌套。

```bash
python -m simpler_setup.tools.strace_timing <log> --assert-native-overlap
# 可选、更强的断言：还要求 prepare(N+1) 在 device(N) 之内结束
python -m simpler_setup.tools.strace_timing <log> \
    --assert-native-overlap --require-hidden-prepare
```

A2/A3 的并发 prepare 压测在全部 39 对相邻运行上断言该性质，且不改变调度行为。
`--require-hidden-prepare` 是可选项，因为它对共享机器分给 preparing 线程多少
host CPU 很敏感。

---

### 5. 由 mpirun 拉起的跨机 L3 worker 组 — [#1623](https://github.com/hw-native-sys/simpler/pull/1623) [#1624](https://github.com/hw-native-sys/simpler/pull/1624)

**Why：** 此前触达另一台机器的唯一手段是 `add_remote_worker`，而它的单位是
**一个 worker、一个 `host:port`**：

```python
w = Worker(level=4)
w.add_remote_worker(RemoteWorkerSpec(endpoint="10.0.0.2:5001", ...))   # 第 1 台机器
w.add_remote_worker(RemoteWorkerSpec(endpoint="10.0.0.3:5001", ...))   # 第 2 台机器
...                                                                    # 每台机器调一次
```

于是所有东西都在父侧随 rank 数线性增长：你得自己在每台机器上起一个 L3 进程并给它
一个端口；每个 rank 各占一条 TCP 会话承载 task **和**控制流量；加入 Global
CommDomain 还要经串行的 L4 descriptor broker 一个 rank 一个 rank 地走。

**How：** 一次调用注册整组，一个 `mpirun` 把它拉起来。

```python
from simpler import Worker
from simpler.worker import MpiL3GroupSpec

w = Worker(level=4)                       # MPI L3 组要求父节点 level >= 4
ids = w.add_mpirun_worker_group(MpiL3GroupSpec(
    hosts=("10.0.0.2", "10.0.0.3"),       # 每主机一个 rank
    platform="a2a3",
    device_ids_by_rank=((0, 1), (0, 1)),
))                                        # 返回普通的 NEXT_LEVEL worker id
w.init()
```

父进程广播 rank-0 manifest，拉起**一个** `mpirun`，等待各 rank 的 ready 发布后把
每个 rank 当作普通 NEXT_LEVEL worker 挂上 —— 所以返回的 id 在任何接受本地 fork
worker id 的地方都能用。随后 `ALLOC_DOMAIN` 向所有 rank 并发扇出，descriptor 在
rank 侧经 MPI 集合通信交换，L4 import 阶段被整体跳过；部分组仍走串行 broker 路径。

**#1624 换掉了底下的传输层**：组的 task 与控制流量改走一个具名的 rank-0 共享内存
mailbox —— 一次 MPI bcast 出、gather 回 —— 取代每 rank 一条 TCP 会话。整组的
`submit_next_level_group` 被批成单个 PER_RANK 信封，rank 0 在两次请求之间 park 在
请求状态字上（Linux 上是共享 futex），而不是占住一个 host 核。这也是为什么
`MpiL3GroupSpec` 的那些 TCP 字段（`command_port_base`、`session_listen_hosts` 等）
虽然被接受却被忽略 —— 它们只为兼容 #1623 最初的 TCP 会话形态而保留。

v1 的 MPI descriptor 交换路径要求这些 id 作为一个完整集合使用；把 MPI rank 与其它
worker 混在一个组里、且规模等于组的 world size，会被拒绝。跨 rank 复用同一个
global device rank 会在 spec 构造时被拒绝 —— 它命名的是集群里的某一个设备，因此
无论重复出现在一个 rank 内还是跨两个 rank，都是同一种缺陷。新增的
`global_tload_mpirun_l3` L4 示例在真实硬件上验证了该路径：经一个整组的
`a3-fabric-v1` Global CommDomain，为每张 NPU 驱动一次 peer TLOAD。

---

### 6. SDMA 控制面在 `Worker.init()` 时预热一次，卡故障时 init 直接失败 — [#1896](https://github.com/hw-native-sys/simpler/pull/1896) [#1906](https://github.com/hw-native-sys/simpler/pull/1906)

**Why：** 某个 SDMA 通道上**第一次** `TPREFETCH_ASYNC` 要付一次冷的 STARS 提交
队列发布开销。该开销按通道计（约 92 µs）且在引擎内部串行，因此无法在核之间摊薄：
无论多少核发起，一次运行开头的 prefetch 都堵在它后面，而这笔账落在第一次真实运行
的关键路径上。

**How：** 提前把那条路径用一次"什么都不做的传输"走一遍。一个纯 vector 的预热 ELF
（`sdma_warmup_kernel.cpp`）从 `provision_dma_workspace` 中启动一次，对每个通道
touch 一次 channel-info cache line、读 head/tail 对、**原地**重写 SQE 字（identity
write —— 不提交任何传输），然后敲 doorbell。kernel 自己的注释记下了两个设计要点：

- 它是**纯 vector** ELF 而非 MIX，这样 `block_dim` 与 AIV 一一对应。MIX 启动会把
  `get_block_idx()` 限制在 cube 数上，导致两个 AIV 共用一个 stride 槽位。
- 通道按 **grid-stride** 遍历，而不是一个 block 一个通道，因为冷启动开销按通道计
  且与核无关 —— 实测：一个 block 预热全部 48 个通道后，随后的 48-block 启动全是
  热的。所以 `block_dim` 只决定遍历怎么切分。

各通道状态经一个 64 字节跨步的 buffer 回传（紧凑数组会丢掉相邻的存储，因为每个
预热核的 `dcci` clean 也会让邻居共享的那条 cache line 失效），通道数按平台发布
（a2a3 取自 PTO 常量，a5 为 0 —— 它不提供设备级 SDMA workspace），因此 launcher
不含硬编码拓扑。

**#1906 是另一半：** provisioning 会吞掉**所有**预热结果，于是一次在卡上失败的
launch 或 stream sync 仍然报成功，把中毒的 device 交给第一次运行 —— 并且那条路径
还会对 status buffer 调 `rtFree`，正是会在 `DEV_RUNNING_DOWN` 下阻塞、SDMA 致命
清理专门要避开的 per-resource 释放。现在预热**不可用**与 device **故障**被区分开：
缺少 ELF、没有通道、注册或分配失败仍算 provision 成功；而 launch 或 sync 失败会把
runner 标为不可用并让 provisioning 失败，于是 `finalize()` 走有界的 fatal 路径，
status buffer 留给整体 abandon 处理。declined 与 unreached 通道分开上报；某架构带了
预热源码却没有产出 object 时会在构建期告警，而不是静默降级。

无 API 变更 —— 这些都发生在 `Worker.init()` 内部。PTO-ISA 固定到 `cd4a3d3f`，
它提供 `WarmupSdmaControlPathForAiv`。

---

### 7. scene test kernel 按 incore 产物缓存并并发编译 — [#1869](https://github.com/hw-native-sys/simpler/pull/1869)

**Why：** 缓存此前只有整 callable 一级，所以改动某个用例里的一个 kernel 会让该
callable 的所有 kernel 全部重编；编译默认串行以免拖垮 host，这让几百个 kernel 的
用例（DSv4 的 367 个、qwen3 的）冷跑一次就是几分钟的单核工作；而且缓存 key 嵌了
checkout 的绝对路径，在另一台 CI runner 上恢复的条目永远命不中。

**How：** 缓存新增第二级 —— `callable.bin` 未命中时，每个 incore kernel 从
`build/cache/kernels/incore/` 各自加载独立产物，只有缺失或变更的 kernel 才重编，
然后组装出新的 callable。incore key 与编排源码、callable ABI、`func_id`、签名和
所属 test class 无关，并使用 checkout 相对路径，因此不同用例目录下的 callable 可以
共享同一产物，在另一台 runner 上恢复的缓存也能命中。编译现在可跨 class **并且**
跨同一 callable 的产物推进，但共用同一个进程内信号量，因此两级并行不会相乘。

```bash
# 默认预算由串行改为 min(8, max(1, 可用 CPU - 2))
pytest tests/st --platform a2a3
pytest tests/st --platform a2a3 --compile-workers 16     # 显式覆盖
```

该预算统计的是实际的编译器子进程数，而非 class 线程数。当 `build/` 不可写
（安装到只读 `site-packages` 的 wheel）时，缓存被跳过并告警，所有 callable 在进程
内编译，与缓存出现之前一致。

---

### 8. Qwen3-14B decode 上 A5，两个运行时均可跑 — [#1818](https://github.com/hw-native-sys/simpler/pull/1818) [#1833](https://github.com/hw-native-sys/simpler/pull/1833)

**Why：** 40 层的 Qwen3-14B decode 示例此前只有 a2a3 版本，A5 没有整模型负载可用于
验证 —— 而移植并非机械工作：A5 的 cube、pipe 和 barrier 接口差异足以让直接拷贝
"编得过、算得错"。

**How：** `examples/a5/tensormap_and_ringbuffer/qwen3_14b_decode/` 完成移植，并在
A5 硅片上通过 golden —— 输出与全部 40 层 KV cache 在 RTOL=5e-2 / ATOL=1e-1 下与
torch 参考一致。#1833 补上使用 host graph execution 的 `host_build_graph` 形态。
PR 中记录了五处差异：`set_block_num` → `set_core_num`（仅 TMR）、`pipe_barrier`
参数限制为 `{PIPE_MTE3, PIPE_M, PIPE_ALL}`、18 个 AIC kernel 中 matmul Left tile
由 `RowMajor` 改 `ColMajor`、FAI attention extern 由硬 FFTS `SyncAll` 改为软 GM
计数器 `SYNCALL<Soft, Mix>`（A5 没有 FFTS），以及 `ring_dep_pool=65536` ——
40 层图约 3.2 万条在飞依赖会撑爆 A5 默认的 16k 依赖池。

---

### 9. `host_build_graph` 接入 benchmark 工具链 — [#1797](https://github.com/hw-native-sys/simpler/pull/1797)

**Why：** `tools/benchmark_rounds.sh` 默认假定 `tensormap_and_ringbuffer`：一份
语料、一套列、以及 `--serial-orch-sched` 这类 TMR 专属开关。既没法 benchmark 一个
HBG 用例，又不能把 TMR 的 `Orch` / `Sched` 列印给一个根本没有 device 编排器的
运行时 —— 那会把 0 当成测量值报出去。

**How：** 每个架构/运行时象限在脚本顶部各有自己的语料列表，TMR 保持为默认，每个
象限按名字纳入其对应的 Qwen 用例。只报告该运行时真实支持的计时列（`Orch` 与
`Sched` 仅 TMR），benchmark 轮次中跳过 golden 校验，baseline 与 current 共享一次
`task-submit` 分配但工作区隔离。失败会穿透 `task-submit`、`tee` 管道和并行对比
运行传播出来。

```bash
tools/benchmark_rounds.sh -r host_build_graph -n 100      # -d/--device 可省，自动分配
```

四个昂贵用例仍保留在 daily 而非 per-PR CI 中，并由显式的象限与 manual 断言保护
路由。

---

### 10. host dep-gen 捕获外层 Graph 提交 — [#1911](https://github.com/hw-native-sys/simpler/pull/1911)

**Why：** `--enable-dep-gen` 产出的依赖图在 a2a3 与 a5 上都漏掉了运行时可见的外层
Graph 提交，因此使用 Graph Execution 的编排，其 `deps.json` 恰好在 Graph 所在位置
是个空洞 —— 而且编排中途失败的运行会留下未关闭的 capture 记录。

**How：** 外层 Graph 提交改走正常的 fan-in 标注路径被捕获，因此 creator 与
tensormap 边界边的标注方式与普通 task 完全一致，capture 记录在成功和失败时都会
关闭。Graph 执行本身不变。新增混合 fallback 与纯 Graph 的 record/replay 用例覆盖，
回归断言现在只选取运行后产物，因此陈旧的 `deps.json` 无法蒙混过关。

---

## 三、用户可见的缺陷修复

| PR | 修复说明 |
| ----------- | ---------------------------------------------------------------- |
| [#1902](https://github.com/hw-native-sys/simpler/pull/1902) | 两个 L3 worker 拿到同一 backing 的不相交视图（`x[0]`、`x[1]`）时会产生一条虚假的 rank0 → rank1 边并被串行化；当两个 rank 的 kernel 各自自旋等待对方的跨 rank notify 时，整个运行以 `TENSOR_WAIT_TIMEOUT` 死锁。同一 task 引用同一 buffer 的两块不相交 tile 也会在 submit 时被误判为重叠写而拒绝。 |
| [#1898](https://github.com/hw-native-sys/simpler/pull/1898) | A5 上的 SPMD paged attention 对任何非零 query 都算错，且负载一旦跨越超过 `FIFO_DEPTH` 个 KV block 就直接挂死。A5 用例现在以与 a2a3 完全相同的 shape 和名字运行；该负载的仿真覆盖被移除（MIX kernel 无法为 CPU 模拟器构建）。 |
| [#1804](https://github.com/hw-native-sys/simpler/pull/1804) | 最大的 host_build_graph 图会以 `sched_error_code=5 INVALID_ARGS` 失败而小图正常 —— qwen3-14B 40 层 host-graph decode 从 0/6 变为 6/6。同时图节点改为边物化边分发，消除了每层约 530 µs 所有 AICore 空转的窗口。 |
| [#1847](https://github.com/hw-native-sys/simpler/pull/1847) | 已注销 callable 遗留的 `func_id` 表项会在整个 `Runtime` 生命周期里存活并指向可被重新分配的 GM，而且它是被**当作代码执行**的，表现为 PC 落在数据区的 AICore UB 越界（#1489）。 |
| [#1812](https://github.com/hw-native-sys/simpler/pull/1812) | 宽 producer 突发涌入 64 条目的 early-dispatch 队列时，会让发起的 AICPU scheduler 线程无出口地自旋。per-shape 候选队列同时由 64 增至 256。 |
| [#1850](https://github.com/hw-native-sys/simpler/pull/1850) | 经 `submit_sub` / `submit_sub_group` 交给子 worker 的 `Buffer` 可能在飞行途中被 close 并 unlink，让子进程在一个已无名字的 segment 上以 `FileNotFoundError` 失败；`Buffer.close()` 中 unlink 抛异常后无法重试；消费者侧 close 抛 `BufferError` 会留下无人可及的映射。 |
| [#1826](https://github.com/hw-native-sys/simpler/pull/1826) | 在 `ASCEND_RT_VISIBLE_DEVICES` 隔离下，除恒等映射外的每一对卡都会以 `domain_alloc_via_fabric: create local Fabric window -> 507899` 中止 comm domain。 |
| [#1858](https://github.com/hw-native-sys/simpler/pull/1858) | standalone 方式运行 scene test 时，模块中仅仅 import 进来的 `SceneTestCase` 子类也会作为额外的运行时组被执行。 |
| [#1837](https://github.com/hw-native-sys/simpler/pull/1837) | host_build_graph 容量耗尽时的提示指向了 `tensormap_and_ringbuffer` 专属的 `PTO2_RING_DEP_POOL`；现在会立即失败并给出指明真正耗尽资源的诊断，同时显式报告 HBG 的 inline fanin 上限。 |
| [#1835](https://github.com/hw-native-sys/simpler/pull/1835) | 在 native host mapping close 失败之后的 close 重放中，同一个 worker-chip region 会被释放第二次。 |
| [#1882](https://github.com/hw-native-sys/simpler/pull/1882) | Global CommDomain attachment 中非法的 `adapter_kind` / `adapter_profile` 只报 `'X' is not a valid AdapterKind`，不像 `address_space` / `role` 那样指明出错字段。 |
