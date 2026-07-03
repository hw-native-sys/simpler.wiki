# simpler — 全部合并 PR（2026-06-26 ~ 2026-07-02）

本窗口内所有已合并 PR 的完整清单（内部 + 对外）。
`User-visible` ✓ = 同时出现在精选文档 `WEEKLY_CHANGES_2026-06-26.md`。
Size = `+新增/-删除, N 个文件`。

## 概览

| PR | 标题 | 分类 | User-visible |
| --- | --- | --- | :---: |
| [#1258](https://github.com/hw-native-sys/simpler/pull/1258) | 在根就绪任务上唤醒 L3 scheduler | Scheduler & Runtime | ✓ |
| [#1192](https://github.com/hw-native-sys/simpler/pull/1192) | 按 runtime 窗口设定 scope_tasks_cap | Scheduler & Runtime | ✓ |
| [#1191](https://github.com/hw-native-sys/simpler/pull/1191) | 按计数器频率缩放 tensor-data 等待超时 | Scheduler & Runtime | ✓ |
| [#1176](https://github.com/hw-native-sys/simpler/pull/1176) | 串行 orch→sched 启动闸门 | Scheduler & Runtime | ✓ |
| [#1182](https://github.com/hw-native-sys/simpler/pull/1182) | 子分类 scheduler no-progress 超时 | Scheduler & Runtime | ✓ |
| [#1175](https://github.com/hw-native-sys/simpler/pull/1175) | 抬高超时默认值，保留 CI 快速失败 | Scheduler & Runtime | ✓ |
| [#1127](https://github.com/hw-native-sys/simpler/pull/1127) | Runtime 超时环境变量覆盖 | Scheduler & Runtime | ✓ |
| [#1198](https://github.com/hw-native-sys/simpler/pull/1198) | 常开的 TRB 临时变量缓冲 | Scheduler & Runtime | — |
| [#1199](https://github.com/hw-native-sys/simpler/pull/1199) | 提交时重置 slot_state，去掉每次启动初始化 | Scheduler & Runtime | — |
| [#1208](https://github.com/hw-native-sys/simpler/pull/1208) | 去掉每次启动 256KB mailbox memset | Scheduler & Runtime | — |
| [#1212](https://github.com/hw-native-sys/simpler/pull/1212) | 去掉 sched deinit 中每运行每核 memset | Scheduler & Runtime | — |
| [#1245](https://github.com/hw-native-sys/simpler/pull/1245) | 移除 PTO2LocalReadyBuffer 本地优先分发 | Scheduler & Runtime | — |
| [#1217](https://github.com/hw-native-sys/simpler/pull/1217) | 移除 PTO2_ORCH_TO_SCHED 特性与死分支 | Scheduler & Runtime | — |
| [#1210](https://github.com/hw-native-sys/simpler/pull/1210) | 将 prepare/run 词汇改名为 register | Lifecycle & Refactor | — |
| [#1207](https://github.com/hw-native-sys/simpler/pull/1207) | 从 runtime 导出 register_callable | Lifecycle & Refactor | — |
| [#1203](https://github.com/hw-native-sys/simpler/pull/1203) | 让 run 仅消费；加载即注册 | Lifecycle & Refactor | — |
| [#1242](https://github.com/hw-native-sys/simpler/pull/1242) | 将每运行 simpler_run 状态移到其生命周期 | Lifecycle & Refactor | — |
| [#1223](https://github.com/hw-native-sys/simpler/pull/1223) | 经 InitArgs 按设备锁存 scheduler 超时 | Lifecycle & Refactor | — |
| [#1228](https://github.com/hw-native-sys/simpler/pull/1228) | 将 orch_device_id 移入 aicpu_device_config | Lifecycle & Refactor | — |
| [#1224](https://github.com/hw-native-sys/simpler/pull/1224) | 移除死代码 gm_heap_ptr_ / slot_states_ptr_ | Lifecycle & Refactor | — |
| [#1219](https://github.com/hw-native-sys/simpler/pull/1219) | 将 PTO2RuntimeArenaLayout 拆为 sizing+offsets | Lifecycle & Refactor | — |
| [#1216](https://github.com/hw-native-sys/simpler/pull/1216) | 将 trb Runtime 拆为 launch desc + host tail | Lifecycle & Refactor | — |
| [#1215](https://github.com/hw-native-sys/simpler/pull/1215) | 将 trb bind_callable 拆为生命周期助手 | Lifecycle & Refactor | — |
| [#1201](https://github.com/hw-native-sys/simpler/pull/1201) | 将每设备不变量拆为一次性 init | Lifecycle & Refactor | — |
| [#1227](https://github.com/hw-native-sys/simpler/pull/1227) | 将 HostApi 移出 Runtime | Lifecycle & Refactor | — |
| [#1240](https://github.com/hw-native-sys/simpler/pull/1240) | 移除死的 set_function_bin_addr 机制 | Lifecycle & Refactor | — |
| [#1244](https://github.com/hw-native-sys/simpler/pull/1244) | 移除未使用的 mirror_shm_to_device | Lifecycle & Refactor | — |
| [#1255](https://github.com/hw-native-sys/simpler/pull/1255) | 移除 common/python 中已核验的死代码 | Lifecycle & Refactor | — |
| [#1234](https://github.com/hw-native-sys/simpler/pull/1234) | 复用常驻的预建 runtime arena | Lifecycle & Refactor | — |
| [#1193](https://github.com/hw-native-sys/simpler/pull/1193) | 缓存预建 runtime arena 镜像 | Lifecycle & Refactor | — |
| [#1177](https://github.com/hw-native-sys/simpler/pull/1177) | [STRACE] host/device 计时标记 | DFX / Profiling | ✓ |
| [#1183](https://github.com/hw-native-sys/simpler/pull/1183) | 将 graph_build 预处理细分为 3 个阶段 | DFX / Profiling | ✓ |
| [#1213](https://github.com/hw-native-sys/simpler/pull/1213) | l0_swimlane 核内流水线剖析器 | DFX / Profiling | ✓ |
| [#1204](https://github.com/hw-native-sys/simpler/pull/1204) | 将 SPMD 依赖箭头折叠为锚点 | DFX / Profiling | ✓ |
| [#1167](https://github.com/hw-native-sys/simpler/pull/1167) | 改进 task allocator 死锁诊断 | DFX / Profiling | ✓ |
| [#1162](https://github.com/hw-native-sys/simpler/pull/1162) | 减少各 collector 的 profiling 缓冲丢弃 | DFX / Profiling | ✓ |
| [#1169](https://github.com/hw-native-sys/simpler/pull/1169) | 将 a5 collector 发布推迟到 rollback guard 之后 | DFX / Profiling | ✓ |
| [#1123](https://github.com/hw-native-sys/simpler/pull/1123) | 经 arg_index 按 subtask 归属被 dump 的 tensor | DFX / Profiling | ✓ |
| [#1181](https://github.com/hw-native-sys/simpler/pull/1181) | 用位置化 dump + func_id 数组替换 arg_index | DFX / Profiling | ✓ |
| [#1171](https://github.com/hw-native-sys/simpler/pull/1171) | 给 l3_l2_orch_comm 测试加上强制 arg_index | DFX / Profiling | — |
| [#1154](https://github.com/hw-native-sys/simpler/pull/1154) | 在 PTO2_PROFILING 下门控残余 PMU/dep_gen enable() | DFX / Profiling | — |
| [#1225](https://github.com/hw-native-sys/simpler/pull/1225) | 将 Scheduler 摘要日志置于 PTO2_SCHED_PROFILING 之后 | DFX / Profiling | — |
| [#1229](https://github.com/hw-native-sys/simpler/pull/1229) | 在 sim 就绪守卫中纳入 L2-swimlane setter | DFX / Profiling | — |
| [#1246](https://github.com/hw-native-sys/simpler/pull/1246) | 将 a2a3 DFX scene 测试镜像到 a5 | DFX / Profiling | — |
| [#1015](https://github.com/hw-native-sys/simpler/pull/1015) | L3-L2 编排通信 | L3 orchestration | ✓ |
| [#1230](https://github.com/hw-native-sys/simpler/pull/1230) | 在 Worker.close() 中清空 callable 注册表 | Worker / Python | ✓ |
| [#1222](https://github.com/hw-native-sys/simpler/pull/1222) | 在 Worker.close() L2 分支释放 _ChipWorker 句柄 | Worker / Python | ✓ |
| [#1231](https://github.com/hw-native-sys/simpler/pull/1231) | 固定 PTO-ISA 托管检出 | Platform / Build | — |
| [#1233](https://github.com/hw-native-sys/simpler/pull/1233) | 将 pinned pto-isa 升到 83d01313 | Platform / Build | — |
| [#1194](https://github.com/hw-native-sys/simpler/pull/1194) | pto-isa commit 变更时重建 a2a3 host_runtime | Platform / Build | — |
| [#1196](https://github.com/hw-native-sys/simpler/pull/1196) | 将本地 pto-isa 默认设为仓库 pin | Platform / Build | — |
| [#1195](https://github.com/hw-native-sys/simpler/pull/1195) | 在 glibc < 2.34 上为 shm_open 链接 librt | Platform / Build | — |
| [#1218](https://github.com/hw-native-sys/simpler/pull/1218) | 移除 SIMPLER_PTO_ISA_COMMIT 覆盖通道 | Platform / Build | — |
| [#1166](https://github.com/hw-native-sys/simpler/pull/1166) | 为最新 pto-isa 布局更新 SDMA 头文件 | Platform / Build | — |
| [#1158](https://github.com/hw-native-sys/simpler/pull/1158) | SDMA workspace 初始化可见性跟进 | Platform / Build | — |
| [#1211](https://github.com/hw-native-sys/simpler/pull/1211) | 在 CI 中暴露 Resource 阶段子失败 | CI / Tests | — |
| [#1206](https://github.com/hw-native-sys/simpler/pull/1206) | 从 runtime_fatal_codes onboard 中去掉 a5 | CI / Tests | — |
| [#1184](https://github.com/hw-native-sys/simpler/pull/1184) | 将 slash 命令合并进 skills | Docs / Skills | — |
| [#1178](https://github.com/hw-native-sys/simpler/pull/1178) | 新增 multi-repo-qwen-setup skill | Docs / Skills | — |
| [#1163](https://github.com/hw-native-sys/simpler/pull/1163) | 设备日志排障 + DFX-tools skill 文档 | Docs / Skills | — |
| [#1239](https://github.com/hw-native-sys/simpler/pull/1239) | 在 review-pr skill 中加入 PR 体量与 pto-isa pin 检查 | Docs / Skills | — |

共 61 个 PR；19 个 user-visible（#1258 #1230 #1222 #1213 #1204 #1192 #1191
#1183 #1182 #1181 #1177 #1176 #1175 #1169 #1167 #1162 #1127 #1123 #1015）。

## Scheduler & Runtime behavior

### [#1258](https://github.com/hw-native-sys/simpler/pull/1258) Wake L3 scheduler on root ready tasks · `+32/-7, 7f` · ✓

当 orchestrator 发布根就绪任务时，L3 scheduler 现在以事件驱动方式唤醒（就绪队列加入等待谓词），替换了 1 ms 的轮询回退。
qwen3-14B decode 的 L3→L2 中位间隔 1.63 ms → 0.60 ms。

### [#1192](https://github.com/hw-native-sys/simpler/pull/1192) Size scope_tasks_cap from the runtime window · `+106/-10, 6f` · ✓

用 `sum(task_window_sizes)` 而非编译期常量推导 `scope_tasks_cap`，使放大的 `ring_task_window` 不再触发假的
`SCOPE_TASKS_OVERFLOW`。a2a3 + a5。

### [#1191](https://github.com/hw-native-sys/simpler/pull/1191) Scale tensor-data wait timeout by counter frequency · `+34/-6, 4f` · ✓

最后一个原始 cycle 截止（`PTO2_TENSOR_DATA_TIMEOUT_CYCLES`）现改为按时间表达；两个 arch 都在 15 s 回收。
a2a3 从 300 s → 15 s；a5 不变。

### [#1176](https://github.com/hw-native-sys/simpler/pull/1176) Serial orch→sched start gate · `+219/-34, 18f` · ✓

可选的 `PTO2_SERIAL_ORCH_SCHED=1` 让 AICPU scheduler 在分发前等待 `orchestrator_done_`；
`benchmark_rounds.sh --serial-orch-sched` 打印 serial-vs-parallel 差异表。a2a3 + a5，默认不变。

### [#1182](https://github.com/hw-native-sys/simpler/pull/1182) Sub-classify scheduler no-progress timeout · `+1541/-77, 32f` · ✓

Code 100 仍为 100，但现在携带停滞子分类（S1 running / S3 ready-idle / S4 dep-deadlock / S5
orch-starvation）+ host 打印的定位信息。同时修复了一处 a5 teardown segfault，并为每个可达 fatal 码添加端到端覆盖。

### [#1175](https://github.com/hw-native-sys/simpler/pull/1175) Raise timeout defaults, keep CI fast-fail · `+144/-109, 17f` · ✓

抬高本地/onboard 默认超时以免长时负载被过早回收；CI 与 aicore-timeout ST 保留较紧的 env 值用于快速失败。

### [#1127](https://github.com/hw-native-sys/simpler/pull/1127) Runtime timeout env overrides · `+610/-32, 20f` · ✓

host 解析 `PTO2_OP_EXECUTE_TIMEOUT_US` / `PTO2_STREAM_SYNC_TIMEOUT_MS` /
`PTO2_SCHEDULER_TIMEOUT_MS` 并做 onboard 顺序校验；sim 仅采纳 scheduler 预算。

### [#1198](https://github.com/hw-native-sys/simpler/pull/1198) Always-on TRB temporary variable buffer · `+1030/-86, 23f` · —

trb runtime 的内部常开临时变量缓冲；无用户开关、无 API 面。

### [#1199](https://github.com/hw-native-sys/simpler/pull/1199) Reset slot_state at submit · `+36/-32, 4f` · —

将 slot-state 重置移到提交时，去掉每次启动的每槽初始化循环（启动延迟优化，无行为变化）。

### [#1208](https://github.com/hw-native-sys/simpler/pull/1208) Drop 256KB per-boot mailbox memset · `+172/-8, 4f` · —

每次启动跳过 256KB mailbox memset，同时保持 head/tail/seq 单调（启动延迟优化）。

### [#1212](https://github.com/hw-native-sys/simpler/pull/1212) Drop per-run per-core memset in scheduler deinit · `+20/-6, 2f` · —

移除 scheduler deinit 中冗余的每运行每核 memset（每运行优化）。

### [#1245](https://github.com/hw-native-sys/simpler/pull/1245) Remove PTO2LocalReadyBuffer local-first dispatch · `+465/-810, 28f` · —

删除 trb 本地优先分发路径及其缓冲；纯重构。

### [#1217](https://github.com/hw-native-sys/simpler/pull/1217) Remove PTO2_ORCH_TO_SCHED feature · `+64/-418, 25f` · —

移除一个死特性开关及其转换分支；无用户可见开关变化。

## Runtime lifecycle, refactors & arena caching

### [#1210](https://github.com/hw-native-sys/simpler/pull/1210) Rename prepare/run vocabulary to register · `+383/-377, 63f` · —

围绕 `register` 对 callable 生命周期名称按 ABI 层分层改名（`pto_runtime_c_api.h`
符号 + 内部 `*_from_blob` Python 助手）。非对外：被改名的方法只由框架和单测调用，examples
用的是未改动的 `worker.run` / `worker.register` 入口。

### [#1207](https://github.com/hw-native-sys/simpler/pull/1207) Export register_callable from runtime · `+181/-121, 26f` · —

从 runtime 导出 `register_callable`，去掉平台转发与 KernelArgs 杂项；内部 C-API 重构。

### [#1203](https://github.com/hw-native-sys/simpler/pull/1203) Make run consume-only; loading is registration · `+108/-180, 9f` · —

将加载（注册）与 run（仅消费）分离；内部生命周期重构。

### [#1242](https://github.com/hw-native-sys/simpler/pull/1242) Move per-run simpler_run state to its lifecycle · `+512/-274, 32f` · —

将每运行状态迁移到其正确的生命周期归属；内部。

### [#1223](https://github.com/hw-native-sys/simpler/pull/1223) Latch scheduler timeout per-device via InitArgs · `+152/-88, 18f` · —

将 scheduler 超时从每运行布局移入每设备 InitArgs；内部（为 #1127 的每设备覆盖接线做铺垫）。

### [#1228](https://github.com/hw-native-sys/simpler/pull/1228) Move orch_device_id into aicpu_device_config · `+19/-33, 8f` · —

将 `orch_device_id` 移出 `platform_regs`；内部。

### [#1224](https://github.com/hw-native-sys/simpler/pull/1224) Remove dead gm_heap_ptr_ / slot_states_ptr_ · `+0/-30, 8f` · —

删除 trb Runtime 中的死成员；内部。

### [#1219](https://github.com/hw-native-sys/simpler/pull/1219) Split PTO2RuntimeArenaLayout into sizing + offsets · `+138/-92, 12f` · —

将 arena sizing 与 offset 计算分离；内部。

### [#1216](https://github.com/hw-native-sys/simpler/pull/1216) Split trb Runtime into launch desc + host tail · `+609/-638, 45f` · —

将 trb Runtime 重构为设备 launch 描述符 + host-only 尾部；内部。

### [#1215](https://github.com/hw-native-sys/simpler/pull/1215) Split trb bind_callable into lifecycle helpers · `+517/-324, 2f` · —

将 `bind_callable` 拆解为生命周期助手；内部。

### [#1201](https://github.com/hw-native-sys/simpler/pull/1201) Split per-device invariants into one-shot AICPU init · `+483/-180, 25f` · —

将每设备不变量移入一次性 AICPU init 入口；内部。

### [#1227](https://github.com/hw-native-sys/simpler/pull/1227) Move HostApi out of Runtime · `+347/-385, 11f` · —

将 HostApi 作为共享显式参数传递，而非 Runtime 成员；内部。

### [#1240](https://github.com/hw-native-sys/simpler/pull/1240) Remove dead set_function_bin_addr machinery · `+35/-271, 17f` · —

删除未使用的 kernel-tracking 机制；内部。

### [#1244](https://github.com/hw-native-sys/simpler/pull/1244) Remove unused mirror_shm_to_device · `+13/-36, 2f` · —

删除未使用的 BufferPoolManager 方法；内部。

### [#1255](https://github.com/hw-native-sys/simpler/pull/1255) Remove verified dead code in common/python · `+0/-51, 12f` · —

移除零调用者的死代码；内部。

### [#1234](https://github.com/hw-native-sys/simpler/pull/1234) Reuse resident prebuilt runtime arenas · `+473/-38, 20f` · —

跨运行复用常驻预建 arena；内部构建/启动优化。

### [#1193](https://github.com/hw-native-sys/simpler/pull/1193) Cache prebuilt runtime arena images · `+522/-50, 16f` · —

缓存预建 arena 镜像；内部构建/启动优化。

## DFX / Profiling

### [#1177](https://github.com/hw-native-sys/simpler/pull/1177) [STRACE] host/device timing markers · `+1970/-2030, 54f` · ✓

默认开启、可选的 `[STRACE]` 分阶段 host + AICPU-device-phase 计时标记，离线解析；唯一真相来源（旧 device-log
解析器已移除）。破坏性：`run` 不再返回计时对象。见精选文档 §二。

### [#1183](https://github.com/hw-native-sys/simpler/pull/1183) Subdivide graph_build prep into 3 phases · `+633/-290, 15f` · ✓

#1177 的跟进：将 graph_build 预处理拆为 config_validate/arena_wire/sm_reset，加入 RAII 阶段打点、
`SIMPLER_DEVICE_PROFILING` 门控，以及 `--tree`/`--trace-out` 视图。

### [#1213](https://github.com/hw-native-sys/simpler/pull/1213) l0_swimlane intra-core pipeline profiler · `+2181/-0, 3f` · ✓

dump 驱动的工具，从真实 args dump 在 msprof op simulator 下回放单个任务的核内 AICore 流水线。见精选文档 §二。

### [#1204](https://github.com/hw-native-sys/simpler/pull/1204) Collapse SPMD dependency arrows to anchors · `+594/-125, 4f` · ✓

swimlane 的 SPMD 依赖箭头从 N×N 交叉折叠为逐核锚点行并标注 fan 度。

### [#1167](https://github.com/hw-native-sys/simpler/pull/1167) Improve task allocator deadlock diagnostics · `+156/-24, 6f` · ✓

死锁报告现在给出 ring id、真实 used/available 字节以及正确的 `PTO2_RING_HEAP=<bytes>` 提示。a2a3 + a5。

### [#1162](https://github.com/hw-native-sys/simpler/pull/1162) Reduce profiling buffer drops across collectors · `+1946/-957, 29f` · ✓

分片 drain/refill + 分片本地设备缓冲池，使压力下 paged_attention 的 PERF 丢弃减少约 91%。a2a3 + a5。

### [#1169](https://github.com/hw-native-sys/simpler/pull/1169) Defer a5 collector publish past rollback guard · `+66/-39, 3f` · ✓

仅在 `guard.commit()` 之后才发布 a5 collector 的设备缓冲成员与 init 门，堵住 init 失败回退时的
double-free/UAF。仅 a5（a2a3 不使用 rollback guard）。

### [#1123](https://github.com/hw-native-sys/simpler/pull/1123) Attribute dumped tensors per-subtask (arg_index) · `+604/-134, 98f` · ✓

最初的修复：让每个 incore 声明强制 `arg_index` 数组 + args_dump.json 逐记录 `func_id`。**同一周内被 #1181 取代**
——见合并后的精选 §一。它引入的 `arg_index` 要求在窗口结束时已不复存在。

### [#1181](https://github.com/hw-native-sys/simpler/pull/1181) Replace arg_index with positional dump + func_id array · `+325/-525, 100f` · ✓

取代 #1123（及 #1171 回填）：完全移除 `arg_index` 参数/字段，按位置将 `signature[i]` 映射到 payload 第 `i` 槽，并把
dump 的标量 `func_id` 变为 `func_ids` 数组。这是窗口结束时对 incore 编写者与 args_dump.json 消费者的最终模型；见合并后的精选 §一。

### [#1171](https://github.com/hw-native-sys/simpler/pull/1171) Add mandatory arg_index to l3_l2_orch_comm test · `+2/-2, 2f` · —

仅测试的跟进，为一个 callable 补上现已强制的 `arg_index`。

### [#1154](https://github.com/hw-native-sys/simpler/pull/1154) Gate residual PMU/dep_gen enable() under PTO2_PROFILING · `+172/-13, 10f` · —

将两个残余的 profiling `enable()` 谓词从热路径折入已有的 `PTO2_PROFILING` 宏；默认构建行为不变，量级未测。a2a3 + a5。

### [#1225](https://github.com/hw-native-sys/simpler/pull/1225) Gate Scheduler summary log behind PTO2_SCHED_PROFILING · `+70/-82, 4f` · —

将 scheduler 摘要日志移到已有的 profiling 宏之后；仅诊断门控。

### [#1229](https://github.com/hw-native-sys/simpler/pull/1229) Include L2-swimlane setters in sim readiness guard · `+5/-2, 2f` · —

将 L2-swimlane setter 纳入 sim DeviceRunner 就绪守卫；sim fixture 正确性。

### [#1246](https://github.com/hw-native-sys/simpler/pull/1246) Mirror a2a3 DFX scene tests to a5 · `+1195/-6, 10f` · —

将 a2a3 DFX scene 测试移植到 a5；仅测试覆盖。

## L3 orchestration

### [#1015](https://github.com/hw-native-sys/simpler/pull/1015) L3-L2 orchestration communication · `+5235/-139, 47f` · ✓

新的共享内存 L3↔L2 运行中控制路径（payload_write/read、notify/test/wait）+ Python API + a2a3 流式示例。
a5 onboard 尚未启用。见精选文档 §二。

## Worker / Python lifecycle

### [#1230](https://github.com/hw-native-sys/simpler/pull/1230) Clear callable registries in Worker.close() · `+29/-0, 2f` · ✓

在 `Worker.close()` 中清空 `_callable_registry` / `_identity_registry` / `_live_handles`，
使已关闭的 Worker 不再保留任何 nanobind callable 句柄。

### [#1222](https://github.com/hw-native-sys/simpler/pull/1222) Release _ChipWorker handle in Worker.close() L2 branch · `+1/-0, 1f` · ✓

在 L2 close 分支中丢弃 `self._chip_worker`（#1230 的前置）。

## Platform / Build

### [#1231](https://github.com/hw-native-sys/simpler/pull/1231) Pin PTO-ISA managed checkout · `+692/-1038, 56f` · —

固定托管的 PTO-ISA 检出；构建基础设施。

### [#1233](https://github.com/hw-native-sys/simpler/pull/1233) Bump pinned pto-isa to 83d01313 · `+1/-1, 1f` · —

CI pin 升级。

### [#1194](https://github.com/hw-native-sys/simpler/pull/1194) Rebuild a2a3 host_runtime on pto-isa change · `+225/-18, 4f` · —

当 pto-isa commit 变更时触发 onboard a2a3 host_runtime 重建；构建正确性。

### [#1196](https://github.com/hw-native-sys/simpler/pull/1196) Default local pto-isa to repository pin · `+392/-47, 7f` · —

将托管 pto-isa 检出默认设为仓库 pin；构建基础设施。

### [#1195](https://github.com/hw-native-sys/simpler/pull/1195) Link librt for shm_open on glibc < 2.34 · `+11/-0, 2f` · —

链接 `librt` 以便在较老 glibc 上解析 `shm_open`；构建修复。

### [#1218](https://github.com/hw-native-sys/simpler/pull/1218) Drop SIMPLER_PTO_ISA_COMMIT override channels · `+45/-91, 6f` · —

移除构建期 pto-isa commit 覆盖通道；构建基础设施清理。

### [#1166](https://github.com/hw-native-sys/simpler/pull/1166) Update SDMA includes for latest pto-isa layout · `+4/-4, 4f` · —

跟进最新 pto-isa 头文件布局用于 SDMA；a2a3 构建修复。

### [#1158](https://github.com/hw-native-sys/simpler/pull/1158) Follow-up visibility for SDMA workspace init · `+120/-78, 6f` · —

a2a3 SDMA workspace 初始化可见性跟进；保持 SDMA 启用。

## CI / Tests

### [#1211](https://github.com/hw-native-sys/simpler/pull/1211) Surface Resource phase child failures · `+153/-2, 3f` · —

让 CI 暴露 Resource 阶段的子失败，而非将其吞掉。

### [#1206](https://github.com/hw-native-sys/simpler/pull/1206) Drop a5 from runtime_fatal_codes onboard · `+1/-1, 1f` · —

从一条 onboard fatal-codes ST leg 中移除 a5；CI 覆盖微调。

## Docs / Skills

### [#1184](https://github.com/hw-native-sys/simpler/pull/1184) Merge slash commands into skills · `+358/-132, 21f` · —

将仓库 slash 命令整合进 skills 框架。

### [#1178](https://github.com/hw-native-sys/simpler/pull/1178) Add multi-repo-qwen-setup skill · `+392/-57, 2f` · —

新增 qwen3 跨仓库设置 skill，并重组 multi-repo-setup。

### [#1163](https://github.com/hw-native-sys/simpler/pull/1163) Device-log triage + DFX-tools skill docs · `+156/-0, 4f` · —

新增 onboard 设备日志排障、一个 DFX-tools skill，以及一处重建陷阱说明。

### [#1239](https://github.com/hw-native-sys/simpler/pull/1239) PR sizing + pto-isa pin check in review-pr skill · `+198/-0, 1f` · —

在 review-pr skill 中加入 PR 体量拆分与 pto-isa pin 检查。
