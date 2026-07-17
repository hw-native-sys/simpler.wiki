# simpler —— 全部合入 PR（2026-07-10 ~ 2026-07-16）

本窗口内合入的每个 PR 的完整清单（内部 + 对外）。
`User-visible` ✓ = 同时收录于精选文档 `WEEKLY_CHANGES_2026-07-10.md`。
Size = `+新增/-删除, N 文件`。

## 总览

| PR | 标题 | 分类 | 对外可见 |
| --- | --- | --- | :---: |
| [#1185](https://github.com/hw-native-sys/simpler/pull/1185) | host_build_graph runtime (host-orchestration variant of tensormap) | host_build_graph | ✓ |
| [#1327](https://github.com/hw-native-sys/simpler/pull/1327) | Sync: host_build_graph scheduler up a generation to tmr | host_build_graph | — |
| [#1335](https://github.com/hw-native-sys/simpler/pull/1335) | Sync: host_build_graph early-dispatch up to current tmr | host_build_graph | — |
| [#1338](https://github.com/hw-native-sys/simpler/pull/1338) | Sync: host_build_graph tmr parity catch-up | host_build_graph | — |
| [#1337](https://github.com/hw-native-sys/simpler/pull/1337) | host_build_graph ring/heap overflow errors cleanly instead of hanging | host_build_graph | ✓ |
| [#1330](https://github.com/hw-native-sys/simpler/pull/1330) | compile host_build_graph orchestration with host g++ | host_build_graph | — |
| [#1367](https://github.com/hw-native-sys/simpler/pull/1367) | build host_build_graph orchestration on x86 hosts | host_build_graph | — |
| [#1304](https://github.com/hw-native-sys/simpler/pull/1304) | early-dispatch for require_sync_start SPMD cohorts (a2a3 tmr) | Dispatch | ✓ |
| [#1326](https://github.com/hw-native-sys/simpler/pull/1326) | defer early dispatch until producer publication | Dispatch | — |
| [#1329](https://github.com/hw-native-sys/simpler/pull/1329) | make early-dispatch doorbell ownership exclusive | Dispatch | — |
| [#1336](https://github.com/hw-native-sys/simpler/pull/1336) | validate early-dispatch queue generations | Dispatch | — |
| [#1319](https://github.com/hw-native-sys/simpler/pull/1319) | sync_start strict Tier-0 + shared staging order | Dispatch | — |
| [#1328](https://github.com/hw-native-sys/simpler/pull/1328) | shrink dispatch cold-write cost on the sync_start drain | Dispatch | — |
| [#1314](https://github.com/hw-native-sys/simpler/pull/1314) | predicated dispatch — retire tasks inline without dispatch | Scheduler/Runtime | ✓ |
| [#1331](https://github.com/hw-native-sys/simpler/pull/1331) | serialize block range claims | Scheduler/Runtime | — |
| [#1322](https://github.com/hw-native-sys/simpler/pull/1322) | eager prebuilt runtime-arena prewarm at worker init | Scheduler/Runtime | — |
| [#1323](https://github.com/hw-native-sys/simpler/pull/1323) | cut TMARB preamble ~72µs → ~9µs | Scheduler/Runtime | — |
| [#1295](https://github.com/hw-native-sys/simpler/pull/1295) | retain callable chip buffers by registration | Scheduler/Runtime | ✓ |
| [#1354](https://github.com/hw-native-sys/simpler/pull/1354) | L2-swimlane critical-path analysis tool | DFX | ✓ |
| [#1348](https://github.com/hw-native-sys/simpler/pull/1348) | correct L2 swimlane statistics and SPMD flow anchors | DFX | ✓ |
| [#1358](https://github.com/hw-native-sys/simpler/pull/1358) | render drain/drain_prepare/drain_publish swimlane phases | DFX | ✓ |
| [#1332](https://github.com/hw-native-sys/simpler/pull/1332) | map dummy and alloc tasks to correct AICPU worker lanes | DFX | ✓ |
| [#1333](https://github.com/hw-native-sys/simpler/pull/1333) | strace_timing --tree medians all invocations, not the first | DFX | ✓ |
| [#1339](https://github.com/hw-native-sys/simpler/pull/1339) | deps_viewer node label shows the kernel name(s) | DFX | ✓ |
| [#1311](https://github.com/hw-native-sys/simpler/pull/1311) | deps_viewer transitive-reduction edge modes (--edge-mode) | DFX | ✓ |
| [#1372](https://github.com/hw-native-sys/simpler/pull/1372) | keep deps_viewer edges visible in reduced/omitted modes | DFX | ✓ |
| [#1374](https://github.com/hw-native-sys/simpler/pull/1374) | exclude alloc-only fanin from ⭐ star markers | DFX | ✓ |
| [#1340](https://github.com/hw-native-sys/simpler/pull/1340) | capture early-dispatch flag in dep_gen, badge it in deps_viewer | DFX | ✓ |
| [#1349](https://github.com/hw-native-sys/simpler/pull/1349) | mark alloc tasks as fire sources in deps_viewer | DFX | ✓ |
| [#1321](https://github.com/hw-native-sys/simpler/pull/1321) | preserve deps viewer layout for edge modes | DFX | ✓ |
| [#1320](https://github.com/hw-native-sys/simpler/pull/1320) | decouple tensor-dump args mask pool from runtime ring depth | DFX | ✓ |
| [#1343](https://github.com/hw-native-sys/simpler/pull/1343) | scale host drain/collector threads with aicpu_thread_num | DFX | — |
| [#1342](https://github.com/hw-native-sys/simpler/pull/1342) | unify collector headers | DFX | — |
| [#1357](https://github.com/hw-native-sys/simpler/pull/1357) | rebalance returned profiling buffers across shards | DFX | — |
| [#1355](https://github.com/hw-native-sys/simpler/pull/1355) | restore the collector shard count that #1343 left undefined | DFX | — |
| [#1312](https://github.com/hw-native-sys/simpler/pull/1312) | shard profiling collector accumulation | DFX | — |
| [#1287](https://github.com/hw-native-sys/simpler/pull/1287) | update profiling buffer pool to SPSC | DFX | — |
| [#1270](https://github.com/hw-native-sys/simpler/pull/1270) | rename TensorDump internals to ArgsDump | DFX | ✓ |
| [#1236](https://github.com/hw-native-sys/simpler/pull/1236) | L2 input window support to L3-L2 message queue | Distributed/Comm | ✓ |
| [#1267](https://github.com/hw-native-sys/simpler/pull/1267) | convert all_to_all distributed to push-based lowering | Distributed/Comm | ✓ |
| [#1179](https://github.com/hw-native-sys/simpler/pull/1179) | SDMA workspace overlay + async completion demo on a5 onboard | Distributed/Comm | ✓ |
| [#1334](https://github.com/hw-native-sys/simpler/pull/1334) | use ACL VMM shareable-handle for cross-process comm windows | Distributed/Comm | — |
| [#1324](https://github.com/hw-native-sys/simpler/pull/1324) | HostApi register/unregister_device_memory_to_host (SVM host-map) | Distributed/Comm | — |
| [#1365](https://github.com/hw-native-sys/simpler/pull/1365) | skip device staging for pure-output tensors | Platform/Timing | ✓ |
| [#1370](https://github.com/hw-native-sys/simpler/pull/1370) | get_sys_cnt rescales by the clock's own frequency (arm/x86) | Platform/Timing | — |
| [#1081](https://github.com/hw-native-sys/simpler/pull/1081) | atomic acquire/release for sim register handshake gate (a2a3 + a5) | Platform/Timing | — |
| [#1316](https://github.com/hw-native-sys/simpler/pull/1316) | finish #1268 rename — profiling-flags-smoke uses SIMPLER_ macro names | Build/CI | — |
| [#1361](https://github.com/hw-native-sys/simpler/pull/1361) | run pytest/ctest directly on X64 runners, task-submit on ARM64 | Build/CI | — |
| [#1356](https://github.com/hw-native-sys/simpler/pull/1356) | serialize a2a3 onboard steps through task-submit | Build/CI | — |
| [#1369](https://github.com/hw-native-sys/simpler/pull/1369) | record WAR anti-dependency handling decision | Docs | — |

共 50 个 PR；23 个对外可见（#1185 #1337 #1304 #1314 #1295 #1354 #1348 #1358 #1332 #1333 #1339 #1340 #1349 #1374 #1311 #1321 #1372 #1320 #1270 #1236 #1267 #1179 #1365）。

## host_build_graph 运行时

### [#1185](https://github.com/hw-native-sys/simpler/pull/1185) Add: host_build_graph runtime (host-orchestration variant of tensormap) · `+19435/-3358, 81f` · ✓

a2a3 全新主机侧编排运行时：编排器运行在主机 CPU 上，通过 SVM 恒等映射在主机侧读取控制张量，将构建好的镜像 H2D 下发，设备仅启动调度器。附带 6 个 a2a3 示例。用 `@scene_test(runtime="host_build_graph")` 选择。本窗口的标志性功能。

### [#1327](https://github.com/hw-native-sys/simpler/pull/1327) Sync: host_build_graph scheduler up a generation to tmr · `+1264/-1449, 18f` · —

内部对齐同步——使 hbg 的调度器代际与 `tensormap_and_ringbuffer` 一致，降低未来同步成本。无对外接口。

### [#1335](https://github.com/hw-native-sys/simpler/pull/1335) Sync: host_build_graph early-dispatch up to current tmr · `+990/-283, 10f` · —

将 tmr 的 early-dispatch 代际移植进 hbg。内部对齐。

### [#1338](https://github.com/hw-native-sys/simpler/pull/1338) Sync: host_build_graph tmr parity catch-up · `+41/-10, 6f` · —

将 tmr 的三处改动低优先级同步进 hbg：每设备调度器超时覆盖、`PTO2_TENSOR_DATA_TIMEOUT` 毫秒 vs 周期、运行时 `scope_tasks_cap`。保留 hbg 的主机编排不变式。

### [#1337](https://github.com/hw-native-sys/simpler/pull/1337) Fix: host_build_graph ring/heap overflow errors cleanly instead of hanging · `+48/-6, 2f` · ✓

主机侧 `get_sys_cnt_aicpu` 回退返回常量 `0`，导致死锁兜底从不触发、ring/heap 溢出永远自旋并占住 NPU。回退现在返回按 AICPU 周期单位缩放的单调墙钟，使溢出在 ~500 ms 内报错。

### [#1330](https://github.com/hw-native-sys/simpler/pull/1330) Fix: compile host_build_graph orchestration with host g++ · `+18/-12, 1f` · —

构建修复——hbg 编排在主机 g++ 下可编译。仅构建基础设施。

### [#1367](https://github.com/hw-native-sys/simpler/pull/1367) Fix: build host_build_graph orchestration on x86 hosts · `+37/-9, 3f` · —

x86 主机构建修复。仅构建基础设施。

## Dispatch / early-dispatch（a2a3 tmr）

### [#1304](https://github.com/hw-native-sys/simpler/pull/1304) Add: early-dispatch for require_sync_start SPMD cohorts (a2a3 tmr) · `+1635/-168, 21f` · ✓

把投机式 early-dispatch 扩展到 `require_sync_start` SPMD 队列:队列现在能在生产者运行时预暂存,并在其释放的瞬间原子启动,而不必在生产者尾部空转——补上此前缺失的 early-dispatch × sync_start 组合。对用户代码透明。

### [#1326](https://github.com/hw-native-sys/simpler/pull/1326) Fix: defer early dispatch until producer publication · `+68/-37, 5f` · —

early dispatch 的完整发布门控。内部正确性。

### [#1329](https://github.com/hw-native-sys/simpler/pull/1329) Fix: make early-dispatch doorbell ownership exclusive · `+293/-71, 6f` · —

普通非 sync early dispatch 的破坏式唯一 doorbell 所有权。内部正确性。

### [#1336](https://github.com/hw-native-sys/simpler/pull/1336) Fix: validate early-dispatch queue generations · `+108/-38, 10f` · —

early-dispatch 队列的代际校验。内部正确性。

### [#1319](https://github.com/hw-native-sys/simpler/pull/1319) feat(a2a3/dispatch): sync_start strict Tier-0 + shared staging order · `+142/-87, 5f` · —

调度器 dispatch 的单一占用模型：两个源（normal ready ▸ speculative early），`sync_start > MIX > C/V`，`idle > pending`。内部调度器重构。

### [#1328](https://github.com/hw-native-sys/simpler/pull/1328) perf(a2a3/tmr): shrink dispatch cold-write cost on the sync_start drain · `+300/-59, 8f` · —

将冷的每核结构写入从串行的 sync_start drain dispatch 路径上移除。内部性能。

## Scheduler / Runtime

### [#1314](https://github.com/hw-native-sys/simpler/pull/1314) feat(runtime/pto2): predicated dispatch · `+1189/-30, 23f` · ✓

由调度器在 dispatch 点求值的每任务谓词（`args.set_predicate`），使静态物化的任务可基于仅由前置任务产出的值就地退休而不下发。动机是 MoE 空 expert 跳过。C++ 编排 API；Python 前端另行提交。

### [#1331](https://github.com/hw-native-sys/simpler/pull/1331) Fix: serialize block range claims · `+88/-44, 5f` · —

串行化一处普通 dispatch/晚暂存者的 block-range claim 竞态，该竞态独立于 #1304 存在于 `main`。内部正确性。

### [#1322](https://github.com/hw-native-sys/simpler/pull/1322) Add: eager prebuilt runtime-arena prewarm at worker init · `+247/-64, 13f` · —

在 worker init 时依据声明的运行配置提前填充 prebuilt runtime-arena 缓存，使首个 `simpler_run` 跳过 ~800 ms 冷 arena 构建（并在 ep>1 时移除一次跨卡集合等待）。内部 init 性能。

### [#1323](https://github.com/hw-native-sys/simpler/pull/1323) perf(runtime): cut TMARB preamble ~72µs → ~9µs · `+230/-128, 8f` · —

report-first + 批量握手重构 AICPU-init/AICore 握手，将 TMARB preamble 从 ~72µs 降到 ~9µs/步（a2a3 + a5）。内部性能。

### [#1295](https://github.com/hw-native-sys/simpler/pull/1295) Fix: retain callable chip buffers by registration · `+360/-188, 15f` · ✓

为每个已注册 callable 保留一份引用计数的 ChipCallable 缓冲租约，复用保留的芯片存储作为设备编排 SO——移除第二次编排 SO 上传；unregister 时释放。修复 #1082。

## DFX / 诊断工具

### [#1354](https://github.com/hw-native-sys/simpler/pull/1354) feat(tools): add L2-swimlane critical-path analysis · `+523/-0, 2f` · ✓

新增 `tools/critical_path.py` 后处理工具：重建运行的关键路径（Static CPM 下限 + Observed 归因回溯），写出 `critical_path_report.md`。

### [#1348](https://github.com/hw-native-sys/simpler/pull/1348) Fix: correct L2 swimlane statistics and SPMD flow anchors · `+292/-130, 5f` · ✓

按源 `l2_swimlane_level` 报告统计（level-1 采集不再有无效 AICPU 派生指标）；Worker 与 Scheduler 视图中独立的 SPMD/complete-flow 锚点；自动发现兄弟 name_map JSON。

### [#1358](https://github.com/hw-native-sys/simpler/pull/1358) Fix: render drain/drain_prepare/drain_publish swimlane phases · `+16/-1, 1f` · ✓

教会 Python swimlane 渲染器识别三种 sync_start drain 阶段类型（设备侧由 #1304 加入），使 sync_start 队列 dispatch 不再从 Perfetto trace 中消失。

### [#1332](https://github.com/hw-native-sys/simpler/pull/1332) Fix: map dummy and alloc tasks to correct AICPU worker lanes · `+378/-218, 11f` · ✓

依据真实调度器拓扑构建 AICPU worker lane，并把 dummy/alloc 任务锚在其 Worker View 切片上，使其不再落错 lane 或被误分类。

### [#1333](https://github.com/hw-native-sys/simpler/pull/1333) fix(dfx): strace_timing --tree medians all invocations, not the first · `+77/-21, 3f` · ✓

`--tree` 对每个 span 取该 callable 全部调用的中位数，而非打印第一次（warmup）——修复稳态 decode 约 12 ms 的低报。

### [#1339](https://github.com/hw-native-sys/simpler/pull/1339) fix(dfx): deps_viewer HTML/DOT node label shows the kernel name · `+17/-2, 1f` · ✓

节点标签追加由每个活跃核 slot（AIC-only / AIV-only / MIX）构建的 `· <kernel 名称>`，消除不可读的 `· -1` 标签。

### [#1311](https://github.com/hw-native-sys/simpler/pull/1311) Add: deps_viewer transitive-reduction edge modes · `+271/-2, 3f` · ✓

新增 `--edge-mode {full,reduced,omitted}`(默认 full)。`reduced` 画传递归约后的最小边集(已有 A→B→C 时去掉 A→C),`omitted` 只画冗余补集。text + HTML,各写各的 `deps_viewer_{reduced,omitted}.*`;O(V*E) Kahn 拓扑;有环图跳过并告警。

### [#1372](https://github.com/hw-native-sys/simpler/pull/1372) Fix: keep deps_viewer edges visible in reduced and omitted modes · `+75/-10, 3f` · ✓

禁用 Graphviz 边聚合,使 reduced/omitted HTML 下选中边保留完整样条;把背景色的边铺在选中边之下,并在各模式间保持节点位置一致。

### [#1374](https://github.com/hw-native-sys/simpler/pull/1374) Fix: exclude alloc-only fanin from star markers · `+49/-9, 2f` · ✓

消费者现在要拿到 ⭐ 标记,至少需要一个非 alloc 的被标记前驱;alloc 任务与 early-dispatch 任务混合时仍保留为 🔥 源。

### [#1340](https://github.com/hw-native-sys/simpler/pull/1340) feat(dfx): capture early-dispatch flag in dep_gen, badge it in deps_viewer · `+75/-24, 15f` · ✓

`dep_gen` 按 submit 记录 `allow_early_resolve` 并在 `deps.json` 输出 `"early_dispatch"`；deps_viewer 给生产者打 🔥、给完全被供给的消费者打 ⭐。a2a3 + a5，tmr + hbg。

### [#1349](https://github.com/hw-native-sys/simpler/pull/1349) feat(deps-viewer): mark alloc tasks as fire sources · `+26/-10, 2f` · ✓

扩展 #1340：alloc 节点渲染 🔥，并在 ⭐ 消费者计算中计为 fire 标记源。

### [#1321](https://github.com/hw-native-sys/simpler/pull/1321) Update: preserve deps viewer layout for edge modes · `+144/-62, 3f` · ✓

reduced / omitted 边模式保留 Graphviz 布局中的所有边，并用背景色隐藏未选中的边，使布局在不同模式间不再偏移。文本输出仍为过滤后的边集视图。

### [#1320](https://github.com/hw-native-sys/simpler/pull/1320) Fix: decouple tensor-dump args mask pool from runtime ring depth · `+397/-36, 6f` · ✓

args-dump 掩码池将完整 64 位 task_id（`high ^ low`）折入表索引，而非以 `ring_id` 作键，使 ring 字段超过 `PTO2_MAX_RING_DEPTH` 的任务掩码不再被静默丢弃。

### [#1343](https://github.com/hw-native-sys/simpler/pull/1343) feat(dfx): scale host drain/collector threads with aicpu_thread_num · `+631/-168, 24f` · —

将 DFX drain/collector 线程与缓冲按运行时实际 `aicpu_thread_num` 定尺，而非编译期 `PLATFORM_MAX_AICPU_THREADS`。内部 DFX 资源定尺。

### [#1342](https://github.com/hw-native-sys/simpler/pull/1342) refactor(dfx): unify collector headers · `+49/-1997, 14f` · —

DFX collector 头文件统一重构。内部（净 −1948 行）。

### [#1357](https://github.com/hw-native-sys/simpler/pull/1357) Update: rebalance returned profiling buffers across shards · `+423/-57, 7f` · —

将完成的 profiling 缓冲路由到同类中缺口最大的 recycled lane，同时保持 SPSC 所有权。内部 DFX。

### [#1355](https://github.com/hw-native-sys/simpler/pull/1355) fix(dfx): restore the collector shard count that #1343 left undefined · `+9/-6, 5f` · —

编译修复——恢复 #1343 遗留未定义的 shard-count 符号（main 无法编译）。构建修复。

### [#1312](https://github.com/hw-native-sys/simpler/pull/1312) Refactor: shard profiling collector accumulation · `+918/-139, 12f` · —

按 collector 线程分片 PMU-CSV 与 ArgsDump 累积，将共享输出锁移出热路径。内部 DFX 性能。

### [#1287](https://github.com/hw-native-sys/simpler/pull/1287) Update profiling buffer pool to SPSC · `+1542/-409, 23f` · —

将共享 profiling 缓冲池改为每 lane 的 SPSC ready/done/recycled 队列，并配独立 replenish 线程。内部 DFX 性能。

### [#1270](https://github.com/hw-native-sys/simpler/pull/1270) Update: rename TensorDump internals to ArgsDump · `+624/-618, 100f` · ✓

完成 tensor-dump → args-dump 更名：内部 C++ 类型/标志，以及公开的 `CallConfig::enable_dump_tensor` → `enable_dump_args`。无兼容别名——下游（pypto）必须迁移。线协议字节布局不变。

## Distributed / Comm / Remote-L3

### [#1236](https://github.com/hw-native-sys/simpler/pull/1236) Add: L2 input window support to L3-L2 message queue · `+1654/-794, 25f` · ✓

通过 `L3L2QueueEndpointConfig{.max_l2_input_inflight = N}` 提供 L2 侧输入窗口：多活跃输入句柄、FIFO 安全的延迟释放、STOP 排空、`queue.input().drained()`。`peek`/`try_peek` 现在按引用接收句柄。

### [#1267](https://github.com/hw-native-sys/simpler/pull/1267) update(distributed): convert all_to_all distributed to push-based lowering · `+36/-42, 4f` · ✓

将 all_to_all 集合通信 demo 从 pull 改为 push（`TPUT` → barrier → 本地 copy-out）：无 stage-in 循环、copy-out 无远端读、单 `pushTile`、无交换后 barrier。

### [#1179](https://github.com/hw-native-sys/simpler/pull/1179) Add: SDMA workspace overlay + async completion demo on a5 onboard · `+585/-5, 9f` · ✓

由 `SIMPLER_ENABLE_PTO_SDMA_WORKSPACE` 门控的主机侧 SDMA workspace overlay（在 CANN 8.5 上降级为"无 workspace"），将 `sdma_async_completion_demo` 迁移到 `examples/a5/`，在 a5 硅片上解锁异步 notify comm demo。

### [#1334](https://github.com/hw-native-sys/simpler/pull/1334) Fix: use ACL VMM shareable-handle for cross-process comm windows · `+624/-277, 2f` · —

用 ACL VMM shareable-handle 替换 `aclrtIpcMemImportByKey`（仅 HCCS；在 PCIe 接入的 910B2C 上返回 507899）用于跨进程 comm 窗口。内部 comm 后端；修复 #1037。

### [#1324](https://github.com/hw-native-sys/simpler/pull/1324) Add: HostApi register/unregister_device_memory_to_host (SVM host-map) · `+132/-1, 8f` · —

通过共享 `HostApi` 表把设备缓冲映射进主机地址空间（主机可读 VA）的平台能力——即 hbg 主机编排器所用的接缝。C-API 内部（被 #1185 消费）。

## Platform / Timing

### [#1365](https://github.com/hw-native-sys/simpler/pull/1365) perf: skip device staging for pure-output tensors · `+55/-61, 6f` · ✓

纯 `OUT` 张量不再在设备上清零（跳过每次运行的 HBM memset）。行为变更：此前比对整个 OUT 缓冲区的 golden 现在必须只比对已写入区域。a2a3 tmr + hbg，a5 tmr。

### [#1370](https://github.com/hw-native-sys/simpler/pull/1370) Refactor: get_sys_cnt rescales by the clock's own frequency (arm/x86) · `+20/-60, 5f` · —

`get_sys_cnt_*` 通过按 arch 重缩放原始计数器，以 `PLATFORM_PROF_SYS_CNT_FREQ` 单位报告 tick（此前在任何 aarch64 上都是原始 `cntvct`）。支撑超时阈值的内部时序正确性。

### [#1081](https://github.com/hw-native-sys/simpler/pull/1081) Fix: atomic acquire/release for sim register handshake gate (a2a3 + a5) · `+108/-23, 11f` · —

仿真寄存器握手门上的原子 acquire/release 顺序。仅仿真正确性；API 层不可观测。

## Build / CI

### [#1316](https://github.com/hw-native-sys/simpler/pull/1316) CI: finish #1268 rename — profiling-flags-smoke uses SIMPLER_ macro names · `+16/-16, 4f` · —

把 `profiling-flags-smoke` CI 组合的 defines 和文档改到 #1268 更名后的 `SIMPLER_*` 宏名;此前遗留的 `-DPTO2_*` 定义的是不存在的宏,导致每个组合都静默地按 `SIMPLER_DFX=1` 构建。仅 config/文档,无代码改动。

### [#1361](https://github.com/hw-native-sys/simpler/pull/1361) ci(a2a3): run pytest/ctest directly on X64 runners, task-submit on ARM64 · `+51/-14, 2f` · —

CI 路由——X64 runner 直接跑 pytest/ctest，ARM64 走 task-submit。仅 CI 基础设施。

### [#1356](https://github.com/hw-native-sys/simpler/pull/1356) CI: serialize a2a3 onboard steps through task-submit · `+32/-15, 2f` · —

通过 task-submit 串行化 a2a3 onboard CI 步骤以做设备隔离。仅 CI 基础设施。

## Docs

### [#1369](https://github.com/hw-native-sys/simpler/pull/1369) docs: record WAR anti-dependency handling decision (#1306) · `+131/-1, 2f` · —

记录 WAR 反依赖处理的设计决策。仅文档。
