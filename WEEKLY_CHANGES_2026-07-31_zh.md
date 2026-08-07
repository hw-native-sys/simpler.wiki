# simpler 每周对外变更（2026-07-31 ~ 2026-08-06）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1. Worker/Chip/Core 分层命名 —— kernel、orchestration 与 DFX 开关全部改名 —— [#1681](https://github.com/hw-native-sys/simpler/pull/1681)

**动机：** 公共类型和配置项的名字里带着数字拓扑层级（`L0`、`L2`、`L3L2`），导致两个无关的东西挤在同一个拼写下。`Tensor` 既指 kernel 解引用的、带 GM 地址的设备描述符，又指 scene-test 里不带地址的参数规格；`L0TaskArgs` / `L2TaskArgs` 用一个读者还得去解码的层级数字来命名 per-core 和 chip 的参数容器。Codestyle 规则 13 要求按角色（`Worker` / `Chip` / `Core`）而非层级来命名运行时对象。

**做法：** 每个受影响的标识符都改成其角色名，且**不保留兼容别名** —— 仓库外的 orchestration 与 kernel 源码必须迁移：

- `L0TaskArgs`/`L0TaskArgsWithDeps`/`L0TaskPredicate` → `CoreTaskArgs` / `CoreTaskArgsWithDeps` / `CoreTaskPredicate`
- `L2TaskArgs` → `ChipTaskArgs`；C++/kernel 的 `Tensor`（设备描述符）→ `ChipTensor`，在 Python 中绑定为 `simpler.task_interface.ChipTensor`
- pytest `--enable-l2-swimlane` → `--enable-chip-swimlane`、`--l2-swimlane-records-json` → `--chip-swimlane-records-json`；CASES 配置项 `enable_l2_swimlane` → `enable_chip_swimlane`；DFX 开关 `SIMPLER_DFX_FLAG_L2_SWIMLANE` → `SIMPLER_DFX_FLAG_CHIP_SWIMLANE`
- 工具 `simpler_setup.tools.l0_swimlane` → `simpler_setup.tools.core_swimlane`

Wire 布局、结构体大小与 offset 断言均不变 —— 这是改名，不是格式变更。`simpler_setup.Tensor`（scene-test 参数规格）保留原名；只有设备描述符从这个名字上挪走了。

Orchestration C++：

```diff
-async_notify_orchestration_config(const L2TaskArgs &orch_args) {
-    const Tensor &input  = orch_args.tensor(0).ref();
-    const Tensor &output = orch_args.tensor(1).ref();
+async_notify_orchestration_config(const ChipTaskArgs &orch_args) {
+    const ChipTensor &input  = orch_args.tensor(0).ref();
+    const ChipTensor &output = orch_args.tensor(1).ref();
```

Python 参数构造：

```diff
-from simpler.task_interface import CoreCallable, DataType, Tensor
-args.add_tensor(Tensor.make(dev_ptr, (rows, cols), DataType.FLOAT32))
+from simpler.task_interface import ChipTensor, CoreCallable, DataType
+args.add_tensor(ChipTensor.make(dev_ptr, (rows, cols), DataType.FLOAT32))
```

### 2. AICPU 线程数自动默认 —— `aicpu_thread_num` 默认值改为 `0`（自动）—— [#1521](https://github.com/hw-native-sys/simpler/pull/1521)

**动机：** 每个 scene test 和示例都得手动选一个 AICPU 线程数，而正确的值在不同架构（a2a3 vs a5）上是不同的 —— 一个写死在 `config` 里的数字，只要用例在架构间迁移就可能是错的或次优的。而普通运行里把它设成 `1` 是一种此前会被静默接受的错误配置。

**做法：** `aicpu_thread_num` 现在默认为 `0`，即“解析架构默认值”的哨兵：a2a3 上 4 个活跃线程，a5 上 5 个（仿真无需探测硬件即可解析）。仍然尊重按运行显式覆盖；普通运行下设成一个线程现在会被拒绝，而不是静默地在配置不足的情况下运行。此前写死架构默认值的用例可以删掉它：

```diff
 {
     "name": "default",
     "platforms": ["a2a3sim", "a2a3"],
-    "config": {"aicpu_thread_num": 4},
     "params": {},
 },
```

```diff
 | Field | Default | Meaning |
 | ----- | ------- | ------- |
-| `aicpu_thread_num` | `3` | AICPU threads for this run |
+| `aicpu_thread_num` | `0` | AICPU threads for this run; `0` selects the architecture default |
```

