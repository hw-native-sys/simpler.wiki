# simpler 每周对外变更（2026-10-16 ~ 2026-10-22）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1.1 A5 统一逻辑块命名 — [#2644](https://github.com/hw-native-sys/simpler/pull/2644) [#2648](https://github.com/hw-native-sys/simpler/pull/2648)

*适用于 A5 `tensormap_and_ringbuffer` 的 C++ 编排调用方，也包括其他仓库。*

**原因：** A5 TMR 的 launch API 使用 `core_num`，kernel 上下文使用 `s_block_idx`/`s_block_num`，与其他架构和运行时组合不一致。上下文的前缀在历史文档中用于规避编译器内建名称冲突；launch API 的命名差异还使共享编排必须按架构选择 setter。

**实现：** `LaunchSpec::core_num()`/`set_core_num()` 改为 `block_num()`/`set_block_num()`，`LocalContext::s_block_idx`/`s_block_num` 改为 `block_idx`/`block_num`。kernel accessor `get_block_idx`/`get_block_num`、上下文布局和调度行为不变。`CoreTracker::core_num()` 仍表示物理核数量，保留原名。

以下片段来自 `examples/a5/tensormap_and_ringbuffer/merge_pipeline_barrier/kernels/orchestration/merge_orch.cpp`：

```diff
-    p.launch_spec.set_core_num(8);
+    p.launch_spec.set_block_num(8);
     rt_submit_aiv_task(0, p);
```

配套的上下文字段更名位于 `src/a5/runtime/tensormap_and_ringbuffer/common/intrinsic.h`。#2648 报告在 A5 CANN 9.3.0 / CCEC 15.0.5 上编译成功，四项针对性板测通过；未验证 CANN 9.1.T500。这证明该工具链支持统一命名，但不能确定历史限制从何时解除。#2644 的依据是统一 API，未证明其修改以编译器版本升级为前提。

---

## 二、新特性

### 2.0 背景：接入上层框架的 kernel mode

simpler 的设备执行基于 CANN Runtime。发起 kernel launch 前，需要完成运行时初始化、设备选择、上下文设置，以及执行流和设备内存等资源准备。原有独立运行模式由 simpler 管理这些准备工作；接入上层框架的 kernel mode 则复用框架已经建立的运行环境、调用方流和输入输出内存，simpler 负责内部执行资源、kernel 提交及与调用方流的同步衔接。

**之前：** 默认由 simpler 管理设备运行环境和执行资源，应用可通过 simpler 的接口分配、复制输入输出，再发起计算。

```text
simpler 绑定设备、准备运行环境（rtSetDevice）
  → 创建内部执行流（rtStreamCreate）
  → 分配设备内存、准备输入数据（rtMalloc / rtMemcpy 等）
  → 加载程序、准备工作区和参数
  → launch → 完成等待与资源回收
```

**现在接入上层框架：** 框架已经管理设备、上下文、stream 和模型数据，kernel mode 直接借用这些资源，由 simpler L2 提供计算调用。

```text
上层准备设备和当前上下文
  （例如 aclInit → aclrtSetDevice → aclrtCreateContext；
    换线程或切换上下文后用 aclrtSetCurrentContext 设置）
  → 上层创建 / 取得 caller_stream（例如 aclrtCreateStream）
  → 上层分配输入输出并准备数据（框架分配器或 aclrtMalloc / aclrtMemcpy）
  → simpler 获取当前设备和上下文（aclrtGetDevice / aclrtGetCurrentContext）
  → simpler 准备内部执行资源并异步 launch
  → 通过 stream / event 接回上层的后续算子
```

转交上层的是设备环境、调用方流和业务输入输出的管理。simpler 仍创建内部 AICPU/AICore 两条流和同步事件、加载程序、分配内部工作区；在 `caller_stream` 上通过 `aclrtRecordEvent` / `aclrtStreamWaitEvent` 建立“前置算子 → simpler → 后续算子”的顺序。退出时只清理自身资源，不重置上层设备或释放上层资源。

### 2.1 通过 Worker 借用调用方的设备上下文 — [#2599](https://github.com/hw-native-sys/simpler/pull/2599) [#2608](https://github.com/hw-native-sys/simpler/pull/2608) [#2610](https://github.com/hw-native-sys/simpler/pull/2610) [#2624](https://github.com/hw-native-sys/simpler/pull/2624)

