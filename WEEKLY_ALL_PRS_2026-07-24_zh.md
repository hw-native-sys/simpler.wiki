# simpler —— 全部合入 PR（2026-07-24 ~ 2026-07-30）

窗口内合入的所有 PR 完整清单（内部 + 面向用户）。
`用户可见` ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-07-24.md` 中。
Size = `+added/-deleted, N files`。

## Overview

| PR | 标题 | 分类 | 用户可见 |
| --- | --- | --- | :---: |
| [#1592](https://github.com/hw-native-sys/simpler/pull/1592) | committed_device_memory() API（L1 计数器 + L2/L3 查询） | Worker 与 L3 | ✓ |
| [#1460](https://github.com/hw-native-sys/simpler/pull/1460) | Worker.submit 与按次运行的完成句柄 | Worker 与 L3 | ✓ |
| [#1467](https://github.com/hw-native-sys/simpler/pull/1467) | launch-acceptance flight fence | Worker 与 L3 | — |
| [#1466](https://github.com/hw-native-sys/simpler/pull/1466) | 按 worker 运行隔离资源 | Worker 与 L3 | — |
| [#1459](https://github.com/hw-native-sys/simpler/pull/1459) | 隔离层级 worker 运行状态 | Worker 与 L3 | — |
| [#1495](https://github.com/hw-native-sys/simpler/pull/1495) | 父进程消失后退出 fork 的 worker 子进程 | Worker 与 L3 | ✓ |
| [#1003](https://github.com/hw-native-sys/simpler/pull/1003) | 检测 L3 worker 子进程退出而非永久自旋 | Worker 与 L3 | ✓ |
| [#1482](https://github.com/hw-native-sys/simpler/pull/1482) | 中断时绝不让 RunHandle 停留在非终态 | Worker 与 L3 | ✓ |
| [#1523](https://github.com/hw-native-sys/simpler/pull/1523) | 拒绝来自不同树版本的 _task_interface | Worker 与 L3 | ✓ |
| [#1557](https://github.com/hw-native-sys/simpler/pull/1557) | 接受活跃分配内部的 copy_to/copy_from 范围 | Worker 与 L3 | ✓ |
| [#1499](https://github.com/hw-native-sys/simpler/pull/1499) | 禁止在 dispatch 路径上 sleep | Worker 与 L3 | — |
| [#1494](https://github.com/hw-native-sys/simpler/pull/1494) | 把三个子进程 mailbox 循环合并为一个状态机 | Worker 与 L3 | — |
| [#1524](https://github.com/hw-native-sys/simpler/pull/1524) | 等 remote-L3 守护进程开始监听，而非固定 0.3 秒 | Worker 与 L3 | — |
| [#1586](https://github.com/hw-native-sys/simpler/pull/1586) | 修复调度器空闲时的 consumed-head 推进 | 运行时与调度器 | — |
| [#1565](https://github.com/hw-native-sys/simpler/pull/1565) | 为 ready 组预留 NEXT_LEVEL worker | 运行时与调度器 | — |
| [#1553](https://github.com/hw-native-sys/simpler/pull/1553) | 在 AICPU 线程间并行化启动阶段 initial-classify | 运行时与调度器 | — |
| [#1544](https://github.com/hw-native-sys/simpler/pull/1544) | 专用解析线程（3S+1P） | 运行时与调度器 | — |
| [#1452](https://github.com/hw-native-sys/simpler/pull/1452) | 所有 AICPU 线程都参与调度（去掉 orch/sched 拆分） | 运行时与调度器 | — |
| [#1550](https://github.com/hw-native-sys/simpler/pull/1550) | completion watermark 模块化 + 伪共享修复 | 运行时与调度器 | — |
| [#1530](https://github.com/hw-native-sys/simpler/pull/1530) | 移除调度器冷路径中残留的死 dep_gen 守卫 | 运行时与调度器 | — |
| [#1518](https://github.com/hw-native-sys/simpler/pull/1518) | 让启动失败走公共 teardown | 运行时与调度器 | — |
| [#1478](https://github.com/hw-native-sys/simpler/pull/1478) | 从设备而非字面量确定 SPMD sync_start 队列宽度 | 运行时与调度器 | — |
| [#1463](https://github.com/hw-native-sys/simpler/pull/1463) | 声明 K=1 运行时流水线契约 | 运行时与调度器 | — |
| [#1540](https://github.com/hw-native-sys/simpler/pull/1540) | 代际安全的深度二流水线 slot | 运行时与调度器 | — |
| [#1461](https://github.com/hw-native-sys/simpler/pull/1461) | 让 sync_start 排空在无选举下代际安全 | 运行时与调度器 | — |
| [#1486](https://github.com/hw-native-sys/simpler/pull/1486) | 在编排器上初始化 dep_gen | 运行时与调度器 | ✓ |
| [#1485](https://github.com/hw-native-sys/simpler/pull/1485) | 前驱被消费时保留同一次运行的更新 TensorMap entry | 运行时与调度器 | ✓ |
| [#1511](https://github.com/hw-native-sys/simpler/pull/1511) | cleanup_retired 只释放正在退休任务的 entry | 运行时与调度器 | ✓ |
| [#1514](https://github.com/hw-native-sys/simpler/pull/1514) | 修复空 ring-heap 重定位死锁 | 运行时与调度器 | ✓ |
| [#1477](https://github.com/hw-native-sys/simpler/pull/1477) | 按设备 cluster 数而非按 uint64_t 确定 CoreTracker 大小 | 运行时与调度器 | — |
| [#1472](https://github.com/hw-native-sys/simpler/pull/1472) | host_build_graph 回归测试 + 少计检查 | 运行时与调度器 | — |
| [#1309](https://github.com/hw-native-sys/simpler/pull/1309) | 移除面向用户的 block_dim 开关 | 设备与平台 | ✓ |
| [#1458](https://github.com/hw-native-sys/simpler/pull/1458) | rt_available_cluster_count / rt_available_aiv_count | 设备与平台 | ✓ |
| [#1497](https://github.com/hw-native-sys/simpler/pull/1497) | 提取 AICore .text 前先链接 incore object | 设备与平台 | ✓ |
| [#1500](https://github.com/hw-native-sys/simpler/pull/1500) | 在发布句柄前清零 comm-domain 窗口 | 设备与平台 | — |
| [#1464](https://github.com/hw-native-sys/simpler/pull/1464) | 按流水线 slot 隔离 A2A3 run stream 集 | 设备与平台 | — |
| [#1462](https://github.com/hw-native-sys/simpler/pull/1462) | 分离 A2A3 设备 launch 与 reap | 设备与平台 | — |
| [#1451](https://github.com/hw-native-sys/simpler/pull/1451) | 将 a2a3 eager prewarm arena 移植到 a5 tmr | 设备与平台 | — |
| [#1473](https://github.com/hw-native-sys/simpler/pull/1473) | task_interface 中的 FP8/FP4 MX dtype 支持 | Python API | ✓ |
| [#1535](https://github.com/hw-native-sys/simpler/pull/1535) | 从 simpler 包根导出 Worker | Python API | ✓ |
| [#1470](https://github.com/hw-native-sys/simpler/pull/1470) | 场景测试 skip_golden + 自定义 compare 钩子 | Python API | ✓ |
| [#1377](https://github.com/hw-native-sys/simpler/pull/1377) | 区分 deps_viewer 结构模式与数据流模式 | DFX 与日志 | ✓ |
| [#1492](https://github.com/hw-native-sys/simpler/pull/1492) | 在 host 编排器上捕获 dep_gen | DFX 与日志 | ✓ |
| [#1513](https://github.com/hw-native-sys/simpler/pull/1513) | 防止 L2 swimlane 记录跨越缓冲 | DFX 与日志 | ✓ |
| [#1475](https://github.com/hw-native-sys/simpler/pull/1475) | 用严重级别替代冗长的日志分层 | DFX 与日志 | ✓ |
| [#1447](https://github.com/hw-native-sys/simpler/pull/1447) | 缩减日志足迹：精简 LOG_* 调用点 | DFX 与日志 | — |
| [#1506](https://github.com/hw-native-sys/simpler/pull/1506) | 重新采集 qwen3_14b_decode 并扩到全部 40 层 | 示例 | — |
| [#1488](https://github.com/hw-native-sys/simpler/pull/1488) | 将 bgemm 的 C 累加器暂存到设备 | 示例 | — |
| [#1547](https://github.com/hw-native-sys/simpler/pull/1547) | 让 examples 树内部保持一致 | 示例 | — |
| [#1568](https://github.com/hw-native-sys/simpler/pull/1568) | notify-demo 测试从 fixture 取 platform/device | 示例 | — |
| [#1584](https://github.com/hw-native-sys/simpler/pull/1584) | 在 a2a3 板上运行 deferred_notify_demo | 示例 | — |
| [#1573](https://github.com/hw-native-sys/simpler/pull/1573) | merge_pipeline_barrier/scalar_data/benchmark_bgemm 的 README | 示例 | — |
| [#1571](https://github.com/hw-native-sys/simpler/pull/1571) | 四个 a2a3 paged_attention 变体的 README | 示例 | — |
| [#1576](https://github.com/hw-native-sys/simpler/pull/1576) | a5 bgemm 与 deferred-completion demo 的 README | 示例 | — |
| [#1559](https://github.com/hw-native-sys/simpler/pull/1559) | 六个未记录 L3 示例的 README | 示例 | — |
| [#1564](https://github.com/hw-native-sys/simpler/pull/1564) | examples/、a2a3/、a5/ 的目录索引 | 示例 | — |
| [#1572](https://github.com/hw-native-sys/simpler/pull/1572) | 从 unroll 编排头部删除过时的 N_UNROLL 值 | 示例 | — |
| [#1526](https://github.com/hw-native-sys/simpler/pull/1526) | 面向用户的"在 simpler 上构建"文档 | 文档 | — |
| [#1543](https://github.com/hw-native-sys/simpler/pull/1543) | MkDocs 文档站点 + 自动生成 API 参考 | 文档 | — |
| [#1542](https://github.com/hw-native-sys/simpler/pull/1542) | remote-buffer API 与 Worker 生命周期的 docstring | 文档 | — |
| [#1546](https://github.com/hw-native-sys/simpler/pull/1546) | 让文档构建在无抑制下严格通过 | 文档 | — |
| [#1581](https://github.com/hw-native-sys/simpler/pull/1581) | 让 --strict 捕获损坏锚点，并修复其掩盖的六处 | 文档 | — |
| [#1525](https://github.com/hw-native-sys/simpler/pull/1525) | docs/ 索引与运行时能力概览 | 文档 | — |
| [#1534](https://github.com/hw-native-sys/simpler/pull/1534) | 更正与代码相矛盾的文档 | 文档 | — |
| [#1520](https://github.com/hw-native-sys/simpler/pull/1520) | 停止重复运行时已打印的错误码表 | 文档 | — |
| [#1528](https://github.com/hw-native-sys/simpler/pull/1528) | 将三个 snake_case 文档文件名改为 kebab-case | 文档 | — |
| [#1529](https://github.com/hw-native-sys/simpler/pull/1529) | 更正 qwen3 重新采集遗留的两处说法 | 文档 | — |
| [#1519](https://github.com/hw-native-sys/simpler/pull/1519) | 将 pypto-lib 描述为模型而非 kernel | 文档 | — |
| [#1517](https://github.com/hw-native-sys/simpler/pull/1517) | 更名为 simpler 并加入 PTO 退役规则 | 文档 | — |
| [#1501](https://github.com/hw-native-sys/simpler/pull/1501) | 在设备错误码指南中加入 AICore 故障分诊 | 文档 | — |
| [#1502](https://github.com/hw-native-sys/simpler/pull/1502) | 关于 host worker dispatch 延迟预算的调查 | 文档 | — |
| [#1579](https://github.com/hw-native-sys/simpler/pull/1579) | 让日志级别的分工落在两个文件都声明的位置 | 文档 | — |
| [#1580](https://github.com/hw-native-sys/simpler/pull/1580) | 让 testing skill 与 ci.yml 板上隔离项一致 | 文档 | — |
| [#1577](https://github.com/hw-native-sys/simpler/pull/1577) | V 分层退役后把 scalar_data README 修为 LOG_INFO | 文档 | — |
| [#1569](https://github.com/hw-native-sys/simpler/pull/1569) | 删除文档 workflow 中对已删钩子的引用 | 文档 | — |
| [#1527](https://github.com/hw-native-sys/simpler/pull/1527) | 为两个 sim CMakeLists 加上版权头 | 文档 | — |
| [#1471](https://github.com/hw-native-sys/simpler/pull/1471) | 更正 doc-consistency 规则中的 MD013 说法 | 文档 | — |
| [#1590](https://github.com/hw-native-sys/simpler/pull/1590) | 测试类别维度，使只改一个套件的变更只跑该套件 | CI 与测试设施 | — |
| [#1589](https://github.com/hw-native-sys/simpler/pull/1589) | CI 变更检测的统一词汇 + 统一 fail-open 守卫 | CI 与测试设施 | — |
| [#1563](https://github.com/hw-native-sys/simpler/pull/1563) | 重新启用 a5 自托管作业 | CI 与测试设施 | — |
| [#1533](https://github.com/hw-native-sys/simpler/pull/1533) | a5 runner 维修期间跳过 ut-a5 | CI 与测试设施 | — |
| [#1481](https://github.com/hw-native-sys/simpler/pull/1481) | a5 runner 维修期间跳过 st-onboard-a5 | CI 与测试设施 | — |
| [#1522](https://github.com/hw-native-sys/simpler/pull/1522) | 仅改 markdown 的 PR 只跑 pre-commit | CI 与测试设施 | — |
| [#1509](https://github.com/hw-native-sys/simpler/pull/1509) | 以重叠而非墙钟时间断言 worker 并发 | CI 与测试设施 | — |
| [#1504](https://github.com/hw-native-sys/simpler/pull/1504) | 从文件而非父进程日志读取孤儿测试的子 pid | CI 与测试设施 | — |
| [#1490](https://github.com/hw-native-sys/simpler/pull/1490) | 在一个 L4 测试中给每个进程独立的计数器 slot | CI 与测试设施 | — |
| [#1578](https://github.com/hw-native-sys/simpler/pull/1578) | 在栈展开路径上回收 test_remote_endpoint 的服务线程 | CI 与测试设施 | — |
| [#1554](https://github.com/hw-native-sys/simpler/pull/1554) | 关于跨 worktree 共享分支引用的纪律规则 | 规则与工具 | — |
| [#1549](https://github.com/hw-native-sys/simpler/pull/1549) | 关于 kernel 中 pto:: 限定的 codestyle 规则 | 规则与工具 | — |
| [#1465](https://github.com/hw-native-sys/simpler/pull/1465) | 扩展 codestyle 规则 + 同步提交信息指引 | 规则与工具 | — |
| [#1516](https://github.com/hw-native-sys/simpler/pull/1516) | fix-pr 中先 rebase 再 squash；用三点 diff 检查 | 规则与工具 | — |
| [#1512](https://github.com/hw-native-sys/simpler/pull/1512) | 在 fix-pr skill 中读取全部三个 PR 评论面 | 规则与工具 | — |

共 92 个 PR；21 个用户可见（#1592 #1460 #1495 #1003 #1482 #1523 #1557 #1486 #1485 #1511 #1514 #1309 #1458 #1497 #1473 #1535 #1470 #1377 #1492 #1513 #1475）。

## Worker 与 L3 编排

### [#1592](https://github.com/hw-native-sys/simpler/pull/1592) committed_device_memory() API（L1 字节计数器 + L2/L3 查询） · `+355/-24, 23f` · ✓

通过 L1 字节计数器、L2 `ChipWorker` 属性、以及 `Worker` 门面上的 L3 控制 op，暴露 simpler 权威的已提交 HBM 总量（`aclrtGetMemInfo` 会少算）。Closes #1457。

### [#1460](https://github.com/hw-native-sys/simpler/pull/1460) Worker.submit 与按次运行的完成句柄 · `+615/-80, 9f` · ✓

`Worker.submit()` 构建 DAG 并返回一个 `RunHandle`（`done` / `wait` / `result`），此时设备工作可能仍在进行；`Worker.run()` 变为 `submit().wait()`。同一时刻只允许一次活跃运行。

### [#1467](https://github.com/hw-native-sys/simpler/pull/1467) 加入 launch-acceptance flight fence · `+933/-137, 35f` · —

将一次运行的"已受理启动"点与其完成点分离，使后一次 `submit()` 能在前一次运行仍在设备上执行时构建其图。A2A3 板上发布受理；其它端点退化为按完成处理。

### [#1466](https://github.com/hw-native-sys/simpler/pull/1466) 按 worker 运行隔离资源 · `+568/-51, 2f` · —

将某次运行创建的 Python 资源（remote slot、动态 CommDomain、L3-L2 区域、host-buffer 注册）绑定到拥有它的 `RunHandle`，因此完成一次运行只释放它自己的资源。

### [#1459](https://github.com/hw-native-sys/simpler/pull/1459) 隔离层级 worker 运行状态 · `+749/-350, 28f` · —

在按次运行的 fence 上跟踪完成与首个错误，并按运行给 TensorMap entry 命名空间，去除全局排空依赖，同时保持 `Worker.run` 阻塞。

### [#1495](https://github.com/hw-native-sys/simpler/pull/1495) 父进程消失后退出 fork 的 worker 子进程 · `+135/-418, 3f` · ✓

fork 的子进程现在在空闲路径上采样 `getppid()`，父进程死亡时拆解，而不再忙等一个已死的 mailbox 并永久占核（某共享机上曾有六个此类进程以约 99.6% CPU 运行 5-7 天）。

### [#1003](https://github.com/hw-native-sys/simpler/pull/1003) 检测 L3 worker 子进程退出而非永久自旋 · `+210/-41, 7f` · ✓

在轮询 mailbox 时用 `waitpid(WNOHANG)` 采样子进程存活；死掉的子进程被报告为 `ENDPOINT_FAILURE`（dispatch）或毒化 mailbox（control），而不再对着 `<defunct>` 子进程永久自旋。

### [#1482](https://github.com/hw-native-sys/simpler/pull/1482) finalize 被中断时绝不让 RunHandle 停留在非终态 · `+138/-12, 2f` · ✓

`RunHandle.wait()` 期间的异步异常不再让句柄停在非终态；发布是无条件的，被停放的等待者在有界间隔上重新检查，因此 `Worker.close()` 总能完成。

### [#1523](https://github.com/hw-native-sys/simpler/pull/1523) 拒绝来自不同树版本的 _task_interface · `+115/-2, 4f` · ✓

扩展记录其构建 commit，并在 import 时与工作树对比，报错并给出精确的重装命令，而不是在切分支/rebase 后把结构体字段静默读成 0。

### [#1557](https://github.com/hw-native-sys/simpler/pull/1557) 接受活跃分配内部的 copy_to/copy_from 范围 · `+187/-76, 4f` · ✓

在 provenance 中记录每个分配的字节跨度，接受任何完全包含在单个活跃分配内的拷贝范围，因此对常驻设备缓冲的局部更新（`base + offset`）不再被拒绝。Fixes #1537。

### [#1499](https://github.com/hw-native-sys/simpler/pull/1499) 禁止在 dispatch 路径上 sleep，并停止在其上 sleep · `+41/-15, 2f` · —

将 codestyle 规则 5 推广到 host，并移除 `LocalMailboxEndpoint::run` 中的 50 µs sleep；`run()` 中位 dispatch 从 150 µs 降到 51 µs。

### [#1494](https://github.com/hw-native-sys/simpler/pull/1494) 把三个子进程 mailbox 循环合并为一个状态机 · `+714/-278, 2f` · —

将 `_sub_worker_loop` / `_child_worker_loop` / `_run_chip_main_loop` 合并为一个 `_run_mailbox_loop`，使协议单一归属（"在 DONE 之前发布错误"的顺序集中于一处）。

### [#1524](https://github.com/hw-native-sys/simpler/pull/1524) 等 remote-L3 守护进程开始监听，而非固定 0.3 秒 · `+107/-161, 1f` · —

用端口轮询（`await_ready()`）替代连接前的固定 `sleep(0.3)`，修复在负载高的机器/macOS runner 上的 `ConnectionRefusedError`。

## 运行时与调度器

### [#1586](https://github.com/hw-native-sys/simpler/pull/1586) 修复调度器空闲时的 consumed-head 推进 · `+486/-108, 12f` · —

加入调度器本地的 `advance_pending_mask`，使竞争下的 ring-head COMPLETED→CONSUMED 转变不会丢失其回收边并把 `last_task_alive` 钉住，避免人为的 task-window/heap 背压。a2a3+a5 tmr。Fixes #1545。

### [#1565](https://github.com/hw-native-sys/simpler/pull/1565) 为 ready 组预留 NEXT_LEVEL worker · `+196/-65, 17f` · —

被阻塞的 NEXT_LEVEL 组只从后续单任务处预留头组的目标，在保持集合式全或无 dispatch 的同时让无关队列继续。Fixes #1551。

### [#1553](https://github.com/hw-native-sys/simpler/pull/1553) 在 AICPU 线程间并行化启动阶段 initial-classify · `+89/-32, 3f` · —

host_build_graph：每个 AICPU 线程在启动时分类任务范围的一个不相交切片；在 65792 任务的 paged_attention 图上，classify 阶段从 2.26 ms 降到 1.58 ms。

### [#1544](https://github.com/hw-native-sys/simpler/pull/1544) 专用解析线程（3S+1P） · `+305/-160, 5f` · —

host_build_graph：将 AICPU 线程拆为调度线程加一个拥有完成/wake-list 排空的解析线程；paged_attention batch=256 从 29.5 ms 降到 25.4 ms（-14%）。

### [#1452](https://github.com/hw-native-sys/simpler/pull/1452) 所有 AICPU 线程都参与调度（去掉 orch/sched 拆分） · `+60/-104, 9f` · —

host_build_graph 在 host 上构图，因此移除那个预留的无核"orchestrator"线程；在 aicpu_thread_num=4 时得到 4 个调度线程（原为 3）。

### [#1550](https://github.com/hw-native-sys/simpler/pull/1550) completion watermark 模块化 + 伪共享对齐修复 · `+46/-27, 4f` · —

抽取 completion-flag 辅助函数，用一次 CAS 跨连续前缀跳进 completed watermark，并给 `task_window_size` 独立 cache line 以消除与被 CAS 的 watermark 之间的伪共享。

### [#1530](https://github.com/hw-native-sys/simpler/pull/1530) 移除调度器冷路径中残留的死 dep_gen 守卫 · `-16, 2f` · —

在 dep_gen init 移到编排器线程后，删除两个被清空的 `is_dep_gen_enabled()` 守卫、一处过时注释和一个未用 include；a2a3+a5。

### [#1518](https://github.com/hw-native-sys/simpler/pull/1518) 让启动失败走公共 teardown；修正 Level-1 文档 · `+75/-54, 2f` · —

host_build_graph 的启动失败分支现在落入公共 teardown 而非直接返回 -1，因此失败的启动不再挂进 507018 op 超时。Fixes #1515。

### [#1478](https://github.com/hw-native-sys/simpler/pull/1478) 从设备而非字面量确定 SPMD sync_start 队列宽度 · `+744/-238, 25f` · —

六个 spmd_sync_start 场景测试从 `rt_available_cluster_count()`/`rt_available_aiv_count()` 推导队列宽度，并从上报的 `layout` 张量重建 golden，而非硬编码 24-cluster 几何。

### [#1463](https://github.com/hw-native-sys/simpler/pull/1463) 声明 K=1 运行时流水线契约 · `+330/-4, 8f` · —

定义带版本的 `PipelineContract` C ABI 及 HOST_PER_RUN/DEVICE_SCRATCH/EXEC_HANDLE 资源类；a2a3 host_build_graph 与 tmr 声明跨 KernelLaunch 的资源。ChipWorker 拒绝其无法满足的契约。

### [#1540](https://github.com/hw-native-sys/simpler/pull/1540) 代际安全的深度二流水线 slot · `+1678/-297, 30f` · —

让 A2/A3 host 运行时声明 `pipeline_depth = 2`，为每个 slot 提供资源副本和 `PipelineSlotLease {slot, generation}`，同时不让第二次运行进入设备执行。

### [#1461](https://github.com/hw-native-sys/simpler/pull/1461) 让 sync_start 排空在无选举下代际安全 · `+552/-223, 22f` · —

用 drain 尝试给每线程的 tree ack 打标签，并用调度器线程 0 作为固定的暂存协调者，在保持 64 字节共享状态布局的同时移除确定性运行时钩子。

### [#1486](https://github.com/hw-native-sys/simpler/pull/1486) 在编排器而非握手之后初始化 dep_gen · `+48/-17, 5f` · ✓

将 `dep_gen_aicpu_init()` 移到编排器线程，使早期 `submit_task` 记录不再在调度器仍握手时被丢弃——此前在满配设备宽度下会得到缺失最初若干任务的残缺图，却被报告为一致。

### [#1485](https://github.com/hw-native-sys/simpler/pull/1485) 前驱被消费时保留同一次运行的更新 TensorMap entry · `+68/-14, 6f` · ✓

`erase_task_outputs` 现在只在某 key 仍映射到被消费 slot 时才删它，因此被消费写入者的清理不会移除一个后来的同运行 OUTPUT 写入者所拥有的映射（那会让消费者提前 dispatch）。Fixes #1480。

### [#1511](https://github.com/hw-native-sys/simpler/pull/1511) cleanup_retired 只释放正在退休任务的 entry · `+229/-36, 10f` · ✓

只释放 `producer_task_id` 与正在退休任务匹配的 entry，因此被复用的共享 slot 不再丢掉仍存活任务的 TensorMap entry——release 构建中的静默损坏。a2a3+a5 tmr 与 a2a3 host_build_graph。

### [#1514](https://github.com/hw-native-sys/simpler/pull/1514) 修复空 ring heap 重定位死锁 · `+476/-4, 13f` · ✓

当整段分配能放进已排空的 heap ring 但两段空闲弧都不连续时，将 ring 重定位到其基址，同时保留环回守卫。补充 a2a3/a5/host_build_graph 分配器覆盖。Fixes #1469。

### [#1477](https://github.com/hw-native-sys/simpler/pull/1477) 按设备 cluster 数而非按 uint64_t 确定 CoreTracker 大小 · `+191/-90, 5f` · —

`MAX_CLUSTERS` 现在由 `PLATFORM_MAX_BLOCKDIM` 推导（以 `unsigned __int128` 支撑），因此一个调度线程可拥有整颗 24/36-cluster 设备而不越界 `core_id_map_`。今日为潜在问题（场景测试保持在每线程 21 cluster 以下）。

### [#1472](https://github.com/hw-native-sys/simpler/pull/1472) host_build_graph 回归测试与少计检查 · `+301/-38, 6f` · —

新增一个固定 block_dim 的用例，给 host 一个独立于上报 cluster 数的期望，从而捕获自洽的 Auto 用例无法发现的少计，并覆盖 host_build_graph 读路径。

## 设备与平台

### [#1309](https://github.com/hw-native-sys/simpler/pull/1309) 移除面向用户的 block_dim 开关 · `+304/-448, 121f` · ✓

删除 `CallConfig::block_dim` 及其在任务接口、mailbox wire 布局、remote-L3 协议和两个设备 runner 中的管线；runner 始终从 stream 容量解析 block 数。

### [#1458](https://github.com/hw-native-sys/simpler/pull/1458) rt_available_cluster_count / rt_available_aiv_count 编排辅助函数 · `+724/-174, 30f` · ✓

通过 ops 表暴露运行时在 wire 阶段锁存的 cluster/AIV 计数；并缓存 AICore stream 的 block_dim 上限，让 host_build_graph 在其 host 编排器读取前先发布 `worker_count`。

### [#1497](https://github.com/hw-native-sys/simpler/pull/1497) 提取 AICore .text 载荷前先链接 incore object · `+288/-65, 4f` · ✓

`compile_incore` 用 `ld.lld -e kernel_entry` 链接每个 object，从而应用 `.rela.text` 并折叠 `.text.*` COMDAT 组，使带数据重定位的 AscendC kernel 能加载；仓库内全部 202 个 kernel 产出字节相同的载荷。

### [#1500](https://github.com/hw-native-sys/simpler/pull/1500) 在发布句柄前清零 comm-domain 窗口 · `+56/-37, 4f` · —

在三个后端上把窗口清零移到发布之前，使 peer 的 barrier 信号不再在导入后被擦除。通过今日调用者不可达（移除一个顺序隐患）。Refs #1489。

### [#1464](https://github.com/hw-native-sys/simpler/pull/1464) 按流水线 slot 隔离 A2A3 run stream 集 · `+310/-18, 13f` · —

给 A2/A3 runner 每个流水线 slot 自己的 AICPU/AICore stream 集（首用时创建，按 slot 复用），把持久那一对保留给 bootstrap/control 工作。

### [#1462](https://github.com/hw-native-sys/simpler/pull/1462) 分离 A2A3 设备 launch 与 reap · `+30/-6, 2f` · —

将 `DeviceRunner::run()` 拆为 `launch_run()` + `reap_run()`，行为仍同步不变，使后续改动可延后 reap 而无需再拆分输入。

### [#1451](https://github.com/hw-native-sys/simpler/pull/1451) 将 a2a3 eager prewarm arena 移植到 a5 tmr · `+307/-43, 3f` · —

让 a5 runtime_maker 与 a2a3 的共享预建 arena prewarm 对齐；板上冷首跑 bind 约 9.58 ms → 热 约 0.002 ms。

## Python API

### [#1473](https://github.com/hw-native-sys/simpler/pull/1473) 在 task_interface 中加入 FP8/FP4 MX dtype 支持 · `+905/-1, 9f` · ✓

注册 `DataType.FP8E4M3FN` / `FP8E8M0` / `FP4E2M1`（含大小、nanobind 绑定、torch_interop 映射），使 torch FP8/FP4 张量能流经接口；新增一个板上 a5 的 `mx_fp_gemm` ST 覆盖 `TMATMUL_MX`。

### [#1535](https://github.com/hw-native-sys/simpler/pull/1535) 从 simpler 包根导出 Worker · `+124/-12, 5f` · ✓

`from simpler import Worker` 现在经由 PEP 562 `__getattr__` 解析，因此 `import simpler` 仍零开销，且在没有 `_task_interface` 扩展时也能工作。将 `simpler_setup` 记录为面向用户。

### [#1470](https://github.com/hw-native-sys/simpler/pull/1470) 场景测试 skip_golden 与自定义 compare 钩子 · `+201/-33, 4f` · ✓

新增 `CASES[*]["skip_golden"]` 与可覆写的 `compare_outputs()`，使有效范围由设备决定或仅有诊断张量的用例不再需要全局开关或 monkey-patch。

## DFX 与日志

### [#1377](https://github.com/hw-native-sys/simpler/pull/1377) 区分 deps_viewer 结构模式与数据流模式 · `+654/-68, 3f` · ✓

新增 `--edge-mode reduced_dataflow` / `omitted_dataflow`，按字节级 TensorMap 数据流证明选择边；在 `reduced`/`omitted` 中保留 creator 边并保留 `OUTPUT_EXISTING` 边界。

### [#1492](https://github.com/hw-native-sys/simpler/pull/1492) 在 host 编排器上为 host_build_graph 捕获 dep_gen · `+1444/-1033, 22f` · ✓

在 host 编排器上（经 `compute_task_fanin` / `submit_task_common` 钩子）捕获依赖图，产出与设备编排 replay 相同模式的 `deps.json`——`--enable-dep-gen` 现在在 host_build_graph 上可用。Fixes #1487。

### [#1513](https://github.com/hw-native-sys/simpler/pull/1513) 防止 L2 swimlane 记录跨越缓冲 · `+67/-99, 3f` · ✓

在 ACK 前预留每个 AICore 记录 slot，使 FIN 后的 AICPU 缓冲轮转不会把已完成任务重定向到下一个缓冲代。在 Qwen3-14B 预热工作负载上验证（860265 Prefill + 19264 Decode 记录一一对应）。

### [#1475](https://github.com/hw-native-sys/simpler/pull/1475) 用严重级别替代冗长的日志分层 · `+1170/-1149, 161f` · ✓

将 `LOG_INFO_V0..V9` 折叠为 `LOG_INFO` 并新增 `LOG_DEBUG`/`LOG_TIMING`/`LOG_WARN`/`LOG_ERROR`；默认阈值 `TIMING`，板上 TIMING 独立于 CANN 的 WARN 门控。Fixes #1429。

### [#1447](https://github.com/hw-native-sys/simpler/pull/1447) 缩减日志足迹：精简 LOG_* 调用点 · `+162/-321, 39f` · —

精简低信号 `LOG_*` 点：逐项细节降为 `LOG_DEBUG`，失败路径保留 ERROR/WARN，AICPU 热路径不带日志（codestyle 规则 7）。STRACE/ACL 不动。

## 示例

### [#1506](https://github.com/hw-native-sys/simpler/pull/1506) 重新采集 qwen3_14b_decode 并扩到全部 40 层 · `+29999/-11053, 124f` · —

从 pypto-lib `45be52c` 重新采集全部 40 层；attention 现在是一个 CANN FusedInferAttentionScore extern（移除七个 kernel），场景测试新增按 incore 的 `extra_include_dirs` 以引入 CANN devkit 头文件。Fixes #1484。

### [#1488](https://github.com/hw-native-sys/simpler/pull/1488) 将 bgemm 的 C 累加器暂存到设备（host_build_graph） · `+19/-14, 3f` · —

将 RMW 的 `C` 累加器声明为 INOUT（原为 OUT）使其被 host→device 暂存，修复仅在全套件下出现的 1e25-1e36 golden 不匹配。Fixes #1483。

### [#1547](https://github.com/hw-native-sys/simpler/pull/1547) 让 examples 树内部保持一致 · `+67, 13f` · —

将四个场景测试模块重命名以匹配其目录，为四个 L3 示例补上缺失的 `__init__.py`，并给 allreduce 一个（限 a2a3 的）测试。无行为变更。

### [#1568](https://github.com/hw-native-sys/simpler/pull/1568) notify-demo 测试从 fixture 取 platform 与 device · `+241/-9, 7f` · —

四个 `*_notify_demo` 测试采用 marker+fixture 模式，使 `--platform`/`--device` 被遵守并纳入 CI 分派；新增一个拒绝硬编码 platform 字面量的 pre-commit 钩子。Fixes #1561。

### [#1584](https://github.com/hw-native-sys/simpler/pull/1584) 在 a2a3 板上运行 deferred_notify_demo · `+2/-2, 1f` · —

在验证该 demo 于 CI 形态的 sweep 中通过后（此前的失败是缺少 SDMA 隔离的无效基线），在 a2a3 板上重新启用。a5 保持仅 sim。

### [#1573](https://github.com/hw-native-sys/simpler/pull/1573) merge_pipeline_barrier、scalar_data、benchmark_bgemm 的 README · `+236/-2, 4f` · —

记录三个 a2a3 示例——它们各自颠覆了树的一个默认（用 barrier 取代调度器、直接读写张量、shape 扫描）。

### [#1571](https://github.com/hw-native-sys/simpler/pull/1571) 四个 a2a3 paged_attention 变体的 README · `+216/-2, 5f` · —

记录四个同名目录之间的区别，并更正索引对 unroll 变体错误的一行说明。

### [#1576](https://github.com/hw-native-sys/simpler/pull/1576) a5 bgemm 与 deferred-completion demo 的 README · `+212/-5, 4f` · —

记录三个没有 a2a3 对应物的 a5 示例，包括 urma/sdma 完成 demo 的两步 overlay 构建。

### [#1559](https://github.com/hw-native-sys/simpler/pull/1559) 六个未记录 L3 示例的 README · `+492/-5, 7f` · —

为 `examples/workers/l3/` 中没有 README 的六个示例补上 README 和索引行（其中两个此前完全不在索引中）。

### [#1564](https://github.com/hw-native-sys/simpler/pull/1564) examples/、a2a3/、a5/ 的目录索引 · `+225/-1, 4f` · —

补上 `examples/` 缺失的三个索引，按各示例的增量分组 `@scene_test` 示例，并去孤立化 `INCORE_ORCHESTRATION_GUIDE.md`。

### [#1572](https://github.com/hw-native-sys/simpler/pull/1572) 从 unroll 编排头部删除过时的 N_UNROLL 值 · `+5/-6, 5f` · —

删除一处声称 `N_UNROLL=8` 而 `#define` 早已是 64 的头部注释；全部四份（a2a3/a5 示例 + st）。

