# simpler — all merged PRs (2026-06-19 ~ 2026-06-25)

本窗口期内所有合入 PR 的完整清单（内部 + 用户可见）。
`User-visible` ✓ = 同时收录于精选的 `WEEKLY_CHANGES_2026-06-19.md`。
Size = `+added/-deleted, N files`。

## 概览

| PR | Title | 类别 | 用户可见 |
| --- | --- | --- | :---: |
| [#1093](https://github.com/hw-native-sys/simpler/pull/1093) | Unify TaskArgs on strided `Tensor`, drop `ContinuousTensor` | 接口 / TaskArgs | ✓ |
| [#1131](https://github.com/hw-native-sys/simpler/pull/1131) | Remove per-task `DeviceArgs` from `KernelArgs` | 接口 / TaskArgs | — |
| [#1101](https://github.com/hw-native-sys/simpler/pull/1101) | Byte-address `TaskArgsView` to remove under-aligned `Tensor*` | 接口 / TaskArgs | — |
| [#1104](https://github.com/hw-native-sys/simpler/pull/1104) | tensormap L0/L2TaskArgs arg hierarchy + qtile scope extract | 接口 / TaskArgs | — |
| [#1099](https://github.com/hw-native-sys/simpler/pull/1099) | Per-ring runtime_env sizing (arrays + per-ring env) | 运行时配置 | ✓ |
| [#1128](https://github.com/hw-native-sys/simpler/pull/1128) | Unify runtime_env ring sizing into one int-or-list field | 运行时配置 | ✓ |
| [#1122](https://github.com/hw-native-sys/simpler/pull/1122) | Demonstrate per-ring runtime_env sizing in examples | 运行时配置 | ✓ |
| [#1151](https://github.com/hw-native-sys/simpler/pull/1151) | Read pack(1) ring overrides with memcpy (fix unaligned load) | 运行时配置 | ✓ |
| [#1086](https://github.com/hw-native-sys/simpler/pull/1086) | Bump paged_attention_manual_scope Case1 task-ring to 32768 | 运行时配置 | ✓ |
| [#1140](https://github.com/hw-native-sys/simpler/pull/1140) | Single source of truth for per-ring SM layout offsets | 运行时配置 | — |
| [#1132](https://github.com/hw-native-sys/simpler/pull/1132) | tensormap_and_ringbuffer allocator deadlock detector | 死锁检测与恢复 | ✓ |
| [#1141](https://github.com/hw-native-sys/simpler/pull/1141) | Wiring-queue / dep-pool head-of-line deadlock detector | 死锁检测与恢复 | ✓ |
| [#1144](https://github.com/hw-native-sys/simpler/pull/1144) | Poll shared orch_error_code in all orchestrator wait loops | 死锁检测与恢复 | ✓ |
| [#1147](https://github.com/hw-native-sys/simpler/pull/1147) | Back-pressure + deadlock-detect the tensormap entry pool | 死锁检测与恢复 | ✓ |
| [#1135](https://github.com/hw-native-sys/simpler/pull/1135) | Fix tensormap consumed/reuse deadlock (fanout double-claim) | 死锁检测与恢复 | ✓ |
| [#1124](https://github.com/hw-native-sys/simpler/pull/1124) | Trigger + verify + retry in-place card recovery | 死锁检测与恢复 | — |
| [#1121](https://github.com/hw-native-sys/simpler/pull/1121) | Dispatcher fresh-process retry for L2 poison-skips | 死锁检测与恢复 | — |
| [#1097](https://github.com/hw-native-sys/simpler/pull/1097) | Classify MIX scheduling by active cores | 调度器 / AICPU | ✓ |
| [#1089](https://github.com/hw-native-sys/simpler/pull/1089) | AICPU callable prewarm | 调度器 / AICPU | ✓ |
| [#1138](https://github.com/hw-native-sys/simpler/pull/1138) | Fix non-deterministic AICPU affinity gate (cross-NUMA) | 调度器 / AICPU | ✓ |
| [#1119](https://github.com/hw-native-sys/simpler/pull/1119) | Compute onboard AICPU affinity on host | 调度器 / AICPU | — |
| [#1145](https://github.com/hw-native-sys/simpler/pull/1145) | Single source of truth for the affinity gate bound | 调度器 / AICPU | — |
| [#1129](https://github.com/hw-native-sys/simpler/pull/1129) | Consolidate profiling init into `SchedulerContext::init()` | 调度器 / AICPU | — |
| [#1117](https://github.com/hw-native-sys/simpler/pull/1117) | Rename init-claim flag to `init_claimed_` in trb scheduler | 调度器 / AICPU | — |
| [#1095](https://github.com/hw-native-sys/simpler/pull/1095) | Close unpublished host orchestration handles | 调度器 / AICPU | — |
| [#1114](https://github.com/hw-native-sys/simpler/pull/1114) | Close unpublished sim host orchestration handles | 调度器 / AICPU | — |
| [#1011](https://github.com/hw-native-sys/simpler/pull/1011) | Add remote L3 python session runtime (sim) | 远程 L3 与集合通信 | ✓ |
| [#1092](https://github.com/hw-native-sys/simpler/pull/1092) | Consolidate allreduce variants with `--mode` | 远程 L3 与集合通信 | ✓ |
| [#1059](https://github.com/hw-native-sys/simpler/pull/1059) | Remove useless exchange buffer from ring allreduce kernel | 远程 L3 与集合通信 | — |
| [#1091](https://github.com/hw-native-sys/simpler/pull/1091) | Fix highperf paged attention long sequences | Paged attention | ✓ |
| [#1004](https://github.com/hw-native-sys/simpler/pull/1004) | AICore `receive_time` DFX field + swimlane cleanup | DFX / trace | ✓ |
| [#1108](https://github.com/hw-native-sys/simpler/pull/1108) | Swimlane scheduler phase model redesign | DFX / trace | ✓ |
| [#1113](https://github.com/hw-native-sys/simpler/pull/1113) | Add SPMD block markers to dep viewer | DFX / trace | ✓ |
| [#1115](https://github.com/hw-native-sys/simpler/pull/1115) | Refine scope stats HTML labels | DFX / trace | ✓ |
| [#1152](https://github.com/hw-native-sys/simpler/pull/1152) | Right-size DFX buffers per capacity audit | DFX / trace | ✓ |
| [#1143](https://github.com/hw-native-sys/simpler/pull/1143) | Rename dump-tensor public surface to dump-args | DFX / trace | — |
| [#1096](https://github.com/hw-native-sys/simpler/pull/1096) | Validate PTO-ISA revision against runtime build | 校验与构建 | ✓ |
| [#1088](https://github.com/hw-native-sys/simpler/pull/1088) | qwen3_14b_decode 2-layer (decode_fwd_layers N=2) SceneTestCase | 示例与基准 | ✓ |
| [#1109](https://github.com/hw-native-sys/simpler/pull/1109) | Restore SDMA async completion demo | 示例与基准 | ✓ |
| [#1100](https://github.com/hw-native-sys/simpler/pull/1100) | Complete incore tensor signatures in trb ST | 示例与基准 | — |
| [#1157](https://github.com/hw-native-sys/simpler/pull/1157) | Add qwen3_14b_decode to trb benchmark set | 示例与基准 | — |
| [#1076](https://github.com/hw-native-sys/simpler/pull/1076) | Enable highperf s128 + s8192 onboard a2a3 in CI | 示例与基准 | — |
| [#1156](https://github.com/hw-native-sys/simpler/pull/1156) | Bump pinned pto-isa to 016396b5 (fixes mask-form scatter) | CI 与依赖锁定 | ✓ |
| [#1134](https://github.com/hw-native-sys/simpler/pull/1134) | Read pinned pto-isa commit from committed `pto_isa.pin` | CI 与依赖锁定 | — |
| [#1148](https://github.com/hw-native-sys/simpler/pull/1148) | Capture sanitizer reports through aborts + fix `__cxa_throw` | CI 与依赖锁定 | — |
| [#1118](https://github.com/hw-native-sys/simpler/pull/1118) | Document PTO-ISA build and runtime resolution order | 文档 | — |
| [#1155](https://github.com/hw-native-sys/simpler/pull/1155) | Document .text-only loader + library sub-block-id offset | 文档 | — |

共 47 个 PR；26 个用户可见（#1093 #1099 #1128 #1122 #1151 #1086 #1132 #1141 #1144 #1147 #1135 #1097 #1089 #1138 #1011 #1092 #1091 #1004 #1108 #1113 #1115 #1152 #1096 #1088 #1109 #1156）。

## 接口 / TaskArgs

### [#1093](https://github.com/hw-native-sys/simpler/pull/1093) Unify TaskArgs on strided `Tensor`, drop `ContinuousTensor` · `+1207/-1493, 98f` · ✓

去掉 40 B 的 `ContinuousTensor`，将 TaskArgs 统一到 128 B 的带 stride
`Tensor`（公开接口 `ContinuousTensor`→`Tensor`，`.data`→`buffer.addr`，
`CONTINUOUS_TENSOR_MAX_DIMS`→`MAX_TENSOR_DIMS`）；新增 `child_memory`/`nbytes()`/`data_as<T>()`。
行为不变。a2a3/a5 同步镜像；MAILBOX_SIZE 16384→32768。

### [#1131](https://github.com/hw-native-sys/simpler/pull/1131) Remove per-task `DeviceArgs` from `KernelArgs` · `+201/-193, 15f` · —

平台内部的 AICPU launch ABI 清理——单任务 launch 现在直接把一个无前缀的
`KernelArgs *` 传给 `rtsLaunchCpuKernel`；偏移量由静态断言固定。Bootstrap
dispatcher 保留其私有的 `DeviceArgs`。a2a3/a5，不涉及 Python/orch 接口。

### [#1101](https://github.com/hw-native-sys/simpler/pull/1101) Byte-address `TaskArgsView` to remove under-aligned `Tensor*` · `+39/-19, 7f` · —

通过在 `TaskArgsView` 内部按字节寻址带 stride 的 `Tensor`，消除了对齐导致的
未定义行为（此前在 aarch64 上"实际安全"）。前后均无故障或错误输出；仅涉及内部
接口。

### [#1104](https://github.com/hw-native-sys/simpler/pull/1104) tensormap L0/L2TaskArgs arg hierarchy + qtile scope extract · `+1462/-1261, 109f` · —

保持行为的重构：将 trb 编排的 `Arg` 分层为按容量参数化的
`L0TaskArgs<32,16>` / `L2TaskArgs<128,128>` 层次结构，把 `TensorRef` 改为类，
让 AICore 与编排头解耦，并抽出 paged-attn 的 qtile scope。a2a3/a5。

## 运行时配置与 ring sizing

### [#1099](https://github.com/hw-native-sys/simpler/pull/1099) Per-ring runtime_env sizing · `+1377/-316, 45f` · ✓

在标量字段之上新增按 ring 的容量配置（`ring_task_windows`/`ring_heaps`/`ring_dep_pools`
数组 + 逗号分隔的 `PTO2_RING_*` 环境变量），并放宽 `ring_heap` 不再要求为 2 的幂
（`>= 1024` 即可）。复数数组名同周内被 #1128 取代。a2a3/a5 同步镜像。

### [#1128](https://github.com/hw-native-sys/simpler/pull/1128) Unify runtime_env ring sizing into one int-or-list field · `+282/-396, 21f` · ✓

把 #1099 的成对标量/复数字段合并为单个 int-or-list 字段
（`ring_task_window`/`ring_heap`/`ring_dep_pool`）——`int` 广播，list 为按 ring；
getter 返回一个 4 元 list。去掉了标量优先级层；wire 从 15→12 个 uint64 缩减。
a2a3/a5 同步镜像。

### [#1122](https://github.com/hw-native-sys/simpler/pull/1122) Demonstrate per-ring runtime_env sizing in examples · `+137/-51, 4f` · ✓

为 L2 和 L3 的 `per_task_runtime_env` 示例新增 `per_ring` 配置（ring 0..3 独立
设置容量，对比标量形式），说明了优先级链，并引用了 `--enable-scope-stats`
校验路径。a2a3sim 已验证。

### [#1151](https://github.com/hw-native-sys/simpler/pull/1151) Read pack(1) ring overrides with memcpy · `+48/-12, 2f` · ✓

修复一处非对齐的 8 字节加载：按 ring 的 override 数组位于 pack(1) 的
`runtime_env` 偏移 28 处，因此直接的 `uint64_t` 读取属于未定义行为（在
sanitizer 下间歇性致命）。现改用 memcpy 的 `read_ring_override()` 辅助函数读取；
wire 布局不变。a2a3/a5。

### [#1086](https://github.com/hw-native-sys/simpler/pull/1086) Bump paged_attention_manual_scope Case1 task-ring to 32768 · `+5/-1, 1f` · ✓

通过 per-case 的 `config.runtime_env` 把 `ring_task_window` 设为 32768，以消除
a2a3 onboard 上间歇出现的 task-ring 满导致的 `507018` FLOW_CONTROL_DEADLOCK
——是 per-run ring-sizing 旋钮的一个实战示例。

### [#1140](https://github.com/hw-native-sys/simpler/pull/1140) Single source of truth for per-ring SM layout offsets · `+114/-112, 4f` · —

内部重构：抽出 `PTO2RingSegmentOffsets` / `ring_segment_offsets()` 作为按 ring
共享内存段偏移的唯一来源，替换原本四处手工推算的位置。偏移逐字节一致。a2a3/a5。

## 死锁检测与恢复

### [#1132](https://github.com/hw-native-sys/simpler/pull/1132) Allocator deadlock detector · `+332/-115, 12f` · ✓

将一个不透明的 `507018` 分配器挂死转化为具体诊断——在任务分配器中实现两级
（结构化的 head-of-line 证据 + 500 ms 墙钟兜底）检测器；fanin spill pool 也接入
同一兜底机制。a2a3/a5。

### [#1141](https://github.com/hw-native-sys/simpler/pull/1141) Wiring-queue / dep-pool head-of-line deadlock detector · `+202/-4, 4f` · ✓

调度器侧的一级结构化诊断，位于 `drain_wiring_queue` 中断处（dep_pool 耗尽 +
scope 阻塞的队首 + wiring queue 已满），用 `producer_blocked` 凭证证明编排器
卡在 `push()` 中。仅上报。a2a3/a5。

### [#1144](https://github.com/hw-native-sys/simpler/pull/1144) Poll shared orch_error_code in all orchestrator wait loops · `+88/-32, 6f` · ✓

将共享 `orch_error_code` 的快速退出（来自 #1141）扩展到其余等待循环
（`alloc()`、`ensure_space()`、生产者/消费者 tensor-data 等待），在冷的每 1024
次自旋路径上轮询，使任何已锁存的致命错误都能打断所有等待。无热路径开销。a2a3/a5。

### [#1147](https://github.com/hw-native-sys/simpler/pull/1147) Back-pressure + deadlock-detect the tensormap entry pool · `+308/-6, 10f` · ✓

将 tensormap entry pool 从耗尽时硬 `always_assert` 崩溃改为基于水位回收的反压
机制，并带 500 ms 死锁兜底（新增 `PTO2_ERROR_TENSORMAP_OVERFLOW`）；同时修正了
RUNTIME_LOGIC.md。a2a3/a5。

### [#1135](https://github.com/hw-native-sys/simpler/pull/1135) Fix tensormap consumed/reuse deadlock (fanout double-claim) · `+291/-95, 14f` · ✓

修复一处生产者 consumed/reuse 竞态：被提前消费的生产者会被重复认领进后续消费者
的 fanin，导致 slot 引用计数失步并在按序回收时死锁（507018）。在生产者的
`fanout_lock` 下将 claim 与 consume 串行化。a2a3/a5。

### [#1124](https://github.com/hw-native-sys/simpler/pull/1124) Trigger + verify + retry in-place card recovery · `+264/-70, 4f` · —

让原地的中毒卡恢复真正生效——任何 AICore 错误都置位 `device_unusable_`，
`force_reset_device()` 通过 `rtMalloc`/`rtFree` 探测自检并返回其 rc，`finalize()`
将 drain→reset→probe 循环最多重试 3 次。a2a3/a5（a5 的探测较弱，未验证）。

### [#1121](https://github.com/hw-native-sys/simpler/pull/1121) Dispatcher fresh-process retry for L2 poison-skips · `+194/-21, 2f` · —

将被中毒跳过的 L2 类记录到 per-runtime 的 JSONL sink，并在一个全新子进程
（干净的卡）中精确重跑这些类，悄悄恢复因设备中毒而丢失的覆盖。严格基于 sink
——合法的跳过永不重试。是对 #1124 的、与硬件无关的兜底。

## 调度器 / AICPU

### [#1097](https://github.com/hw-native-sys/simpler/pull/1097) Classify MIX scheduling by active cores · `+519/-52, 13f` · ✓

收紧 MIX 派发准入（a2a3/a5 trb 调度器），按每个任务的 `active_mask`/`core_mask`
而非仅按 AIC 可用性来对 cluster 分类，避免 MIX 任务进入 AIV 繁忙的 cluster。
新增 C++ UT。修复 #851。

### [#1089](https://github.com/hw-native-sys/simpler/pull/1089) AICPU callable prewarm · `+839/-417, 22f` · ✓

为 T&R 预备的 callable 在 `prepare_callable()` 期间预热 AICPU 编排 SO 的
加载/解析，使首次 `run_prepared()` 跳过 dlopen（首跑设备 p50 6.5→0.9 ms）；
失败时回滚。`host_build_graph` 不受影响。a2a3/a5。

### [#1138](https://github.com/hw-native-sys/simpler/pull/1138) Fix non-deterministic AICPU affinity gate · `+31/-23, 1f` · ✓

修复旧版 `platform_aicpu_affinity_gate`（a2a3 onboard）中的一处竞态：
report→classify 屏障在 cpu 写入之前就打开，于是幸存者基于半写的表分类并保留了
错误 cluster 的线程（跨 NUMA 吞吐崩塌）。改为每个 slot 在各自上报后再发布
done-mask。已 onboard 验证。

### [#1119](https://github.com/hw-native-sys/simpler/pull/1119) Compute onboard AICPU affinity on host · `+519/-172, 15f` · —

将 a2a3 onboard 的 AICPU 亲和性选择从设备侧的 cluster-majority 改为主机侧探测
（`halGetDeviceInfo(AICPU, OCCUPY)`），把 `allowed_cpus` 存入 `Runtime`，切换到带
确定性 `exec_idx` slot 的 `platform_aicpu_affinity_gate_filter`。Sim gate 不变。
a2a3，内部。

### [#1145](https://github.com/hw-native-sys/simpler/pull/1145) Single source of truth for the affinity gate bound · `+24/-12, 6f` · —

将 `MAX_GATE_THREADS` 提升到共享的 aicpu 亲和性头文件，并据此设定四个
`aicpu_allowed_cpus[]` 数组的大小，去掉重复的字面量 16。取值不变。

### [#1129](https://github.com/hw-native-sys/simpler/pull/1129) Consolidate profiling init into `SchedulerContext::init()` · `+104/-130, 12f` · —

把 dump_args/pmu/dep_gen 缓冲区初始化从 CAS 守护的派发循环一次性初始化中移出，
放进单线程的 `SchedulerContext::init()`；删除 `init_claimed_`/`init_complete_`
原子量与跨线程握手。行为不变。a2a3/a5。

### [#1117](https://github.com/hw-native-sys/simpler/pull/1117) Rename init-claim flag to `init_claimed_` in trb scheduler · `+12/-12, 8f` · —

纯重命名一个内部调度器标志（a2a3 `pto2_init_done_`→`pto2_init_claimed_`；
a5 `init_done_`→`init_claimed_`），并更新 RUNTIME_LOGIC.md。`aicpu_executor init_done_`
不动。

### [#1095](https://github.com/hw-native-sys/simpler/pull/1095) Close unpublished host orchestration handles · `+11/-1, 1f` · —

在 host-build-graph 编排的 `dlopen` 句柄外加一个 RAII 守卫，仅在
`register_callable_host_orch()` 成功后才解除，防止在 publish/register 失败时
泄漏 SO 句柄。内部。

### [#1114](https://github.com/hw-native-sys/simpler/pull/1114) Close unpublished sim host orchestration handles · `+101/-0, 3f` · —

#1095 的 sim 对应改动——加 RAII 守卫，使 sim 的 `host_build_graph` 准备路径在
register 失败时关闭其未发布的编排句柄。内部。

## 远程 L3 与集合通信

### [#1011](https://github.com/hw-native-sys/simpler/pull/1011) Add remote L3 python session runtime (sim) · `+6381/-773, 47f` · ✓

新增 Python 远程 L3 会话运行时 + sim 远程 worker 集成
（`RemoteCallable`/`RemoteWorkerSpec`/远程缓冲区、`add_remote_worker`、两个
CLI 入口）；`HELLO READY` 屏障把控资格门槛。仅 sim 传输；硬件传输待后续。
与架构无关。

### [#1092](https://github.com/hw-native-sys/simpler/pull/1092) Consolidate allreduce variants with `--mode` · `+708/-124, 17f` · ✓

将 L3 allreduce 示例统一到 `allreduce_distributed/ --mode {onephase,twophase,ring}`
之下，新增一个 twophase mesh RS+AG kernel 和集合通信 README，移除旧的
`allreduce_ring_distributed/`。示例。

### [#1059](https://github.com/hw-native-sys/simpler/pull/1059) Remove useless exchange buffer from ring allreduce kernel · `+21/-40, 2f` · —

从 L3 ring allreduce 的 AIV kernel 中移除从不被读取的 `exchange` 发布缓冲区
（及其 `(P+1)*chunk`→`P*chunk` 的 scratch）；对端已通过 `CommRemotePtr` 直接读取
`chunks[]`。行为/golden 不变。

## Paged attention

### [#1091](https://github.com/hw-native-sys/simpler/pull/1091) Fix highperf paged attention long sequences · `+128/-7, 3f` · ✓

在 a2a3 高性能 paged-attention kernel 中、跨核 FFTS 同步之前加入
`DdrBarrierBeforeFfts()`（使生产者的 DDR 写在消费者同步前可见），把 mask 守卫
切换为 `max_context_len != 0`，修复长序列 tiling，并新增 kv_seq 至 16384 的用例。
仅 a2a3。

## DFX / trace 工具

### [#1004](https://github.com/hw-native-sys/simpler/pull/1004) AICore `receive_time` DFX field + swimlane cleanup · `+745/-304, 36f` · ✓

通过新增的 AICore `receive_time` 采集，把 `head_OH` 拆分为传播与 local_setup
两部分，新增 swimlane setup 条与一个可选的 `--enable-swimlane-overhead`
（8 个计数器 track），外加 Worker/Scheduler View 重命名与 pid 重新编号（无兼容
垫片）。a2a3 完整；a5 仅重命名。

### [#1108](https://github.com/hw-native-sys/simpler/pull/1108) Swimlane scheduler phase model redesign · `+378/-115, 8f` · ✓

重新设计 swimlane 调度器阶段模型（6 个外层 / 1 个内层 `resolve` / 1 个独立 lane
的 `dummy_task`），并修复一处时间归属 bug，使 100% 的 finish 事件现都落在一个
Complete 条内；分配移到统一的 `AICPU_N` lane。a2a3 + a5（a5 仅枚举）。

### [#1113](https://github.com/hw-native-sys/simpler/pull/1113) Add SPMD block markers to dep viewer · `+359/-75, 13f` · ✓

呈现 SPMD 任务的多重性——在 deps.json 中新增 `tasks[].block_num` + `kernel_ids[]`，
并渲染 `SPMD block num = N`（文本）以及一个红色 `xN` HTML 徽标 + 图例。记录布局
不变。a2a3/a5（a5 取自 launch-spec 的 `core_num`）。修复 #1084。

### [#1115](https://github.com/hw-native-sys/simpler/pull/1115) Refine scope stats HTML labels · `+17/-14, 2f` · ✓

优化 scope_stats 的 HTML 标签（`Scope alloc`→`Alloc per scope`，
`Scope`→`Scope Index`），并调整图表系列配色以便更清晰阅读。仅工具，无指标语义
变更。

### [#1152](https://github.com/hw-native-sys/simpler/pull/1152) Right-size DFX buffers per capacity audit · `+461/-58, 9f` · ✓

跨子系统的容量审计：缩减 pmu/scope/l2_swimlane 池（释放约 ~66 MB，零 ABI），
但**提高**了 dep_gen 的 `PLATFORM_DEP_GEN_RECORDS_PER_BUFFER` 32→1024（a2a3 +
a5），使依赖驱动节奏的工作负载和大 fanin 提交在 `--enable-dep-gen` 下不再丢弃/
截断记录（`dep_gen: … records dropped` 错误 + 被截断的 deps.json / dep-viewer
图）；而病态的"裸 flood"场景仍保持限速。新增
`docs/dfx/dfx-buffer-capacity-audit.md`。a2a3（a5 已镜像，silicon 验证待定）。

### [#1143](https://github.com/hw-native-sys/simpler/pull/1143) Rename dump-tensor public surface to dump-args · `+32/-32, 27f` · —

在 dfx smoke test、CI 步骤名、文档（`tensor-dump.md`→`args-dump.md`）和注释中
完成此前 dump-tensor→dump-args 的重命名。`--dump-args` 标志本身已在 #1072
发布；无行为变更。

## 校验与构建

### [#1096](https://github.com/hw-native-sys/simpler/pull/1096) Validate PTO-ISA revision against runtime build · `+342/-29, 9f` · ✓

将构建期的 PTO-ISA commit 记录到 `pto_isa_build.json`，并在运行期选定的 revision
与之不符时（仅 a2a3 onboard）以清晰的主机侧错误提早失败。缺少元数据的安装会
跳过检查；a5/sim 不在范围内。

## 示例与基准

### [#1088](https://github.com/hw-native-sys/simpler/pull/1088) qwen3_14b_decode 2-layer SceneTestCase · `+14604/-6195, 52f` · ✓

将单层的 `qwen3_14b_decode` 替换为融合的 2 层 `decode_fwd_layers` N=2
SceneTestCase（40 个 kernel 源 + 2 层 torch golden），匹配 vLLM 压测场景
（BATCH=16, seq=3500）。在 SceneTestCase-L2 run-path 竞态修复前标记
`xfail(strict=False)`。a2a3。

### [#1109](https://github.com/hw-native-sys/simpler/pull/1109) Restore SDMA async completion demo · `+12/-5, 2f` · ✓

移除一个临时的 `@pytest.mark.skip`，恢复被 #1068 禁用的 onboard a2a3
`sdma_async_completion_demo`（STARS 异步完成查询）。修复 #1067。仅 a2a3。

### [#1100](https://github.com/hw-native-sys/simpler/pull/1100) Complete incore tensor signatures in trb ST · `+112/-8, 15f` · —

修正众多 trb ST（a2a3，并在 a5 paged_attention_unroll 中镜像）的 incore
`signature` 声明，使每个 kernel 的 `--dump-args` tensor 数量与 payload 匹配，
让 dump 真正运行而非被跳过。新增一个手工 SmallCase1。派发不受影响。

### [#1157](https://github.com/hw-native-sys/simpler/pull/1157) Add qwen3_14b_decode to trb benchmark set · `+2/-0, 1f` · —

将 `qwen3_14b_decode` 用例（场景 `StressBatch16Seq3500`）加入
`tools/benchmark_rounds.sh` 中的 `TMR_EXAMPLE_CASES`/`TMR_EXAMPLE_ORDER` 扫描集。
仅配置。a2a3。

### [#1076](https://github.com/hw-native-sys/simpler/pull/1076) Enable highperf s128 + s8192 onboard a2a3 in CI · `+5/-4, 1f` · —

重新启用 `b1_h32_kv8_s128` 的 onboard（此前仅 a2a3sim），并从
`b1_h32_kv8_s8192` 去掉 `manual:True`，使 CI 在 onboard 上守护 #1070 回归。
仅测试。a2a3。

## CI 与依赖锁定

### [#1156](https://github.com/hw-native-sys/simpler/pull/1156) Bump pinned pto-isa to 016396b5 · `+7/-1, 2f` · ✓

将 `pto_isa.pin` 从 ddafa8da → 016396b5，引入 a2a3 上的 mask-form row-scatter
修复（此前产生交换的输出，也导致 Qwen3-14B decode 出现 AICore 507018）。无运行时
代码变更。

### [#1134](https://github.com/hw-native-sys/simpler/pull/1134) Read pinned pto-isa commit from committed `pto_isa.pin` · `+40/-11, 4f` · —

新增仓库根目录的 `pto_isa.pin`（= 现有的 ddafa8da）和一个 `read-pto-isa`
复合 action；从 ci.yml/sanitizers.yml 中移除 `PTO_ISA_COMMIT` 字面量，使该 pin
集中在一个文件中。无版本变更。

### [#1148](https://github.com/hw-native-sys/simpler/pull/1148) Capture sanitizer reports through aborts + fix `__cxa_throw` · `+70/-7, 2f` · —

让夜间 ASAN 任务可自报告（log_path 制品 + `pytest -s`），并通过额外预加载
g++-15 的 libstdc++ 修复一个虚假的 `__cxa_throw` abort；新增 `workflow_dispatch`。
与 #1151 配套。仅 sanitizer harness。

## 文档

### [#1118](https://github.com/hw-native-sys/simpler/pull/1118) Document PTO-ISA build and runtime resolution order · `+103/-0, 1f` · —

在 `docs/getting-started.md` 中新增 PTO-ISA revision 选择章节（安装期 vs 运行期
解析顺序、优先级，以及 a2a3-onboard 兼容性检查）。仅文档。

### [#1155](https://github.com/hw-native-sys/simpler/pull/1155) Document .text-only loader + library sub-block-id offset · `+86/-3, 1f` · —

在 `docs/aicore-kernel-programming.md` 中补充关于 pto-isa tile-pipe 库内
`get_subblockid()`（使用 `setEntryOffset`/`get_sub_block_id`）以及 AICore loader
仅运行裸 `.text`（无重定位）的说明。仅文档。
