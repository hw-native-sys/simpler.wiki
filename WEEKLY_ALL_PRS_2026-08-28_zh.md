# simpler —— 全部合入 PR（2026-08-28 ~ 2026-09-03）

窗口内合入的所有 PR 完整清单（内部 + 面向用户）。
`用户可见` ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-08-28.md` 中。
Size = `+added/-deleted, N files`。

## 总览

| PR | 标题 | 分类 | 用户可见 |
| --- | --- | --- | :---: |
| [#2118](https://github.com/hw-native-sys/simpler/pull/2118) | 场景测试读取捕获 span 前先排空主机日志写线程 | 主机日志 | — |
| [#2113](https://github.com/hw-native-sys/simpler/pull/2113) | 去掉 `SimplerHostSpan` 的 version 与 size 字段 | 主机日志 | — |
| [#2112](https://github.com/hw-native-sys/simpler/pull/2112) | 将 `maybe_rendezvous_ring` 更名为 `try_launch_sync_start_cohort` | 命名 | — |
| [#2111](https://github.com/hw-native-sys/simpler/pull/2111) | 将 pto-isa 固定版本升至 `c0e28cfb` | 构建 · CI | ✓ |
| [#2110](https://github.com/hw-native-sys/simpler/pull/2110) | 按地址分类 Graph 张量来源，并按 kind 命名 | 性能 | ✓ |
| [#2108](https://github.com/hw-native-sys/simpler/pull/2108) | 记录为何主机日志的 claim 预算并非它看起来的那个旋钮 | 文档 | — |
| [#2107](https://github.com/hw-native-sys/simpler/pull/2107) | 在编译期固定 swimlane 池布局 | DFX | — |
| [#2101](https://github.com/hw-native-sys/simpler/pull/2101) | 让 host_build_graph 的 include 如实反映各文件所用 | HBG 整理 | — |
| [#2100](https://github.com/hw-native-sys/simpler/pull/2100) | 将 AICPU 调度器超时收敛为单一 20 秒常量 | 调度器 | ✓ |
| [#2098](https://github.com/hw-native-sys/simpler/pull/2098) | 断开 host_build_graph 主机侧对 device 设施的依赖 | HBG 主机/device 边界 | — |
| [#2095](https://github.com/hw-native-sys/simpler/pull/2095) | 通过 ED 发布表实现 host_build_graph 早派发 | 调度器 | ✓ |
| [#2094](https://github.com/hw-native-sys/simpler/pull/2094) | 将 host_build_graph 编排收拢到主机侧 | HBG 主机/device 边界 | — |
| [#2093](https://github.com/hw-native-sys/simpler/pull/2093) | 将 DFX 采集器的单次运行输出配置单独绑定 | DFX | — |
| [#2092](https://github.com/hw-native-sys/simpler/pull/2092) | 在 `simpler_init` 内部完成异步 DMA workspace 的开通 | 异步 DMA | — |
| [#2091](https://github.com/hw-native-sys/simpler/pull/2091) | 新增 `ProfilerBase::quiesce()`：排空但不退休线程 | DFX | — |
| [#2090](https://github.com/hw-native-sys/simpler/pull/2090) | 将 A5 HBG 单车道调度切换到 AICore | A5 HBG 调度器 | ✓ |
| [#2089](https://github.com/hw-native-sys/simpler/pull/2089) | 异步 DMA 开通改为要一个 flag，而非一组引擎 | 异步 DMA | — |
| [#2088](https://github.com/hw-native-sys/simpler/pull/2088) | 按实际行为描述异步 DMA workspace | 文档 | — |
| [#2087](https://github.com/hw-native-sys/simpler/pull/2087) | 让每个 runtime 拥有自己的 `TaskId` 类型 | 命名 | — |
| [#2086](https://github.com/hw-native-sys/simpler/pull/2086) | 给 host_build_graph 一个统一的有符号计数域 | HBG 整理 | — |
| [#2085](https://github.com/hw-native-sys/simpler/pull/2085) | 将 pto-isa 固定版本升至 `96ba706c` | 构建 · CI | ✓ |
| [#2083](https://github.com/hw-native-sys/simpler/pull/2083) | 在 socket transport 构造完成后再注入对端 RST | 测试基建 | — |
| [#2082](https://github.com/hw-native-sys/simpler/pull/2082) | 在 a5 上产出主机编排的 dep_gen 图 | DFX | ✓ |
| [#2081](https://github.com/hw-native-sys/simpler/pull/2081) | 修正 bind 阶段分组；补齐 dsv4 驱动缺失的可观测性调用 | DFX · 示例 | ✓ |
| [#2080](https://github.com/hw-native-sys/simpler/pull/2080) | 拒绝 hbg 对有生产者的张量做标量访问 | HBG API | ✓ |
| [#2079](https://github.com/hw-native-sys/simpler/pull/2079) | 接通 dsv4 decode 驱动的日志等级；让 bind-phases 配方可填 | 示例 · 文档 | ✓ |
| [#2077](https://github.com/hw-native-sys/simpler/pull/2077) | 加固 A5 HBG Ready 调度器契约 | A5 HBG 调度器 | ✓ |
| [#2075](https://github.com/hw-native-sys/simpler/pull/2075) | 让手动时钟在 rollback 中继续推进 | 测试基建 | — |
| [#2074](https://github.com/hw-native-sys/simpler/pull/2074) | 把 hbg submit-poison 谓词测试恢复到当前 fatal API | 测试基建 | — |
| [#2073](https://github.com/hw-native-sys/simpler/pull/2073) | 将 hbg 任务表合并为单一 `ChipTaskStorage` 数组 | HBG 布局 | — |
| [#2072](https://github.com/hw-native-sys/simpler/pull/2072) | 补齐 A5 HBG 单车道调度 | A5 HBG 调度器 | ✓ |
| [#2069](https://github.com/hw-native-sys/simpler/pull/2069) | 处理调度器 profiling 与 xdist 的遗留问题 | DFX · 测试基建 | ✓ |
| [#2068](https://github.com/hw-native-sys/simpler/pull/2068) | 退役不再契合主机编排的 hbg 逻辑 | HBG 主机/device 边界 | — |
| [#2065](https://github.com/hw-native-sys/simpler/pull/2065) | 让 qwen skill 的 Path 0 保持为指针，并把门禁放在加锁之前 | 文档 | — |
| [#2063](https://github.com/hw-native-sys/simpler/pull/2063) | 新增 A5 HBG Ready 路由 | A5 HBG 调度器 | ✓ |
| [#2062](https://github.com/hw-native-sys/simpler/pull/2062) | 将 A5 HBG 调度器辅助函数与 TMR 对齐 | A5 HBG 调度器 | ✓ |
| [#2061](https://github.com/hw-native-sys/simpler/pull/2061) | 将仿真 device 日志并入 `HostLogger` | 主机日志 | ✓ |
| [#2060](https://github.com/hw-native-sys/simpler/pull/2060) | 通过 `src/common` 共享 host_build_graph 的 a2a3/a5 主机逻辑 | HBG 整理 | — |
| [#2057](https://github.com/hw-native-sys/simpler/pull/2057) | 在 dep_gen 重放中保留显式依赖标志 | DFX | ✓ |
| [#2056](https://github.com/hw-native-sys/simpler/pull/2056) | 定义 A5 HBG 调度器契约 | A5 HBG 调度器 | ✓ |
| [#2054](https://github.com/hw-native-sys/simpler/pull/2054) | L2 分发器尊重被禁用的 xdist | 测试基建 | — |
| [#2051](https://github.com/hw-native-sys/simpler/pull/2051) | 按「任务」命名 hbg 的 in-graph 任务；Graph 归属交给 `graph_context` | 命名 | — |
| [#2041](https://github.com/hw-native-sys/simpler/pull/2041) | 让 Qwen decode 参数常驻 device | 示例 | ✓ |
| [#2031](https://github.com/hw-native-sys/simpler/pull/2031) | 暴露 HBG 解析线程的 swimlane 阶段 | DFX | ✓ |
| [#2029](https://github.com/hw-native-sys/simpler/pull/2029) | 让主机日志非阻塞，且丢失可计量 | 主机日志 | ✓ |
| [#2024](https://github.com/hw-native-sys/simpler/pull/2024) | 递归式单属主 comm region 委派 | 远程 · L3 | — |

共 46 个 PR；其中 21 个用户可见（#2111 #2110 #2100 #2095 #2090 #2085 #2082
#2081 #2080 #2079 #2077 #2072 #2069 #2063 #2062 #2061 #2057 #2056 #2041 #2031
#2029）。

## A5 HBG 调度器

六个层叠 PR，把 A5 `host_build_graph` 的依赖解析与派发从 AICPU 调度器搬到常驻
AICore worker 上。全过程 a2a3 不受影响。

### [#2056](https://github.com/hw-native-sys/simpler/pull/2056) 定义 A5 HBG 调度器契约 · `+1636/-17, 11f` · ✓

新增共享调度器状态布局、graph view、GM 原语与 worker 拓扑映射，同时保持旧
AICPU 调度器可构建。从既有的 `ActiveMask` / `TaskAttrs` 契约推导紧凑的 AICore
元数据，为任意容量保留全图任务直接索引，并用聚焦的 C++ 测试锁定 cache line 布局。

### [#2063](https://github.com/hw-native-sys/simpler/pull/2063) 新增 A5 HBG Ready 路由 · `+2275/-20, 6f` · ✓

引导期依赖分类、唤醒表迁移、owner 管理的 FIFO 收件箱、分片 Ready 发现与受约束
的窃取。在 device 解引用之前校验 callable 索引与带谓词的派发元数据，并在任务
分配之前拒绝非法的主机谓词操作数。

### [#2062](https://github.com/hw-native-sys/simpler/pull/2062) 将 A5 HBG 调度器辅助函数与 TMR 对齐 · `+28/-41, 2f` · ✓

改用仓库自己的 `__aicore__` 回退，而不是把 CUDA 风格的 `__host__` 与 CCEC 注解
混用；把仅主机侧的布局规划挡在 AICore 翻译单元之外，使 AIC 与 AIV 两种构建都能
编译这些共享契约。

### [#2077](https://github.com/hw-native-sys/simpler/pull/2077) 加固 A5 HBG Ready 调度器契约 · `+343/-152, 4f` · ✓

以 resolver 容量为界约束 Ready 目录操作，要求发布、认领与完成唤醒都持有本地
owner 状态，并在索引之前拒绝畸形的派发/完成元数据（含未知的目标核类型）。
wire 布局保持不变；a2a3 与 common 行为不变。

### [#2072](https://github.com/hw-native-sys/simpler/pull/2072) 补齐 A5 HBG 单车道调度 · `+1522/-0, 5f` · ✓

直接服务普通完成代次并补充核槽位，派发普通 AIC/AIV 工作同时延后 Resolver AIV
预留，并把派发进展与致命的填充失败上报分开。

### [#2090](https://github.com/hw-native-sys/simpler/pull/2090) 将 A5 HBG 单车道调度切换到 AICore · `+3879/-618, 34f` · ✓

正式开启。普通 DAG 解析与派发跑在常驻 AICore worker 上；含有有效 MIX、SPMD 或
sync-start 工作的整次运行回退到旧调度器，Graph replay 留在其显式的兼容执行器
上。调度器超时上报在常驻等待期间被保留。

## 主机日志

收尾 #1792 的第 5、6 项——一套日志实现、一个目的地、一种所有权模型。

### [#2029](https://github.com/hw-native-sys/simpler/pull/2029) 让主机日志非阻塞，且丢失可计量 · `+1838/-251, 27f` · ✓

输出改由专用写线程承担，前面挡着固定 4096 槽位的 MPSC 队列。生产者只有三条
有界出口、没有无界出口，因此写入不再阻塞派发路径，但可能丢弃。每次丢弃都累加
总数并恰好落入 `queue_full` / `claim_exhausted` / `output_failed` /
`not_admitted` 之一，以 `[HOSTLOG_DROPS]` 上报。绑定的日志目录是目的地而非
偏好——没有 stderr 回退。记录上限 512 字节。

### [#2061](https://github.com/hw-native-sys/simpler/pull/2061) 将仿真 device 日志并入 `HostLogger` · `+357/-146, 15f` · ✓

把 `host_log.cpp` 编入两个仿真 AICPU 目标，并把每个 DSO 绑定到进程所有的状态，
使仿真记录共享主机信封、实时阈值与目的地。`dev_vlog_*` 退化为 `va_list` 转发器；
导出的 `g_is_log_enable_*` 全局量改为平台相关查询，使运行中的 `set_level` 能
生效。同时给 `HostLogFileSink` 加了析构函数——此前 `dlclose` 会丢弃模块缓冲的
DEBUG/INFO/TIMING 尾部。

### [#2113](https://github.com/hw-native-sys/simpler/pull/2113) 去掉 `SimplerHostSpan` 的 version 与 size 字段 · `+19/-79, 6f`

`SimplerHostSpan` 是交给同一 DSO 内链接期符号的栈上临时量，根本不跨越任何边界，
它携带的 ABI 握手因而是恒真式。`log_host_span` 保留真正可能失败的检查：span 或
name 为空。

### [#2118](https://github.com/hw-native-sys/simpler/pull/2118) 场景测试读取捕获 span 前先排空主机日志写线程 · `+72/-23, 4f`

自 #2029 起 `[STRACE]` 记录要经写线程才到达被捕获的 stderr，所以裸的
`capfd.readouterr()` 会与之竞争。在 `tests/st/conftest.py` 增加 `drain_host_log`
fixture，并用在 #2029 漏掉的三个文件上。

### [#2108](https://github.com/hw-native-sys/simpler/pull/2108) 记录为何主机日志的 claim 预算并非它看起来的那个旋钮 · `+159/-0, 2f`

`kProducerClaimAttempts = 1024` 是队列里最像旋钮的常量，也是错误的杠杆：生产者
有 57–78% 的概率首次尝试即成功，实测最坏计数是 86。同时记录了饱和式基准测不出
这一点的原因，以及两条无测试覆盖的实现性质。

## HBG 主机/device 边界

`host_build_graph` 在主机侧编排所带来的后果：仍然假设自己身处被拷贝而来的 TMR
世界的代码、状态与命名。

### [#2094](https://github.com/hw-native-sys/simpler/pull/2094) 将 host_build_graph 编排收拢到主机侧 · `+325/-445, 25f`

编排源码位于 `shared/`，导致 aicpu 目标把它们全部编译——4.8 MB device 镜像里有
1.6 MB 是任何 device 代码都触及不到的。将其移入 `host/`，去掉此后已无所选择的
weak 标记，并让 `RuntimeOps` 只写一份而不是三份。

### [#2098](https://github.com/hw-native-sys/simpler/pull/2098) 断开 host_build_graph 主机侧对 device 设施的依赖 · `+82/-147, 13f`

编排器的 profiling 调用 `get_sys_cnt_aicpu`，于是在主机上把纳秒换算成名义 device
周期并以 `cycles=` 记录；累加器现在读 `clock_gettime`，日志改为 `ns=`。删除
`host/aicpu_shims.cpp` 与 `OrchestratorState::scheduler`——后者是一个指向主机从不
映射的 device 内存的指针，且无人读取。

### [#2068](https://github.com/hw-native-sys/simpler/pull/2068) 退役不再契合主机编排的 hbg 逻辑 · `+654/-517, 44f`

移除主机编排器腾空的共享内存状态（`orchestrator_done`、`total_size`、
`task_descriptors_offset`、`orch_error_code`），把致命状态收敛为单一原子
`OrchestratorState::fatal_code`，并修正录制生命周期：`rt_graph_end` 遇 fatal 会
短路返回、把条目留在 RECORDING，而 `graph_commit` 的无超时排空会在那儿永远等下去。
结构体大小不变，但几乎每个字段都挪了位置——对混用产物是二分定位的隐患。

## HBG 整理 · 布局 · 命名

### [#2060](https://github.com/hw-native-sys/simpler/pull/2060) 通过 `src/common` 共享 host_build_graph 的 a2a3/a5 主机逻辑 · `+357/-11088, 123f`

两棵 arch 树此前几乎是重复的；每一份逐字节相同的主机侧源码现在只存在于
`src/common/host_build_graph` 一处。`src/` 净减约 10,700 行，行为不变。仍有十个
文件按架构不同。

### [#2073](https://github.com/hw-native-sys/simpler/pull/2073) 将 hbg 任务表合并为单一 `ChipTaskStorage` 数组 · `+892/-698, 43f`

一个任务的描述符、槽位状态与 payload 此前是三段并行的共享内存；两类 hbg 任务
现在都住在 `ChipTaskStorage` 里，它们的相对位置成为该类型的布局而非数据。
GLOBAL 任务的 SM 条目由 296 增至 320 字节；`packed_buffer_base` 不变。

### [#2086](https://github.com/hw-native-sys/simpler/pull/2086) 给 host_build_graph 一个统一的有符号计数域 · `+324/-262, 29f`

hbg 对同一类量混用 `uint32_t` 与 `int32_t`，导致每个边界都要做一次转换。凡是
计数的现在都是 `int32_t`；字节量仍为无符号。给池偏移量加符号后负值变得可表示，
因此 `bind_graph_topology` 与 `graph_layout_definition` 会直接拒绝负值。

### [#2101](https://github.com/hw-native-sys/simpler/pull/2101) 让 host_build_graph 的 include 如实反映各文件所用 · `+99/-148, 48f`

移除 105 个 include、新增 51 个。三个头文件此前充当了非正式的中转枢纽。
`scheduler.h` 的 `device_time.h` 移入 profiling 条件块内。通过在两种架构、两种
平台变体上构建全部四种 profiling 配置来验证。

### [#2087](https://github.com/hw-native-sys/simpler/pull/2087) 让每个 runtime 拥有自己的 `TaskId` 类型 · `+590/-613, 77f`

`TaskId` 此前是两个 runtime 共享的一个全局命名空间结构体，同样的高 32 位却有两
种位布局。现在每个 runtime 各自声明、把编码作为成员携带。编排源码与生成的
kernel 无需改动——尾部的 using 声明让非限定名仍可解析，而同一作用域内出现两个
这样的声明是非良构的。

### [#2051](https://github.com/hw-native-sys/simpler/pull/2051) 按「任务」命名 hbg 的 in-graph 任务；Graph 归属交给 `graph_context` · `+1384/-1189, 65f`

`TaskKind::GRAPH_NODE` 把任务「属于哪里」编码进了一个本该说明它「是什么」的枚举；
归属现在只由 `graph_context` 承载，`TaskKind` 收敛为 `{KERNEL, DUMMY, GRAPH}`。
`ActiveMask::is_dummy()` 成为 dummy 的唯一定义。无布局与 ABI 变更；
`strace_timing.py` 同时接受新旧两种阶段名拼写，历史 trace 仍可解析。

### [#2112](https://github.com/hw-native-sys/simpler/pull/2112) 将 `maybe_rendezvous_ring` 更名为 `try_launch_sync_start_cohort` · `+24/-24, 12f`

在 *ring* 是承重名词的代码库里，旧名读起来像个名词短语，而它的 `maybe_` 前缀是
所有可能失败的 bool 辅助函数中唯一不遵循 `try_` 约定的。四棵调度器树上的机械
重命名。

## 调度器

### [#2095](https://github.com/hw-native-sys/simpler/pull/2095) 通过 ED 发布表实现 host_build_graph 早派发 · `+1578/-208, 33f` · ✓

接入一个契合 hbg 轮询依赖模型的早派发探测器。主机侧在 bind 时完成候选判定（按
Definition 形状缓存）；ED 发布表以「发布」而非「完成」为键；派发路径上的发布信号
与 fanout 无关，为 O(1)。完成唤醒扫描增加了续扫游标，把稠密 fanin 的判定落空级联
从 O(F²) 降到 O(F)。结构体大小不变（`TaskPayload` 192、`ChipTaskSlotState` 64）。

### [#2100](https://github.com/hw-native-sys/simpler/pull/2100) 将 AICPU 调度器超时收敛为单一 20 秒常量 · `+80/-94, 15f` · ✓

无进展预算此前以两种不同形态定义了两次。现在是 `platform_config.h` 中唯一的
`PLATFORM_SCHEDULER_TIMEOUT_MS = 20000`。仿真需要这份余量（它的 AICPU 线程与做
实际工作的 AICore 线程共享主机核）；onboard 仍远早于 45 秒的 STARS op-execute
超时触发。同时移除两处本地重定义，其中之一曾让 a5sim hbg 静默使用 onboard 预算。
CI 不受影响——每个 job 都显式固定了该环境变量。

## DFX

### [#2031](https://github.com/hw-native-sys/simpler/pull/2031) 暴露 HBG 解析线程的 swimlane 阶段 · `+1091/-59, 22f` · ✓

在 a2a3 与 a5 上都把 HBG 解析线程的调度器阶段暴露到 chip-swimlane trace 中，并把
异步轮询在空闲调度迭代之间聚合。扩展 trace 转换与开销分析以支持 P 线程阶段，并
补齐镜像的场景与单元测试覆盖。

### [#2069](https://github.com/hw-native-sys/simpler/pull/2069) 处理调度器 profiling 与 xdist 的遗留问题 · `+496/-155, 17f` · ✓

区分 HBG 外层 resolve 记录与嵌套的 TMR resolve 工作，并共享调度器阶段分类与队列
深度采样。对判别位出现之前的采集，包含关系回退只在末端严格。另外，L2 分发在
xdist 被禁用或已显式配置时予以尊重，并让 `--pdb` 以其自身选项而非 worker 数为门。

### [#2057](https://github.com/hw-native-sys/simpler/pull/2057) 在 dep_gen 重放中保留显式依赖标志 · `+548/-154, 23f` · ✓

`DepGenRecord` 此前不携带逐依赖类别，于是 replay 把每条显式边都写成
`["wait","retain"]`，`add_dep_wait()` 表达的「只要顺序」边在 `deps.json` 里完全
看不见。两种记录形态现在都增加了与 `deps[]` 并行的 `kinds[]` 数组（内联 64 条、
每个 overflow 槽 524 条），边因此携带提交时捕获的类别；replay 会把 creator 的
flags 按位或累加进显式边以匹配运行时 fanin 去重，未知 flag 位则有专门的 replay
错误。记录由 4672 增至 4736 字节，overflow 槽的依赖容量由 582 降至 524。`flags`
目前仅由 `tensormap_and_ringbuffer` 发出。另外修复了：尾推进已把缓冲所有权移交
主机之后，push gate 超时仍上报失败的问题。修复 #1827。

### [#2082](https://github.com/hw-native-sys/simpler/pull/2082) 在 a5 上产出主机编排的 dep_gen 图 · `+321/-47, 6f` · ✓

a5 的 device runner 一律走 device ring 路径，于是主机编排的 `host_build_graph`
产出空的 `deps.json`，主机侧捕获也从未被开启。两个 a5 runner 现在都通过
`dep_gen_host_graph_active()` 选择形态，与 a2a3 一致，这也避免了为一条不产生记录
的流分配每线程 19.4 MiB 的 ring 和一个排空线程。补上缺失的 a5 hbg dep_gen 场景测试。

### [#2081](https://github.com/hw-native-sys/simpler/pull/2081) 修正 bind 阶段分组；补齐 dsv4 驱动缺失的可观测性调用 · `+240/-23, 5f` · ✓

`BIND_CLOSING_PHASE = "arena_h2d"` 并不是一次 bind 的最后一段，于是每次 bind 的
`host_view_close` 都挂到了下一组，报告统计覆盖的 bind 集合是错的。分组现在以重复
出现的段名为键。另外，dsv4 驱动补上了 `log_torch_backend_autoload_once()` 与
`finalize_diagnostic_outputs()`——缺了后者时，它的 `--enable-dep-gen` 与
`--enable-scope-stats` 只写出原始采集、静默地什么后处理也没做。

### [#2107](https://github.com/hw-native-sys/simpler/pull/2107) 在编译期固定 swimlane 池布局 · `+49/-45, 4f`

四个池数组中有三个是由 `num_cores` 定位的，而主机与 AICPU 各自提供这个数；它们
今天一致只是因为两个数恰好相等。偏移量现在由 `PLATFORM_MAX_CORES` 推导，访问器
不再接受该参数。`header->num_cores` 不再是寻址输入。

### [#2093](https://github.com/hw-native-sys/simpler/pull/2093) 将 DFX 采集器的单次运行输出配置单独绑定 · `+115/-87, 14f`

各采集器的 `initialize()` 此前把 device 资源与本次运行的产物配置混在一起接收；
配置现在在有此需求的三个采集器上拥有自己的 `set_run_output()`。尺寸类参数刻意
保留——`num_aicore` 是寻址基准，不是容量。

### [#2091](https://github.com/hw-native-sys/simpler/pull/2091) 新增 `ProfilerBase::quiesce()`：排空但不退休线程 · `+178/-11, 2f`

`stop()` 的排空保证是靠线程退出换来的，这正是 DFX 采集器每次运行都要启停的原因。
`quiesce()` 用两阶段 epoch 握手给出同样的保证，同时保留线程。`stop()` 不变。

## 性能

### [#2110](https://github.com/hw-native-sys/simpler/pull/2110) 按地址分类 Graph 张量来源，并按 kind 命名 · `+190/-105, 5f` · ✓

记录 Graph body 时要把每个张量参数分类为 `BOUNDARY_EXACT` / `BOUNDARY_VIEW` /
`INTERNAL` / `OWN_OUTPUT` 之一，replay 才能据此把它重新绑定到新的边界上。三处
改动，每条查找路径各一处：地址窗口决定哪些 kind 可能匹配（于是内部地址不再扫描
边界）；两种 `BOUNDARY_*` 共享同一前提，改为在 12 字节的地址索引上走一趟，而不是
在 128 字节的张量上走两趟；`owner_task_id` 作为线索直达生产者——判定权仍在地址
——这让 `output_ranges`、它的二分查找以及每个 recorder 线程的 20 KB 全都无事可做。
qwen3-14b 的 `record_in_graph_task` −30%、`host_orch` −10%；dsv4 flash 每任务
−34%，`recording_wait` 由 86–95 µs 降至 0.5–31 µs。录出的 Definition 逐字节一致。

## 异步 DMA

### [#2089](https://github.com/hw-native-sys/simpler/pull/2089) 异步 DMA 开通改为要一个 flag，而非一组引擎 · `+90/-51, 10f`

`DmaWorkspaceKind` 是一个谁也无法置起多于一位的位掩码。改为从绑定层把一个 bool
传到 `DeviceRunnerBase`，并在那里以「支持集减去拒绝集」推导掩码。由于推导出的掩码
按构造不含不支持位，拒绝不可满足的请求变成一次显式检查。在接缝处增加一个休眠的
保护，当支持掩码为 URMA 扩宽时会自动生效。

### [#2092](https://github.com/hw-native-sys/simpler/pull/2092) 在 `simpler_init` 内部完成异步 DMA workspace 的开通 · `+280/-199, 11f`

开通此前发生在 device 拉起已经启动 `simpler_aicpu_init` 之后，因此要清掉一个一次性
保护并再启动一次。把开通排在启动之前即可消除这一点；`simpler_provision_dma_workspace`
被删除（少一个导出符号、少一次 dlsym）。同时纠正了「`enable_sdma` 只被
`tensormap_and_ringbuffer` 采纳」的文档说法——门禁在平台，不在 runtime。

### [#2088](https://github.com/hw-native-sys/simpler/pull/2088) 按实际行为描述异步 DMA workspace · `+37/-11, 3f`

树内有三处陈述与代码矛盾：开通规则、一处号称发生「在注册时」的拒绝、以及一个没有
任何 callable 会声明的「callable 声明式 workspace 机制」。同时记录 `enable_sdma`
其实是对一个未修复 CANN 缺陷的隔离措施及其退出条件，使该 flag 将来可以被删除，
而不是作为配置永远背下去。

## 示例

### [#2041](https://github.com/hw-native-sys/simpler/pull/2041) 让 Qwen decode 参数常驻 device · `+2457/-1063, 24f` · ✓

在四个 arch/runtime 组合上，把 `qwen3_14b_decode` 拆成独立 `main.py` 驱动加一层薄
pytest 封装。驱动把每个入口参数在 device 内存里只分配一次，并在每次 Graph replay
中复用这些地址。`simpler_setup.scene_test` 为独立驱动新增
`standalone_pytest_options`、`log_torch_backend_autoload_once` 与
`finalize_diagnostic_outputs`。

### [#2079](https://github.com/hw-native-sys/simpler/pull/2079) 接通 dsv4 decode 驱动的日志等级；让 bind-phases 配方可填 · `+67/-9, 4f` · ✓

DeepSeek-V4 驱动从不调用 `configure_logging()`，因此主机与 device 两侧都被钉死在
TIMING——文档中的配方在 `task-submit` 已占下两块 die 之后才撞上
`unrecognized arguments: --log-level info`。同时把 `NAME`、`DEVICES`、`TIMEOUT`、
`RUN` 变成真正的配方字段，并拒绝已存在的日志路径，使一次重复运行不再静默毁掉上
一次的日志。

## HBG API

### [#2080](https://github.com/hw-native-sys/simpler/pull/2080) 拒绝 hbg 对有生产者的张量做标量访问 · `+306/-465, 25f` · ✓

`wait_for_tensor_ready` 的消费者分支拿一个只有 device 才推进的主机镜像去比一个被
初始化成任务自身 id 的值，于是恒为真，调用只能在 15 秒超时处结束。
`get_tensor_data` / `set_tensor_data` 现在以 `INVALID_ARGS` 失败并指名生产者。
移除 `last_consumer_local_id` 与 `completed_watermark`，顺带把一次每完成一次的
CAS 前缀遍历从调度器完成路径上拿掉。

## 远程 · L3

### [#2024](https://github.com/hw-native-sys/simpler/pull/2024) 递归式单属主 comm region 委派 · `+6286/-2396, 28f`

在既有的 W4.5 allocate/release 命令旁落地一条 W5a 控制路径（DRCT v1，命令 26），
使 L3 与 L4 可以委派一个单属主 region 而不改动公开的 create API。中间跳在严格的
路径前缀检查下拷贝一个有界暂存缓冲、且不拥有任何东西；只有 L2 chip 进程持有事务
表。为场景测试暴露了一个**私有** Worker 入口；命令 16/17 已退役。

## 测试基建

### [#2054](https://github.com/hw-native-sys/simpler/pull/2054) L2 分发器尊重被禁用的 xdist · `+119/-19, 3f`

改用 pytest 插件管理器状态而非包可导入性，因此显式禁用插件时 L2 子进程保持串行。
资源阶段的并发仍然可用。

### [#2083](https://github.com/hw-native-sys/simpler/pull/2083) 在 socket transport 构造完成后再注入对端 RST · `+60/-22, 1f`

在 transport 构造函数返回前一直持有已 accept 的测试 socket，然后显式注入对端
reset，使 progress-error 测试留在其预期的清理路径上，并去掉 SIGPIPE 测试里的固定
延时。关闭 #2053。

### [#2075](https://github.com/hw-native-sys/simpler/pull/2075) 让手动时钟在 rollback 中继续推进 · `+23/-9, 1f`

启动超时测试把逻辑时间上限压在 2 秒，于是 rollback 创建出的「当前时间 +10 秒」
截止点永远到不了。改为按请求的 sleep 间隔推进逻辑时间，而不是拿墙上时钟当判据。

### [#2074](https://github.com/hw-native-sys/simpler/pull/2074) 把 hbg submit-poison 谓词测试恢复到当前 fatal API · `+4/-4, 1f`

两个测试断言的 `OrchestratorState::fatal` 与 `SharedMemoryHeader::orch_error_code`
都已不存在——两个并行的改动无冲突地合入，导致 `test_hbg_submit_poison` 在 main 上
编译不过。

## 文档

### [#2065](https://github.com/hw-native-sys/simpler/pull/2065) 让 qwen skill 的 Path 0 保持为指针，并把门禁放在加锁之前 · `+11/-17, 1f`

Path 0 存在的意义只是指向仓内示例；#2041 把它扩成了两大段与示例 README 重复的
`task-submit` 块，还把 `onboard-arch-precheck` 挪进了 `task-submit --run` 里面
——在那里它要付排队等待、还要占一块 die，才能得到同样的拒绝结果。

## 构建 · CI

`pto_isa.pin` 是所有 kernel 编译所对的 PTO-ISA 版本的唯一真源，且被计入 cmake
cache stamp 与 `host_runtime` 的 ccache key。因此一次 bump 会让本地的 PTO-ISA
clone 和 `build/lib` 双双过期——需重跑 `pip install --no-build-isolation -e .`。

### [#2085](https://github.com/hw-native-sys/simpler/pull/2085) 将 pto-isa 固定版本升至 `96ba706c` · `+1/-1, 1f` · ✓

`be5ccb76` → `96ba706c`。PR 说明为空；pin 只记录版本号，不记录 PTO-ISA 内部改了什么。

### [#2111](https://github.com/hw-native-sys/simpler/pull/2111) 将 pto-isa 固定版本升至 `c0e28cfb` · `+1/-1, 1f` · ✓

`96ba706c` → `c0e28cfb`。PR 说明同样为空。