## 文档

### [#1526](https://github.com/hw-native-sys/simpler/pull/1526) 面向用户的"在 simpler 上构建"文档 · `+804/-1, 9f` · —

新增 `docs/user/` 作为按任务路由的一层（安装、写并运行 kernel、profile、多芯片运行、调试），外加手工维护的 Python-API 与 CLI 参考页。

### [#1543](https://github.com/hw-native-sys/simpler/pull/1543) MkDocs 文档站点 + 自动生成 API 参考 · `+362/-3, 11f` · —

将 `docs/` 构建为可搜索站点，附带 griffe 自动生成的 `simpler.worker`/`task_interface`/`orchestrator` 参考；CI 中运行 `--strict` 构建与出树链接重写。

### [#1542](https://github.com/hw-native-sys/simpler/pull/1542) remote-buffer API 与 Worker 生命周期的 docstring · `+145/-7, 3f` · —

为 worker.py/task_interface.py/orchestrator.py 中每个公开的非嵌套符号补上 docstring，重点覆盖 L4 remote-buffer 调用和 `close()` 契约。

### [#1546](https://github.com/hw-native-sys/simpler/pull/1546) 让文档构建在无抑制下严格通过 · `+44/-50, 4f` · —

启用 `validation.nav.omitted_files`（缺失 nav 项现在会让 `--strict` 失败），标注九个 griffe 上报的参数，并删除最后一个抑制钩子。

