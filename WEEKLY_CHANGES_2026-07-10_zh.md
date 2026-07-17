# simpler 每周对外变更（2026-07-10 ~ 2026-07-16）

本文通过示例对比呈现核心接口与功能变更；细节请见各 PR。

---

## 一、接口变更

### 1. `CallConfig::enable_dump_tensor` 更名为 `enable_dump_args` — [#1270](https://github.com/hw-native-sys/simpler/pull/1270)

**为什么：** DFX 参数 dump 子系统在早前几轮（#1072、#1143）只完成了部分更名：该功能 dump 的是*全部*任务参数，而非仅张量，但公开配置字段仍叫 `enable_dump_tensor`，DFX 标志仍叫 `SIMPLER_DFX_FLAG_DUMP_TENSOR`。由于该字段横跨 L3→L2 线协议、Python 解码器、nanobind 属性以及 `scene_test`，任何设置了 `enable_dump_tensor` 的外部调用方（如 pypto）都被绑定在一个仓库正在废弃的名字上。

**怎么做：** 将公开字段更名为 `enable_dump_args`（并将 `DumpTensorLevel` → `DumpArgsLevel`、`SIMPLER_DFX_FLAG_DUMP_TENSOR` → `SIMPLER_DFX_FLAG_DUMP_ARGS`），覆盖结构体、线协议编解码、Python 解码器、nanobind、`scene_test` 与示例。线协议的**字节布局不变**（字段位置保持，仅标识符改变），因此无需重新序列化。**不保留兼容别名**，下游调用方必须迁移。

```diff
- cfg.enable_dump_tensor = base.enable_dump_tensor
+ cfg.enable_dump_args = base.enable_dump_args
```

无别名——下游代码（pypto 等）中设置 `enable_dump_tensor` 的地方必须改为 `enable_dump_args`。

---

### 2. 纯输出张量不再在设备上清零 — [#1365](https://github.com/hw-native-sys/simpler/pull/1365)

**为什么：** 纯只写 `OUT` 张量在每次运行的参数暂存阶段会在设备上被清零（`device_memset`），因此 kernel 未写入的字节读回时为 `0`。对大输出而言，这次全缓冲区 HBM memset 是**可观测的每次运行开销**，且对正确性并非必需——`OUT` 张量只写，kernel 从不读取其初始内容，未写入的区域按约定即为未定义。

**怎么做：** 对纯 `OUT` 张量完全跳过暂存——`device_malloc` 后直接把缓冲区交给 kernel，不做 memset、不做 H2D 拷贝。`IN` / `INOUT`（先读后写）仍做 H2D；输出的 D2H 回拷不变。三条暂存路径（`a2a3` tensormap_and_ringbuffer、`a2a3` host_build_graph、`a5` tensormap_and_ringbuffer）一致应用。

```diff
- # golden 比对了整个 OUT 缓冲区（依赖隐式的清零）
- np.testing.assert_allclose(out, golden)
+ # kernel 未写入的 OUT 字节现在是未定义的——只比对已写入区域
+ np.testing.assert_allclose(out[:written], golden[:written])
```

若某 kernel 未写满纯 `OUT` 缓冲区、而 golden 比对整个缓冲区，此前被清零掩盖的未定义字节现在会暴露出来。此类 golden 必须只比对已写入区域。

---

## 二、新功能

### 1. `host_build_graph` —— a2a3 的主机侧编排运行时 — [#1185](https://github.com/hw-native-sys/simpler/pull/1185)

**为什么：** 此前唯一的生产运行时是 `tensormap_and_ringbuffer`，其编排器在设备侧（AICPU）运行并在设备上构建任务图。希望由主机 CPU 塑造任务图的负载——例如读取主机可见的控制张量来在设备运行前决定图结构——在 a2a3 上没有主机侧编排选项。

**怎么做：** 为 a2a3 新增 `host_build_graph`（hbg）运行时。编排器运行在主机 CPU 上，通过 SVM 恒等映射在主机侧读取控制张量以塑造任务图，将构建好的镜像 H2D 下发，设备仅启动调度器。通过 `runtime="host_build_graph"` 在场景测试中选择。附带 6 个 a2a3 示例（bgemm、dump_args、matmul、paged_attention、prepared_callable、vector_example）。

```python
@scene_test(level=2, runtime="host_build_graph")
class MyMatmul(SceneTestCase):
    ...
```

---

### 2. 谓词化 dispatch —— 就地退休任务而不下发 — [#1314](https://github.com/hw-native-sys/simpler/pull/1314)

**为什么：** 静态物化固定数量任务、只用其中子集（比动态调整图规模性能更好）的运行时，仍要为未使用的任务付出代价。具体案例：DeepSeek-V4 MoE `expert_routed` 在 incore kernel *内部*读取每个 expert 的行数——编排只有张量地址而没有值——因此"跳过空 expert"无法在 submit 时得知，而在编排中读取又会阻塞在 `wait_for_tensor_ready`（生产者必须先完成）。