---

## 二、新特性

### 1. host_build_graph 的图执行 —— 缓存一个定形 DAG 并作为单个任务重放 —— [#1444](https://github.com/hw-native-sys/simpler/pull/1444)

**动机：** 一个每层都派发相同定形子 DAG（解码块、重复的 tile 模式）的 host_build_graph orchestrator，即便图形状每次迭代都不变，也要在每一层付出重建并重新提交每个节点的全部 host 开销。

**做法：** `rt_submit_graph(&fn, args, ...)` 在首次调用时记录 `fn` 构建的 AIC/AIV/MIX/SPMD DAG，并按函数指针与边界形状缓存；后续调用重放一个缓存的 `GRAPH` 任务，由设备 Scheduler 展开为片上节点，仅刷新动态地址补丁。边界 `CoreTaskArgs` 中的标量暂不可缓存 —— 这类调用会回退到普通提交。

```cpp
void layer(const CoreTaskArgs &args, float left_delta, float right_delta) {
    // builds the per-layer AIC/AIV/MIX DAG from args
}

void submit_layer(const CoreTaskArgs &args) {
    rt_submit_graph(&layer, args, 1.0F, 2.0F);  // 1st call records; later calls replay one Graph task
}
```

随附 `graph_execution` scene tests 以及一个三层 Qwen3-14B workload；参见 `src/a2a3/runtime/host_build_graph/docs/GRAPH_EXECUTION.md`。

### 2. a5 host_build_graph 现在跑 host 编排运行时 —— [#1661](https://github.com/hw-native-sys/simpler/pull/1661)

**动机：** a5 `host_build_graph` 原本是最初的独立图构建器（`add_task` / `add_successor`，定长任务表，无 TensorMap/ring/scope），与 a2a3 的 host 编排版本只共享一个名字，因此对 host 编排路径的每一项改进都止步于 a2a3，a5 的图运行时越拖越落后。

**做法：** a5 现在跑与 a2a3 相同的 host 编排树（仅六个架构相关文件不同）。a5 `host_build_graph` 的 scene tests 从旧 ABI（`add_task` / `add_successor` / `record_tensor_pair`）迁移到现代的 `submit_task` / `ChipTensor` / `pto_orchestration_api.h` 接口，`task_timing` 现在也在 a5 上运行。新的 a5 示例（`vector_example`、`dump_args`、`prepared_callable`、`paged_attention`）随之带过来。

```diff
-add_task(...); add_successor(...); record_tensor_pair(...);   // legacy a5 hbg ABI
+submit_task(FUNC_ID, chip_task_args);                         // host-orchestrated a5 hbg
```

### 3. 单设备 TMR 场景与示例移植到 A5 —— [#1450](https://github.com/hw-native-sys/simpler/pull/1450)

**动机：** 大多数单设备 `tensormap_and_ringbuffer` 覆盖只存在于 a2a3，因此 A5 在交替 matmul/add、paged attention、4D unroll、动态注册、fanin 查表、空 ring 堆重定基、SPMD 批派发、L3 依赖/host-buffer 行为上都没有可供差分验证的对照。

**做法：** 这些场景被移植到 A5，另加新的 `scalar_data`、`paged_attention` ringbuffer 和 `merge_pipeline_barrier` 示例，配有架构相关的 README 和一份 A5 InCore 编排指南。移植会适配当前 A5 API 与由架构推导的启动默认值；多设备覆盖与 `spmd_paged_attention` 有意排除在本次移植之外。

```bash
# A5 now has its own single-device TMR examples and scenes
pytest tests/st/a5/tensormap_and_ringbuffer --platform a5
python examples/a5/tensormap_and_ringbuffer/scalar_data/test_*.py -p a5
```

### 4. 跨两台机器的 L4 示例 —— [#1688](https://github.com/hw-native-sys/simpler/pull/1688)

**动机：** 一个 `Worker(level=4)` 可以同时持有一个 fork 出来的本地 L3 和一个 TCP 挂接的远端 L3，但没有任何东西演练过这种形态 —— 每个示例和 CI job 都在单台 host 上，因此双机路径毫无覆盖。