### [#1581](https://github.com/hw-native-sys/simpler/pull/1581) 让 --strict 捕获损坏锚点，并修复其掩盖的六处 · `+22/-15, 7f` · —

启用 `validation.links.anchors: warn` 并修复六处损坏/方言分歧的标题锚点，使 GitHub 与 MkDocs 的 slug 一致。

### [#1525](https://github.com/hw-native-sys/simpler/pull/1525) docs/ 索引与运行时能力概览 · `+501/-55, 10f` · —

新增索引每篇文档的 `docs/README.md`、带 file:line 证据的 `capability-survey.md` 快照，以及 `docs/dfx/` 索引；去孤立化四篇未链接文档。

### [#1534](https://github.com/hw-native-sys/simpler/pull/1534) 更正与代码相矛盾的文档 · `+65/-52, 22f` · —

重新核对并修复承载信息的文档/注释说法（MMIO 内存类型、dispatch 等待是自旋而非 sleep、AICore ELF 惰性注册、comm-domain 句柄路径、SDMA 选择性开启）。

### [#1520](https://github.com/hw-native-sys/simpler/pull/1520) 停止重复运行时已打印的错误码表 · `+328/-270, 5f` · —

删去重述 `error_desc()`/`error_hint()` 的 "Meaning" 列，只保留日志无法提供的信息，并将追查流程按意图拆成子页。

