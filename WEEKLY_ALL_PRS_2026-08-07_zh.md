# simpler —— 全部合入 PR（2026-08-07 ~ 2026-08-13）

窗口内合入的所有 PR 完整清单（内部 + 面向用户）。
`用户可见` ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-08-07.md` 中。
Size = `+added/-deleted, N files`。

## 总览

| PR | 标题 | 分类 | 用户可见 |
| --- | --- | --- | :---: |
| [#1733](https://github.com/hw-native-sys/simpler/pull/1733) | Support Graph Execution on A5 | Graph & HBG | ✓ |
| [#1732](https://github.com/hw-native-sys/simpler/pull/1732) | Support dynamic Graph boundary scalars | Graph & HBG | ✓ |
| [#1777](https://github.com/hw-native-sys/simpler/pull/1777) | Support dynamic Graph boundary scalars on A5 | Graph & HBG | ✓ |
| [#1808](https://github.com/hw-native-sys/simpler/pull/1808) | Preserve args dump selection in host-built graphs | Graph & HBG | ✓ |
| [#1767](https://github.com/hw-native-sys/simpler/pull/1767) | Harden host-built Graph execution failures | Graph & HBG | — |
| [#1731](https://github.com/hw-native-sys/simpler/pull/1731) | hbg: record Graph off the ring (first invocation one GRAPH task) | Graph & HBG | — |
| [#1780](https://github.com/hw-native-sys/simpler/pull/1780) | hbg: record Graph off the ring on A5 | Graph & HBG | — |
| [#1766](https://github.com/hw-native-sys/simpler/pull/1766) | hbg: init-on-write the tensormap entry pool | Graph & HBG | — |
| [#1763](https://github.com/hw-native-sys/simpler/pull/1763) | hbg: skip redundant orchestrator init in arena build | Graph & HBG | — |
| [#1762](https://github.com/hw-native-sys/simpler/pull/1762) | hbg: shrink ready-queue capacity 65536 → 8192 | Graph & HBG | — |
| [#1773](https://github.com/hw-native-sys/simpler/pull/1773) | a5 hbg: shrink ready-queue + graph_ready safe-fail | Graph & HBG | — |
| [#1759](https://github.com/hw-native-sys/simpler/pull/1759) | Port hbg host-overhead reduction (#1659) to a5 | Graph & HBG | — |
| [#1789](https://github.com/hw-native-sys/simpler/pull/1789) | a5 hbg: converge scheduler_dispatch + runtime_maker with a2a3 | Graph & HBG | — |
| [#1751](https://github.com/hw-native-sys/simpler/pull/1751) | Reject Buffer release while an in-flight run references it | Buffer & memory | ✓ |
| [#1757](https://github.com/hw-native-sys/simpler/pull/1757) | Give L2 the same in-flight protection release_buffer() gives L3+ | Buffer & memory | ✓ |
| [#1749](https://github.com/hw-native-sys/simpler/pull/1749) | Harden Buffer.close() — close-failure ordering + post-release Tensor | Buffer & memory | ✓ |
| [#1769](https://github.com/hw-native-sys/simpler/pull/1769) | Broadcast import-cache release when Worker.release_buffer() runs | Buffer & memory | ✓ |
| [#1747](https://github.com/hw-native-sys/simpler/pull/1747) | Close 4 of #1729's 5 deferred buffer-registry cleanup items | Buffer & memory | ✓ |
| [#1744](https://github.com/hw-native-sys/simpler/pull/1744) | Mint owner_instance_id after fork; check device backing owner | Buffer & memory | — |
| [#1748](https://github.com/hw-native-sys/simpler/pull/1748) | Return a live handle from the direct-chip submit | Chip-run lane | ✓ |
| [#1750](https://github.com/hw-native-sys/simpler/pull/1750) | Enable direct-chip depth-two admission | Chip-run lane | ✓ |
| [#1650](https://github.com/hw-native-sys/simpler/pull/1650) | Centralize chip native run ownership in a C++ lane | Chip-run lane | — |
| [#1743](https://github.com/hw-native-sys/simpler/pull/1743) | Pin the chip-run lane's blocking wait and drop its unused API | Chip-run lane | — |
| [#1746](https://github.com/hw-native-sys/simpler/pull/1746) | Report the TMR depth-one fallback and mark the lease preview const | Chip-run lane | — |
| [#1588](https://github.com/hw-native-sys/simpler/pull/1588) | Prepare compatible TMR successors | Chip-run lane | — |
| [#1774](https://github.com/hw-native-sys/simpler/pull/1774) | Enable concurrent A5 prepared runs | Chip-run lane | — |
| [#1456](https://github.com/hw-native-sys/simpler/pull/1456) | Support mixed local and remote L4 CommDomains | CommDomain & remote-L4 | ✓ |
| [#1696](https://github.com/hw-native-sys/simpler/pull/1696) | The W2 CPU-NPU comm endpoint model | CommDomain & remote-L4 | — |
| [#1770](https://github.com/hw-native-sys/simpler/pull/1770) | Materialize planned comm endpoint regions | CommDomain & remote-L4 | — |
| [#1782](https://github.com/hw-native-sys/simpler/pull/1782) | Give ImportContext's capability rejections the domain-scoped vocabulary | CommDomain & remote-L4 | — |
| [#1756](https://github.com/hw-native-sys/simpler/pull/1756) | Carry the wire Tensor as the remote-L3 per-argument record | Wire ABI & task args | — |
| [#1729](https://github.com/hw-native-sys/simpler/pull/1729) | Cut task args over to the self-describing Tensor wire ABI | Wire ABI & task args | — |
| [#1741](https://github.com/hw-native-sys/simpler/pull/1741) | Rename simpler_setup.Tensor → simpler_setup.TensorArg | Wire ABI & task args | ✓ |
| [#1765](https://github.com/hw-native-sys/simpler/pull/1765) | Check mailbox wire constants against the C++ enums at import | Wire ABI & task args | — |
| [#1755](https://github.com/hw-native-sys/simpler/pull/1755) | Decode a chip child's mailbox blob once per dispatch | Wire ABI & task args | — |
| [#1728](https://github.com/hw-native-sys/simpler/pull/1728) | Make worker endpoints uniformly progressable | Endpoints & scheduler | — |
| [#1739](https://github.com/hw-native-sys/simpler/pull/1739) | Retire the blocking endpoint channel and tighten the mailbox contract | Endpoints & scheduler | — |
| [#1754](https://github.com/hw-native-sys/simpler/pull/1754) | Centralize endpoint progress in Scheduler | Endpoints & scheduler | — |
| [#1783](https://github.com/hw-native-sys/simpler/pull/1783) | Gate the group-publish test hook until first_group has dispatched | Endpoints & scheduler | — |
| [#1776](https://github.com/hw-native-sys/simpler/pull/1776) | Count a pending accept only for a slot that reaches an endpoint | Endpoints & scheduler | — |
| [#1806](https://github.com/hw-native-sys/simpler/pull/1806) | tmr: split fanin edges into orthogonal WAIT/RETAIN flags | TMR & AICPU runtime | — |
| [#1795](https://github.com/hw-native-sys/simpler/pull/1795) | Align tensormap_and_ringbuffer across A2/A3 and A5 | TMR & AICPU runtime | — |
| [#1718](https://github.com/hw-native-sys/simpler/pull/1718) | Converge A2A3 and A5 TMR internals | TMR & AICPU runtime | — |
| [#1735](https://github.com/hw-native-sys/simpler/pull/1735) | Derive tmr scheduler thread/core dims from platform_config | TMR & AICPU runtime | — |
| [#1679](https://github.com/hw-native-sys/simpler/pull/1679) | Parallelize A5 dummy task resolution | TMR & AICPU runtime | — |
| [#1643](https://github.com/hw-native-sys/simpler/pull/1643) | Make A5 AICPU topology launches explicit | TMR & AICPU runtime | — |
| [#1702](https://github.com/hw-native-sys/simpler/pull/1702) | Let device ops on different chips run in parallel | TMR & AICPU runtime | — |
| [#1730](https://github.com/hw-native-sys/simpler/pull/1730) | Expose L3/L4 host scheduling swimlane | DFX & profiling | ✓ |
| [#1711](https://github.com/hw-native-sys/simpler/pull/1711) | Align A5 scheduler phase telemetry | DFX & profiling | ✓ |
| [#1778](https://github.com/hw-native-sys/simpler/pull/1778) | Report staged blocks for sync-start drain | DFX & profiling | — |
| [#1779](https://github.com/hw-native-sys/simpler/pull/1779) | Defer A2/A3 swimlane head resolution | DFX & profiling | — |
| [#1705](https://github.com/hw-native-sys/simpler/pull/1705) | Enrich A5 scheduler stall diagnostics | DFX & profiling | — |
| [#1819](https://github.com/hw-native-sys/simpler/pull/1819) | Run Qwen3-14B decode with host graph execution | Benchmarks & examples | ✓ |
| [#1815](https://github.com/hw-native-sys/simpler/pull/1815) | A5 benchmark cases across graph runtimes | Benchmarks & examples | — |
| [#1787](https://github.com/hw-native-sys/simpler/pull/1787) | Benchmark batch paged attention on host build graph | Benchmarks & examples | — |
| [#1786](https://github.com/hw-native-sys/simpler/pull/1786) | Benchmark manual-scope paged attention on host build graph | Benchmarks & examples | — |
| [#1785](https://github.com/hw-native-sys/simpler/pull/1785) | Test alternating matmul-add on host build graph | Benchmarks & examples | — |
| [#1784](https://github.com/hw-native-sys/simpler/pull/1784) | Benchmark paged attention unroll on host build graph | Benchmarks & examples | — |
| [#1771](https://github.com/hw-native-sys/simpler/pull/1771) | Benchmark BGEMM on host build graph | Benchmarks & examples | — |
| [#1817](https://github.com/hw-native-sys/simpler/pull/1817) | Add manual cross-runtime SPMD paged attention coverage | Benchmarks & examples | — |
| [#1738](https://github.com/hw-native-sys/simpler/pull/1738) | Move comm-domain demos to scene tests | Benchmarks & examples | — |
| [#1752](https://github.com/hw-native-sys/simpler/pull/1752) | Mirror a2a3 scope-guard regression to a5 and fix stale TMR docs | Benchmarks & examples | — |
| [#1805](https://github.com/hw-native-sys/simpler/pull/1805) | Reduce packaging, profiling, and unit-test overhead | Build · CI | — |
| [#1790](https://github.com/hw-native-sys/simpler/pull/1790) | Move redundant scene tests to daily sweep | Build · CI | — |
| [#1781](https://github.com/hw-native-sys/simpler/pull/1781) | Build only job-targeted runtime platforms | Build · CI | — |
| [#1788](https://github.com/hw-native-sys/simpler/pull/1788) | Streamline unit test jobs | Build · CI | — |
| [#1775](https://github.com/hw-native-sys/simpler/pull/1775) | Unify L4 pod selection on scene-test levels | Build · CI | — |
| [#1758](https://github.com/hw-native-sys/simpler/pull/1758) | Collect L4 Pod Tests through pytest | Build · CI | — |
| [#1753](https://github.com/hw-native-sys/simpler/pull/1753) | Adapt DFX smokes to allocated device count | Build · CI | — |
| [#1760](https://github.com/hw-native-sys/simpler/pull/1760) | Run A5 SDMA tests on x86 | Build · CI | — |
| [#1644](https://github.com/hw-native-sys/simpler/pull/1644) | Bump pinned pto-isa for PTOAS v0.55 | Build · CI | — |
| [#1761](https://github.com/hw-native-sys/simpler/pull/1761) | Align the threading model with the single progress owner | Docs | — |
| [#1745](https://github.com/hw-native-sys/simpler/pull/1745) | State the launched invariant in simpler_finalize_run | Docs | — |

共 73 个 PR;其中 16 个对外可见(#1733 #1732 #1777 #1808 #1751 #1757 #1749 #1769 #1747 #1748 #1750 #1456 #1741 #1730 #1711 #1819)。

## Graph & HBG

### [#1733](https://github.com/hw-native-sys/simpler/pull/1733) Support Graph Execution on A5 · `+3484/-44, 27f` · ✓
将 A2/A3 的 Graph 录制、缓存、materialization 与回放移植到 A5(host 上传、保留的执行 buffer、运行时生命周期钩子),保持地址空间与 `TensorArg` ABI 兼容。新增 A5 `graph_execution` 场景(AIV、AIC/AIV 混合 fan-in、MIX/SPMD)。

### [#1732](https://github.com/hw-native-sys/simpler/pull/1732) Support dynamic Graph boundary scalars · `+455/-93, 11f` · ✓
A2/A3:在直接与拷贝参数间保留边界标量来源,序列化当前绑定并在回放时刷新,允许未使用的边界标量,拒绝可变的被追踪标量。

### [#1777](https://github.com/hw-native-sys/simpler/pull/1777) Support dynamic Graph boundary scalars on A5 · `+455/-93, 11f` · ✓
将 #1732 逐行镜像到 A5 树——该树移植自 #1732 之前的快照,因而缺失边界标量支持。

### [#1808](https://github.com/hw-native-sys/simpler/pull/1808) Preserve args dump selection in host-built graphs · `+198/-117, 30f` · ✓
把 dump 选择掩码、歧义标志与标量 dtype 嵌入每个 HBG task 载荷与缓存的 Graph definition(HBG 编排在 AICPU 之外运行,原来的 dump-mask 表在 host 侧是 no-op)。Fixes #1800。

### [#1767](https://github.com/hw-native-sys/simpler/pull/1767) Harden host-built Graph execution failures · `+669/-134, 22f`
校验 Graph wire 镜像与 affine 回放 patch 边界,把内部节点解析与 host task 完成分离,并在 A2/A3 与 A5 上通过 scheduler shutdown 暴露队列溢出 / 非法完成。

### [#1731](https://github.com/hw-native-sys/simpler/pull/1731) hbg: record Graph off the ring · `+293/-149, 7f`
缓存未命中时,录制过程现在把布局录制在 ring 之外,并把首次调用作为一个 GRAPH task 执行,而非让每个 per-run decode 循环的第一层重付完整的 N-slot ring 代价。Fixes #1713。

### [#1780](https://github.com/hw-native-sys/simpler/pull/1780) hbg: record Graph off the ring on A5 · `+293/-149, 7f`
#1731 的 A5 移植(在 #1777 落地它所依赖的标量来源机制后解锁)。

### [#1766](https://github.com/hw-native-sys/simpler/pull/1766) hbg: init-on-write the tensormap entry pool · `+72/-40, 4f`
把每次 bind 对整个 65536 条目 tensormap 池的 8 MB memset 替换为逐条目惰性初始化,削减 orchestrator init 的大头。

### [#1763](https://github.com/hw-native-sys/simpler/pull/1763) hbg: skip redundant orchestrator init in arena build · `+264/-12, 6f`
在 arena 构建期间去掉一次针对 device SM 的死 orchestrator init;`run_host_orchestration` 独占针对 host SM 的唯一 init。

### [#1762](https://github.com/hw-native-sys/simpler/pull/1762) hbg: shrink ready-queue capacity 65536 → 8192 · `+25/-19, 2f`
Vyukov ring 约束的是峰值并发占用而非 task 总数;HBG 套件实测峰值为 106,8192 仍留 77× 余量,同时把队列占用削减 8×(每 run ~13.5 MB → ~1.7 MB)。

### [#1773](https://github.com/hw-native-sys/simpler/pull/1773) a5 hbg: shrink ready-queue + graph_ready safe-fail · `+25/-19, 2f`
#1762 的 A5 镜像;同时把 GRAPH task 走带校验的 push,让 `graph_ready_queue` 满时锁存溢出错误而非静默丢 task。

### [#1759](https://github.com/hw-native-sys/simpler/pull/1759) Port hbg host-overhead reduction (#1659) to a5 · `+306/-38, 9f`
将有界 SM H2D、逐 slot 的 init-on-write 复用重置,以及 ready-queue 溢出保护逐文件移植到 A5 HBG 树。Fixes #1716。

### [#1789](https://github.com/hw-native-sys/simpler/pull/1789) a5 hbg: converge scheduler_dispatch + runtime_maker with a2a3 · `+48/-68, 2f`
行为保持的收敛,使这两个文件与 a2a3 逐字节一致(保留 A5 独有的 topology 导出)。

## Buffer & memory

### [#1751](https://github.com/hw-native-sys/simpler/pull/1751) Reject Buffer release while an in-flight run references it · `+283/-12, 6f` · ✓
`release_buffer()` 转为公开,若任何尚未结算的 run 把该 buffer 身份作为 `NEXT_LEVEL` Tensor 参数发送过,则抛出 `RuntimeError`。

### [#1757](https://github.com/hw-native-sys/simpler/pull/1757) Give L2 the same in-flight protection release_buffer() gives L3+ · `+166/-28, 4f` · ✓
补上一处缺口:L2 直连芯片 worker 可持有已注册 Buffer 并对其派发 chip run 却无释放保护(潜在缺陷,尚未触发)。

### [#1749](https://github.com/hw-native-sys/simpler/pull/1749) Harden Buffer.close() · `+46/-5, 2f` · ✓
在 `finally` 中清空 `self.shm` 并 unlink,使抛异常的 `close()` 不再泄漏内存段,并拒绝从已释放的 Buffer 派生 Tensor。关闭 P1-B gate G5。

### [#1769](https://github.com/hw-native-sys/simpler/pull/1769) Broadcast import-cache release when release_buffer() runs · `+183/-14, 6f` · ✓
`ImportRegistry.unregister()` 在释放时丢弃 consumer 的常驻映射,修复长期运行 worker 上缓慢的 `/dev/shm` 泄漏。自 #1751 延期而来。

### [#1747](https://github.com/hw-native-sys/simpler/pull/1747) Close 4 of #1729's 5 deferred buffer-registry cleanup items · `+69/-21, 4f` · ✓
`MappedArg.buffer` 现在对 READ 访问返回只读视图(此前通过它写入,例如 FORK_COW,会静默丢数据),外加另外三项 #1729 后续。

### [#1744](https://github.com/hw-native-sys/simpler/pull/1744) Mint owner_instance_id after fork; check device backing owner · `+101/-15, 5f`
在 `Worker.init()`(位于 fork 出的子进程内)重新铸造 `owner_instance_id`,使 buffer/endpoint 身份绝不早于承载它的那次 fork。

## Chip-run lane

### [#1748](https://github.com/hw-native-sys/simpler/pull/1748) Return a live handle from the direct-chip submit · `+311/-9, 6f` · ✓
L2 `Worker.submit()` 返回一个在途 `RunHandle`,其完成栅栏由调用方通过 `wait()` 掌控,而非一个预先完成的句柄。

### [#1750](https://github.com/hw-native-sys/simpler/pull/1750) Enable direct-chip depth-two admission · `+181/-16, 4f` · ✓
准入有条件排空,让已启动、无诊断的队首保留在位以便后继准备——即运行时早已宣告的深度二流水。

### [#1650](https://github.com/hw-native-sys/simpler/pull/1650) Centralize chip native run ownership in a C++ lane · `+1337/-276, 13f`
让 `ChipRunLane` 成为 FIFO 准入、lease 过滤、prepare/launch/poll/finalize、poison、drain 与 close 的唯一持有者;task 协议升到 v3 以携带 preparation disposition。

### [#1743](https://github.com/hw-native-sys/simpler/pull/1743) Pin the chip-run lane's blocking wait and drop its unused API · `+34/-17, 3f`
新增回归,若无界 wait 忙轮询而非在 device 上阻塞则快速失败。

### [#1746](https://github.com/hw-native-sys/simpler/pull/1746) Report the TMR depth-one fallback and mark the lease preview const · `+25/-3, 2f`
共享 arena 兼容性未命中现在以 INFO 记录(探测失败以 ERROR),而非静默返回;`is_admissible` 改为 const。

### [#1588](https://github.com/hw-native-sys/simpler/pull/1588) Prepare compatible TMR successors · `+273/-9, 14f`
把同 bank 的一刀切排除替换为对预建 arena 缓存的精确探测,使缓存布局兼容时 TMR 准备可与执行重叠。

### [#1774](https://github.com/hw-native-sys/simpler/pull/1774) Enable concurrent A5 prepared runs · `+57/-0, 2f`
在 A5 上宣告并发 native 准备,并以解析后的 ring sizing 探测 arena 缓存;兼容命中时准备与前驱重叠。

## CommDomain & remote-L4

### [#1456](https://github.com/hw-native-sys/simpler/pull/1456) Support mixed local and remote L4 CommDomains · `+5503/-23, 44f` · ✓
单个 L4 parent 通过一个 Global CommDomain 驱动本地 L3(rank 0)与远端 L3(rank 1);导入的 window 切片成为 `VMM_WINDOW` Buffer,释放绑定到 run 栅栏,并有两个双机 pod ST 覆盖。

### [#1696](https://github.com/hw-native-sys/simpler/pull/1696) The W2 CPU-NPU comm endpoint model · `+1854/-3, 5f`
落地取代裸芯片索引成员制的 endpoint 身份、选择器语言与逐 region 传输计划(仅 Python,暂无 materializer 或 wire ABI)。

### [#1770](https://github.com/hw-native-sys/simpler/pull/1770) Materialize planned comm endpoint regions · `+1137/-43, 4f`
把 endpoint/backend planner 绑定到 worker-chip region backend;`validate_single_owner_region_shape()` 只接受当前生产形态,其余以带类型的 `RefusalReason` 拒绝。

### [#1782](https://github.com/hw-native-sys/simpler/pull/1782) Give ImportContext's capability rejections the domain-scoped vocabulary · `+36/-2, 2f`
把 ImportContext 的自由文本 `ValueError` 对齐到 #1696 的域范围能力词汇(一个小而 fork-safe 的步骤,非完整统一)。

## Wire ABI & task args

### [#1756](https://github.com/hw-native-sys/simpler/pull/1756) Carry the wire Tensor as the remote-L3 per-argument record · `+382/-170, 13f`
remote L3 TASK 帧直接推送 `a.tensor(i)`,而非把 shape/dtype 剥出再打包进零地址 ChipTensor。

### [#1729](https://github.com/hw-native-sys/simpler/pull/1729) Cut task args over to the self-describing Tensor wire ABI · `+4433/-3027, 126f`
把 wire 从带 GM 地址的 ChipTensor 翻转为无地址的 `Tensor`;consumer 按规范身份解析 backing,进程边界间不再传递任何地址。`ChipTensor` 仅在 L2 叶子的 `ChipStorageTaskArgs` 内存活。

### [#1741](https://github.com/hw-native-sys/simpler/pull/1741) Rename simpler_setup.Tensor → simpler_setup.TensorArg · `+557/-556, 126f` · ✓
机械重命名场景测试参数规格,涉及 119 处调用点,以结束它与 #1729 wire `Tensor` 的命名冲突。

### [#1765](https://github.com/hw-native-sys/simpler/pull/1765) Check the mailbox wire constants against the C++ enums at import · `+169/-0, 4f`
把 Python 的 `MailboxState` / disposition 常量与 C++ enum 绑定,使跨语言分歧(挂起或错路的 frame)在 import 时高声失败。

### [#1755](https://github.com/hw-native-sys/simpler/pull/1755) Decode a chip child's mailbox blob once per dispatch · `+28/-53, 4f`
两条派发路径现在只把 mailbox 解码一次进 wire `TaskArgs`,去掉第二次 144 B/参数拷贝与 `validate_tensor`(上限时每次派发 36 KiB + 256 次校验)。

## Endpoints & scheduler

### [#1728](https://github.com/hw-native-sys/simpler/pull/1728) Make worker endpoints uniformly progressable · `+736/-195, 11f`
让容量一的本地与远端 endpoint 走 submit/poll 推进,把逻辑 lease 映射到可用的 task frame。

### [#1739](https://github.com/hw-native-sys/simpler/pull/1739) Retire the blocking endpoint channel and tighten the mailbox contract · `+235/-491, 13f`
在两类 endpoint 都变为推进驱动后,移除已无用的阻塞 channel(`WorkerEndpoint::run` 及其调用者);存活的不变量迁移到推进路径。

### [#1754](https://github.com/hw-native-sys/simpler/pull/1754) Centralize endpoint progress in Scheduler · `+615/-477, 15f`
移除每 endpoint 的 WorkerThread 执行线程与派发队列;Scheduler 成为每个 endpoint lane 的唯一推进持有者。

### [#1783](https://github.com/hw-native-sys/simpler/pull/1783) Gate the group-publish test hook until first_group has dispatched · `+11/-0, 1f`
修复一个 flaky 的 group-scheduler 单测——它对一个在 submit 可见前就到达的空 group phase 装载了一次性 hook。

### [#1776](https://github.com/hw-native-sys/simpler/pull/1776) Count a pending accept only for a slot that reaches an endpoint · `+60/-8, 3f`
中毒的 slot 不再让 `pending_accepts` 停在正值,于是 acceptance 栅栏在 acceptance 时而非 completion 时开启——恢复了提交重叠。

## TMR & AICPU runtime

### [#1806](https://github.com/hw-native-sys/simpler/pull/1806) tmr: split fanin edges into orthogonal WAIT/RETAIN flags · `+1393/-318, 26f`
把 fanin 边的就绪与生命周期语义解耦为 `DEP_WAIT` / `DEP_RETAIN`(打包进 producer slot 指针的低 2 位),解锁传递归约。Fixes #1375。

### [#1795](https://github.com/hw-native-sys/simpler/pull/1795) Align tensormap_and_ringbuffer across A2/A3 and A5 · `+798/-436, 41f`
跨架构对齐 TMR 数据结构、scheduler 状态、依赖处理与运行时设置,并记录剩余的有意差异。

### [#1718](https://github.com/hw-native-sys/simpler/pull/1718) Converge A2A3 and A5 TMR internals · `+104/-93, 18f`
跨 TMR 运行时对齐 scope-mode 转发、载荷预取、scheduler 布局与内部命名。

### [#1735](https://github.com/hw-native-sys/simpler/pull/1735) Derive tmr scheduler thread/core dims from platform_config · `+34/-28, 10f`
用等值的具名平台常量替换裸数字字面量(无行为变化)。Fixes #1734。

### [#1679](https://github.com/hw-native-sys/simpler/pull/1679) Parallelize A5 dummy task resolution · `+6/-4, 1f`
让全部四个 A5 scheduler 线程通过 MPMC ready 队列以更小批次共享仅依赖类的 task 解析。

### [#1643](https://github.com/hw-native-sys/simpler/pull/1643) Make A5 AICPU topology launches explicit · `+2154/-367, 24f`
为 active role 构建显式 launch 计划并带 FG/PG 亲和,通过 AICPU query JSON 模式暴露 topology/launch 决策,并移除遗留 probe 缓存。

### [#1702](https://github.com/hw-native-sys/simpler/pull/1702) Let device ops on different chips run in parallel · `+285/-31, 7f`
用逐 worker 的 native 调用锁替换粗粒度的 bookkeeping 锁串行化,使不同芯片上的设备内存 op(如 8 路上传)重叠而非背靠背。

## DFX & profiling

### [#1730](https://github.com/hw-native-sys/simpler/pull/1730) Expose L3/L4 host scheduling swimlane · `+1663/-68, 24f` · ✓
发出 host 的 build/submit/dispatch/publication/activation/completion span,并以 `strace_timing --swimlane` 渲染——一个基于真实 OS pid/tid 泳道、带 submit→dispatch 流向箭头的 Perfetto 视图。

### [#1711](https://github.com/hw-native-sys/simpler/pull/1711) Align A5 scheduler phase telemetry · `+231/-30, 9f` · ✓
A5 现在记录 Resolve / Drain / DrainPrepare / DrainPublish / Release 调度器阶段,使其 chip swimlane 暴露与 A2/A3 相同的细节。

### [#1778](https://github.com/hw-native-sys/simpler/pull/1778) Report staged blocks for sync-start drain · `+109/-4, 4f`
从全局 drain 路径返回每线程 staged block 计数,并把它记为 phase work 而非墙钟周期。

### [#1779](https://github.com/hw-native-sys/simpler/pull/1779) Defer A2/A3 swimlane head resolution · `+7/-7, 1f`
仅在首个真实 task 派发时解析逐核轮转 channel,避免在 AICPU 发布 task 状态前于启动期触碰它。

### [#1705](https://github.com/hw-native-sys/simpler/pull/1705) Enrich A5 scheduler stall diagnostics · `+6/-2, 2f`
防护 dispatch 入口以防未初始化的 scheduler 状态,并在 FIN 异常中纳入 hardware/running/pending token 计数,以便从 A5 stall 日志诊断 token 漂移。

## Benchmarks & examples

### [#1819](https://github.com/hw-native-sys/simpler/pull/1819) Run Qwen3-14B decode with host graph execution · `+75/-38, 5f` · ✓
把 A3 host-build-graph Qwen 场景提升为完整的 40 层 decode,录制一层并以逐层 tensor 绑定回放。

### [#1815](https://github.com/hw-native-sys/simpler/pull/1815) A5 benchmark cases across graph runtimes · `+983/-0, 9f`
为非 Qwen 的 benchmark 用例新增 A5 host-build-graph 对应版本,并为 A5 TMR 与 HBG 新增 `benchmark_bgemm` Case0。

### [#1787](https://github.com/hw-native-sys/simpler/pull/1787) Benchmark batch paged attention on host build graph · `+197/-0, 1f`
把七个 golden 有效用例移植到 HBG,复用 TMR 编排与 incore 源使两个运行时执行同一 graph(Case3 排除——共享的 head_dim=256 kernel golden 失败)。

### [#1786](https://github.com/hw-native-sys/simpler/pull/1786) Benchmark manual-scope paged attention on host build graph · `+120/-2, 2f`
把 Case1/Case2 以匹配 golden 移植到 HBG,并用 block-table 输入补全 QK/PV 签名。

### [#1785](https://github.com/hw-native-sys/simpler/pull/1785) Test alternating matmul-add on host build graph · `+132/-1, 2f`
把三个用例移植到 HBG,复用 TMR 编排与 incore kernel。

### [#1784](https://github.com/hw-native-sys/simpler/pull/1784) Benchmark paged attention unroll on host build graph · `+118/-0, 1f`
把 Case1/Case2 以相同 golden 移植到 HBG(Case3 排除)。

### [#1771](https://github.com/hw-native-sys/simpler/pull/1771) Benchmark BGEMM on host build graph · `+115/-1, 3f`
把 Case0 移植到 HBG,直接复用 TMR 编排与 incore kernel。

### [#1817](https://github.com/hw-native-sys/simpler/pull/1817) Add manual cross-runtime SPMD paged attention coverage · `+1084/-2, 8f`
新增 A5 专属 MIX 执行与手动 A2/A3 和 A5 用例,验证 A5 受支持的 tile 形状与串行化握手。

### [#1738](https://github.com/hw-native-sys/simpler/pull/1738) Move comm-domain demos to scene tests · `+611/-1726, 35f`
把 SDMA 与 URMA runner 转为 `SceneTestCase` 用例与 golden,把 async/deferred 通知去重到共享场景测试下。Fixes #1616。

### [#1752](https://github.com/hw-native-sys/simpler/pull/1752) Mirror a2a3 scope-guard regression to a5 and fix stale TMR docs · `+45/-5, 5f`
新增 a2a3 于 #1718 获得的 a5 scope-guard MANUAL 转发回归,并再钉一个 `offsetof` 守卫。

## Build · CI

### [#1805](https://github.com/hw-native-sys/simpler/pull/1805) Reduce packaging, profiling, and unit-test overhead · `+615/-92, 27f`
复用进程全局运行时 helper,生成逐 target 的 profiling 头,隔离 sanitizer/ccache 状态,并在源码树外验证 packaging 安装。

### [#1790](https://github.com/hw-native-sys/simpler/pull/1790) Move redundant scene tests to daily sweep · `+496/-65, 42f`
新增一个定时的完整场景测试工作流(Sim/Onboard/Pod),把冗余的单卡 / timing / P4 覆盖移出 per-PR 路径,同时保留代表性用例。

### [#1781](https://github.com/hw-native-sys/simpler/pull/1781) Build only job-targeted runtime platforms · `+135/-110, 19f`
每个 job 选一个非缓存的聚合 CMake target,避免 sim、onboard、pod、profiling、pre-commit 与 sanitizer job 中未用/重复的运行时构建。

### [#1788](https://github.com/hw-native-sys/simpler/pull/1788) Streamline unit test jobs · `+9/-25, 4f`
把硬件 pytest 收集限制到单测树,只构建 A2/A3 C++ 硬件 target,并并行化无硬件 CTest。

### [#1775](https://github.com/hw-native-sys/simpler/pull/1775) Unify L4 pod selection on scene-test levels · `+367/-69, 17f`
新增 `SceneTestLevel` / `scene_level` 元数据,并把 pod wrapper、CI 与文档切到 level-4 选择。

### [#1758](https://github.com/hw-native-sys/simpler/pull/1758) Collect L4 Pod Tests through pytest · `+603/-373, 23f`
用按 marker 的 pytest 收集替换手写的逐示例 pod 工作流步骤,堵住 `continue-on-error` 下静默变绿的缺口。

### [#1753](https://github.com/hw-native-sys/simpler/pull/1753) Adapt DFX smokes to allocated device count · `+332/-118, 5f`
在 a2a3/a5 onboard 工作流间共享一个复合 action,并以 hermetic 测试覆盖一到四个分配。

### [#1760](https://github.com/hw-native-sys/simpler/pull/1760) Run A5 SDMA tests on x86 · `+55/-44, 6f`
在 runner 支持 SDMA 后,移除 A5 onboard 场景测试的 x86_64 marker 过滤。

### [#1644](https://github.com/hw-native-sys/simpler/pull/1644) Bump pinned pto-isa for PTOAS v0.55 · `+430/-313, 36f`
限定 dispatch DCCI 缓存行参数,把 SDMA 完成轮询迁移到 post-done ID,并以精确 SHA 拉取固定的 PTO-ISA 提交(带重试/回退)。

## Docs

### [#1761](https://github.com/hw-native-sys/simpler/pull/1761) Align the threading model with the single progress owner · `+58/-27, 6f`
更新六处仍在描述 async-pipeline 之前线程世界的地方,并把 stall 窗口就地记录而非从外部描述。

### [#1745](https://github.com/hw-native-sys/simpler/pull/1745) State the launched invariant in simpler_finalize_run · `+12/-0, 2f`
仅注释:在 onboard 与 sim 两份拷贝中说明 `launched` 的含义(run 已到达 device)。Fixes #1742。