**怎么做：** 新增一个由**调度器**在 dispatch 点求值的每任务谓词，而非在编排中求值。编排 API 通过 `args.set_predicate(pred)` 附加一个 `L0TaskPredicate`（操作数张量 + 索引 + `PredicateOp` + target）；`submit` 将其解析为绝对 GM 地址加一次比较。任务就绪时其生产者已完成，因此调度器无需等待即可读到当前值：PASS → 正常下发（所有 SPMD block）；FAIL → 任务经既有的仅依赖路径就地退休（fanin/fanout 仍会解算，消费者照常解锁）。

```cpp
L0TaskPredicate pred;
pred.operand.tensor = &ext_gate;   // 生产者必须是本任务的依赖
pred.operand.ndims = 1;
pred.operand.indices[0] = 0;
pred.op = PredicateOp::GT;          // gate[0] > 0
pred.target = 0;
args.set_predicate(pred);           // FALSE ⇒ 本任务永不下发到 AICore
```

谓词张量的生产者必须是被谓词任务的依赖，以保证任务就绪时值是当前的。Python 前端（`pl.spmd(predicate=...)`）另行提交。

---

### 3. L3-L2 消息队列的 L2 输入窗口 — [#1236](https://github.com/hw-native-sys/simpler/pull/1236)

**为什么：** L3-L2 消息队列的 L2 消费端一次只能持有**一个**活跃的 DATA / ERROR 输入句柄（`L3L2QueueEndpoint<>`），强制 `peek → 处理 → publish → release` 严格串行——每个输入完全退休后才能取下一个。持久化的 L2 循环因此无法预取下一个输入、也无法乱序完成：前一个输入的 AICore 在跑时，后续输入只能干等，没有重叠空间。

**怎么做：** 新增编译期输入窗口 `L3L2QueueEndpoint<N>`（L3 侧 `max_l2_input_inflight = N`，`1 <= N <= depth`），允许 L2 最多持有 N 个在途 DATA / ERROR 句柄——单在途的串行模型变为可流水线的窗口模型。`release()` 变为**逻辑**完成：队列只把共享 input head 推进到已完成的 **FIFO 前缀**，因此应用可乱序处理与发布，而物理回收仍严格有序、无死锁。STOP 不计入窗口并有独立的排空语义（`queue.input().drained()`）。队列 layout 与共享 ABI 不变。已折入 `tensormap_and_ringbuffer/l3_l2_message_queue` 示例。

```cpp
L3L2QueueEndpointConfig cfg{.max_l2_input_inflight = N};
// 持久化 L2 循环：
if (!queue.input().peek(kQueueTimeoutNs, input)) {   // 注意：现在按引用传入
    if (!queue.input().drained()) { /* 继续等待 */ }
}
```

`queue.input().peek()` / `try_peek()` 现在**按引用**接收句柄（原为指针）——既有调用方需去掉 `&`。`drained()` 仅在 STOP 被物理释放后返回 true；持久化 L2 代码应在 `drained()` 为 true 后才退出。

---

### 4. `critical_path.py` —— L2-swimlane 关键路径分析 — [#1354](https://github.com/hw-native-sys/simpler/pull/1354)

**为什么：** L2-swimlane 运行会产出每任务记录，但没有工具来重建关键路径。用户看不到依赖受限的延迟下限与实际执行 makespan 的对比，也看不到每个任务的时间里有多少是计算、多少是运行时调度停顿。

**怎么做：** 新增 `tools/critical_path.py`，纯后处理工具：自动发现运行目录下每个 rank/device，按观测到的 swimlane 时间戳构建 happens-before DAG，并计算两条关键路径——**Static CPM**（时长加权的最长路径 = 无限核下依赖受限的延迟下限）与 **Observed**（实际执行的反向"归因"回溯，把每个任务拆成计算加上其 `data-wait` / `core-wait` 停顿）。将 `critical_path_report.md` 写入运行目录。

```bash
python tools/critical_path.py <run-dir>
# 或： python tools/critical_path.py <run-dir> --report critical_path_report.md --top 25 --stdout
```

纯后处理（无设备、仅标准库）。消费该运行的 `l2_swimlane_records.json` + `deps.json` + `name_map.json`。

---

### 5. `deps_viewer` —— kernel 名称标签、early-dispatch 徽标、边模式 — [#1339](https://github.com/hw-native-sys/simpler/pull/1339) [#1340](https://github.com/hw-native-sys/simpler/pull/1340) [#1349](https://github.com/hw-native-sys/simpler/pull/1349) [#1374](https://github.com/hw-native-sys/simpler/pull/1374) [#1311](https://github.com/hw-native-sys/simpler/pull/1311) [#1321](https://github.com/hw-native-sys/simpler/pull/1321) [#1372](https://github.com/hw-native-sys/simpler/pull/1372)