### [#1528](https://github.com/hw-native-sys/simpler/pull/1528) 将三个 snake_case 文档文件名改为 kebab-case · `+43/-40, 33f` · —

重命名三篇文档为 kebab-case，并更新 30 个文件中的 64 处引用；只重写 `.md` 字符串，因此共享 `dep_gen` 拼写的代码标识符不受影响。

### [#1529](https://github.com/hw-native-sys/simpler/pull/1529) 更正 qwen3 重新采集遗留的两处说法 · `+32/-9, 2f` · —

更正 l0-swimlane 中"不再是 l0 目标"的说法（真正限制是工具缺口），并删除一行过时的 buffer-capacity 行。

### [#1519](https://github.com/hw-native-sys/simpler/pull/1519) 将 pypto-lib 描述为模型而非 kernel · `+3/-3, 1f` · —

修正三处把 pypto-lib 称作 "kernels" 的地方；它是围绕 `models/{qwen3,deepseek}/` 组织的。

### [#1517](https://github.com/hw-native-sys/simpler/pull/1517) 更名为 simpler 并加入 PTO 退役规则 · `+84/-20, 12f` · —

将 README 重命名为 simpler，加入 stack 章节，并加入 codestyle 规则 10（分级 PTO 命名退役）；对 17 处提及应用 prose 层。