**做法：** 新增 `examples/workers/l4/vector_add_mixed_l3`，在一次运行中同时向本地和远端 L3 派发并在两侧校验 golden，本地输入通过 fork 继承的共享内存暂存，远端输入通过 `remote_malloc` / `remote_copy_to`。新的 `_st-pod.yml` CI job 驱动一对机器（runner 作为 parent；其 peer 完全通过 ssh 到达）。

```python
worker = Worker(level=4, num_sub_workers=0, remote_session_timeout_s=timeout)
local_worker  = worker.add_worker(local_l3)                       # forked local L3
remote_worker = worker.add_remote_worker(...)                     # TCP-attached remote L3
remote_handles = [worker.remote_malloc(worker=remote_worker, nbytes=N) for _ in range(COUNT)]
worker.remote_copy_to(remote_handles[0], array, N)
worker.run(parent_orch, args=None, config=config)                 # dispatches to both L3s
```

### 5. Buffer/Tensor wire ABI 与 owner 侧 `create_buffer` —— [#1599](https://github.com/hw-native-sys/simpler/pull/1599) [#1703](https://github.com/hw-native-sys/simpler/pull/1703) [#1704](https://github.com/hw-native-sys/simpler/pull/1704)

**动机：** 在 L3 及以上，任务参数是一个裸指针加一个 `child_memory` 布尔值，接收方只能猜自己拿到了什么 —— 没有侧表和地址重写就无法跨 L3→L2、L4→L3 边界解析一个 buffer。

**做法：** 引入一个带类型、自描述的替代品：`Buffer`（带生命周期的自有后备存储）、`Tensor`（对一个整体内嵌 buffer 描述符的 strided 视图，不带地址），以及 `Worker.create_buffer(nbytes)`（在 POSIX shm 上分配一个 owner 侧 `Buffer` 并登记以便拆卸）。每个接收边界都运行单一的 `validate_tensor` / `validate_buffer_descriptor` 校验；#1703 与 #1704 加固该校验（extent 饱和运算、缓存命中的逐字段比较、shm 大小与 body 形状校验）。字节布局已冻结，但**目前行为中立** —— `TaskArgs` 仍派发设备 POD，因此 `Tensor` 留在 `simpler.buffer` 且尚不可提交。

```python
h = worker.create_buffer(n * 4)     # owner-side shared host buffer (POSIX shm), released at teardown
```

### 6. 256 个 chip 级 tensor 参数 —— [#1648](https://github.com/hw-native-sys/simpler/pull/1648)

**动机：** callable 签名被限制在 128 个 tensor 参数，挡住了需要更多参数的 workload，而溢出时抛出的是一个没有具体数字、无从下手的 "exceeds MaxSig"。

**做法：** 共享的 chip-callable / task-storage / L2 运行时容量从 128 翻倍到 256（每个 mailbox 帧从 32 KiB 增至 64 KiB，使最大 blob 连同协议元数据仍能放下），签名溢出时现在会报告请求数与支持数。

```diff
-inline constexpr int CHIP_MAX_TENSOR_ARGS = 128;
+inline constexpr int CHIP_MAX_TENSOR_ARGS = 256;
```

```text
make_callable: requested tensor count 300 exceeds supported tensor count 256
```

### 7. A5 SDMA workspace 默认启用 —— [#1615](https://github.com/hw-native-sys/simpler/pull/1615)

**动机：** a5 的 PTO-ISA 异步 SDMA workspace overlay 已存在但默认关闭，因此 a5 onboard 运行不走 SDMA 完成路径，SDMA 示例也不在 sweep 中运行。

**做法：** A5 onboard host 运行时默认预置 SDMA workspace，URMA 作为显式备选保留；SDMA 完成示例默认运行。每个 A5 onboard 构建现在都记录并校验固定的 PTO-ISA 版本，使缓存失效与加载期检查覆盖已编译的 workspace 后端。（在 x86 runner 上 A5 SDMA 测试被取消选择 —— 见 #1709。）

### 8. scene-test kernel 编译缓存持久化 —— [#1675](https://github.com/hw-native-sys/simpler/pull/1675)

**动机：** 每次 scene-test 运行都要从零重新编译其 `ChipCallable` kernel，CI 每个 job 都要付出这份编译开销，跨运行零复用。

**做法：** 编译产物按内容寻址存放在 `build/cache/kernels` 下，具备原子发布、按 key 加锁和完整性校验；key 覆盖 orchestration/incore 源码、编译器身份、有效编译选项与绑定 ABI。两个 onboard CI job 在拿到 NPU 之前用八个 host worker 预热缓存，并通过 `actions/cache` 保留。14 天未使用的条目会被清理；不可写的 `build/`（例如只读的 wheel 安装）降级为进程内编译并给出告警。

