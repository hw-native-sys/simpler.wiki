# simpler —— 全部合入 PR（2026-09-11 ~ 2026-09-17）

窗口内合入的所有 PR 完整清单（内部 + 面向用户）。
`用户可见` ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-09-11.md` 中。
Size = `+added/-deleted, N files`。

## 总览

| PR | 标题 | 分类 | 用户可见 |
| --- | --- | --- | :---: |
| [#2160](https://github.com/hw-native-sys/simpler/pull/2160) | Make a Graph boundary scalar a formal parameter | Graph 与编排 API | ✓ |
| [#2197](https://github.com/hw-native-sys/simpler/pull/2197) | Unify scalar reads across host_build_graph and TaskArgsTpl | Graph 与编排 API | ✓ |
| [#2251](https://github.com/hw-native-sys/simpler/pull/2251) | Resolve Graph recording by provenance and shrink its bind path | Graph 与编排 API | ✓ |
| [#2167](https://github.com/hw-native-sys/simpler/pull/2167) | hbg early dispatch across in-graph tasks and into a Graph body | Graph 与编排 API | ✓ |
| [#2212](https://github.com/hw-native-sys/simpler/pull/2212) | Host-orchestrator access to child-memory tensors | Graph 与编排 API | ✓ |
| [#2283](https://github.com/hw-native-sys/simpler/pull/2283) | Preserve each run's error result in storage that run owns | Run 隔离与设备生命周期 | — |
| [#2277](https://github.com/hw-native-sys/simpler/pull/2277) | Own the AICore register tables per device context | Run 隔离与设备生命周期 | — |
| [#2271](https://github.com/hw-native-sys/simpler/pull/2271) | Retire the AICPU loader when a program close's reset also fails | Run 隔离与设备生命周期 | — |
| [#2275](https://github.com/hw-native-sys/simpler/pull/2275) | Require the arena compatibility probe only when the bank is shared | Run 隔离与设备生命周期 | — |
| [#2272](https://github.com/hw-native-sys/simpler/pull/2272) | Give each onboard run its own dual-stream completion boundary | Run 隔离与设备生命周期 | — |
| [#2268](https://github.com/hw-native-sys/simpler/pull/2268) | Give each run its own device timing storage and result | Run 隔离与设备生命周期 | — |
| [#2222](https://github.com/hw-native-sys/simpler/pull/2222) | Reuse each pipeline slot's device argument blocks across its runs | Run 隔离与设备生命周期 | — |
| [#2204](https://github.com/hw-native-sys/simpler/pull/2204) | Hold host-orchestration phase state per pipeline slot | Run 隔离与设备生命周期 | — |
| [#2201](https://github.com/hw-native-sys/simpler/pull/2201) | Let a diagnostics config overlap its predecessor | Run 隔离与设备生命周期 | — |
| [#2200](https://github.com/hw-native-sys/simpler/pull/2200) | Build the DFX collector pools under the execution claim | Run 隔离与设备生命周期 | — |
| [#2163](https://github.com/hw-native-sys/simpler/pull/2163) | Arm the resident DFX collectors under the execution claim | Run 隔离与设备生命周期 | — |
| [#2064](https://github.com/hw-native-sys/simpler/pull/2064) | Kernel-mode C ABI skeleton and wire headers | Kernel mode | — |
| [#2176](https://github.com/hw-native-sys/simpler/pull/2176) | Persistent kernel-context execution resources | Kernel mode | — |
| [#2177](https://github.com/hw-native-sys/simpler/pull/2177) | TMR kernel-mode resource contracts and init admission | Kernel mode | — |
| [#2259](https://github.com/hw-native-sys/simpler/pull/2259) | Streamline A5 HBG scheduler handoffs | 调度与性能 | — |
| [#2178](https://github.com/hw-native-sys/simpler/pull/2178) | Refine A5 HBG scheduler swimlane phases | 调度与性能 | ✓ |
| [#2168](https://github.com/hw-native-sys/simpler/pull/2168) | Give hbg device args slices of the retained temporary buffer | 调度与性能 | — |
| [#2231](https://github.com/hw-native-sys/simpler/pull/2231) | Name the args-dump modes, and order their values by containment | DFX 与诊断 | ✓ |
| [#2262](https://github.com/hw-native-sys/simpler/pull/2262) | Publish RunWall's raw device-clock bounds on the device_wall marker | DFX 与诊断 | ✓ |
| [#2263](https://github.com/hw-native-sys/simpler/pull/2263) | Namespace nested worker diagnostics by topology | DFX 与诊断 | ✓ |
| [#2225](https://github.com/hw-native-sys/simpler/pull/2225) | Preserve device profiling across captures and repeated runs | DFX 与诊断 | ✓ |
| [#2207](https://github.com/hw-native-sys/simpler/pull/2207) | Export a failed run's diagnostics instead of dropping them | DFX 与诊断 | ✓ |
| [#2208](https://github.com/hw-native-sys/simpler/pull/2208) | Fail the run when a5 cannot set up the PMU collector | DFX 与诊断 | ✓ |
| [#2145](https://github.com/hw-native-sys/simpler/pull/2145) | Close profiler drain and mapping races | DFX 与诊断 | ✓ |
| [#2213](https://github.com/hw-native-sys/simpler/pull/2213) | Name the per-run H2D copy-in instead of overloading "staged" | DFX 与诊断 | ✓ |
| [#2102](https://github.com/hw-native-sys/simpler/pull/2102) | Add Max/Min/Prod to allreduce/reduce_scatter kernels | 集合通信（L3） | ✓ |
| [#2230](https://github.com/hw-native-sys/simpler/pull/2230) | Take the a2a3 HAL device-info selectors and signature from the driver header | 平台与 HAL | — |
| [#2195](https://github.com/hw-native-sys/simpler/pull/2195) | Map AICPU CPU IDs across dies | 平台与 HAL | ✓ |
| [#1854](https://github.com/hw-native-sys/simpler/pull/1854) | Declare L2 tensor residency per argument | Scene test 与示例 | ✓ |
| [#2209](https://github.com/hw-native-sys/simpler/pull/2209) | Keep ChildMemoryTaskArgs inside scene_test | Scene test 与示例 | ✓ |
| [#2258](https://github.com/hw-native-sys/simpler/pull/2258) | In-graph sync_start early-dispatch scene coverage | Scene test 与示例 | — |
| [#2214](https://github.com/hw-native-sys/simpler/pull/2214) | Check args-dump payload truth at every level, on both arches | Scene test 与示例 | — |
| [#2229](https://github.com/hw-native-sys/simpler/pull/2229) | Give the failed-startup reap test a real clock | Scene test 与示例 | — |
| [#2243](https://github.com/hw-native-sys/simpler/pull/2243) | Give each DFX lane a different args-dump mode | 构建与 CI | — |
| [#2236](https://github.com/hw-native-sys/simpler/pull/2236) | Bump pinned pto-isa to 3b4faf67 | 构建与 CI | — |
| [#2219](https://github.com/hw-native-sys/simpler/pull/2219) | Bump pinned pto-isa to 03e45c4b | 构建与 CI | — |
| [#2211](https://github.com/hw-native-sys/simpler/pull/2211) | Keep one copy of tensormap_and_ringbuffer's shared host sources | 文档与代码布局 | — |
| [#2234](https://github.com/hw-native-sys/simpler/pull/2234) | Measure the device-copy fallback instead of estimating it | 文档与代码布局 | — |
| [#2235](https://github.com/hw-native-sys/simpler/pull/2235) | Say why sim never stages a prepared successor | 文档与代码布局 | — |

共 44 个 PR；其中 18 个用户可见 —— #2160 #2197 #2251 #2167 #2212 #2178 #2231
#2262 #2263 #2225 #2207 #2208 #2145 #2213 #2102 #2195 #1854 #2209。它们在精选
文档中构成 17 条条目，因为 #2160+#2197 合并为一条。

## Graph 与编排 API

### [#2160](https://github.com/hw-native-sys/simpler/pull/2160) Make a Graph boundary scalar a formal parameter · `+1058/-551, 19f` · ✓

标量现在同时携带值与它来自的 slot，因此"把形参读入局部变量再转发"的 Graph body 会被录成动态形参，而不是
被冻结成一个此后每次回放都复用的常量。`add_static_scalar` 用于显式声明相反语义；读取形参 bits 要走一个
已废弃的转换，使这种冻结变成编译器诊断。

### [#2197](https://github.com/hw-native-sys/simpler/pull/2197) Unify scalar reads across host_build_graph and TaskArgsTpl · `+766/-238, 48f` · ✓

`scalar(i)` 在两侧都变为模板且参数同名，被废弃的隐式 `uint64_t` 转换被移除，因此不写类型的数值读取变成
编译错误而非警告。20 个 orchestration 文件中的 98 个调用点改为显式写法，语义均未改变。

### [#2251](https://github.com/hw-native-sys/simpler/pull/2251) Resolve Graph recording by provenance and shrink its bind path · `+1399/-991, 24f` · ✓

被录制的 tensor 变成带形参下标标记的重定位记录，因此分类既不需要地址搜索，也不再假设 `1<<63` 地址区间。
从未跨过边界的 tensor 会被按名字拒绝，而不是归属到地址恰好落在附近的形参；`graph_rebind_tensor` 精简为
一次拷贝加一次加法。

### [#2167](https://github.com/hw-native-sys/simpler/pull/2167) hbg early dispatch across in-graph tasks and into a Graph body · `+636/-47, 11f` · ✓

把已有的 publish 链扩展到 Graph body 的内部边，以及从普通 task 进入 Graph 的那条边。Graph 作为生产者仍
未覆盖——shell 本身不发布任何放置信息可供押注。

### [#2212](https://github.com/hw-native-sys/simpler/pull/2212) Host-orchestrator access to child-memory tensors · `+832/-38, 24f` · ✓

bind 认领每一段 child memory，只有当访问真正落入其中时才解析触达方式（映射，或每次访问一次设备拷贝），
因此 `get_tensor_data` / `set_tensor_data` 可以作用于常驻 tensor，而无需付出无条件注册那约 256 ms/run 的
代价。a2a3 onboard 跑 5 轮只建立 2 次映射而非 10 次。

## Run 隔离与设备生命周期

### [#2283](https://github.com/hw-native-sys/simpler/pull/2283) Preserve each run's error result in storage that run owns · `+789/-22, 28f` · —

TMR 的 run 通过共享内存状态上报设备侧失败，而这块状态会被下一个 run 复位，host 抢不到任何窗口。现在每个
pipeline slot 拥有一块结果区域，run 的设备代码在其 kernel 返回前把内容写入并发布；只在失败时发布，是否
过期由该 run 的 epoch 判定。

### [#2277](https://github.com/hw-native-sys/simpler/pull/2277) Own the AICore register tables per device context · `+194/-85, 10f` · —

Ctrl 表此前按 pipeline slot 持有（深度为二的 runner 会派生并上传两份完全相同的副本），a2a3 的 Pmu 表则
完全没有缓存，每次启用 PMU 的 run 都要重新查询驱动。现在两者都按设备上下文的生命周期持有。

### [#2271](https://github.com/hw-native-sys/simpler/pull/2271) Retire the AICPU loader when a program close's reset also fails · `+206/-31, 6f` · —

修复 #2269。被保留的 binary handle 此前只在设备复位成功时退役；在复位失败的分支上它变得不可达，而析构
函数仍会对一个复位从未完成的设备再发一次 unload。

### [#2275](https://github.com/hw-native-sys/simpler/pull/2275) Require the arena compatibility probe only when the bank is shared · `+39/-2, 3f` · —

prepare 门禁此前对任何重叠的 prepare 都执行布局探测，并依靠一个弱符号的默认返回值放行
host_build_graph。现在它读取 `arena_bank`，因此 hbg 是凭真正的理由（bank 归自己所有）被放行，而一个共享
bank 却忘了实现探测的 runtime 不会被误放行。两个 runtime 的行为均未改变。

### [#2272](https://github.com/hw-native-sys/simpler/pull/2272) Give each onboard run its own dual-stream completion boundary · `+2247/-65, 18f` · —

完成与否此前是整个 stream 对的属性，因此一个已入队的后继会拖住已经结束的 run 被判定为完成。现在每条
stream 在自己的 kernel 之后记录一个 event，并以该 run 的身份为键。a2a3 实测：只有
`aclrtSynchronizeStreamWithTimeout` 会暴露 507018，因此 drain 先由这两个边界确立完成，再读取判定结果。

### [#2268](https://github.com/hw-native-sys/simpler/pull/2268) Give each run its own device timing storage and result · `+206/-106, 5f` · —

设备计时 buffer 及其回读字段此前都挂在 runner 上，描述的是"最近一次完成的 run"。两者都迁移到拥有该 run
的 pipeline slot，并为每个 slot 增加一个标志，使未被消费的结果会被上报而不是被静默覆盖。

### [#2222](https://github.com/hw-native-sys/simpler/pull/2222) Reuse each pipeline slot's device argument blocks across its runs · `+189/-82, 6f` · —

设备侧 `Runtime` 副本、设备侧 `KernelArgs` 副本与 AICore 寄存器表尺寸在 runner 生命周期内固定，却按 run
分配与释放。a2a3 硅上验证：一次两用例的 run 中，一次提交对应四次 cleanup。

### [#2204](https://github.com/hw-native-sys/simpler/pull/2204) Hold host-orchestration phase state per pipeline slot · `+497/-286, 19f` · —

host-phase 记录存储与时钟关联 provider 此前是每 runner 一份，生命周期却是每 run 一份，因此已 prepare 的
后继在 bind 时会复位前驱刚写完、正等待发布的存储。两者改为按 slot 持有，这也是 #2201 的串行化得以撤除的
前提。

### [#2201](https://github.com/hw-native-sys/simpler/pull/2201) Let a diagnostics config overlap its predecessor · `+279/-142, 26f` · —

此前只要启用五个诊断开关中的任意一个，流水线深度就退回 1。在 collector 的建立被移到执行认领之下
（#2163、#2200）之后，这个宽泛条件从四处准入点上全部撤除；只有 host 侧编排的 bind（chip-swimlane
level 4，或 host-phase-records 开关）保留一个更窄的串行化条件。

### [#2200](https://github.com/hw-native-sys/simpler/pull/2200) Build the DFX collector pools under the execution claim · `+434/-299, 9f` · —

pool 构建、按 shape 触发的重建与 profiling 标志位域，从 `prepare_execution` 移入 launch 期的
`arm_collectors_for_run()`，其后再刷新一次 `KernelArgs`。至此 prepare 阶段完全不再触碰 collector 状态。

### [#2163](https://github.com/hw-native-sys/simpler/pull/2163) Arm the resident DFX collectors under the execution claim · `+282/-331, 18f` · —

`begin_run()` 是破坏性的——它会丢弃上一个 run 的记录——却运行在 prepare 阶段，后继可能因此把正在执行的
run 的 collector 复位。它被移到 launch；六个只写不读的 runner 成员连同其 setter 一并删除。

## Kernel mode

### [#2064](https://github.com/hw-native-sys/simpler/pull/2064) Kernel-mode C ABI skeleton and wire headers · `+1514/-35, 26f` · —

定义四个 `simpler_kernel_mode` 入口、40 字节的 invocation header，以及写一次即锁定的执行身份 latch，并在
每个 `host_runtime.so` 中提供会做校验的 unsupported 桩。kernel init 仍不支持，因此没有任何生产调用会锁定
KERNEL。

### [#2176](https://github.com/hw-native-sys/simpler/pull/2176) Persistent kernel-context execution resources · `+4357/-213, 40f` · —

在 K1 ABI 之上提供常驻的 kernel stream、event、runtime 参数与 callable 上传，全程遵循同一条失败生命周期
规则：释放失败则保留一个还能重试它的所有者；在借用设备上的致命 teardown 只做隔离，而不会宣称一次它从未
执行过的复位。

### [#2177](https://github.com/hw-native-sys/simpler/pull/2177) TMR kernel-mode resource contracts and init admission · `+1042/-44, 18f` · —

让上下文的容量测算可以无副作用地回答——基于一个永不 commit 的栈上 arena。bind 会 commit 的三个尺寸现在
统一来自一个 `ArenaStaticSizes`，因此一份配置要么在 bind 路径与 kernel 准入两边都通过，要么两边都失败；
越界的配置会被直接拒绝，而不是被收窄进一个 Release 编译会剥掉的 assert。

## 调度与性能

### [#2259](https://github.com/hw-native-sys/simpler/pull/2259) Streamline A5 HBG scheduler handoffs · `+383/-174, 11f` · —

对兼容的单 fanin 消费者直接 refill，省去 ready 状态与 wait 元数据流量；把 dispatch slot 的归属状态收在
Scheduler 本地；并移除执行后的 `DispatchPayload` 缓存维护，以及失效的 Scheduler 状态和冗余的本地 Gang
镜像。

### [#2178](https://github.com/hw-native-sys/simpler/pull/2178) Refine A5 HBG scheduler swimlane phases · `+668/-523, 23f` · ✓

把 StateProbe 与 ready 选择（含 deferred task）对齐，用物理 AIV 与 task id 标注 Scheduler phase，按线程
采集 AICPU 生命周期，并退役无人消费的 fanin / bootstrap 结束 / tail 计时，同时保留共享设备布局中的预留
存储。

### [#2168](https://github.com/hw-native-sys/simpler/pull/2168) Give hbg device args slices of the retained temporary buffer · `+1268/-400, 29f` · —

修复 #2151。hbg 的 bind 此前对每个 host 侧 tensor 每轮都做一次 `device_malloc` + H2D + `device_free`；
现在改为在 runner 级别的保留 buffer 上做 bump 切片，与 TMR 自 #1198 起的做法一致。`RetainedTempBump`、
`TensorLease` 账本与打包计划各自收敛为一份定义，由两个 runtime、两种架构共用。

## DFX 与诊断

### [#2231](https://github.com/hw-native-sys/simpler/pull/2231) Name the args-dump modes, and order their values by containment · `+250/-162, 14f` · ✓

`DumpArgsLevel` 重新编号使每个值严格包含下一级，并且所有面向调用方的入口都改收模式名——这正是重新编号
得以安全的原因：过时的数字参数现在会报错，而不是静默选中另一个模式。

### [#2262](https://github.com/hw-native-sys/simpler/pull/2262) Publish RunWall's raw device-clock bounds on the device_wall marker · `+108/-2, 5f` · ✓

新增 `dev_start_cycle` / `dev_end_cycle` / `dev_cnt_hz` / `dev_id` 属性，使两次 run *之间*的设备侧间隔可
从轻量计时通道推导出来。仅 onboard；sim 仍只发 `ts`/`dur`。

### [#2263](https://github.com/hw-native-sys/simpler/pull/2263) Namespace nested worker diagnostics by topology · `+232/-20, 10f` · ✓

被 attach 的 Worker 把自己的 Host 日志与按 rank 的产物放在父级分配的层级命名空间之下，兄弟节点不再抢占
同一个 `rank0/d0`。本地、TCP 远程与 MPI 三类 L3 worker 都从同一个计数器传播该 id。

### [#2225](https://github.com/hw-native-sys/simpler/pull/2225) Preserve device profiling across captures and repeated runs · `+64/-18, 5f` · ✓

三处修复：时钟锚点采集不再把设备编排误标为 host 编排（那会让导出器因时钟域混杂而拒绝并丢弃 JSON）；每次
launch 前复位设备 profiling 状态，使复用的 AICPU 模块不会保留上一次 run 的 writer；每次采集独立于 golden
比对进行校验。

### [#2207](https://github.com/hw-native-sys/simpler/pull/2207) Export a failed run's diagnostics instead of dropping them · `+158/-72, 9f` · ✓

两个 sim runner 现在都走成功路径同样的 collector teardown，只是以 `device_execution_complete=false` 精确
地扣掉失败 run 从未到达的那一个时钟锚点。`dep_gen` 被抽出，使四个 runner 在两条路径上都会发出它。

### [#2208](https://github.com/hw-native-sys/simpler/pull/2208) Fail the run when a5 cannot set up the PMU collector · `+8/-16, 4f` · ✓

a5 是所有架构上唯一降级而不失败的 collector。`arm_collectors_for_run` 在四个 runner 中都改为按 const 引用
接收 `dfx`，使这种降级成为编译错误，而不是一处后续修改可以悄悄重新引入的东西。解决 #2162 中列出的行为
分歧。

### [#2145](https://github.com/hw-native-sys/simpler/pull/2145) Close profiler drain and mapping races · `+221/-40, 5f` · ✓

以共享读 / 独占写锁把动态映射更新与 drain 期的指针解析同步起来，并在每轮 drain 扫描前先观察 quiesce
epoch，使确认不会基于陈旧的工作。

### [#2213](https://github.com/hw-native-sys/simpler/pull/2213) Name the per-run H2D copy-in instead of overloading "staged" · `+134/-139, 42f` · ✓

"stage" 承载了四种互不相干的含义，其中两种挤在同一个文件里。只重命名其中一种——每次 run 把调用方 tensor
拷入设备——改为 `h2d` / `copy_in`，与相邻 bind 阶段已有的写法一致。行为不变。

## 集合通信（L3）

### [#2102](https://github.com/hw-native-sys/simpler/pull/2102) Add Max/Min/Prod to allreduce/reduce_scatter kernels · `+553/-84, 18f` · ✓

把 `reduce_op` 标量贯通到手写的 onephase / twophase / ring allreduce 与 reduce_scatter kernel。
`bidirectional_ring` 与 `ibing` 在 ISA 上只支持 Sum，现在会在提交前拒绝其它算子，而不是派发一个会静默
不写输出的 kernel。

## 平台与 HAL

### [#2230](https://github.com/hw-native-sys/simpler/pull/2230) Take the a2a3 HAL device-info selectors and signature from the driver header · `+120/-96, 6f` · —

该探测此前手工转录驱动的枚举值与函数指针类型，而那个 typedef 本身已经是错的
（`int (*)(uint64_t, …)` 对 `drvError_t (*)(uint32_t, …)`——UB，只是在 AArch64 上碰巧能跑）。文件被拆分：
亲和性算术保持不依赖 CANN 以供单测编译，驱动查询部分则直接 include `ascend_hal.h`。

### [#2195](https://github.com/hw-native-sys/simpler/pull/2195) Map AICPU CPU IDs across dies · `+82/-11, 3f` · —

A2/A3 以 die 本地位序上报 AICPU 占用，而 worker 亲和性用的是共享的 OS CPU 命名空间。现在从 `PHY_DIE_ID`
解析物理 die 并应用其八 CPU 基址；非法的 die 元数据与超宽 OCCUPY 掩码会被拒绝而不是截断。

## Scene test 与示例

### [#1854](https://github.com/hw-native-sys/simpler/pull/1854) Declare L2 tensor residency per argument · `+670/-182, 14f` · ✓

`TensorArg(name, value, child_memory=True)` 让该参数在整个 case 期间持有 case 自有的设备 buffer，因此常驻
输入在任何一轮都没有分配、H2D 或拷回开销——这才忠实于让 KV cache 常驻的 serving decode。该声明按参数粒度
生效，且与 `--rounds` 无关。

### [#2209](https://github.com/hw-native-sys/simpler/pull/2209) Keep ChildMemoryTaskArgs inside scene_test · `+106/-116, 6f` · ✓

把该 helper 从 `simpler_setup` 顶层移走——它待在那里看起来像公开接口，而对没有 scene-test
`TaskArgsBuilder` 的调用方毫无意义。行为不变。

### [#2258](https://github.com/hw-native-sys/simpler/pull/2258) In-graph sync_start early-dispatch scene coverage · `+638/-0, 7f` · —

新增 a2a3 与 a5 场景：Graph body 内的 `require_sync_start` root 经由 `early_sync_start_queue` 抵达
sync-start 会合点——相邻场景各自缺少其中一个条件。cohort 宽度通过 layout tensor 上报，因此短 cohort 会
失败，而不是把自己要被检查的宽度一起缩小。

### [#2214](https://github.com/hw-native-sys/simpler/pull/2214) Check args-dump payload truth at every level, on both arches · `+50/-15, 2f` · —

该 scene test 此前只校验结构，而全零 payload 也能满足所有结构断言——#1560 正是这种失败。现在断言锚定在
已知的 `a + b` 结果上，在所有会写 payload 的等级、两种架构上都执行。注意 CI 目前仍只跑等级 1。

### [#2229](https://github.com/hw-native-sys/simpler/pull/2229) Give the failed-startup reap test a real clock · `+9/-1, 1f` · —

修复 #2210。该测试在 manual clock 下断言关于真实 fork 出的 pid 的 OS 级事实，而这个 clock 的 `sleep` 只推进
逻辑时间不真正等待，于是 rollback 的 10 s 预算实际只值约 29 ms 墙钟时间——这是一个只在完整 pyut 运行中
出现的、与负载相关的偶发失败。

## 构建与 CI

### [#2243](https://github.com/hw-native-sys/simpler/pull/2243) Give each DFX lane a different args-dump mode · `+32/-6, 3f` · —

三处 args-dump 调用此前都传裸 `--dump-args`（即 partial），因此 `hybrid` 与 `full` 完全没有覆盖——包括
`core_swimlane` 回放所依赖的那个模式。每条 lane 各用一种模式（a2a3sim partial、a5sim hybrid、onboard
full），不增加 CI 时间即覆盖全部三种。

### [#2236](https://github.com/hw-native-sys/simpler/pull/2236) Bump pinned pto-isa to 3b4faf67 · `+1/-1, 1f` · —

固定依赖版本升级。

### [#2219](https://github.com/hw-native-sys/simpler/pull/2219) Bump pinned pto-isa to 03e45c4b · `+1/-1, 1f` · —

固定依赖版本升级。

## 文档与代码布局

### [#2211](https://github.com/hw-native-sys/simpler/pull/2211) Keep one copy of tensormap_and_ringbuffer's shared host sources · `+48/-1009, 11f` · —

`dep_gen_replay.{cpp,h}` 与 `runtime_compile_info.cpp` 此前每个架构一份且完全相同——占两个 `host/` 目录
2015 行中的 990 行。它们迁到 `src/common/tensormap_and_ringbuffer/host/`；`runtime_maker.cpp` 因其设备符号
列表差异保持按架构分开。a2a3 与 a5 的清单从代码树重新统计，而非在旧数上做加减。

### [#2234](https://github.com/hw-native-sys/simpler/pull/2234) Measure the device-copy fallback instead of estimating it · `+73/-12, 3f` · —

"每次访问约 1.5 µs"这个数字从未被实测过。实测为约 9.5 µs，且从 4 字节到 64 字节保持平坦——这是一次同步的
驱动往返，是估计值的六倍——这把"映射 vs 拷贝"的交叉点推到一到两次访问，并使 `paged_attention` Case1 的
`block_table` 变成约 156 ms 的往返开销。

### [#2235](https://github.com/hw-native-sys/simpler/pull/2235) Say why sim never stages a prepared successor · `+13/-2, 2f` · —

记录 sim 上深度为 2 的流水线是*不可达*而非被关闭：那里没有 `try_reserve_native_run` 供后继持有。纯注释
改动。