### [#1501](https://github.com/hw-native-sys/simpler/pull/1501) 在设备错误码指南中加入 AICore 故障分诊 · `+84/-2, 1f` · —

从 #1489 调查中记录一个三步（F1/F2/F3）AICore 寻址故障分诊——通用 507018 背后的第三种机制。

### [#1502](https://github.com/hw-native-sys/simpler/pull/1502) 关于 host worker dispatch 延迟预算的调查 · `+110, 2f` · —

记录 `Worker.run()` 拆为约 43.3 µs 固定 + 8.08 µs/任务，且阻塞式唤醒会增加延迟，从延迟角度了结 #1498。

### [#1579](https://github.com/hw-native-sys/simpler/pull/1579) 让日志级别的分工落在两个文件都声明的位置 · `+71/-40, 2f` · —

将日志机制从 testing.md 移到 logging.md，使每个方面只有一个归属者（与 #1475 的严重级别模型相关）。

### [#1580](https://github.com/hw-native-sys/simpler/pull/1580) 让 testing skill 与 ci.yml 板上隔离项一致 · `+33/-5, 1f` · —

记录 CI 实际运行的 SDMA/HEAVY ignore 集，以及"把某个失败的板上测试单独跑一遍再判定为回归"的分诊规则。

### [#1577](https://github.com/hw-native-sys/simpler/pull/1577) V 分层退役后把 scalar_data README 修为 LOG_INFO · `+1/-1, 1f` · —

