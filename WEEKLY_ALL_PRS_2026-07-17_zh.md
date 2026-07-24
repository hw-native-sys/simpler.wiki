# simpler —— 全部合入 PR（2026-07-17 ~ 2026-07-23）

窗口内合入的所有 PR 完整清单（内部 + 面向用户）。
`用户可见` ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-07-17.md` 中。
Size = `+added/-deleted, N files`。

## Overview

| PR | 标题 | 分类 | 用户可见 |
| --- | --- | --- | :---: |
| [#1397](https://github.com/hw-native-sys/simpler/pull/1397) | Eager, transactional, recursive `Worker.init()` for L3+ | Worker 生命周期 | ✓ |
| [#1398](https://github.com/hw-native-sys/simpler/pull/1398) | Unify lifecycle into one terminal-`close()` machine | Worker 生命周期 | ✓ |
| [#1396](https://github.com/hw-native-sys/simpler/pull/1396) | Bound hierarchical startup with readiness protocol | Worker 生命周期 | ✓ |
| [#1420](https://github.com/hw-native-sys/simpler/pull/1420) | Bound Remote-L3 startup by one root budget | Remote-L3 | ✓ |
| [#1426](https://github.com/hw-native-sys/simpler/pull/1426) | Preflight Remote-L3 timeouts before any resource | Remote-L3 | ✓ |
| [#1432](https://github.com/hw-native-sys/simpler/pull/1432) | Single root startup deadline; split attach vs runtime | Remote-L3 | ✓ |
| [#1427](https://github.com/hw-native-sys/simpler/pull/1427) | Isolate Remote-L3 daemon per-connection send failures | Remote-L3 | ✓ |
| [#1424](https://github.com/hw-native-sys/simpler/pull/1424) | Use Fabric V2 handles for A3 L3 comm windows | Remote-L3 | — |
| [#1390](https://github.com/hw-native-sys/simpler/pull/1390) | Expose host buffers to L3 subworkers | Remote-L3 | ✓ |
| [#1430](https://github.com/hw-native-sys/simpler/pull/1430) | Reject kind4 device pointers on the wrong worker | Worker/设备内存 | ✓ |
| [#1401](https://github.com/hw-native-sys/simpler/pull/1401) | Bind runner TLS during arena prewarm | Worker 生命周期 | ✓ |
| [#1406](https://github.com/hw-native-sys/simpler/pull/1406) | Opt-in async-DMA SDMA workspace via `enable_sdma` | 平台/异步 | ✓ |
| [#1392](https://github.com/hw-native-sys/simpler/pull/1392) | A5 URMA deferred completion backend (tmr) | 平台/异步 | ✓ |
| [#1421](https://github.com/hw-native-sys/simpler/pull/1421) | A5 URMA deferred completion demo | 示例 | ✓ |
| [#1404](https://github.com/hw-native-sys/simpler/pull/1404) | Extend PTO-ISA version guard to a5 async overlays | 构建·CI | — |
| [#1418](https://github.com/hw-native-sys/simpler/pull/1418) | Pass pin-resolved `PTO_ISA_ROOT` by value and `-D` | 构建·CI | — |
| [#1305](https://github.com/hw-native-sys/simpler/pull/1305) | Onboard implementation for L3-L2 orch comm data path | Remote-L3 | — |
| [#1383](https://github.com/hw-native-sys/simpler/pull/1383) | allreduce: `TPUT_ASYNC` + `NeighborBarrier` | 集合通信 | ✓ |
| [#1434](https://github.com/hw-native-sys/simpler/pull/1434) | Predicated dispatch for host_build_graph (a2a3) | 调度器/运行时 | ✓ |
| [#1423](https://github.com/hw-native-sys/simpler/pull/1423) | Port `allow_early_resolve` / early-dispatch to a5/tmr | 调度器/运行时 | ✓ |
| [#1436](https://github.com/hw-native-sys/simpler/pull/1436) | Simplify NEXT_LEVEL scheduling with explicit targets | 调度器/运行时 | ✓ |
| [#1441](https://github.com/hw-native-sys/simpler/pull/1441) | Consolidate per-task markers into one `TaskAttrs` byte (a2a3/hbg) | 调度器/运行时 | — |
| [#1435](https://github.com/hw-native-sys/simpler/pull/1435) | Polling completion scheduler for host_build_graph (a2a3) | 调度器/运行时 | — |
| [#1405](https://github.com/hw-native-sys/simpler/pull/1405) | Preserve early dispatch for late-wired consumers | 调度器/运行时 | — |
| [#1411](https://github.com/hw-native-sys/simpler/pull/1411) | Keep dispatch marker in producer slot state | 调度器/运行时 | — |
| [#1410](https://github.com/hw-native-sys/simpler/pull/1410) | Consolidate per-task markers into one `TaskAttrs` byte | 调度器/运行时 | — |
| [#1415](https://github.com/hw-native-sys/simpler/pull/1415) | Name task lifecycle flags accurately | 调度器/运行时 | — |
| [#1345](https://github.com/hw-native-sys/simpler/pull/1345) | Barrier-free per-thread scheduler init (a2a3 + a5) | 性能 | — |
| [#1412](https://github.com/hw-native-sys/simpler/pull/1412) | Skip runtime status copy after successful execution | 调度器/运行时 | ✓ |
| [#1439](https://github.com/hw-native-sys/simpler/pull/1439) | Remove legacy graph output metadata | 调度器/运行时 | — |
| [#1442](https://github.com/hw-native-sys/simpler/pull/1442) | Merged 3-stage pipeline w/ intra-task cross-core barrier | 示例 | ✓ |
| [#1359](https://github.com/hw-native-sys/simpler/pull/1359) | Selective task-timing slots | DFX | ✓ |
| [#1353](https://github.com/hw-native-sys/simpler/pull/1353) | Print what an error code means in the host log | DFX | ✓ |
| [#1413](https://github.com/hw-native-sys/simpler/pull/1413) | Critical-path Perfetto traces | DFX | ✓ |
| [#1393](https://github.com/hw-native-sys/simpler/pull/1393) | deps_viewer: fanin/fanout counts + name_hint breakdown | DFX | ✓ |
| [#1395](https://github.com/hw-native-sys/simpler/pull/1395) | deps_viewer: conventional scroll/zoom gestures | DFX | ✓ |
| [#1363](https://github.com/hw-native-sys/simpler/pull/1363) | Split async-wait time into its own scheduler phase | DFX | ✓ |
| [#1419](https://github.com/hw-native-sys/simpler/pull/1419) | Label false predicated dispatches in L2 swimlanes | DFX | ✓ |
| [#1445](https://github.com/hw-native-sys/simpler/pull/1445) | Use `task_attrs.has_predicate()` in swimlane skip path | DFX | ✓ |
| [#1362](https://github.com/hw-native-sys/simpler/pull/1362) | Report the drained slot count on the Release bar | DFX | ✓ |
| [#1394](https://github.com/hw-native-sys/simpler/pull/1394) | Restore missing L2 swimlane dependency arrows in Perfetto | DFX | ✓ |
| [#1448](https://github.com/hw-native-sys/simpler/pull/1448) | Make dense dependency diagnostics debug-only | DFX | ✓ |
| [#1391](https://github.com/hw-native-sys/simpler/pull/1391) | Unify L2 phase buffer switching | DFX | — |
| [#1313](https://github.com/hw-native-sys/simpler/pull/1313) | Dual-signal DFX backpressure with unified timeout config | DFX | — |
| [#1373](https://github.com/hw-native-sys/simpler/pull/1373) | Allocate a2a3 onboard devices via `task-submit --device auto` | 构建·CI | — |
| [#1446](https://github.com/hw-native-sys/simpler/pull/1446) | Enable `-cce-vf-aa-between-iters` by default for A5 CCEC builds | 构建·CI | — |
| [#1431](https://github.com/hw-native-sys/simpler/pull/1431) | Characterize SceneTest rehost stride / storage-split | 测试基础设施 | — |
| [#1449](https://github.com/hw-native-sys/simpler/pull/1449) | scalar_data_test: check tensor read uninitialized device slot | 测试基础设施 | — |
| [#1417](https://github.com/hw-native-sys/simpler/pull/1417) | Add multi-repo-dsv4flash-setup benchmark skill | 文档·Skills | — |
| [#1414](https://github.com/hw-native-sys/simpler/pull/1414) | Update qwen multi-repo Path B for decode_fwd | 文档·Skills | — |
| [#1400](https://github.com/hw-native-sys/simpler/pull/1400) | fix-pr skill: squash fixes into the PR commit | 文档·Skills | — |
| [#1318](https://github.com/hw-native-sys/simpler/pull/1318) | weekly-changelog: anchor window to China time | 文档·Skills | — |
| [#1387](https://github.com/hw-native-sys/simpler/pull/1387) | Fix stale TensorDump comment to ArgsDump | 文档·Skills | — |

总计 54 个 PR；31 个用户可见
(#1397 #1398 #1396 #1420 #1426 #1432 #1427 #1390 #1430 #1401 #1406 #1392 #1421
#1383 #1434 #1423 #1436 #1412 #1442 #1359 #1353 #1413 #1393 #1395 #1363 #1419
#1445 #1362 #1394 #1448 #1422)。

## Worker 生命周期与 Remote-L3

### [#1397](https://github.com/hw-native-sys/simpler/pull/1397) Eager, transactional, recursive `Worker.init()` for L3+ · `+1423/-518, 18f` · ✓

对于 `level >= 3`，`init()` 是唯一的原子化启动点 —— fork 所有子进程，
将子树带到 READY，激活远程会话，启动 C++ 调度器；`run()`/`create_host_buffer()`/远程
API 上的五个惰性 `_start_hierarchical()` 触发点被移除。SceneTest 新增
事务化 rehost 适配器。a2a3 tmr 已在 sim 中验证。

### [#1398](https://github.com/hw-native-sys/simpler/pull/1398) Unify lifecycle into one terminal-`close()` machine · `+1811/-384, 13f` · ✓

将三个互相重叠的真相来源合并为一个 5 状态 `_Lifecycle`
（`NEW/INITIALIZING/READY/FAILED/CLOSED`）。`close()` 单次触发且为终态；
INITIALIZING 期间的 `close()` 快速失败，拆除后存活的子进程 / 未释放的
资源被报告为错误。a2a3 + a5 全量 onboard 通过。

### [#1396](https://github.com/hw-native-sys/simpler/pull/1396) Bound hierarchical startup with readiness protocol · `+758/-68, 3f` · ✓

新增 `INIT_READY`/`INIT_FAILED` 发布以及每子进程的截止时间 + `waitpid`
存活等待；挂起/死亡的子进程抛出有界的 `RuntimeError` 而非
死锁（#1003/#980 挂起类问题）。新增 `startup_timeout_s` kwarg
（默认 300s）。

### [#1420](https://github.com/hw-native-sys/simpler/pull/1420) Bound Remote-L3 startup by one root budget · `+383/-60, 6f` · ✓

root 拥有唯一的绝对启动截止时间；每个远程会话通过新的
`startup_remaining_s` manifest 字段获取剩余时间片。增加更多
remote 不再成倍放大预算。Sim / 无设备。

### [#1426](https://github.com/hw-native-sys/simpler/pull/1426) Preflight Remote-L3 timeouts before any resource · `+128/-0, 3f` · —

对 #1420 的小幅后续：将 `remote_session_timeout_s` /
`session_timeout_s` 校验前移到任何 mailbox shm / fork / runner spawn 之前。
拒绝行为相同，只是更早 —— 无新的错误类型。

### [#1432](https://github.com/hw-native-sys/simpler/pull/1432) Single root startup deadline; split attach vs runtime · `+974/-119, 13f` · ✓

将单 root 截止时间做成横跨
`parent → daemon → runner → native-attach` 的硬墙，并把 attach 超时与
READY 之后的 runtime 超时分离。新要求 `RemoteWorkerSpec.endpoint` 主机
必须是数字 IP（在 `add_remote_worker()` 处拒绝主机名）。

### [#1427](https://github.com/hw-native-sys/simpler/pull/1427) Isolate Remote-L3 daemon per-connection send failures · `+456/-25, 2f` · ✓

单个 parent 连接上的发送失败不再杀掉整个 daemon（以及后续
到该主机的每个会话）。重构为 `_serve_connection`
（每连接隔离，恰好一次的 runner 释放）+ `_serve_loop`。
控制面可靠性；归入精选的 Remote-L3 条目下。

### [#1424](https://github.com/hw-native-sys/simpler/pull/1424) Use Fabric V2 handles for A3 L3 comm windows · `+744/-511, 3f` · —

将 A3 L3 base/dynamic-domain 通信窗口交换替换为带版本的 Fabric V2
handle + VMM 映射追踪/释放；移除旧的 peer-access 轮询。
内部 a2a3 C++ 通信面替换；公共 API、L3-L2、A5、kernel 均不变。

### [#1390](https://github.com/hw-native-sys/simpler/pull/1390) Expose host buffers to L3 subworkers · `+222/-79, 3f` · ✓

将 host-buffer MAP/UNMAP 控制广播给 L3 subworker，并在 subworker 解码
task args 之前重写 parent VA，使得 fork 之后的 `create_host_buffer`
对 subworker 可见（此前仅限 chip-children）。Python 控制路径；
无设备。

### [#1430](https://github.com/hw-native-sys/simpler/pull/1430) Reject kind4 device pointers on the wrong worker · `+973/-18, 4f` · ✓

新增 `(worker_id, ptr)` 溯源表并校验每个 kind4 消费者
（`malloc`/`free`/`copy_*`、`submit_next_level[_group]`、`CommDomain`
窗口/缓冲区）。在非拥有者 worker 上使用的指针，或一个组的两个
成员位于同一 worker，都会被拒绝。仅 Python；a2a3 + a5。

### [#1401](https://github.com/hw-native-sys/simpler/pull/1401) Bind runner TLS during arena prewarm · `+50/-0, 3f` · ✓

在整个 `simpler_init()` 期间将活跃的 `DeviceRunner` 绑定到 TLS
（每次返回时通过 RAII 清除），使得 `Worker.init(prewarm_config=...)` 不再
解引用空 runner。新增一个 a2a3sim TRB 回归测试。

### [#1305](https://github.com/hw-native-sys/simpler/pull/1305) Onboard implementation for L3-L2 orch comm data path · `+2458/-2903, 43f` · —

完成直连数据路径模型（#1291）的 onboard 侧：经 ACL IPC 的 L3-L2 primitive
区域、经 L3 直连后端的 payload/counter 操作，移除旧的持久化
child-service 路径。公共 region-descriptor API 保留。

## 平台 / 异步 workspace

### [#1406](https://github.com/hw-native-sys/simpler/pull/1406) Opt-in async-DMA SDMA workspace via `enable_sdma` · `+1234/-183, 47f` · ✓

在 `Worker` / `ChipWorker.init` 上新增 `enable_sdma=False` kwarg。当在
a2a3 onboard 上为 `True` 时，在 init 时一次性预置 48 条 STARS async-SDMA 流；
默认保持 Worker 无流并具备快速（~0.3s）故障恢复。替换旧的
comm run-gate 为 provision/release。

### [#1392](https://github.com/hw-native-sys/simpler/pull/1392) A5 URMA deferred completion backend (tmr) · `+802/-39, 11f` · ✓

新增 A5 URMA async 后端：AICore TGET/TPUT 提交、作为延迟完成
token 的 URMA async 事件、AICPU 侧 CQ 轮询 + task 退休、PTO-ISA
URMA workspace init。以 `SIMPLER_ENABLE_PTO_URMA_WORKSPACE` 门控（默认
OFF，与 SDMA overlay 互斥）。

### [#1421](https://github.com/hw-native-sys/simpler/pull/1421) A5 URMA deferred completion demo · `+430/-0, 4f` · ✓

演练 URMA 路径的双 rank 示例（producer 从 peer 窗口延迟 `UrmaTget`
→ 依赖的 consumer `out+1`）。除非启用 URMA overlay，否则 Pytest 用例跳过。

### [#1404](https://github.com/hw-native-sys/simpler/pull/1404) Extend PTO-ISA version guard to a5 async overlays · `+219/-46, 9f` · —

将 pin/metadata/staleness/ccache guard 从仅 a2a3-onboard 泛化到
任何嵌入 pto-isa 头文件的 host（新的 `platform_embeds_pto_isa` 谓词；带
SDMA/URMA overlay 的 a5 onboard）。仅 Build/CI。

### [#1418](https://github.com/hw-native-sys/simpler/pull/1418) Pass pin-resolved `PTO_ISA_ROOT` by value and `-D` · `+209/-105, 18f` · —

不再通过环境变量 `os.environ` 传递受管的 pto-isa checkout；host CMake
直接获得 `-DPTO_ISA_ROOT=`。刷新 `docs/a5-sdma-overlay.md`。Build/CI。

## 调度器 / 运行时

### [#1434](https://github.com/hw-native-sys/simpler/pull/1434) Predicated dispatch for host_build_graph (a2a3) · `+601/-18, 12f` · ✓

将每 task 的 dispatch 谓词从 tmr 移植到 a2a3 hbg。`args.set_predicate`
附加一个谓词；调度器在 dispatch 时求值并在不 dispatch 的情况下退休
FAIL task（MoE "skip empty experts"）。

### [#1423](https://github.com/hw-native-sys/simpler/pull/1423) Port `allow_early_resolve` / early-dispatch to a5/tmr · `+2149/-258, 27f` · ✓

将 a5/tmr 带到与 a2a3 early-dispatch 对齐：`set_allow_early_resolve` /
`require_sync_start`、prepare/publish、DMB doorbell gate、Phase-4b 投机
staging。新增 a5 st 场景 `spmd_sync_start_early_dispatch` /
`spmd_sync_start_mix_spill`。

### [#1436](https://github.com/hw-native-sys/simpler/pull/1436) Simplify NEXT_LEVEL scheduling with explicit targets · `+1146/-1117, 40f` · ✓

使 NEXT_LEVEL worker id 对单个和组提交都成为强制且精确的
（Python `Orchestrator` + C++ `submit_next_level` / `submit_next_level_group`）：
移除 `worker=-1` 自由选择，将 READY 单个通过每 worker
FIFO 路由，仅当组的完整精确目标集合空闲时才 dispatch 该组，并
拒绝 bool / float / 数字字符串 id。SUB API 不变。此前省略
`worker=` 的调用方现在会抛出 `TypeError`。

### [#1441](https://github.com/hw-native-sys/simpler/pull/1441) Consolidate per-task markers into one `TaskAttrs` byte (a2a3/hbg) · `+126/-67, 7f` · —

将 #1402/#1410 的 TaskAttrs 合并移植到 a2a3 `host_build_graph`：把
`allow_early_resolve` / `sync_start` / `has_predicate` / timing-tag 折叠成一个字节，
并将 `active_mask` 还原为纯粹的 subtask mask。ABI 保留（40B/64B）。仅剩
a5 hbg。无行为变化。

### [#1435](https://github.com/hw-native-sys/simpler/pull/1435) Polling completion scheduler for host_build_graph (a2a3) · `+576/-1733, 19f` · —

将轮询完成调度器（tmr #1137）移植进 a2a3 hbg，用每 slot 的
`completion_flags` + watermark + wake-list 替换 `dep_pool`/refcount/两阶段释放
接线。行为保留（Milestone 1；predicated early-dispatch 打桩）。无 API 变化。

### [#1405](https://github.com/hw-native-sys/simpler/pull/1405) Preserve early dispatch for late-wired consumers · `+142/-37, 5f` · —

将 dispatch-propagation claim 与 producer fanout 快照串行化，使得
后接线的 consumer 仍能正确 early-dispatch（支持 pypto-lib#796）。
内部调度器接线/锁序修复；无 API 变化。

### [#1411](https://github.com/hw-native-sys/simpler/pull/1411) Keep dispatch marker in producer slot state · `+82/-41, 8f` · —

将 dispatch-propagated 的 once-guard 从 `PTO2TaskPayload` atomic 移入
`PTO2TaskSlotState` 位（32→64B），使 `wire_fanin_task` 不再触碰
producer payload 缓存行。将 `early_finished` 重命名为 `completed_fanin`。a2a3 tmr
性能/正确性。

### [#1410](https://github.com/hw-native-sys/simpler/pull/1410) Consolidate per-task markers into one `TaskAttrs` byte · `+355/-200, 19f` · —

将 `allow_early_resolve`/`sync_start`/`has_predicate`/timing-tag 折叠为单个
`TaskAttrs` 字节，并将 `active_mask` 还原为纯粹的 subtask mask。ABI 保留，
性能中性。a2a3/a5 tmr；hbg 后续待办。Orchestration setter 保持
相同调用形态。

### [#1415](https://github.com/hw-native-sys/simpler/pull/1415) Name task lifecycle flags accurately · `+59/-74, 6f` · —

将 slot 局部的 `ready_state` 位掩码重命名为 `lifecycle_flags` 并把
ready/completion/deferred/propagation 位合并进枚举（两个 a2a3 运行时）。位
值 / 顺序 / 布局不变。

### [#1412](https://github.com/hw-native-sys/simpler/pull/1412) Skip runtime status copy after successful execution · `+162/-145, 14f` · ✓

Finalization 根据设备 rc 分支：失败时读取详细的
`pto2_read_runtime_status` 并跳过 copy-back；成功时从各自的分配中拷贝每个
输出。移除未使用的打包 graph-output 回退。sim +
onboard。

### [#1439](https://github.com/hw-native-sys/simpler/pull/1439) Remove legacy graph output metadata · `+45/-45, 14f` · —

移除未使用的 `graph_output_ptr`/`_size` 并用编译期断言固定 shm 头
大小/偏移。无行为变化（#1412 的后续）。A2/A3 + A5，sim +
onboard。

## 性能

### [#1345](https://github.com/hw-native-sys/simpler/pull/1345) Barrier-free per-thread scheduler init (a2a3 + a5) · `+603/-52, 6f` · —

在 tmr init 中移除围绕 AICore 握手的全线程 barrier：
orchestrator 立即构建 graph，每个线程只对其
拥有的 cluster 握手。~11µs/run 的固定成本收益，与规模无关；无 API/行为
变化（保留 DFX barrier + 串行路径）。

## DFX / 诊断 / 工具

### [#1359](https://github.com/hw-native-sys/simpler/pull/1359) Selective task-timing slots · `+1596/-21, 44f` · ✓

在轻量级 device-phase 传输上提供 16 个每 run 的 task-timing slot；
orchestration 用 slot id 给 task 打标，host 将每个作为设备时钟的
`[STRACE]` span 发出。在 L2 swimlane 关闭以及 `SIMPLER_DFX=0` 下均可用。a2a3/a5，
onboard/sim，两个运行时。

### [#1353](https://github.com/hw-native-sys/simpler/pull/1353) Print what an error code means in the host log · `+933/-16, 18f` · ✓

在不变的机器可读行之后，用各自独立的行为 PTO2（1–11/100–103）与 CANN ACL 码
（如 507018）标注名称 + 提示 +
`aclGetRecentErrMsg()`。新增文档 `docs/troubleshooting/device-error-codes.md`。全部三个打印点。

### [#1413](https://github.com/hw-native-sys/simpler/pull/1413) Critical-path Perfetto traces · `+464/-71, 8f` · ✓

新工具 `simpler_setup.tools.critical_path` 从 L2-swimlane run 计算
Static-CPM + Observed 关键路径，写出 `critical_path_report.md` 和
淡化非关键路径 bar 的 `CPM_static/observed.json` Perfetto trace。纯
后处理。

### [#1393](https://github.com/hw-native-sys/simpler/pull/1393) deps_viewer: fanin/fanout counts + name_hint breakdown · `+289/-28, 2f` · ✓

HTML 节点追加 `↓fanin ↑fanout` 唯一 peer 计数；点击节点按
`name_hint` 对前驱/后继分桶。全部 arch。

### [#1395](https://github.com/hw-native-sys/simpler/pull/1395) deps_viewer: conventional scroll/zoom gestures · `+35/-15, 3f` · ✓

裸滚轮 / 双指滑动平移；Ctrl+滚轮 / 触控板捏合围绕
光标缩放（此前裸滚轮为缩放）。每事件缩放被钳制。全部 arch。

### [#1363](https://github.com/hw-native-sys/simpler/pull/1363) Split async-wait time into its own scheduler phase · `+140/-46, 11f` · ✓

新的 `async_poll` 外层调度器阶段（黄色）将 async-wait 轮询从
`complete` 中拆出；分类从 5→6 个阶段；`sched_overhead_analysis` + 冷路径
摘要已更新。a2a3/a5 tmr。

### [#1419](https://github.com/hw-native-sys/simpler/pull/1419) Label false predicated dispatches in L2 swimlanes · `+229/-72, 9f` · ✓

对 dispatch 谓词为假的 task，在 Worker-View AICPU_N lane 上发出
`predicated_skip` 阶段，携带 `predicated_pass: false`；依赖箭头
可锚定在 skip 切片上。a2a3 + a5 tmr。

### [#1445](https://github.com/hw-native-sys/simpler/pull/1445) Use `task_attrs.has_predicate()` in swimlane skip path · `+2/-2, 2f` · ✓

两行的合并顺序编译修复：在 #1410 移动访问器之后，将 #1419 skip-site 的
`has_predicate()` 调用重新指向 `TaskAttrs`。无行为变化；属于
predicated-dispatch DFX 组的一部分。

### [#1362](https://github.com/hw-native-sys/simpler/pull/1362) Report the drained slot count on the Release bar · `+8/-2, 2f` · ✓

`release(n)` bar（L2 swimlane AICPU Scheduler view）现在报告实际
drain 的 slot 数，而非总是 `0`。a2a3 hbg + tmr。

### [#1394](https://github.com/hw-native-sys/simpler/pull/1394) Restore missing L2 swimlane dependency arrows in Perfetto · `+37/-10, 4f` · ✓

将 flow 路由为 bar-start → bar-start（此前是 producer-completion），使得
Perfetto 静默丢弃的逆时间 flow 现在得以渲染；completion 时间戳只用于
分类 `dependency` 与 `hb_violation`。

### [#1448](https://github.com/hw-native-sys/simpler/pull/1448) Make dense dependency diagnostics debug-only · `+56/-60, 8f` · ✓

将每个 dense-task 一次的 fanin/fanout "dense dependency" 消息从
WARN 降级为 DEBUG（a2a3 + a5 tmr）；阈值（degree 16）与每 task 一次的行为
不变。默认 INFO run 现在不再输出；这些行仅在
DEBUG 日志 run 下出现。新增一个 `case=4` DenseFanoutFanin dummy-task 场景（18 宽
fanout+fanin）。

### [#1391](https://github.com/hw-native-sys/simpler/pull/1391) Unify L2 phase buffer switching · `+307/-112, 5f` · —

复用 `DeviceProfilerEngine` 做 sched/orch 阶段缓冲区切换/恢复
（free-queue 所有权、head 更新、序列簿记）。带单元测试的内部重构；
无可观察的工具输出变化。

### [#1313](https://github.com/hw-native-sys/simpler/pull/1313) Dual-signal DFX backpressure with unified timeout config · `+628/-39, 23f` · —

将五个 DFX 子系统统一到一个 block-on-contention 背压机制
（`DfxBackpressureHeader`，30s 超时）。以 `enable_dfx_backpressure` 门控，
默认 OFF（照旧丢弃记录）；无 Python flag，无计算行为变化。

## 构建 · CI

### [#1373](https://github.com/hw-native-sys/simpler/pull/1373) Allocate a2a3 onboard devices via `task-submit --device auto` · `+38/-36, 1f` · —

将 a2a3 self-hosted onboard CI 从固定的 `DEVICE_LIST` 切换到
`task-submit --device auto --device-num`，把 `$TASK_DEVICE` 穿引进
pytest/ctest。需要新的 `DEVICE_NUM` runner 环境变量；a5/x86 不变。

### [#1446](https://github.com/hw-native-sys/simpler/pull/1446) Enable `-cce-vf-aa-between-iters` by default for A5 CCEC builds · `+9/-1, 1f` · —

为 A5 硬件 kernel 的默认 CCEC 编译 flag 添加
`-mllvm -cce-vf-aa-between-iters=true`（跨迭代别名分析，使 BiSheng VF fusion 在
更严格、正确的 AA 下运行）；a2a3 / a5sim 不动。仅编译器 flag；
修复 DSV4 `qkv_proj_rope.py` a5 decode 中的一个 AICore/调度器 stall。

## 测试基础设施

### [#1431](https://github.com/hw-native-sys/simpler/pull/1431) Characterize SceneTest rehost stride / storage-split · `+109/-0, 1f` · —

新增四个无设备的表征测试，将当前 SceneTest rehost /
`make_tensor_arg` 行为固定为计划中的 typed-`BufferHandle` 变更的基线。
仅测试。

### [#1449](https://github.com/hw-native-sys/simpler/pull/1449) scalar_data_test: check tensor read uninitialized device slot · `+4/-1, 1f` · —

修复一个间歇性的 `st-onboard-a2a3` golden 不匹配：`check` 输出
tensor 被定为 10 大小，但 orchestration 只写 `check[0..8]`，所以 `check[9]`
在全量套件下读取到回收的设备缓冲区残留。将 `check` 定为已写的 9 个
slot 大小。测试 fixture 修复；sim 位精确且不受影响。

## 文档 · Skills

### [#1417](https://github.com/hw-native-sys/simpler/pull/1417) Add multi-repo-dsv4flash-setup benchmark skill · `+263/-0, 3f` · —

新 skill（SKILL.md + `bench_attn.sh` / `bench_moe.sh`），记录针对 worktree 的
simpler 对 DeepSeek-V4 FLASH attention 和分布式 MoE 做基准测试的配方。
仅 skill。

### [#1414](https://github.com/hw-native-sys/simpler/pull/1414) Update qwen multi-repo Path B for decode_fwd · `+96/-41, 1f` · —

在 pypto-lib qwen 入口移动到 `decode_fwd.py` 之后重写 multi-repo-qwen-setup
skill 的 Path B；新增 device-decode-TPOT / DFX 工作流。仅文档。

### [#1400](https://github.com/hw-native-sys/simpler/pull/1400) fix-pr skill: squash fixes into the PR commit · `+78/-14, 2f` · —

重做 fix-pr skill，使 review/CI 修复折叠进已有的 PR commit，其
message 随之演进，而非追加独立的 `fix(pr)` commit。仅 skill。

### [#1318](https://github.com/hw-native-sys/simpler/pull/1318) weekly-changelog: anchor window to China time · `+88/-8, 1f` · —

修复 weekly-changelog skill，改为 `export TZ='Asia/Shanghai'` 并用 awk 按
China-local 提交日期做区间过滤，而非 `git log --since/--until`。仅 skill。

### [#1387](https://github.com/hw-native-sys/simpler/pull/1387) Fix stale TensorDump comment to ArgsDump · `+1/-1, 1f` · —

将 `test_profiler_base.cpp` 中最后一处过时的 `TensorDump` 注释更新为
重命名后的 `ArgsDump` 子系统。仅外观。