*适用于 A2/A3 和 A5 两种运行时的板载直连 L2 `Worker`；共享运行时支持也适用于外部调用方。*

**原因：** 上层已管理设备上下文、流和内存，希望通过公开 `Worker` 接口调用 simpler，并限制其内部工作区占用。

**实现：** 新增上下文借用和调用方流参数，并将已有工作区预算支持扩展到借用模式。原有调用方式继续支持，主要涉及三处接口：

| 接口 | 变化与作用 |
| --- | --- |
| `Worker(..., workspace_budget_bytes=N)` | 在构造 Worker 时配置可选的工作区上限，单位为字节；现在借用模式也支持。例如 `1 << 30` 表示 1 GiB。不设置则不施加该字节上限，超预算的分配会被拒绝。 |
| `worker.init(borrowed_context_generation=token)` | 借用调用线程当前的 RTS 上下文；`token` 是调用方维护的非零 uint64 生命周期编号，不是上下文句柄。不传则继续由 Worker 管理设备环境。 |
| `worker.submit(..., caller_stream=stream)` / `worker.run(...)` | 指定调用方的 RTS 流整数句柄，建立“前置工作 → simpler → 后续工作”的顺序；借用模式必须提供，内部两条执行流仍由 simpler 管理。 |

调用位置的示意对比（`chip_callable` 和 `args` 已准备好，借用前上层已设置当前 RTS 上下文）：

```diff
 worker = Worker(
     level=2, platform="a2a3", runtime="host_build_graph", device_id=0,
+    workspace_budget_bytes=1 << 30,
 )
 handle = worker.register(chip_callable)
-worker.init()
+worker.init(borrowed_context_generation=context_generation)
-worker.submit(handle, args).wait()
+worker.submit(handle, args, caller_stream=stream_handle).wait()
```

预算覆盖 simpler 保留的临时存储及三个池化 arena（包括保留的旧代存储），不包括调用方 tensor、注册代码、诊断等其他内存，因此不是设备总内存上限。内部 arena 可随调用需求增长，但仍受预算约束。

用完调用 `worker.close()`；借用模式不重置调用方设备、不销毁调用方流。外部内存、上下文和流须存活至运行回收完成；当前不支持隐式 tensor H2D 或 graph capture/replay。

### 2.2 本地 L3 Worker 自动调整异步提交容量 — [#2596](https://github.com/hw-native-sys/simpler/pull/2596)

*适用于带直连板载 PROGRAM 端点的根级本地 L3 Worker，覆盖 A2/A3 和 A5 的两种运行时。*

**原因：** 以前异步提交使用固定默认容量，用户需要手动配置深度来适配工作负载，难以提前判断能容纳多少次调用。

**实现：** 未显式配置容量时，Worker 根据底层实际成功准备的运行资源，自动调整允许进入准备和排队阶段的调用数量：

- 从一次调用开始，确认资源可用后逐步扩大容量；仍受内部槽位和后端能力限制，满时新的 `submit()` 等待，不会无限排队。
- 分配内存不足时，尝试释放无人使用的内部工作区缓存，容量也可能缩小。HBG 可保留本次已生成的执行计划重试分配，无需重复 host 编排。

```python
worker = Worker(level=3, platform="a2a3", runtime="host_build_graph",
                device_ids=[0], num_sub_workers=0)
```

手动配置仍然支持：设置 `pipeline_depth`、`pending_run_depth`、`launch_depth` 或 `workspace_budget_bytes` 中任一项，就不启用上述自动策略。该变化允许后续调用提前准备和排队，设备仍按顺序执行完整算子。

### 2.3 通过统一 API 创建和复用通信域 — [#2639](https://github.com/hw-native-sys/simpler/pull/2639)

*适用于 Python L3/L4 编排和通信域 API。*