在 #1475 移除 `LOG_INFO_V0` 后，让 scalar_data README 与代码对齐。

### [#1569](https://github.com/hw-native-sys/simpler/pull/1569) 删除文档 workflow 中对已删钩子的引用 · `+2/-3, 1f` · —

移除 `mkdocs build --strict` 中指向已删 `griffe_filter.py` 的注释。

### [#1527](https://github.com/hw-native-sys/simpler/pull/1527) 为两个 sim CMakeLists 加上版权头 · `+16, 2f` · —

唯二未通过全仓 `check_headers.py` 扫描的文件补上所需的头。

### [#1471](https://github.com/hw-native-sys/simpler/pull/1471) 更正 doc-consistency 规则中的 MD013 说法 · `+5/-3, 1f` · —

修正规则，说明 MD013 已禁用（行长是约定而非强制）。

## CI 与测试设施

### [#1590](https://github.com/hw-native-sys/simpler/pull/1590) 测试类别维度，使只改一个套件的变更只跑该套件 · `+127/-38, 3f` · —

新增 `st_affected`/`ut_affected`（形状与 arch flag 相同，先减去 NON_CODE），使只改场景测试或只改单元测试的 diff 只跑对应套件；并把失败的 `git diff` 归入空集情形。

### [#1589](https://github.com/hw-native-sys/simpler/pull/1589) CI 变更检测的统一词汇 + 统一 fail-open 守卫 · `+168/-23, 4f` · —