**为什么：** `deps_viewer --format html` / DOT 图难以阅读，且隐藏了关键调度信号：
1. 计算节点从不显示 kernel 名称（只有 `(ring, task_id)`）；AIV-only 任务显示 `· -1`，MIX 任务只显示两个名字中的一个。
2. `dep_gen` 从不记录某次 submit 是否是被标记的 early-dispatch 生产者，因此 viewer 无法显示哪些任务驱动了 a2a3 `sync_start` early-dispatch 队列。
3. `deps.json` 里带有结构冗余的边（已有 A→B→C 时还有 A→C），把图弄乱，却没有办法隐藏它们；而一旦加了隐藏边的功能，reduced/omitted 视图又会让布局偏移、边的样条丢失。

**怎么做：**
1. （#1339）节点标签现在追加 `· <kernel 名称>`，由每个活跃核 slot 构建——AIC-only → AIC 名称、AIV-only → AIV 名称、MIX → 两者（保序去重）。
2. （#1340、#1349、#1374）`dep_gen` 捕获 `early_dispatch` 标志并在 `deps.json` 中按任务输出 `"early_dispatch": <bool>`；viewer 给被标记的生产者打 **🔥**、给完全由被标记生产者供给的消费者打 **⭐**、两者兼具打 **🔥⭐**。alloc 节点计为 🔥 源（#1349），但一个消费者要拿到 ⭐ 至少需要一个**非 alloc** 的被标记前驱（#1374）。
3. （#1311）新增 `--edge-mode {full,reduced,omitted}`——`reduced` 画传递归约后的最小边集，`omitted` 只画冗余的那部分补集（text + HTML，各写各的 `deps_viewer_{reduced,omitted}.*` 文件名）。（#1321、#1372）让布局在**各模式间完全一致**：所有边都留在 Graphviz 布局里、未选中的用背景色隐藏，并禁用边聚合，使选中边保留完整样条。

```text
(3, 8)   · paged_attention_cce_aic + paged_attention_cce_aiv   (MIX)
(3, 213) · silu                                                (AIV-only, was · -1)
🔥 (3, 3) · q_proj                                             (flagged producer)
```

```bash
deps_viewer --format html --edge-mode reduced deps.json   # 传递归约视图
```

徽标捕获覆盖 a2a3 + a5、tmr + hbg；a5 tmr 无 early-dispatch，故所有任务输出 `early_dispatch: false`。边模式遇到有环的图会跳过并告警。

---

### 6. `require_sync_start` SPMD 队列的 early-dispatch —— a2a3 tmr — [#1304](https://github.com/hw-native-sys/simpler/pull/1304)

> 对用户代码透明（无 API 变更）；它改变的是 sync_start 队列**何时**启动——有助于推理 a2a3 的 dispatch 时延。

**为什么：** a2a3 调度器此前已有两个各自独立的机制:投机式 *early-dispatch*(在生产者仍在运行时就预暂存任务的核,使其在生产者一释放的瞬间就启动)与 *sync_start* 队列(一组 SPMD block 必须原子地一起启动)。但 early-dispatch 此前只服务普通任务——sync_start 队列被排除在外,只能等生产者**完全**释放后才开始暂存。队列中的每个核都在生产者尾部空转;在关键路径上这段间隙纯粹是时延。

**怎么做：** #1304 把两者结合起来——补上 dispatch 模型里此前缺失的那个组合(early-dispatch × sync_start)。`require_sync_start` 队列现在也能被 early-dispatch:在生产者运行时就预暂存,生产者一释放就原子启动。普通任务和非投机的 sync_start 队列不受影响。

```text
before:  producer ▓▓▓▓▓▓▓▓|  队列空转、核空闲   |▓▓▓▓ 队列运行
after:   producer ▓▓▓▓▓▓▓▓|▓▓▓▓ 队列运行   （在生产者尾部就已预暂存）
```

