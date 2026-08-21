# simpler —— 全部合入 PR（2026-08-14 ~ 2026-08-20）

窗口内合入的所有 PR 完整清单（内部 + 面向用户）。
`用户可见` ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-08-14.md` 中。
Size = `+added/-deleted, N files`。

## 总览

| PR | 标题 | 分类 | 用户可见 |
| --- | --- | --- | :---: |
| [#1935](https://github.com/hw-native-sys/simpler/pull/1935) | 跳过 device 运行时也写出 host phase records 产物 | DFX · profiling | ✓ |
| [#1934](https://github.com/hw-native-sys/simpler/pull/1934) | 文档：如何度量 host_build_graph 的 bind 路径 | DFX · profiling | ✓ |
| [#1930](https://github.com/hw-native-sys/simpler/pull/1930) | HBG：删除 `TensorCreateInfo` 的初值填充 | HBG · runtime | ✓ |
| [#1929](https://github.com/hw-native-sys/simpler/pull/1929) | 预热并发 Graph 录制 | HBG · Graph Execution | ✓ |
| [#1926](https://github.com/hw-native-sys/simpler/pull/1926) | 用 dispatch predicate 表达 DSv4 MoE tile 循环的控制流 | DeepSeek-V4 | ✓ |
| [#1924](https://github.com/hw-native-sys/simpler/pull/1924) | 反转 task 唤醒的被唤醒方 | Scheduler | — |
| [#1922](https://github.com/hw-native-sys/simpler/pull/1922) | DSv4 decode buffer 改为 device 侧初始化；约束 `hc_head_linear` | DeepSeek-V4 | ✓ |
| [#1921](https://github.com/hw-native-sys/simpler/pull/1921) | 把 DSv4 的 scale 读取从编排器移入 kernel | DeepSeek-V4 | ✓ |
| [#1914](https://github.com/hw-native-sys/simpler/pull/1914) | test(a5)：不再与发布窗口竞争地判定死锁头 | Scheduler | — |
| [#1913](https://github.com/hw-native-sys/simpler/pull/1913) | test(a5)：不再与握手竞争地断言 reclaim 发布协议 | Scheduler | — |
| [#1912](https://github.com/hw-native-sys/simpler/pull/1912) | HBG：让 dispatch predicate 贯穿 Graph Execution | HBG · Graph Execution | ✓ |
| [#1911](https://github.com/hw-native-sys/simpler/pull/1911) | dfx：在 host dep-gen 中捕获外层 Graph task | DFX · profiling | ✓ |
| [#1909](https://github.com/hw-native-sys/simpler/pull/1909) | 把 C++ span 名字钉在层级阶梯上，并停止重复书写 | DFX · tracing | — |
| [#1907](https://github.com/hw-native-sys/simpler/pull/1907) | 让诊断开关与其生效值一致 | DFX · profiling | ✓ |
| [#1906](https://github.com/hw-native-sys/simpler/pull/1906) | SDMA 预热把卡打故障时让 `Worker.init()` 失败 | Platform | ✓ |
| [#1904](https://github.com/hw-native-sys/simpler/pull/1904) | HBG：优化 Definition 构造与查找 | HBG · Graph Execution | — |
| [#1902](https://github.com/hw-native-sys/simpler/pull/1902) | L3 依赖推断中区分同一 backing 的不相交视图 | Remote L3 · CommDomain | ✓ |
| [#1900](https://github.com/hw-native-sys/simpler/pull/1900) | DeepSeek-V4 FLASH decode 以 Graph 形态跑在 host_build_graph 上 | DeepSeek-V4 | ✓ |
| [#1898](https://github.com/hw-native-sys/simpler/pull/1898) | 让 SPMD paged attention 在 A5 上以 a2a3 的 shape 运行 | Examples · kernels | ✓ |
| [#1897](https://github.com/hw-native-sys/simpler/pull/1897) | 让 Graph 录制与外层提交重叠 | HBG · Graph Execution | ✓ |
| [#1896](https://github.com/hw-native-sys/simpler/pull/1896) | 每次 `Worker` init 预热一次 SDMA 控制面 | Platform | ✓ |
| [#1895](https://github.com/hw-native-sys/simpler/pull/1895) | HBG：把 completion mailbox 移入 device-only 区 | HBG · runtime | — |
| [#1894](https://github.com/hw-native-sys/simpler/pull/1894) | HBG：把 runtime arena 划分为拷贝区与非拷贝区 | HBG · runtime | — |
| [#1893](https://github.com/hw-native-sys/simpler/pull/1893) | 用拓扑位置而非所在处理器命名 L3 | DFX · tracing | ✓ |
| [#1892](https://github.com/hw-native-sys/simpler/pull/1892) | CI：集中管理带上限的 APT 安装 | CI | — |
| [#1891](https://github.com/hw-native-sys/simpler/pull/1891) | 给 DFX 统一的多轮契约并同步其文档 | DFX · profiling | ✓ |
| [#1889](https://github.com/hw-native-sys/simpler/pull/1889) | HBG：把大 scheduler 队列放到 arena 尾部 | HBG · runtime | — |
| [#1887](https://github.com/hw-native-sys/simpler/pull/1887) | HBG：teardown 时上报 ready 队列占用高水位 | HBG · runtime | — |
| [#1886](https://github.com/hw-native-sys/simpler/pull/1886) | 让 `ext.` 保留命名空间不受我们自己的推断侵蚀 | DFX · tracing | ✓ |
| [#1885](https://github.com/hw-native-sys/simpler/pull/1885) | HBG：删除对保留展开的 graph-affine 回放 | HBG · Graph Execution | — |
| [#1884](https://github.com/hw-native-sys/simpler/pull/1884) | HBG：把 Graph 执行存储从外层 task 的 heap 中切出 | HBG · Graph Execution | — |
| [#1883](https://github.com/hw-native-sys/simpler/pull/1883) | 把 domain 命令线格式与 descriptor 分开版本化 | Remote L3 · CommDomain | — |
| [#1882](https://github.com/hw-native-sys/simpler/pull/1882) | 为每个未知 attachment 枚举命名并覆盖无 adapter 的行 | Remote L3 · CommDomain | ✓ |
| [#1881](https://github.com/hw-native-sys/simpler/pull/1881) | CI：整合 DFX、clang-tidy 与缓存的后续项 | CI | — |
| [#1880](https://github.com/hw-native-sys/simpler/pull/1880) | 按网络跳数命名 L4 及以上，并收敛 #1877 的评审意见 | DFX · tracing | ✓ |
| [#1879](https://github.com/hw-native-sys/simpler/pull/1879) | 携带 Global CommDomain 的 attachment 元数据 | Remote L3 · CommDomain | — |
| [#1877](https://github.com/hw-native-sys/simpler/pull/1877) | 按发出它的层级重命名 span family | DFX · tracing | ✓ |
| [#1874](https://github.com/hw-native-sys/simpler/pull/1874) | 在 HBG 提交之间共享 Graph Definition | HBG · Graph Execution | — |
| [#1869](https://github.com/hw-native-sys/simpler/pull/1869) | 缓存并并行化 scene test kernel | Build · test tooling | ✓ |
| [#1868](https://github.com/hw-native-sys/simpler/pull/1868) | HBG：用一个轮转记录池为 prepare 路径计时 | DFX · profiling | ✓ |
| [#1867](https://github.com/hw-native-sys/simpler/pull/1867) | CI：动态分配 A5 设备 | CI | — |
| [#1866](https://github.com/hw-native-sys/simpler/pull/1866) | 删除未使用的 HBG fanin 就绪辅助函数 | HBG · runtime | — |
| [#1865](https://github.com/hw-native-sys/simpler/pull/1865) | CI：给 a2a3 硬件 ctest 运行加上单测超时 | CI | — |
| [#1864](https://github.com/hw-native-sys/simpler/pull/1864) | 删除一处死守卫，并写明 `release_buffer` 隐含的两个事实 | Buffers · regions | — |
| [#1862](https://github.com/hw-native-sys/simpler/pull/1862) | 让两处合并后的守卫说清它们真正守护什么 | DFX · tracing | — |
| [#1858](https://github.com/hw-native-sys/simpler/pull/1858) | standalone 场景排除 import 进来的类 | Build · test tooling | ✓ |
| [#1857](https://github.com/hw-native-sys/simpler/pull/1857) | 给 native overlap 证明补上流水线级负控 | DFX · profiling | — |
| [#1852](https://github.com/hw-native-sys/simpler/pull/1852) | a2a3：所有运行共用一对 AICore/AICPU stream | Scheduler | — |
| [#1851](https://github.com/hw-native-sys/simpler/pull/1851) | 在写入方运行期间即排空 sim device-log 捕获管道 | Build · test tooling | — |
| [#1850](https://github.com/hw-native-sys/simpler/pull/1850) | 加固 Buffer 释放路径的属主侧与消费者侧 | Buffers · regions | ✓ |
| [#1847](https://github.com/hw-native-sys/simpler/pull/1847) | 把 dispatch 表的生命周期约束到当前活跃 callable | Scheduler | ✓ |
| [#1846](https://github.com/hw-native-sys/simpler/pull/1846) | 对齐 host 与 device 的 L4 泳道时钟 | DFX · profiling | ✓ |
| [#1845](https://github.com/hw-native-sys/simpler/pull/1845) | 让 host logging 的消费方自包含 | DFX · tracing | — |
| [#1843](https://github.com/hw-native-sys/simpler/pull/1843) | 将 PTO-ISA 升到 f51c92f | Examples · kernels | — |
| [#1838](https://github.com/hw-native-sys/simpler/pull/1838) | DeepSeek-V4 FLASH 完整 43 层 decode 网络作为 EP2 scene test | DeepSeek-V4 | ✓ |
| [#1837](https://github.com/hw-native-sys/simpler/pull/1837) | 删除 HBG 中已死的回收路径 | HBG · runtime | ✓ |
| [#1835](https://github.com/hw-native-sys/simpler/pull/1835) | worker-chip region 清理重放 | Buffers · regions | ✓ |
| [#1833](https://github.com/hw-native-sys/simpler/pull/1833) | feat(a5)：用 host graph execution 跑 qwen3 decode | Examples · kernels | ✓ |
| [#1829](https://github.com/hw-native-sys/simpler/pull/1829) | CI：仅在 clang-tidy 需要时于 pre-commit 中构建工程 | CI | — |
| [#1826](https://github.com/hw-native-sys/simpler/pull/1826) | comm_hccl 的 MemSetAccess 调用点遵循 `ASCEND_RT_VISIBLE_DEVICES` | Remote L3 · CommDomain | ✓ |
| [#1824](https://github.com/hw-native-sys/simpler/pull/1824) | 统一 host trace 时钟与 STRACE 格式 | DFX · tracing | ✓ |
| [#1823](https://github.com/hw-native-sys/simpler/pull/1823) | CI：精简 per-PR 的模拟器场景覆盖 | CI | — |
| [#1822](https://github.com/hw-native-sys/simpler/pull/1822) | 将 region 同步访问迁到 region 原生原语上 | Buffers · regions | — |
| [#1818](https://github.com/hw-native-sys/simpler/pull/1818) | feat(a5)：把 qwen3_14b_decode 移植到 tensormap_and_ringbuffer | Examples · kernels | ✓ |
| [#1814](https://github.com/hw-native-sys/simpler/pull/1814) | 分类 TMR 的平台差异 | Platform | — |
| [#1813](https://github.com/hw-native-sys/simpler/pull/1813) | 跨架构共享 HBG Graph Execution | HBG · Graph Execution | — |
| [#1812](https://github.com/hw-native-sys/simpler/pull/1812) | 约束 a2a3 与 a5 上 early-dispatch 队列的溢出行为 | Scheduler | ✓ |
| [#1811](https://github.com/hw-native-sys/simpler/pull/1811) | 从既有 trace 证明 native decode 的重叠 | DFX · profiling | ✓ |
| [#1807](https://github.com/hw-native-sys/simpler/pull/1807) | 在两次代码发布之间复用 AICore stream | Scheduler | — |
| [#1804](https://github.com/hw-native-sys/simpler/pull/1804) | HBG：图节点随物化增量激活 | HBG · Graph Execution | ✓ |
| [#1797](https://github.com/hw-native-sys/simpler/pull/1797) | 为 host_build_graph 运行时提供 benchmark | Build · test tooling | ✓ |
| [#1624](https://github.com/hw-native-sys/simpler/pull/1624) | 通过 mailbox 分发 MPI worker 组 | Remote L3 · CommDomain | ✓ |
| [#1623](https://github.com/hw-native-sys/simpler/pull/1623) | 支持由 mpirun 拉起的跨机 L3 worker | Remote L3 · CommDomain | ✓ |
| [#1575](https://github.com/hw-native-sys/simpler/pull/1575) | a5：安全地批量发布 reclaim 水位 | Scheduler | — |

共 74 个 PR;其中 41 个对外可见(#1623 #1624 #1797 #1804 #1811 #1812 #1818 #1824
#1826 #1833 #1835 #1837 #1838 #1846 #1847 #1850 #1858 #1868 #1869 #1877 #1880
#1882 #1886 #1891 #1893 #1896 #1897 #1898 #1900 #1902 #1906 #1907 #1911 #1912
#1921 #1922 #1926 #1929 #1930 #1934 #1935)。

## DeepSeek-V4 FLASH decode

### [#1838](https://github.com/hw-native-sys/simpler/pull/1838) Add: DeepSeek-V4 FLASH full 43-layer decode network as an EP2 scene test · `+266548/-2, 373f` · ✓

从 pypto-lib 移植完整的 DSv4 FLASH decode forward，作为第一个从 pypto 采集的分布式
示例：2 die 上的 level-3 scene test，含专家并行 MoE dispatch/combine 和经 comm
domain 的 TP2 LM head。7.8k 行采集来的 chip 编排、367 个 incore kernel，以及覆盖
80 个网络参数的确定性 fixture。a2a3 · TMR。

### [#1900](https://github.com/hw-native-sys/simpler/pull/1900) Add: DeepSeek-V4 FLASH decode on host_build_graph, in Graph form · `+23764/-187, 33f` · ✓

同一网络在 host_build_graph 上的版本，decoder layer 循环被改写为每次迭代一个
`rt_submit_graph` —— 只录制一次 744 节点 Definition，启动时 host 侧提交 1131 个
task 而非 15991 个。附带四项运行时改动：`GraphTaskArgs` 作为 Graph 边界类型、
允许在 Graph body 内 `alloc_tensors`、`SIMPLER_SKIP_DEVICE_RUN`，以及 close 路径
子进程回收的 60 秒独立预算。

### [#1921](https://github.com/hw-native-sys/simpler/pull/1921) Refactor: move DSv4 scale reads from the orchestrator into the kernels · `+212/-472, 26f` · ✓

30 处对 `hc_attn_scale_*` / `hc_ffn_scale_*` 的 `get_tensor_data` 读取搬的是数据而
非控制流。编排改为把 scale 视图作为额外 tensor 输入传入，由各 `kernel_entry` 自行
从 GM 读取。TMR 与 HBG 在这里保持逐字节一致。

### [#1922](https://github.com/hw-native-sys/simpler/pull/1922) Fix: initialize DSv4 decode buffers on device and bound `hc_head_linear` to valid rows · `+390/-11590, 14f` · ✓

把 6 处编排侧 `set_initial_value(0)` 换成 device 侧初始化（新增
`hc_head_mixes_zero` AIV kernel 并显式定序），并把 `hc_head_linear` 的两个
`x_flat` TLOAD 视图约束为 `clamp(t_dim - row_base, 0, 16)` —— 原来硬编码的 16 行
视图会越界读取第 8-15 行，HBG 的精确大小分配把它暴露为 MTE 故障，而 TMR 的 bump
分配把同一 kernel bug 掩盖了。同时删除未参与构建的非 Graph HBG 编排。

### [#1926](https://github.com/hw-native-sys/simpler/pull/1926) Refactor: express the DSv4 MoE tile-loop control flow as dispatch predicates · `+447/-250, 11f` · ✓

最后 10 处对 task 产出 tensor 的编排侧读取，变成静态 tile 网格 + 每 task 的
dispatch predicate（`recv_count_out[expert][0] > t0`），`valid_rows` 变成 kernel
侧的 GM 读取。`decode_fwd_graph.cpp` 至此不含任何运行时特有改写。TMR ring heap
增至 2 GiB 与 HBG 对齐。

## host_build_graph — Graph Execution

### [#1912](https://github.com/hw-native-sys/simpler/pull/1912) HBG: carry dispatch predicates through Graph Execution · `+1634/-65, 18f` · ✓

带 predicate 的 task 被录进 Graph 时曾会让整次录制被标为不支持。operand 现在按
"分类来源 + 元素索引"录制，并在 materialize 时重绑定。新增
`graph_predicated_dispatch` 场景（a2a3、a5）；`predicated_dispatch` 补上 a5 版本。

### [#1897](https://github.com/hw-native-sys/simpler/pull/1897) Update: overlap Graph recording with outer submissions · `+2418/-478, 29f` · ✓

`graph_begin` 一旦算出身份哈希就发布 zero-heap shell，由常驻 worker 从自有参数中
录制 body；延迟的 heap 预留在下一个 barrier 处 finalize。由于 shell 已进入 task
序列，遇到不支持的构造现在 latch `PTO2_ERROR_INVALID_ARGS` 而不再回退。

### [#1929](https://github.com/hw-native-sys/simpler/pull/1929) Update: prewarm concurrent Graph recording · `+1094/-449, 21f` · ✓

不同 Graph 身份可在提交线程继续推进的同时并发录制；常见的四录制器场景被预热并可
增长到 Definition 上限，延迟 shell 在编排结束时按程序序 finalize。

### [#1874](https://github.com/hw-native-sys/simpler/pull/1874) Update: share Graph Definitions across HBG submissions · `+649/-110, 17f` · —

每个不同的 Definition 每次运行只上传一次，各 Graph 提交引用保留的 device 对象，
在保持内容校验与 affine 复用的前提下移除 Graph 执行中的重复 Definition 存储。

### [#1904](https://github.com/hw-native-sys/simpler/pull/1904) HBG: optimize Definition construction and lookup · `+309/-93, 4f` · —

编排器侧的 Definition 构建与缓存查找优化；无对外接口变化。

### [#1885](https://github.com/hw-native-sys/simpler/pull/1885) HBG: drop graph-affine replay of a retained expansion · `+200/-511, 8f` · —

affine 回放路径只可能跨 bind 命中，而本运行时并不允许这种复用，所以它在设计上就
不可达。删除 patch 表后每次展开的存储减少 16,384 字节（qwen3-14B heap 高水位
128.3 MB → 127.7 MB）。

### [#1884](https://github.com/hw-native-sys/simpler/pull/1884) HBG: carve Graph execution storage from the outer task's heap · `+291/-326, 21f` · —

执行存储从 40 块独立的保留 device 分配挪进外层 GRAPH task 自己的 heap 块。
qwen3-14B `graph_upload` 冷启动开销由 12.877 ms 降到 0.652 ms，控制面冷启动由
17.06 ms 降到 2.20 ms，Graph 运行不再有首次 bind 的额外惩罚。

### [#1813](https://github.com/hw-native-sys/simpler/pull/1813) Refactor: share HBG Graph Execution across architectures · `+1008/-2990, 19f` · —

逐字节相同的 Graph cache、materialization 与 host state 代码移入公共 HBG 组件，
针对各架构的原生 include 树分别编译。Fixes #1737。

### [#1804](https://github.com/hw-native-sys/simpler/pull/1804) HBG: activate graph nodes incrementally as they materialize · `+502/-84, 9f` · ✓

根节点一物化即路由，而不必等整张图展开完，消除了每层约 530 µs 所有 AICore 空转的
窗口 —— 同时修复了最大图上的 `sched_error_code=5 INVALID_ARGS` 故障（qwen3-14B
40 层 host-graph decode 由 0/6 变 6/6）。

## host_build_graph — runtime 与 arena

### [#1894](https://github.com/hw-native-sys/simpler/pull/1894) HBG: partition the runtime arena into copy and no-copy zones · `+586/-234, 20f` · —

三个连续分区（host-only / copied / device-only）让 bind 变成对一段边界由 layout
字段给出的区间做单次 `copy_to_device`。Vyukov 队列的序号斜坡与
`PTO2SchedulerState` 改为在 device 侧播种而非上传：`arena_h2d` 由 2,242,048 降到
262,976 字节（-88.3%）。

### [#1895](https://github.com/hw-native-sys/simpler/pull/1895) HBG: move the completion mailbox into the device-only zone · `+189/-28, 10f` · —

剩余 262,272 字节的 mailbox 移到 device 侧，由
`AICoreCompletionMailbox::init_empty()` 在 boot 时清零 head、tail 及每个槽位的
`seq`，堵住原先靠 host memset 覆盖的发布窗口。`arena_h2d` 由 262,976 降到 704
字节。

### [#1889](https://github.com/hw-native-sys/simpler/pull/1889) HBG: place the big scheduler queues at the arena's tail · `+42/-26, 6f` · —

预留顺序显式化，上传边界改为由 layout 字段承载而非推断得出。无行为变化；为上面
两项改动铺路。

### [#1887](https://github.com/hw-native-sys/simpler/pull/1887) HBG: report ready-queue occupancy high-water at teardown · `+102/-19, 8f` · —

每个队列记录 `max_occupancy`，`print_queues()` 每次运行在 LOG_TIMING 上报一次
pushes / 高水位 / 容量。qwen3-14B 的峰值占用为 107（容量 8192），即上传的斜坡有
98.7% 从未被读取。

### [#1930](https://github.com/hw-native-sys/simpler/pull/1930) HBG: drop the `TensorCreateInfo` initial-value fill · `+62/-74, 5f` · ✓

`set_initial_value` 在所有 HBG 路径上都会把编排器打挂 —— 填充目标是 host 无法访问
的 GM heap device 地址。选择删除而非让它在运行期失败，使得使用它的编排编译不过。
TMR 保留该填充。

### [#1837](https://github.com/hw-native-sys/simpler/pull/1837) Refactor: remove dead HBG reclamation paths · `+751/-1468, 43f` · ✓

HBG 在 device 调度开始前就构建完整张图，因此分配期间不可能有回收水位推进。task
槽位、graph heap 与 TensorMap 容量改为只增不回收，并给出指明具体资源的诊断，
不再指向 TMR 专属的 `PTO2_RING_DEP_POOL`。Fixes #1720。

### [#1866](https://github.com/hw-native-sys/simpler/pull/1866) Refactor: remove unused HBG fanin readiness helper · `+22/-32, 6f` · —

删除两个架构 HBG scheduler 中零调用者的 `fanin_satisfied`，并修正 fanin 注释。
Fixes #1719。

## Scheduler 与分发

### [#1924](https://github.com/hw-native-sys/simpler/pull/1924) Update: reversing the task wake-up wakee · `+30/-12, 6f` · —

两个架构 HBG `pto_scheduler.h` 中唤醒方向的调整，并同步更新
`RUNTIME_LOGIC.md` / `SUBMIT_BY_CLUSTER.md`。

### [#1812](https://github.com/hw-native-sys/simpler/pull/1812) Fix: bound early-dispatch queue overflow on a2a3 and a5 · `+325/-38, 12f` · ✓

`push_batch_tagged` 把任何非零 Vyukov 序号差都当作瞬态并重试，于是队列满时会让
发起的 AICPU scheduler 线程无出口地自旋。per-shape 候选队列同时由 64 增至 256。

### [#1575](https://github.com/hw-native-sys/simpler/pull/1575) a5: batch reclaim watermark publication safely · `+823/-72, 17f` · —

非阻塞路径上每 16 次本地推进批量发布一次 `last_task_alive`；只有在 10 ms 没有回收
进展后才把压力提升到 productive-loop 握手，并要求新鲜的 ack 才做结构性死锁判定。
在 request/ack 接线验证通过之前不启用批量发布。

### [#1852](https://github.com/hw-native-sys/simpler/pull/1852) a2a3: submit every run on one AICore/AICPU stream pair · `+878/-858, 14f` · —

`RunStreamSlots` 收敛为 `RunStreamPair`：stream 复用改以代码发布为键之后，按槽位
分组的 stream 集合不再必要。该 pair 由 launch 而非 preparation 就绪，且只有提交它
的那次运行可以退休它。

### [#1807](https://github.com/hw-native-sys/simpler/pull/1807) Fix: reuse AICore streams between code publications · `+389/-115, 14f` · —

在没有新的子代码上传期间，保留已证明完成的 per-slot AICore stream；在唯一的
AICore H2D 发布点把所有槽位标记为陈旧。Fixes #1791。

### [#1847](https://github.com/hw-native-sys/simpler/pull/1847) Fix: bound the dispatch table's lifetime to the active callable · `+210/-107, 13f` · ✓

`Runtime::func_id_to_addr_` 只在构造函数里清过一次，因此已注销 callable 遗留的
表项会在整个 Runtime 生命周期存活并指向可被重新分配的 GM —— 而它是被当作代码执行
的。表现为 PC 落在数据区的 AICore UB 越界（#1489）。

### [#1913](https://github.com/hw-native-sys/simpler/pull/1913) test(a5): assert the reclaim-publication handshake without racing it · `+124/-58, 1f` · —

四个 `WiringTest.*PressurePublishesWithheldProgress` 用例实际断言的是主线程能在
被阻塞线程的 500 ms 兜底期内被调度到，这在无关 PR 上反复染红
`ut (macos-latest)`。改写为三条可单线程断言的事实。

### [#1914](https://github.com/hw-native-sys/simpler/pull/1914) test(a5): classify the deadlock head without racing the publication window · `+12/-13, 1f` · —

两个死锁判定用例上的同类 flake：把两个编排器与 scheduler 的 mask 解绑，使结构性
检查在自旋的第一次判定 pass 就被激活，两个用例从 10-526 ms 的竞争降到 22 ms。

## 示例与 kernel

### [#1818](https://github.com/hw-native-sys/simpler/pull/1818) feat(a5): port qwen3_14b_decode to tensormap_and_ringbuffer · `+34417/-2, 100f` · ✓

40 层 Qwen3-14B decode 示例上 A5，并在 A5 硅片上通过 golden（RTOL=5e-2 /
ATOL=1e-1）。与 a2a3 的五处差异：`set_core_num`、受限的 `pipe_barrier` 参数、
18 个 AIC kernel 中 matmul Left tile 改 ColMajor、以软 `SYNCALL<Soft, Mix>` 替换
硬 FFTS，以及 `ring_dep_pool=65536`。

### [#1833](https://github.com/hw-native-sys/simpler/pull/1833) feat(a5): run qwen3 decode with host graph execution · `+2163/-0, 3f` · ✓

同一用例的 a5 `host_build_graph` 形态，新增 `decode_fwd_layers.cpp` 及其 scene
test。

### [#1898](https://github.com/hw-native-sys/simpler/pull/1898) Fix: run SPMD paged attention on A5 at the a2a3 shapes · `+73/-40, 6f` · ✓

A5 移植版驱动 PTO-ISA TPUSH/TPOP 管道的两个 kernel 缺陷：FIFO 被声明为
`DIR_C2V`/`DIR_V2C`（走片上 VEC_FIFO 路径，完全忽略 GM 基址），以及 Cube 用
`TILE_NO_SPLIT` 弹出 `pij`，跳过了双 lane 同步。结果是任何非零 query 都算错，
且超过 `FIFO_DEPTH` 个 KV block 就挂死。Closes #1816。

### [#1843](https://github.com/hw-native-sys/simpler/pull/1843) Update: bump PTO-ISA to f51c92f · `+14/-9, 2f` · —

pin 升级及对应的 `paged_attention_parallel.cpp` 调整。

## Remote L3、MPI 与 CommDomain

### [#1623](https://github.com/hw-native-sys/simpler/pull/1623) Add: support mpirun-launched multi-host L3 workers · `+1718/-78, 11f` · ✓

`add_mpirun_worker_group` 注册由父进程独有的一个 `mpirun` 拉起的、每主机一 rank
的组；Global CommDomain 的 `ALLOC_DOMAIN` 并发扇出，descriptor 在 rank 侧经 MPI
集合通信交换，跳过 L4 import 阶段。新增 `global_tload_mpirun_l3` L4 示例在硬件上
验证。

### [#1624](https://github.com/hw-native-sys/simpler/pull/1624) Add: dispatch MPI worker groups through mailbox · `+3061/-428, 32f` · ✓

组的 task 与控制流量走具名的 rank-0 共享内存 mailbox —— 一次 MPI bcast 出、
gather 回 —— 整组的 `submit_next_level_group` 批成一个 PER_RANK 信封。rank 0 在
请求间隙 park 在 futex 上而不是占住一个核。

### [#1879](https://github.com/hw-native-sys/simpler/pull/1879) Add: carry Global CommDomain attachment metadata · `+568/-9, 6f` · —

带版本的 per-node/rank attachment 矩阵，在 PREPARE_EXPORT 阶段序列化并在 import
与 commit 中复用，adapter 元数据在 MPI 与非 MPI 路径上都从 endpoint capability
解析。rank 成员关系不变。

### [#1882](https://github.com/hw-native-sys/simpler/pull/1882) Fix: name every unknown attachment enum and cover the adapter-less row · `+146/-6, 4f` · ✓

`adapter_kind` / `adapter_profile` 的转换现在像 `address_space` / `role` 一样指明
出错字段；新增双机测试固定了"某节点访问另一台机器的 rank 因而没有 adapter"这一
混合行。

### [#1883](https://github.com/hw-native-sys/simpler/pull/1883) Refactor: version the domain command wire apart from the descriptor · `+75/-11, 2f` · —

`GLOBAL_DOMAIN_COMMAND_VERSION` 现在管辖 Python 两端自有的四个 L4↔L3 控制命令，
`GLOBAL_DOMAIN_VERSION` 留给跨语言的 descriptor。二者都为 2，线格式无变化。

### [#1826](https://github.com/hw-native-sys/simpler/pull/1826) Fix: honor `ASCEND_RT_VISIBLE_DEVICES` at comm_hccl MemSetAccess sites · `+102/-15, 4f` · ✓

`aclrtMemAccessDesc::location.id` 在 driver 可见空间中被消费，必须做翻译；而其
兄弟字段 `aclrtPhysicalMemProp::location.id` 不能翻译。修正三处调用点，把这种
逐字段的不对称记入 `acl_hal_device.h`，并新增覆盖两层 device id 的 comm-domain ST
用例。

### [#1902](https://github.com/hw-native-sys/simpler/pull/1902) Fix: separate disjoint views of one backing in L3 dependency inference · `+810/-133, 10f` · ✓

`infer_deps` 只用 `hash(buffer.identity)` 作键并丢掉了视图偏移，于是同一 backing
的每个视图都会解析成其它视图的 producer。TensorMap 现在按键保存所有仍然存活的
last-writer，并运行 L2 的重叠级联（先包围盒范围，再逐维求交）。修复
pypto#2448 的死锁。

## Buffer 与 region

### [#1850](https://github.com/hw-native-sys/simpler/pull/1850) Fix: harden the Buffer release path on the owner and consumer sides · `+339/-41, 10f` · ✓

四个只在失败路径上暴露的缺陷：`submit_sub`/`submit_sub_group` 从不记录 touched
identity；被 abandon 的运行所持 buffer 会绕过在飞检查；`Buffer.close()` 无法重试
失败的 unlink；`ImportRegistry` 在映射真正消失之前就把条目丢掉。

### [#1864](https://github.com/hw-native-sys/simpler/pull/1864) Fix: drop a dead guard and state two facts `release_buffer` left implicit · `+35/-19, 1f` · —

删除一处不可能触发的 `handle._resources is None` 守卫，并写明"先 unlink 后失败"
的窗口以及 `_record_touched_identities` 的定序理由。

### [#1835](https://github.com/hw-native-sys/simpler/pull/1835) Fix: worker-chip region cleanup replay · `+108/-13, 5f` · ✓

新增与用户可见的 `_released` 分离的、由 cleanup 拥有的 chip 释放追踪，使 close
重放可以重试 native host mapping 的关闭，而不会把同一个 chip region 释放两次。
#1770 的后续项。

### [#1822](https://github.com/hw-native-sys/simpler/pull/1822) Refactor: region sync access onto region-native primitives · `+1111/-370, 6f` · —

把 native 映射区访问中心迁到中立后端（`RegionMapping` / `RegionEntry` /
`RegionRegistry` / `RegionLease` / `RegionHandle`），由一个 registry 拥有所有映射
区，Python 侧拆成职责互不重叠的三层。调用形态不变；`_worker_host_mapped_*`
绑定作为兼容面保留。

## DFX — tracing 与 span 词表

### [#1877](https://github.com/hw-native-sys/simpler/pull/1877) Rename span families to the level that emits them · `+566/-288, 38f` · ✓

`l3.*` 由与层级无关的代码发出，所以 L4 进程也把 span 标成 `l3.`，而
`simpler_run*` 根本不含层级。两个 family 现在都以取自
`python/simpler/worker_level.py` 的层级词开头；`ext.<producer>.` 保留给外部生产
者。Fixes #1793。

### [#1893](https://github.com/hw-native-sys/simpler/pull/1893) Name L3 by its topology position, not by the processor it runs on · `+185/-130, 14f` · ✓

`host` 同时命名处理器和 L3。层级词改为 `node`（`WorkerLevel.host` → `node`、
`SceneTestLevel.HOST` → `NODE`、41 处 span 字面量），450+ 个处理器语义的标识符
原样不动。

### [#1880](https://github.com/hw-native-sys/simpler/pull/1880) Name L4 and above by network hop, and close the #1877 review · `+656/-497, 41f` · ✓

转换剩余的 `pod` 拼写 —— `SceneTestLevel.POD` → `NETWORK1`、复合 action、
`_st-pod.yml`、`l4_pod` 场景目录、fixture 和 job 名 —— 同时 runner `.env` 的
`POD_*` 键仍被接受并以 `NETWORK1_*` 导出。另修复 `set_level_prefix` 中一处悬垂的
名字指针。

### [#1886](https://github.com/hw-native-sys/simpler/pull/1886) Close the `ext.` reserved namespace against our own inference · `+386/-88, 4f` · ✓

外部生产者的 span 曾能改名泳道、拆分线程，或让某进程被标注成我们的。role 推断与
泳道拆分现在会过滤该 family，进程标签新增第三个分支。`legacy_spans` →
`invocation_spans`；不再支持读取归档日志。

### [#1909](https://github.com/hw-native-sys/simpler/pull/1909) Pin the C++ span names to the ladder, and stop writing them twice · `+41/-9, 2f` · —

`test_scheduler.cpp` 中 8 处字面 span 名改为取自
`host_span_name(HostSpan::…)`，`host_span_names.h` 的 pre-bind 默认词被钉在
`WorkerLevel` 上 —— 一个过期的 `EXPECT_FALSE(captured_host_span("host.…"))` 会
"空洞通过"，那是重命名可能造成的最坏结果。

### [#1824](https://github.com/hw-native-sys/simpler/pull/1824) Fix: unify host trace clocks and STRACE formatting · `+390/-134, 17f` · ✓

host 日志改用单调 span 时钟打时间戳，每进程发一条 wall-clock 锚点；结构化 span
统一经 `HostLogger` 输出，由其独占 STRACE 语法。对应 #1792 的第 1、2 项。

### [#1845](https://github.com/hw-native-sys/simpler/pull/1845) Fix: make host logging consumers self-contained · `+1095/-891, 65f` · —

移除独立的 logger 产物，把进程自有的状态绑定进每个消费方的私有实现，并由一份共享
的 CMake 源码列表编译。对应 #1792 的第 4 项。

### [#1862](https://github.com/hw-native-sys/simpler/pull/1862) Fix: make two merged guards say what they actually guard · `+54/-9, 4f` · —

修正 #1845 与 #1857 遗留的四处问题 —— 一处误述的 callable id 冲突理由、一个断言了
项目打算移除的 fallback 的测试臂、缺失的 `set_host_log_state` 声明，以及一处被
`ChipWorker::init` 类型 `static_assert` 取代的同义反复地址检查。无行为变化。

## DFX — profiling、泳道与产物

### [#1868](https://github.com/hw-native-sys/simpler/pull/1868) HBG: time the prepare path from one rotating record pool · `+2537/-478, 44f` · ✓

bind 阶段与 host 编排器各自缓存同一批计时 —— 每次操作 4 次读时钟，而这条路径正是
被测对象。现在由一个带 kind 标签的 `HostPhaseRecord` 池（此处 32 B；#1897 加入生产者 tid 后为 40 B）服务三种视图：
LOG_TIMING 计数器、chip 泳道的 host lane，以及 `host_phase_records.jsonl`。三个
H2D 传输获得带字节数的独立泳道 lane。

### [#1846](https://github.com/hw-native-sys/simpler/pull/1846) Fix: align host and device L4 swimlane clocks · `+1732/-63, 34f` · ✓

用 endpoint anchor group 与最小 RTT 采样做 host/device 时钟关联，支持 A3 与 A5 的
计数器频率，标定不完整时给出因果合成结果，并在创建输出文件前拒绝混合时钟域。

### [#1935](https://github.com/hw-native-sys/simpler/pull/1935) Fix: write the host phase records artifact when the device run is skipped · `+92/-23, 7f` · ✓

唯一写 `host_phase_records.jsonl` 的调用点落在 device-run 路径上，于是
`SIMPLER_SKIP_DEVICE_RUN` —— 其全部目的就是度量 host 路径 —— 反而把它丢掉了。写入
移到 `DeviceRunnerBase`，"只写一次"的规则移入 store。

### [#1934](https://github.com/hw-native-sys/simpler/pull/1934) docs: how to measure the host_build_graph bind path · `+282/-1, 4f` · ✓

把控制面定义为 `host_orch + graph_upload + relocate + sm_h2d + arena_h2d` ——
是成本份额之和而非一段区间 —— 并记录了四个各自都能得出"自信但错误"结论的陷阱，
以及 `upstream/main` 的参考区间。

### [#1891](https://github.com/hw-native-sys/simpler/pull/1891) Fix: give DFX one multi-round contract and re-sync its documentation · `+448/-217, 13f` · ✓

`--rounds > 1` 的门禁存在三份互相矛盾的副本；两个入口现在都通过唯一的
`_effective_diagnostic_options` 解析全部六个开关。缺少 `--enable-chip-swimlane`
的 `--enable-swimlane-overhead` 会被当作用法错误拒绝。chip swimlane 文档已对照
实现重新核对。

### [#1907](https://github.com/hw-native-sys/simpler/pull/1907) Fix: align diagnostic flags with effective values · `+98/-13, 5f` · ✓

把 pytest 对 L3 chip swimlane 的拒绝限定在单轮运行，分配输出前缀时把 swimlane
overhead 也当作诊断，并删除失效的 dep-gen 告警参数。

### [#1911](https://github.com/hw-native-sys/simpler/pull/1911) dfx: capture outer Graph tasks in host dep-gen · `+170/-22, 4f` · ✓

a2a3 与 a5 的 host dep-gen 通过正常的 fan-in 标注路径捕获运行时可见的外层 Graph
提交，capture 记录在成功与失败时都会关闭。回归断言现在只选取运行后产物。

### [#1811](https://github.com/hw-native-sys/simpler/pull/1811) Support: prove native decode overlap from the existing trace · `+564/-33, 9f` · ✓

`--assert-native-overlap` 让分阶段 native lane 的并发声明可从捕获日志中被机器
校验，`--require-hidden-prepare` 提供更强的断言。depth-0 span 互相重叠的线程会按
pipeline slot 拆成多条泳道 lane，修正 Perfetto 的虚假嵌套。

### [#1857](https://github.com/hw-native-sys/simpler/pull/1857) Test: give the native-overlap proof a pipeline-level negative control · `+214/-49, 2f` · —

该证明此前只有分析器级的负控，且其"关闭条件"恰好就是"跳过条件"。三个提交循环现在
共用同一个 driver，使每个负控臂与正控只差一个变量。Fixes #1855。

## 平台与设备生命周期

### [#1896](https://github.com/hw-native-sys/simpler/pull/1896) Add: warm the SDMA control path once per `Worker` init · `+541/-32, 20f` · ✓

一个纯 vector 的预热 ELF 从 `provision_dma_workspace` 启动一次并覆盖所有通道，
于是一次运行开头的 prefetch 不再各自支付约 92 µs 的冷 STARS 提交队列发布开销。
通道数按平台发布。PTO-ISA 固定到 cd4a3d3f。

### [#1906](https://github.com/hw-native-sys/simpler/pull/1906) Fix: fail `Worker` init when the SDMA warmup faults the card · `+135/-34, 10f` · ✓

provisioning 吞掉了所有预热结果并把中毒的 device 交给第一次运行，同时还在"致命
清理专门要避开"的那条路径上 `rtFree` 掉 status buffer。现在把"不可用"与"设备
故障"区分开。

### [#1814](https://github.com/hw-native-sys/simpler/pull/1814) Update: classify TMR platform differences · `+105/-90, 1f` · —

把 a2a3/a5 的对比钉在当前主线基线上，并把每个
`tensormap_and_ringbuffer` 运行时文件归类为逐字节相同、编译期或非功能性差异、
功能性差异。

## 构建与测试工具

### [#1869](https://github.com/hw-native-sys/simpler/pull/1869) Support: cache and parallelize scene-test kernels · `+887/-138, 13f` · ✓

独立编译的 incore 产物获得自己的缓存层级，key 使用 checkout 相对的安全路径，
因此只有变更的 kernel 需要重编，且在另一台 runner 上恢复的缓存也能命中。一个统一
的编译器预算（默认 `min(8, max(1, CPU 数 - 2))`）在同一进程内跨 class 与 callable
共享。

### [#1797](https://github.com/hw-native-sys/simpler/pull/1797) Add: benchmark host_build_graph runtime · `+657/-158, 20f` · ✓

a2a3/a5 × TMR/HBG 四个象限各有独立 benchmark 语料，TMR 保持默认；只输出该运行时
真实支持的计时列（`Orch`/`Sched` 仅 TMR），benchmark 轮次跳过 golden 校验，
baseline 与 current 共享一次 `task-submit` 分配但工作区隔离。

### [#1858](https://github.com/hw-native-sys/simpler/pull/1858) Fix: exclude imported classes from standalone scenes · `+29/-7, 2f` · ✓

standalone 发现流程现在只保留由被调用模块自身定义的 `SceneTestCase` 子类，于是为
共享 `CALLABLE` 定义而 import 进来的类不再作为额外运行时组被执行。

### [#1851](https://github.com/hw-native-sys/simpler/pull/1851) Fix: drain the sim device-log capture pipe while the writers run · `+84/-15, 2f` · —

`test_sim_device_log` 在所有写入方结束之后才读 stderr 管道，于是 19-23 KiB 的输出
在 16 KiB 的 macOS 管道上死锁 —— 这让 `ut (macos-latest, 3.10)` 撞满 20 分钟上限
且未指名任何失败。读取方现在在安装管道时即启动；no-hardware 的 ctest 运行加上
300 秒上限。

## CI

### [#1892](https://github.com/hw-native-sys/simpler/pull/1892) CI: centralize bounded APT installation · `+531/-48, 11f` · —

一个共享 action 提供带超时的 APT 重试与恢复，被 packaging、lint、单测与 GCC 安装
job 复用，update 命令兼容 Bash 3.2 的 nounset 处理。

### [#1881](https://github.com/hw-native-sys/simpler/pull/1881) CI: consolidate DFX, clang-tidy, and cache follow-ups · `+377/-78, 18f` · —

整合 DFX 选择与产物校验覆盖，共享 clang-tidy 的构建选择（含仅改 dotfile 的情形），
并强化持久化 scene test 缓存键与预算不变式。

### [#1829](https://github.com/hw-native-sys/simpler/pull/1829) CI: build the project in pre-commit only when clang-tidy needs it · `+803/-110, 15f` · —

从 merge-base diff 选择 pre-commit 的打包构建，用共享的 `setup-gcc-15` action
（固定到仓库自带的 armored key）替换四份复制的托管 runner 编译器配置块，并删除
两个未改变任何诊断的 torch 与 `_task_interface` 安装。

### [#1823](https://github.com/hw-native-sys/simpler/pull/1823) CI: trim per-PR simulator scene coverage · `+240/-112, 67f` · —

把仅模拟器的生命周期、错误、压力、规模和冗余覆盖移入由 daily CI 承担的 manual
集合，per-PR 保留代表性路径与专门的 DFX 冒烟校验。onboard 的选择不变。

### [#1867](https://github.com/hw-native-sys/simpler/pull/1867) CI: Allocate A5 devices dynamically · `+8/-7, 4f` · —

在 A5 各工作流中用 `task-submit --device auto --device-num $DEVICE_NUM` 替换固定
的 `DEVICE_LIST` 生成。

### [#1865](https://github.com/hw-native-sys/simpler/pull/1865) CI: bound the a2a3 hardware ctest run with a per-test timeout · `+8/-2, 1f` · —

a2a3 单测 lane 的 ctest 没有 `--timeout`，一个挂死的 C++ 测试会吃掉整个 45 分钟
job 预算 —— 同时还占着该 lane 的独占设备锁 —— 且不指名任何失败。改用 300 秒，与
no-hardware lane 同一常量。Fixes #1863。
