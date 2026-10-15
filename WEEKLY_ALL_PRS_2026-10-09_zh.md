# simpler —— 全部合入 PR（2026-10-09 ~ 2026-10-15）

窗口内合入的所有 PR 完整清单（内部与面向用户）。
User-visible ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-10-09.md` 中。
Size = `+added/-deleted, N files`。

快照截至北京时间 2026-10-15 19:25，main 为 `cc6c4d51f`。

## 总览

| PR# | Title | Category | User-visible |
| --- | ----- | -------- | :----------: |
| [#2576](https://github.com/hw-native-sys/simpler/pull/2576) | Fix: run AICore CANN examples on A5 | CANN 工具 | ✓ |
| [#2575](https://github.com/hw-native-sys/simpler/pull/2575) | CI: skip scene tests for repo-local tools | 打包、构建与 CI | — |
| [#2566](https://github.com/hw-native-sys/simpler/pull/2566) | Update: reduce repeated work in HBG host binding | Graph 编排 | ✓ |
| [#2589](https://github.com/hw-native-sys/simpler/pull/2589) | Refactor: use the native chip worker for direct L2 execution | 原生调用方上下文集成 | — |
| [#2579](https://github.com/hw-native-sys/simpler/pull/2579) | Refactor: separate host_build_graph's host surface from its device state | Graph 编排 | — |
| [#2587](https://github.com/hw-native-sys/simpler/pull/2587) | Fix: bind device Buffer sources to native environment identity | 原生调用方上下文集成 | ✓ |
| [#2586](https://github.com/hw-native-sys/simpler/pull/2586) | CI: bump pinned pto-isa to cbca1e9b | 打包、构建与 CI | — |
| [#2584](https://github.com/hw-native-sys/simpler/pull/2584) | Fix: validate chip context at the operation lease boundary | 原生调用方上下文集成 | ✓ |
| [#2571](https://github.com/hw-native-sys/simpler/pull/2571) | Add: grant run resources per context and split transport from runs | 流水线与完成结果 | ✓ |
| [#2540](https://github.com/hw-native-sys/simpler/pull/2540) | Refactor: use graph_key throughout HBG graph definitions | Graph 编排 | — |
| [#2582](https://github.com/hw-native-sys/simpler/pull/2582) | Fix: validate chip context before publishing caller state | 原生调用方上下文集成 | ✓ |
| [#2581](https://github.com/hw-native-sys/simpler/pull/2581) | Fix: preserve run state on native execution context refusal | 流水线与完成结果 | ✓ |
| [#2577](https://github.com/hw-native-sys/simpler/pull/2577) | Fix: preserve run publication order before successor staging | 流水线与完成结果 | ✓ |
| [#2580](https://github.com/hw-native-sys/simpler/pull/2580) | Fix: preserve L2 run handles after execution context refusal | 流水线与完成结果 | ✓ |
| [#2578](https://github.com/hw-native-sys/simpler/pull/2578) | Add: initialize chip workers on a borrowed RTS context | 原生调用方上下文集成 | — |
| [#2572](https://github.com/hw-native-sys/simpler/pull/2572) | Add: enqueue caller-stream work through the chip run lane | 原生调用方上下文集成 | — |
| [#2568](https://github.com/hw-native-sys/simpler/pull/2568) | Add: qualify continuous Qwen DEVICE feedback | Qwen 示例 | ✓ |
| [#2567](https://github.com/hw-native-sys/simpler/pull/2567) | Add: order native eager runs on a caller stream | 原生调用方上下文集成 | — |
| [#2558](https://github.com/hw-native-sys/simpler/pull/2558) | Fix: use real time for startup-deadline process tests | 测试与文档 | — |
| [#2543](https://github.com/hw-native-sys/simpler/pull/2543) | Fix: widen packed-output totals from int32 to uint64 | Callable 与输出容量 | ✓ |
| [#2564](https://github.com/hw-native-sys/simpler/pull/2564) | Fix: accept current chip swimlane records in critical path | 诊断与采集 | ✓ |
| [#2562](https://github.com/hw-native-sys/simpler/pull/2562) | Fix: run every test the dispatcher selects | 打包、构建与 CI | — |
| [#2563](https://github.com/hw-native-sys/simpler/pull/2563) | Add: name the submission each retained swimlane artifact belongs to | 诊断与采集 | ✓ |
| [#2561](https://github.com/hw-native-sys/simpler/pull/2561) | Fix: honor cleanup-time poison before retiring run resources | 流水线与完成结果 | — |
| [#2560](https://github.com/hw-native-sys/simpler/pull/2560) | Add: let a successor reach the device on A2/A3 tensormap_and_ringbuffer | 流水线与完成结果 | ✓ |
| [#2546](https://github.com/hw-native-sys/simpler/pull/2546) | Refactor: separate a Graph's fixed values from its boundary | Graph 编排 | ✓ |
| [#2541](https://github.com/hw-native-sys/simpler/pull/2541) | Add: stamp packaged simpler with its Git revision | 打包、构建与 CI | ✓ |
| [#2557](https://github.com/hw-native-sys/simpler/pull/2557) | Refactor: bind execution streams to each native run | 原生调用方上下文集成 | — |
| [#2511](https://github.com/hw-native-sys/simpler/pull/2511) | Add: qualify Qwen clone requests with joined enqueue | Qwen 示例 | ✓ |
| [#2536](https://github.com/hw-native-sys/simpler/pull/2536) | Support: correlate AICore faults with callable and dispatch records | 诊断与采集 | ✓ |
| [#2534](https://github.com/hw-native-sys/simpler/pull/2534) | Add: let a granted swimlane collector hold three runs at once | 诊断与采集 | ✓ |
| [#2531](https://github.com/hw-native-sys/simpler/pull/2531) | Add: let a third run hold A5 host_build_graph resources | 流水线与完成结果 | ✓ |
| [#2537](https://github.com/hw-native-sys/simpler/pull/2537) | Fix: read invalid-input diagnostics from the active host log sink | 测试与文档 | — |
| [#2555](https://github.com/hw-native-sys/simpler/pull/2555) | Reduce scene-test cold compilation overhead | 打包、构建与 CI | — |
| [#2554](https://github.com/hw-native-sys/simpler/pull/2554) | Fix: make worker-chip payload rejection test deterministic | 测试与文档 | — |
| [#2551](https://github.com/hw-native-sys/simpler/pull/2551) | Refactor: centralize chip callable capacity | Callable 与输出容量 | ✓ |
| [#2550](https://github.com/hw-native-sys/simpler/pull/2550) | Fix: stabilize close-time dump ownership assertions | 测试与文档 | — |
| [#2424](https://github.com/hw-native-sys/simpler/pull/2424) | Add async-wait snapshots to scheduler timeout diagnostics | 诊断与采集 | ✓ |
| [#2544](https://github.com/hw-native-sys/simpler/pull/2544) | Fix: raise chip callable child capacity to 2048 | Callable 与输出容量 | ✓ |
| [#2529](https://github.com/hw-native-sys/simpler/pull/2529) | Refactor: simplify HBG Graph execution to three phases | Graph 编排 | — |
| [#2542](https://github.com/hw-native-sys/simpler/pull/2542) | Fix: pin docs pymdown-extensions to 12.1 | 打包、构建与 CI | — |
| [#2513](https://github.com/hw-native-sys/simpler/pull/2513) | CI: bump pinned pto-isa to 418de18d | 打包、构建与 CI | — |
| [#2539](https://github.com/hw-native-sys/simpler/pull/2539) | Fix: use logical device IDs for A5 VMM access | 设备拓扑与回收 | ✓ |
| [#2535](https://github.com/hw-native-sys/simpler/pull/2535) | Fix: harden A5 topology driver discovery and fallback | 设备拓扑与回收 | ✓ |
| [#2532](https://github.com/hw-native-sys/simpler/pull/2532) | Fix: preserve completed run outcomes when the chip lane fails | 流水线与完成结果 | ✓ |
| [#2528](https://github.com/hw-native-sys/simpler/pull/2528) | Update: describe current TMR platform differences | 测试与文档 | — |
| [#2516](https://github.com/hw-native-sys/simpler/pull/2516) | Fix: derive HAL and DSMI calls from driver declarations | 设备拓扑与回收 | — |
| [#2506](https://github.com/hw-native-sys/simpler/pull/2506) | Fix: retain A2/A3 retirement requests during initialization | 设备拓扑与回收 | ✓ |
| [#2518](https://github.com/hw-native-sys/simpler/pull/2518) | Refactor: give the Graph submit path its own translation unit | Graph 编排 | — |
| [#2521](https://github.com/hw-native-sys/simpler/pull/2521) | CI: skip A5 visible-device comm-domain test | 打包、构建与 CI | — |
| [#2388](https://github.com/hw-native-sys/simpler/pull/2388) | Fix: align A5 AICore retirement with A2A3 | 设备拓扑与回收 | ✓ |
| [#2503](https://github.com/hw-native-sys/simpler/pull/2503) | Fix: clarify tensor release ownership paths | 测试与文档 | — |
| [#2515](https://github.com/hw-native-sys/simpler/pull/2515) | Refactor: give the Graph module its own files | Graph 编排 | — |
| [#2510](https://github.com/hw-native-sys/simpler/pull/2510) | Fix: validate borrowed RTS context at shared lifecycle boundaries | 原生调用方上下文集成 | — |
| [#2514](https://github.com/hw-native-sys/simpler/pull/2514) | Add: let two swimlane runs at one level share the device queue | 诊断与采集 | ✓ |
| [#2509](https://github.com/hw-native-sys/simpler/pull/2509) | Fix: synchronize scope-stats test publication before slot reuse | 测试与文档 | — |

共 56 个 PR；其中 29 个用户可见（#2388 #2424 #2506 #2511 #2514 #2531 #2532 #2534 #2535 #2536 #2539 #2541 #2543 #2544 #2546 #2551 #2560 #2563 #2564 #2566 #2568 #2571 #2576 #2577 #2580 #2581 #2582 #2584 #2587）。合并为 21 条精选条目：1 条接口变更、10 项新特性和 10 行问题修复。

## Graph 编排

### [#2566](https://github.com/hw-native-sys/simpler/pull/2566) Update: reduce repeated work in HBG host binding · `+799/-107, 31f` · ✓

两种架构的 HBG 按资源槽保留 TensorMap 和 fan-in 数组，每次绑定的执行状态仍独立；减少输出布局初始化和就绪队列重复统计。host 存储保留至关闭。PR 中的性能数字来自较早候选版本，不代表重新基于 main 后的测量。

### [#2579](https://github.com/hw-native-sys/simpler/pull/2579) Refactor: separate host_build_graph's host surface from its device state · `+669/-1600, 78f` · —

合并两种架构的 HBG 编排 API 副本，按 host/device 归属整理头文件，将 host 专用 OrchContext 与上传设备的 RuntimeContext 分离，并支持显式编排 source_files。公共 rt_* 入口名称不变；运行时与编排二进制需一起构建。

### [#2540](https://github.com/hw-native-sys/simpler/pull/2540) Refactor: use graph_key throughout HBG graph definitions · `+137/-155, 24f` · —

HBG Definition 的录制、复用、上传与格式检查统一使用 graph_key。每次编排已有独立缓存，因此删除冗余的 callable 地址混入；保留格式一致性检查，并覆盖两种架构的零值和 UINT64_MAX 键。

### [#2546](https://github.com/hw-native-sys/simpler/pull/2546) Refactor: separate a Graph's fixed values from its boundary · `+2161/-995, 40f` · ✓

将每次刷新值的 Graph 边界参数与固定的有类型 Config 分离，移除静态标量声明，并以致命提交错误替代静默的普通任务回退。适用于两种架构的 HBG。

### [#2529](https://github.com/hw-native-sys/simpler/pull/2529) Refactor: simplify HBG Graph execution to three phases · `+375/-224, 14f` · —

将 HBG 执行状态简化为 SUBMITTED、MATERIALIZED 和 COMPLETED，同时保留外部就绪检查与根任务增量发布。新增两种架构在物化切片之间完成任务的测试覆盖。

### [#2518](https://github.com/hw-native-sys/simpler/pull/2518) Refactor: give the Graph submit path its own translation unit · `+1606/-1326, 13f` · —

将 Graph 提交与编排 profiling 从普通 HBG 提交的编译单元移出。保持现有签名和行为，为共享辅助设施明确归属。

### [#2515](https://github.com/hw-native-sys/simpler/pull/2515) Refactor: give the Graph module its own files · `+1874/-1321, 11f` · —

将 Graph 边界匹配、录制和主机状态拆分至独立文件。直接测试别名分区匹配，合并张量/标量匹配元数据，用户契约不变。

## 流水线与完成结果

### [#2571](https://github.com/hw-native-sys/simpler/pull/2571) Add: grant run resources per context and split transport from runs · `+11211/-2242, 88f` · ✓

将固定最多三套的 ABI 限制改为按 context 授予 run 资源配额，逐 run 存储按配额创建。请求参数帧复制后即可复用，run 状态另存至结束。公共更大请求仍限 L3 根 Worker，默认两套；仿真没有因此获得提前入队能力。

### [#2581](https://github.com/hw-native-sys/simpler/pull/2581) Fix: preserve run state on native execution context refusal · `+117/-43, 11f` · ✓

导出 ExecutionContextRefused 作为 Python RuntimeError 子类，并在原生完成路径保留这一分类。RunHandle 无需单独的 Python 校验回调即可保留可重试状态；普通执行错误仍是终态。

### [#2577](https://github.com/hw-native-sys/simpler/pull/2577) Fix: preserve run publication order before successor staging · `+207/-14, 6f` · ✓

先发布活跃 run，再暂存 FIFO 后继；若前驱在同一端点仍有未发布工作，则延后该端点的暂存。修复流水线提交停滞，也覆盖被依赖阻塞的任务和任务组。

### [#2580](https://github.com/hw-native-sys/simpler/pull/2580) Fix: preserve L2 run handles after execution context refusal · `+141/-6, 8f` · ✓

在 RunHandle 的终态错误处理之前加入直接 L2 上下文预检，使被拒绝的 wait 可重试，且不会释放参数或 Buffer 使用引用。后续 #2581 将该错误分类移入原生 wait。

### [#2561](https://github.com/hw-native-sys/simpler/pull/2561) Fix: honor cleanup-time poison before retiring run resources · `+95/-9, 2f` · —

A2/A3 在有界的已排队 wait 消解后检查 poison 状态，与 A5 对齐。清理无法证明流已消费等待时，隔离槽并保留 fence 引用，避免尝试普通回收。

### [#2560](https://github.com/hw-native-sys/simpler/pull/2560) Add: let a successor reach the device on A2/A3 tensormap_and_ringbuffer · `+2316/-142, 13f` · ✓

为 A2/A3 真机 TMR 启用已有提前入队机制，launch_depth=2 时由已有设备依赖保持算子串行。沿用已有逐 run 终态记录，删除共享错误状态头回退，补接仿真已有结果区，并增加重叠提交与生命周期测试。

### [#2531](https://github.com/hw-native-sys/simpler/pull/2531) Add: let a third run hold A5 host_build_graph resources · `+1262/-18, 6f` · ✓

Python 配置检查将 A5 纳入支持三套资源的范围，同时将 A5 真机 HBG program 容量声明提高到三套。默认资源请求与 kernel 模式容量仍为二；已有 launch_depth 独立配置，仅申请三套资源时仍默认为一。

### [#2532](https://github.com/hw-native-sys/simpler/pull/2532) Fix: preserve completed run outcomes when the chip lane fails · `+193/-34, 5f` · ✓

后继失败触发 lane 清理时，发布每个已完成原生 run 自己的结果。子进程正常或异常退出后，保留身份匹配的终态 mailbox 结果；未完成帧仍报告失败。

## 原生调用方上下文集成

### [#2589](https://github.com/hw-native-sys/simpler/pull/2589) Refactor: use the native chip worker for direct L2 execution · `+419/-223, 23f` · —

直接 L2 Worker 改为直接持有原生 chip 绑定，callable 注册、参数导入和清理仍由 Worker 管理。与兼容包装器共享初始化转发；fork 的 chip 子进程继续使用包装器。公共执行语义不变。

### [#2587](https://github.com/hw-native-sys/simpler/pull/2587) Fix: bind device Buffer sources to native environment identity · `+267/-16, 9f` · ✓

将 DEVICE Buffer 来源绑定到原生进程、实例、context 代次、设备及所有权信息。即使 Python Worker 仍为 READY，包装和绑定也会拒绝已换代或失效的原生环境；清理失败时保留身份供重试。传输格式和公共初始化接口不变。

### [#2584](https://github.com/hw-native-sys/simpler/pull/2584) Fix: validate chip context at the operation lease boundary · `+211/-15, 7f` · ✓

将直接 L2 上下文校验移到共享操作入口，在生命周期锁外、API 执行前进行，覆盖内存/拷贝及未来采用该入口的 API。原生内存操作、设备内存查询和诊断 flush 也在进入后端前校验；纯 device_location 描述查询不要求当前 RTS 上下文。

### [#2582](https://github.com/hw-native-sys/simpler/pull/2582) Fix: validate chip context before publishing caller state · `+287/-12, 10f` · ✓

直接 L2 在发布提交的来源引用、修改 callable 注册表或认领关闭状态前检查原生上下文。上下文拒绝时保留此前生命周期与句柄，便于恢复后重试；原生与兼容注册路径也在修改状态前校验。

### [#2578](https://github.com/hw-native-sys/simpler/pull/2578) Add: initialize chip workers on a borrowed RTS context · `+550/-222, 16f` · —

为 ChipWorker::init 及内部 _ChipWorker 绑定新增 borrowed_context_generation，使用调用方已设为当前的 RTS 上下文。补充上下文校验、回滚/关闭重试和保守析构处理；公共 Worker 初始化仍自行拥有设备。

### [#2572](https://github.com/hw-native-sys/simpler/pull/2572) Add: enqueue caller-stream work through the chip run lane · `+383/-24, 12f` · —

通过内部直接 chip-run lane 传递可选调用方流，并保证成功返回前 run 已入队。接纳前校验，根据条件联合启动或等待前驱清理；公共 Worker.submit 尚未暴露此参数。

### [#2567](https://github.com/hw-native-sys/simpler/pull/2567) Add: order native eager runs on a caller stream · `+1032/-49, 16f` · —

将原生 eager 执行流与调用方流上的工作排序，并保留完成事件引用，直到调用方消费退出等待。拒绝 capture 并校验借用绑定；公共 kernel 启动仍不支持。

### [#2557](https://github.com/hw-native-sys/simpler/pull/2557) Refactor: bind execution streams to each native run · `+310/-116, 11f` · —

在各 PreparedExecution 中保存实际执行流，并用于原生发布、启动与完成全流程。借用上下文恢复仅标记 poison，不排空调用方整个设备；该变更仍属于原生后端集成。

### [#2510](https://github.com/hw-native-sys/simpler/pull/2510) Fix: validate borrowed RTS context at shared lifecycle boundaries · `+288/-78, 14f` · —

保留借用资源所属的 RTS 上下文身份，在不同当前上下文中执行生命周期操作时于资源变更前拒绝。两种真机架构均在清理重试期间保留该身份。

## Callable 与输出容量

### [#2543](https://github.com/hw-native-sys/simpler/pull/2543) Fix: widen packed-output totals from int32 to uint64 · `+168/-13, 13f` · ✓

普通打包输出总量及分配请求大小改用 uint64_t，避免达到或超过 2 GiB 时回绕并造成分配区间重叠。录制 Graph 的自有输出总量仍受 INT32_MAX 校验约束；普通提交测试覆盖 2 GiB 和 5 GiB。

### [#2551](https://github.com/hw-native-sys/simpler/pull/2551) Refactor: centralize chip callable capacity · `+94/-95, 27f` · ✓

将已扩大的容量集中定义于共享头文件，并统一构造器与校验器的来源。新增只读 Python 属性 ChipCallable.MAX_CHILDREN，维持 2048 个 kernel 的行为。

### [#2544](https://github.com/hw-native-sys/simpler/pull/2544) Fix: raise chip callable child capacity to 2048 · `+84/-29, 18f` · ✓

将两种架构、两种运行时的 chip callable kernel 与函数表容量由 1024 扩为 2048。扩大 callable 传输布局，并测试边界校验、溢出及旧容量之外的非法元数据。

## 诊断与采集

### [#2564](https://github.com/hw-native-sys/simpler/pull/2564) Fix: accept current chip swimlane records in critical path · `+271/-33, 3f` · ✓

critical_path 支持当前七列记录，并按 run_epoch 分离任务跨度和关键路径。兼容旧输入，拒绝混合身份或缺失匹配轨迹条目的输入。

### [#2563](https://github.com/hw-native-sys/simpler/pull/2563) Add: name the submission each retained swimlane artifact belongs to · `+1884/-192, 32f` · ✓

修复后续 run 的保留型泳道文件仍写入第一次 run 输出目录的问题。各 run 改为保存到自己指定的目录并携带对应提交身份，转换和后处理工具支持发现这些文件，并分别选择 fixed/retained 采集。

### [#2536](https://github.com/hw-native-sys/simpler/pull/2536) Support: correlate AICore faults with callable and dispatch records · `+361/-11, 11f` · ✓

host 日志新增上传 kernel 的设备代码地址范围、func_id 和指纹，以及完成检查失败时的 L2 执行/callable 信息。run_epoch 标识一次 ChipCallable 执行，与上层 Worker run_id 独立。HBG device 日志补充调度超时退出时正在执行、等待执行的 kernel 入口地址和核编号，需开发者与 CANN 故障日志对照。

### [#2534](https://github.com/hw-native-sys/simpler/pull/2534) Add: let a granted swimlane collector hold three runs at once · `+626/-46, 12f` · ✓

共享泳道采集器可按协商后的 Worker 容量获得三个 run 的配额，在受支持的 A2/A3 真机 HBG 路径上实现深度三采集。其他采集器族维持原有容量和预算。

### [#2424](https://github.com/hw-native-sys/simpler/pull/2424) Add async-wait snapshots to scheduler timeout diagnostics · `+885/-345, 20f` · ✓

补充 TMR 调度超时、等待张量数据超时等失败退出路径的详细日志，包括未满足的异步条件和张量等待的任务/消费者信息。周期日志从按空转次数触发改为连续无进展达到超时一半时打印一次本地 INFO 状态，两种架构的最终详细状态以 WARN 输出。

### [#2514](https://github.com/hw-native-sys/simpler/pull/2514) Add: let two swimlane runs at one level share the device queue · `+3089/-199, 36f` · ✓

A2/A3 真机 HBG 开启保留采集、使用相同泳道级别 1 或 2 时，支持两个 run 提前入队。沿用已有逐 run 记录保留机制，将计数器清零从 host 移到设备执行初始化，在开始采集时保存本次执行的元数据，并报告无法归属的采集损失。

## 设备拓扑与回收

### [#2539](https://github.com/hw-native-sys/simpler/pull/2539) Fix: use logical device IDs for A5 VMM access · `+8/-13, 3f` · ✓

A5 的 IPC/VMM 访问描述符及对端映射使用 ACL 逻辑设备 ID，修复 ASCEND_RT_VISIBLE_DEVICES 下的 107001。恢复 A5 可见设备通信域回归用例；A2/A3 保持兼容性转换。

### [#2535](https://github.com/hw-native-sys/simpler/pull/2535) Fix: harden A5 topology driver discovery and fallback · `+172/-56, 13f` · ✓

A5 拓扑探测与独立查询工具共享驱动根目录发现，并加强 DSMI 头文件/结构校验。超出容量的驱动拓扑视为不可用，从而仍能进入 JSON 和 occupancy 回退。

### [#2516](https://github.com/hw-native-sys/simpler/pull/2516) Fix: derive HAL and DSMI calls from driver declarations · `+1519/-1185, 15f` · —

从选中的驱动声明推导 HAL/DSMI 调用签名与 A5 拓扑结构，同时兼容旧头文件。拆分探测与亲和性组装，并与独立查询工具共享契约。

### [#2506](https://github.com/hw-native-sys/simpler/pull/2506) Fix: retain A2/A3 retirement requests during initialization · `+720/-51, 8f` · ✓

A2/A3 保留提前到达的 EXIT 请求，待所有权和 payload 初始化完成后交付，并在紧急回收前发布已打开窗口。覆盖 TMR 的两种启动布局与 HBG，对齐 A5 的回收边界。

### [#2388](https://github.com/hw-native-sys/simpler/pull/2388) Fix: align A5 AICore retirement with A2A3 · `+1986/-280, 33f` · ✓

A5 核回收对齐分组 EXIT/ACK 与先关闭再返回的顺序，也处理 TMR 在 READY 前待交付的回收请求。扩展启动/失败测试并更新架构对比文档；不声称性能无变化。

## Qwen 示例

### [#2568](https://github.com/hw-native-sys/simpler/pull/2568) Add: qualify continuous Qwen DEVICE feedback · `+1206/-39, 7f` · ✓

新增 device_feedback_worker_submit.py，将本轮 DEVICE 采样 token 输出直接作为下一轮 decode 输入。先提交两轮，随后按提交顺序，每完成一轮就补交下一轮，直到全部轮次完成；最多保持两个 run 在途。检查 token、logits、KV、缓冲复用与提前入队证据。

### [#2511](https://github.com/hw-native-sys/simpler/pull/2511) Add: qualify Qwen clone requests with joined enqueue · `+762/-20, 6f` · ✓

新增 clone_worker_submit.py，以 launch_depth=2 通过 Worker.submit 交错提交两份独立 A3 HBG 请求状态。共享模型权重、隔离请求缓冲，检查 token、logits、KV，并逐对验证实际提前入队。

## 打包、构建与 CI

### [#2575](https://github.com/hw-native-sys/simpler/pull/2575) CI: skip scene tests for repo-local tools · `+3/-3, 1f` · —

场景测试筛选将仅涉及仓库 tools 的修改与仅单测修改同样处理，不再调度场景测试；单测筛选仍覆盖这些工具修改。

### [#2586](https://github.com/hw-native-sys/simpler/pull/2586) CI: bump pinned pto-isa to cbca1e9b · `+1/-1, 1f` · —

将 pto-isa 固定版本从 418de18d 更新为 cbca1e9b。该 PR 没有修改 simpler API 或运行时实现。

### [#2562](https://github.com/hw-native-sys/simpler/pull/2562) Fix: run every test the dispatcher selects · `+372/-40, 5f` · —

资源分发器接纳与运行时无关的设备测试，并执行资源阶段与场景阶段未认领的已选测试。加入内部子进程模式标记，保留 pytest 停止/失败语义，修复静默丢失测试覆盖的问题。

### [#2541](https://github.com/hw-native-sys/simpler/pull/2541) Add: stamp packaged simpler with its Git revision · `+293/-2, 6f` · ✓

为基于 Git 构建的 wheel 安装 simpler.pin，记录 Git 版本和源码干净状态；无 Git 证据时省略。排除生成缓存/数据库，并仅将 DeepSeek A2/A3 CI 作业预算提高至 40 分钟。

### [#2555](https://github.com/hw-native-sys/simpler/pull/2555) Reduce scene-test cold compilation overhead · `+96/-44, 6f` · —

按 ASCEND_HOME_PATH 缓存 CANN 头文件发现，按产物键缓存源码路径编码，编译输入不变。提高指定 CI 预热步骤的编译并发数；编译器逻辑指纹变化后，旧产物会首次失配一次。

### [#2542](https://github.com/hw-native-sys/simpler/pull/2542) Fix: pin docs pymdown-extensions to 12.1 · `+2/-0, 1f` · —

将 pymdown-extensions 固定为 12.1，保持文档工具链与 Python 3.10、mkdocstrings 1.0.6 兼容。

### [#2513](https://github.com/hw-native-sys/simpler/pull/2513) CI: bump pinned pto-isa to 418de18d · `+1/-1, 1f` · —

将 pto_isa.pin 更新至 418de18d，使构建和 CI 使用选定的 PTO-ISA 版本。

### [#2521](https://github.com/hw-native-sys/simpler/pull/2521) CI: skip A5 visible-device comm-domain test · `+12/-8, 1f` · —

等待 ACL 设备 ID 修复期间，暂时取消选择 A5 可见设备通信域用例。同一窗口内的后续 #2539 恢复该覆盖。

## 测试与文档

### [#2558](https://github.com/hw-native-sys/simpler/pull/2558) Fix: use real time for startup-deadline process tests · `+11/-17, 1f` · —

真实 fork 子进程的启动截止时间测试改用真实单调时钟，避免模拟时钟推进过早耗尽进程清理期限。

### [#2537](https://github.com/hw-native-sys/simpler/pull/2537) Fix: read invalid-input diagnostics from the active host log sink · `+9/-31, 1f` · —

从活跃主机日志 sink 读取非法输入诊断，不再假定 stderr 捕获有效；原生生命周期测试重定向日志后，仍保留错误标记与丢失记录断言。

### [#2554](https://github.com/hw-native-sys/simpler/pull/2554) Fix: make worker-chip payload rejection test deterministic · `+1/-1, 1f` · —

payload 拒绝测试直接删除失效分配的注册信息，不再偏移其地址，避免意外落入其他已注册分配。

### [#2550](https://github.com/hw-native-sys/simpler/pull/2550) Fix: stabilize close-time dump ownership assertions · `+4/-0, 1f` · —

接纳 run 前暂停保留型 args-dump writer，使关闭时所有权断言不与 epoch 释放竞争；随后恢复 writer，检查 manifest 和 payload。

### [#2528](https://github.com/hw-native-sys/simpler/pull/2528) Update: describe current TMR platform differences · `+339/-471, 1f` · —

根据当前源码归属、内存可见性、拓扑、回收和联合启动契约更新 TMR 的 A2/A3 与 A5 对比。此 PR 仅更新文档。

### [#2503](https://github.com/hw-native-sys/simpler/pull/2503) Fix: clarify tensor release ownership paths · `+52/-2, 4f` · —

说明现有张量释放所有权：保留的主机 BufferNoop 切片与调用方自有设备张量。补充 HOST/DEVICE Worker 边界和两种运行时 lease 路径测试，行为不变。

### [#2509](https://github.com/hw-native-sys/simpler/pull/2509) Fix: synchronize scope-stats test publication before slot reuse · `+11/-1, 1f` · —

在两个导出槽占用期间同步 scope-stats 发布，再将槽复用于第三个 run，消除测试对 writer 调度时机的依赖。

## CANN 工具

### [#2576](https://github.com/hw-native-sys/simpler/pull/2576) Fix: run AICore CANN examples on A5 · `+482/-239, 22f` · ✓

通过逐 HAL 资源映射寄存器、按硬件核编号覆盖双 die、传递架构专用偏移，使独立 AICore CANN 探测示例支持 A5。直接 HAL 调用前转换 ACL 逻辑设备编号，移除 A5 smoke 跳过并增加映射回归检查。没有修改 simpler 运行时。