把两套"不改变代码行为"的定义统一为 `NON_CODE`（现含 `mkdocs.yml`/`docs.yml`），将 `docs_only` 改名为 `non_code_only`，并把空 diff 测试合入一个守卫。

### [#1563](https://github.com/hw-native-sys/simpler/pull/1563) 重新启用 a5 自托管作业 · `+2/-4, 1f` · —

在 a5 runner 恢复服务后，还原 ut-a5 与 st-onboard-a5 的门控。

### [#1533](https://github.com/hw-native-sys/simpler/pull/1533) a5 runner 维修期间跳过 ut-a5 · `+2/-1, 1f` · —

短路 ut-a5，使其在 runner 无宿主时报告为跳过。

### [#1481](https://github.com/hw-native-sys/simpler/pull/1481) a5 runner 维修期间跳过 st-onboard-a5 · `+2/-1, 1f` · —

短路 st-onboard-a5；a5 覆盖回退到 st-sim-a5。

### [#1522](https://github.com/hw-native-sys/simpler/pull/1522) 仅改 markdown 的 PR 只跑 pre-commit · `+30/-12, 2f` · —

新增 `docs_only` flag，使 packaging-matrix 和四个 UT 作业在仅改 markdown 的 PR 上跳过，而不占用两个硬件 runner。