**原因：** [#2594](https://github.com/hw-native-sys/simpler/issues/2594) 指出，同一通信算法从 L3 迁到 L4 时，建域、Buffer 获取和释放代码都需要改写，不能只调整成员和任务路由。重复运行相同通信拓扑时，也缺少统一的按名称校验配置并复用窗口的入口；L3 还没有 L4 已支持的 `retain_after_run` 参数，无法通过相同接口跨 run 保留窗口数据。

**实现：** L3/L4 统一使用 `allocate_domain(members=...)`，返回 `CommDomainHandle`；L3 也新增 `retain_after_run` 参数。原有 L3 的 `workers=` 写法和 L4 的 `allocate_global_domain(...)` 继续兼容。

以下为完整调用参数的前后对比；`specs = [CommBufferSpec("payload", "float32", 1024, 4096)]`，其中 `CommBufferSpec` 从 `simpler.task_interface` 导入。两段分别用于对应 level 的编排回调，`node0`、`node1` 是已注册的 L3 worker ID。

```diff
 # L3
 domain = orch.allocate_domain(
     name="tp",
-    workers=[0, 1],
+    members=[0, 1],
     window_size=4096,
     buffers=specs,
+    retain_after_run=False,
 )

 # L4
-domain = orch.allocate_global_domain(
+domain = orch.allocate_domain(
     name="tp",
     members=[(node0, 0), (node1, 0)],
     window_size=4096,
     buffers=specs,
     retain_after_run=False,
 )
```

| 参数 | 含义与默认值 |
| --- | --- |
| `name` | 必填，创建方 Worker 内的域名称；同名域仍存在时，创建报错。 |
| `members` | L3 为 chip worker ID 列表；L4 为 `(node_worker_id, chip_worker_id)` 列表。列表顺序定义域内 rank。 |
| `window_size` | 必填，每个成员的通信窗口大小，单位为字节。 |
| `buffers` | 窗口内的命名 buffer 布局，默认 `()`；各 buffer 字节数之和不能超过窗口大小。 |
| `retain_after_run` | 默认 `False`；设为 `True` 时，域在成功运行后保留，之后显式释放。 |
| `workers` | 默认 `None`，仅兼容 L3 旧调用；与 `members` 必须且只能提供一个。新调用使用 `members`。 |

L3 创建域须在首次提交任务前完成；用完调用 `domain.release()`。另外新增的 `get_or_allocate_domain` 用于配置匹配时复用已有域，`get_domain(name)` 用于按名称查找，它们不替代创建接口。

本 PR 只完成 #2594 的域管理与复用部分；L4 创建的 Buffer/Tensor 直接传给下级并统一解析的能力尚未实现，因此 Buffer 获取代码还不能完全跨层复用。

### 2.4 L4 与 L3 在同一 MPI world 中直接通信 — [#2634](https://github.com/hw-native-sys/simpler/pull/2634)

*适用于分布式 L4/L3 Worker。*

**原因：** 之前已有跨节点 L4/L3 架构：L4 可通过 socket 连接远端 daemon 管理的 L3；使用 MPI 启动 L3 组时，L4 本身在 MPI world 外，任务和控制请求必须先经过本机共享内存 mailbox，由 L3 rank 0 接收后再通过 MPI 分发。

**架构对比：** 以下以两个 L3 节点为例，箭头表示任务、控制请求及回复路径。

```text
之前的 MPI 方案：L4 在 MPI world 外

L4 控制进程
    │ 共享内存 mailbox（请求 / 回复）
    ▼
L3 rank 0（与 L4 同机） ──→ 本机 L2 / NPU
    │ MPI 分发 / 汇总
    ▼
L3 rank 1（远端）      ──→ 远端 L2 / NPU

新增的直接 MPI 方案：L4 和 L3 在同一 MPI world

rank 0：L4 控制端
    ├── MPI 点对点（请求 / 回复）──→ rank 1：L3 ──→ 本机 L2 / NPU
    └── MPI 点对点（请求 / 回复）──→ rank 2：L3 ──→ 本机 L2 / NPU
```

**实现：** 一个 MPI launcher 统一启动 L4 和各个 L3。L4 直接向目标 L3 rank 派发任务、注册和内存操作，并接收回复，不再经过旧方案的 group mailbox 和 L3 rank 0 转发。各 L3 继续向本机 L2 派发计算，形成 `L4 → L3 → L2/NPU` 的执行层次。

这是新增的传输方案，原有 socket 和 MPI mailbox 方案仍保留。变化集中在 L4/L3 的进程组织和消息路径；图中的 MPI 连线不代表 NPU 间的 tensor 通信方式。

### 2.5 DFX 适配连续提交与提前入队 — [#2588](https://github.com/hw-native-sys/simpler/pull/2588) [#2649](https://github.com/hw-native-sys/simpler/pull/2649) [#2653](https://github.com/hw-native-sys/simpler/pull/2653) [#2660](https://github.com/hw-native-sys/simpler/pull/2660) [#2663](https://github.com/hw-native-sys/simpler/pull/2663) [#2671](https://github.com/hw-native-sys/simpler/pull/2671)

*适用于 A2/A3 和 A5 的共享平台及运行时诊断；提前入队适用于板载 PROGRAM 执行，仿真仍串行。*

**原因：** Worker 已支持连续提交和后续调用提前入队，但多数 DFX 采集仍依赖共享配置、计数和缓冲区，需要等待前一次调用完成采集处理，限制了流水执行。

**实现：** 按调用隔离诊断配置、计数和输出数据，使 DFX 支持连续提交：

- 每次调用携带自己的 swimlane、PMU 和 args-dump 配置，计数在该次设备执行入口初始化，避免后续调用提前覆盖前一次的状态。
- 按运行编号保留采集数据；args-dump 传输计数跨调用连续维护，避免数据和确认信息串轮。

在配置兼容、采集存储可用时，前一次调用的诊断整理和文件写出可与后一次调用的设备执行重叠；设备上的完整算子仍按顺序执行。

连续保留采集使用 `collect_across_runs=True`，读取产物前调用 `worker.flush_diagnostics()`。A5 HBG 仍不支持 args dump，但支持 swimlane 和 PMU。

### 2.6 验证同一 L3 Worker 连续处理多个 Qwen 请求 — [#2592](https://github.com/hw-native-sys/simpler/pull/2592)

*仅新增验证示例：A3 `host_build_graph`、固定形状 Qwen3-14B、单端点、关闭诊断；没有新增运行时能力。*

**原因：** 需要验证多个生成请求交错提交、完成后接入新请求时，各请求的 KV cache、token 和输出仍彼此独立，缓冲区不会在最后一个使用者完成前被覆盖或释放。

**实现：** `continuous_worker_submit.py` 让多个请求共用同一个 L3 Worker 和 decode callable。每个请求包含多次 `worker.submit()`，每次推进一步 decode；上层按请求绑定输入输出，再由 L3 回调通过 `orch.submit_next_level(...)` 派发到 L2。

```text
上层维护两条独立请求链：
请求 A：A₀ → A₁ → A₂ → …   使用 A 的 KV cache、token 和输出
请求 B：B₀ → B₁ → B₂ → …   使用 B 的 KV cache、token 和输出

同一个 L3 Worker 交错提交，设备串行执行，例如：
A₀ → B₀ → A₁ → B₁ → A₂ → B₂ → …
```

L2 接收同一个 callable 和各次绑定的参数，不需要识别用户请求。每条链的下一步直接读取该请求上一步生成的 DEVICE token；输入输出关联由上层维护，不由 Worker 自动推断。

请求结束后，示例在排空并检查结果的节点重新初始化空闲槽位，接入后续请求。它验证有界请求序列中的数据隔离、设备 token 反馈和安全复用，不代表任意请求到达的动态调度或设备算子并行执行。

---

## 三、用户可见问题修复

| PR | Fix description |
| --- | --- |
| [#2604](https://github.com/hw-native-sys/simpler/pull/2604) | A2/A3 和 A5 的两种运行时：编排提交零个任务时可以正常完成，不再无限等待正数任务量。 |
| [#2612](https://github.com/hw-native-sys/simpler/pull/2612) [#2614](https://github.com/hw-native-sys/simpler/pull/2614) | 准备失败或明确未启动的 launch 设置，在确认清理完成后不再永久占用本次调用的 Buffer 引用。`RunPreparationRefused` 保留原始错误；仍可用的 Worker 可以重试，清理不完整时仍保留引用。 |
| [#2618](https://github.com/hw-native-sys/simpler/pull/2618) | `fork()` 后使用继承的 chip-run 句柄，会在加锁前报告 `ExecutionContextRefused`，避免子进程等待由已不存在的父进程线程持有的互斥锁。 |
| [#2611](https://github.com/hw-native-sys/simpler/pull/2611) | 板载 host 编排在同一线程、同一已加载运行时模块中递归准备另一上下文时，会在影响外层调用之前被拒绝；顺序调用仍受支持。 |
| [#2630](https://github.com/hw-native-sys/simpler/pull/2630) | HBG 图准备队列增加回收余量，降低工作循环入队时的溢出风险；接受的图规模不变，消费者无限期暂停仍可能耗尽队列。 |
| [#2643](https://github.com/hw-native-sys/simpler/pull/2643) | 板载 PMU 采集持有驱动 profiling channel，防护同芯片利用率查询造成的计数归零或截断。通道不可用时记录拒绝信息，并在无保护状态下继续采集。 |