### 9. NEXT_LEVEL 预留停滞诊断 —— [#1613](https://github.com/hw-native-sys/simpler/pull/1613)

**动机：** 一个被阻塞的 NEXT_LEVEL group head 会针对单派发预留其每一个目标，因此某个目标可能空闲地守着自己排队的 single，直到整个 group 启动。这是设计上的“全有或全无”预留，但它与真正的停滞无法区分，且从 scheduler 外部完全不可见。

**做法：** scheduler 检测这种结构形态 —— 一个被阻塞的 head，其某个已预留目标虽空闲却有非空的 single FIFO —— 并在持续五秒后每个 episode 发出一条诊断，标出 group slot、繁忙目标 ID 与空闲但排队的目标 ID。它**仅为观测**：不判定死锁、不释放预留、不改变放置。

```text
[WARN] NEXT_LEVEL group reservation stalled: group_slot=3 busy_target_ids=[1] idle_queued_target_ids=[2,5] ...
```

### 10. Core swimlane 重放可恢复被标记的 tensor —— [#1701](https://github.com/hw-native-sys/simpler/pull/1701)

**动机：** `core_swimlane` 重放工具能重建一个任务的时序，却无法重建其真实输入字节，因此重放跑在零填充或仅有元数据的 tensor 上，无法复现依赖数据的行为。

**做法：** Level-3 args dump 保留完整的参数元数据，同时捕获被标记的 tensor 载荷（复用 Level-1 掩码）。`core_swimlane` 新增 `--restore-arg SLOT`，用捕获的派发前字节（含 strided 视图）初始化 A2/A3 重放 tensor，另加 `--msprof-timeout MINUTES` 用于有界仿真运行。A5 载荷恢复暂不支持（阻塞于 #1560）；仅元数据与零填充的 Core 重放仍受支持。

```bash
python -m simpler_setup.tools.core_swimlane --case <case> \
    --restore-arg 0 --restore-arg 1 --msprof-timeout 10
```

---

## 三、用户可见的缺陷修复

| PR | 修复描述 |
| --- | --- |
| [#1600](https://github.com/hw-native-sys/simpler/pull/1600) | 在 `ASCEND_RT_VISIBLE_DEVICES` 隔离下，芯片 bring-up 以 `halMemCtl rc=42` 失败（直连驱动调用索引了错误的卡）；隔离运行现在能在 a2a3 与 a5 上正确定位到被授予的设备。 |
| [#1631](https://github.com/hw-native-sys/simpler/pull/1631) | 尽管声明了 `requires-python >=3.9`，`simpler` 在 Python 3.9 上失败（`worker.py` 用了 3.10 才有的 `zip(strict=True)`）；3.9 重新可用。 |
| [#1610](https://github.com/hw-native-sys/simpler/pull/1610) | 当正常的 scheduler 回收与检测器竞争时，一次运行可能报出虚假的结构性死锁 fatal；检测现在是 scope-aware 的，只在证实成环时报告。 |
| [#1699](https://github.com/hw-native-sys/simpler/pull/1699) | 在仿真下 `aicpu_thread_num > 1`（或 fork 的 worker）时，设备日志记录交错并跨行断裂，破坏 DFX 排障所依赖的 `SIMPLER_DFX` Total/Orch/Sched 标记与停滞诊断；每条记录现在原子写出。 |
| [#1691](https://github.com/hw-native-sys/simpler/pull/1691) | 共享 stderr 的 fork worker 会把 host 日志记录撕裂，且 `parse_spans`（pypto-lib 会调用）在多行 blob 上会静默丢弃除最后一条外的所有 STRACE 记录；记录保持完整，每一行都被解析。 |
| [#1602](https://github.com/hw-native-sys/simpler/pull/1602) | 在 a5 上，`committed_device_memory()` 少算了 HBM，因为 DFX/profiling collector buffer 绕过了受跟踪的分配器；现在计入其中，与 a2a3 一致。 |
| [#1647](https://github.com/hw-native-sys/simpler/pull/1647) | 在 a5 上，chip（L2）swimlane 漏掉了非最终的 SPMD sub-retire，导致 SPMD FIN 在 Complete 阶段缺失；sub-retire 计数从 a2a3 移植过来。 |