### [#1509](https://github.com/hw-native-sys/simpler/pull/1509) 以重叠而非墙钟时间断言 worker 并发 · `+67/-33, 2f` · —

用对每 worker 工作窗口的互相重叠断言，替代易抖动的 `elapsed < 0.8*serial` 界；并加入一条 testing 文档原则。Refs #1496。

### [#1504](https://github.com/hw-native-sys/simpler/pull/1504) 从文件而非父进程日志读取孤儿测试的子 pid · `+17/-8, 1f` · —

给父进程一个专用 pid 文件，使日志里的杂散数字不再被读作第四个 pid（`finally` 本会对其 SIGKILL）。

### [#1490](https://github.com/hw-native-sys/simpler/pull/1490) 在 test_l4_sub_and_l3_dispatch 中给每个进程独立的计数器 slot · `+29/-16, 1f` · —

给两个互不相同的自增进程各自的计数器 slot，修复非原子共享单元上仅在 macOS 出现的丢更新抖动。

### [#1578](https://github.com/hw-native-sys/simpler/pull/1578) 在栈展开路径上回收 test_remote_endpoint 的服务线程 · `+107/-23, 1f` · —

一个 `ScopedServerThread` 在其析构中 join，使构造函数抛出时不再析构一个可 join 的 `std::thread` 而中止整个 ut-cpp 二进制。

## 规则与工具

### [#1554](https://github.com/hw-native-sys/simpler/pull/1554) 关于跨 worktree 共享分支引用的纪律规则 · `+70, 1f` · —

新增规则 6：只创建或重置你独占的分支；记录 `git checkout -B` 这个会悄悄移动另一个 worktree HEAD 的陷阱。

### [#1549](https://github.com/hw-native-sys/simpler/pull/1549) 关于 kernel 中 pto:: 限定的 codestyle 规则 · `+40, 1f` · —

新增规则 11：新 kernel 用 `pto::` 限定且绝不添加 `using namespace pto;`；一个文件要么全限定要么全不限定；不做全仓扫改。

### [#1465](https://github.com/hw-native-sys/simpler/pull/1465) 扩展 codestyle 规则并同步提交信息指引 · `+63/-1, 2f` · —

加入过程叙述注释禁令（也适用于提交信息）、host-C++/wire-POD 边界规则，以及不引入新 PTO2 的规则。

### [#1516](https://github.com/hw-native-sys/simpler/pull/1516) fix-pr 中先 rebase 再 squash，并用三点 diff 检查 · `+48/-6, 2f` · —

修正 fix-pr skill 的 squash-then-rebase 顺序（那会回退基线期间新增的文件），并加入三点 diff 校验。

### [#1512](https://github.com/hw-native-sys/simpler/pull/1512) 在 fix-pr skill 中读取全部三个 PR 评论面 · `+213/-59, 4f` · —

除 review 线程外，还抓取 review 摘要正文和 PR 会话评论，并在按 PR 的账本中跟踪已处理的反馈。