无需用户改代码——a2a3 tmr 上的 `require_sync_start` 队列自动获得此优化。可观测到:更短的队列启动时延,以及 DFX 的 🔥 徽标(被标记的 early-dispatch 生产者,#1340)与 `drain` swimlane 阶段(#1358)。a5 tmr 无 early-dispatch。

---

### 7. a5 onboard 上的 SDMA workspace overlay + 异步完成 demo — [#1179](https://github.com/hw-native-sys/simpler/pull/1179)

**为什么：** 在 a5 硅片上，SDMA workspace 路径（`aclnnShmemSdmaStarsQuery`）在当前 CANN 上会抛出 AICPU 异常（`InnerCode=0x715002a`），中止整个 ACL 线程上下文——这导致非 SDMA 的 comm demo（`async_notify_demo` 等）在 a5 上根本无法运行。

**怎么做：** 新增由 `SIMPLER_ENABLE_PTO_SDMA_WORKSPACE` 门控的主机侧 SDMA workspace overlay：预分配每 rank 的 workspace 并覆盖进 `CommContext.workSpace`；在 CANN 8.5 上 `dlsym` 按设计失败，此时降级为"无 workspace"而非让 `comm_init` 失败。`sdma_async_completion_demo` 迁移到 `examples/a5/`（kernel + 编排与 a2a3 版本逐字节相同），从而在 a5 onboard 上解锁异步 notify comm demo。

```bash
python examples/a5/sdma_async_completion_demo/test.py -p a5
```

---

### 8. `all_to_all` 集合通信 demo 改写为 push 模式 — [#1267](https://github.com/hw-native-sys/simpler/pull/1267)

**`all_to_all` 是什么：** 每个 rank 给其他**每个** rank 发一块**各不相同**的数据、也从每个 rank 各收一块——本质是跨 rank 的**转置**,即 `rank r` 的 `output[src] == rank src` 的 `input[r]`。这正是它区别于 `broadcast` / `allgather` 的地方:后两者"发给每个人的内容相同",而 all_to_all 发给 rank j 和发给 rank k 的是不同的块。(发给自己的块是本地拷贝——`CommRemotePtr` 指向自己即返回本地指针。)

```text
        发→r0 发→r1 发→r2                          r0.out  r1.out  r2.out
r0.in [  A0    A1    A2  ]    all_to_all             A0      A1      A2
r1.in [  B0    B1    B2  ]   ───────────►            B0      B1      B2
r2.in [  C0    C1    C2  ]    (转置)                 C0      C1      C2
```

**为什么：** demo 此前用 pull 模式实现这个转置（stage-in → barrier → 远端 `TLOAD`），需要单独的 stage-in 循环、copy-out 时的远端读、额外的 tile（`stageTile` + `recvTile`）以及一次交换后 barrier。

**怎么做：** 改写为 push 模式（`TPUT` → barrier → 本地 copy-out），对齐 pypto#1937：对端通过 `TPUT` 接收分片（无 stage-in 循环、copy-out 无远端读、单个 `pushTile`，且因输入只读、对端写入落在不同 scratch slot 而无需交换后 barrier）。位于其 ST 归属目录 `tests/st/worker/collectives/all_to_all/`。

```text
push       for dest in 0..NR-1:  TPUT input[dest] → 对端 dest 的 scratch[my_rank]
barrier    TNOTIFY all, TWAIT all
copy-out   for src  in 0..NR-1:  TLOAD(本地 scratch[src]) → out[src]
```

---

## 三、用户可见的缺陷修复

| PR          | 修复说明                                                                                                            |
| ----------- | ---------------------------------------------------------------------------------------------------------------- |
| [#1337](https://github.com/hw-native-sys/simpler/pull/1337) | `host_build_graph` 运行时若 ring/heap 溢出，现在会在 ~500 ms 内干净地报错（`Task Allocator Deadlock — Heap Exhausted`），而不是永远自旋、占住 NPU 直到被杀。 |
| [#1358](https://github.com/hw-native-sys/simpler/pull/1358) | `sync_start` SPMD 队列的调度器 dispatch（`drain` / `drain_prepare` / `drain_publish` 阶段）现在会出现在 Perfetto swimlane trace 中，而不再在渲染时被静默丢弃。 |
| [#1348](https://github.com/hw-native-sys/simpler/pull/1348) | level-1 采集的 L2 swimlane 任务统计现在正确（不再有无效的 AICPU 派生指标），且 SPMD flow 锚点在 Worker 与 Scheduler 视图中独立解算。 |
| [#1332](https://github.com/hw-native-sys/simpler/pull/1332) | dummy 与 alloc 任务现在渲染在 L2 swimlane 中正确的 AICPU worker lane 上，而不再被错锚或误分类。 |
| [#1333](https://github.com/hw-native-sys/simpler/pull/1333) | `strace_timing --tree` 现在报告所有调用的中位数，而非仅第一次（warmup）——修复了稳态 decode 约 12 ms 的低报。 |
| [#1320](https://github.com/hw-native-sys/simpler/pull/1320) | ring 字段超过运行时最大 ring depth 的任务，其 args-dump 掩码不再被静默丢弃——此前读回为空的 dump 现在会正常填充。 |
| [#1295](https://github.com/hw-native-sys/simpler/pull/1295) | 已注册的 callable 不再向芯片重复上传两次编排二进制；保留的芯片缓冲被复用，并在 unregister 时释放（修复 #1082）。 |
