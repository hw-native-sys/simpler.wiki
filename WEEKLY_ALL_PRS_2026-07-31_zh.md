# simpler —— 全部合入 PR（2026-07-31 ~ 2026-08-06）

窗口内合入的所有 PR 完整清单（内部 + 面向用户）。
`用户可见` ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-07-31.md` 中。
Size = `+added/-deleted, N files`。

## 总览

| PR | 标题 | 分类 | 用户可见 |
| --- | --- | --- | :---: |
| [#1681](https://github.com/hw-native-sys/simpler/pull/1681) | 应用 Worker/Chip/Core 分层命名约定 | Naming·API | ✓ |
| [#1676](https://github.com/hw-native-sys/simpler/pull/1676) | 定义分层运行时命名 | Naming·API | — |
| [#1521](https://github.com/hw-native-sys/simpler/pull/1521) | AICPU 架构默认值自动化 (a2a3/a5) | Naming·API | ✓ |
| [#1648](https://github.com/hw-native-sys/simpler/pull/1648) | 支持 256 个 chip 级 tensor 参数 | Naming·API | ✓ |
| [#1599](https://github.com/hw-native-sys/simpler/pull/1599) | Buffer/Tensor wire ABI 与 owner 侧 create_buffer | Buffer·Remote | ✓ |
| [#1703](https://github.com/hw-native-sys/simpler/pull/1703) | 加固 Buffer/Tensor wire 校验与 create_buffer 子节点检查 | Buffer·Remote | ✓ |
| [#1704](https://github.com/hw-native-sys/simpler/pull/1704) | 检查此前被信任的 buffer 描述符字段 | Buffer·Remote | ✓ |
| [#1688](https://github.com/hw-native-sys/simpler/pull/1688) | 一个跨两台机器的 L4 示例及其 CI job | Buffer·Remote | ✓ |
| [#1692](https://github.com/hw-native-sys/simpler/pull/1692) | 验证远端启动失败的清理 | Buffer·Remote | — |
| [#1583](https://github.com/hw-native-sys/simpler/pull/1583) | generation 安全的双帧本地 endpoint | Buffer·Remote | — |
| [#1664](https://github.com/hw-native-sys/simpler/pull/1664) | 致命 AICore 错误后避免远端拆卸 | Buffer·Remote | — |
| [#1444](https://github.com/hw-native-sys/simpler/pull/1444) | 为 host_build_graph 增加图执行 | host_build_graph | ✓ |
| [#1661](https://github.com/hw-native-sys/simpler/pull/1661) | 将 a5 host_build_graph 收敛到 host 编排运行时 | host_build_graph | ✓ |
| [#1659](https://github.com/hw-native-sys/simpler/pull/1659) | init-on-write 有界 SM 上传 + 跳过 orch 块 | host_build_graph | — |
| [#1674](https://github.com/hw-native-sys/simpler/pull/1674) | 加固 host-build-graph 校验与拆卸 | host_build_graph | — |
| [#1651](https://github.com/hw-native-sys/simpler/pull/1651) | 通过 host 视图解析 host 编排器的 tensor 访问 | host_build_graph | — |
| [#1587](https://github.com/hw-native-sys/simpler/pull/1587) | 让 HBG 后继准备与活动执行重叠 | host_build_graph | — |
| [#1655](https://github.com/hw-native-sys/simpler/pull/1655) | 让 hbg 文档/注释与轮询运行时模型对齐 | host_build_graph | — |
| [#1670](https://github.com/hw-native-sys/simpler/pull/1670) | 用 #pragma once 替换传统头文件卫士 | host_build_graph | — |
| [#1450](https://github.com/hw-native-sys/simpler/pull/1450) | 将单设备 TMR 场景与示例移植到 A5 | A5 runtime | ✓ |
| [#1615](https://github.com/hw-native-sys/simpler/pull/1615) | 默认启用 A5 SDMA workspace | A5 runtime | ✓ |
| [#1602](https://github.com/hw-native-sys/simpler/pull/1602) | 让 a5 DFX collector 经由 MemoryAllocator | A5 runtime | ✓ |
| [#1647](https://github.com/hw-native-sys/simpler/pull/1647) | 在 a5 L2 swimlane 中暴露 SPMD sub-retire | A5 runtime | ✓ |
| [#1678](https://github.com/hw-native-sys/simpler/pull/1678) | 声明 A5 TMR 流水线契约 | A5 runtime | — |
| [#1641](https://github.com/hw-native-sys/simpler/pull/1641) | 增加 ready sync-start 优先车道 (a5/tmr) | A5 runtime | — |
| [#1603](https://github.com/hw-native-sys/simpler/pull/1603) | 拆分 A5 L2 record 的 reserve 与 commit | A5 runtime | — |
| [#1680](https://github.com/hw-native-sys/simpler/pull/1680) | 守卫 A5 TMR AICPU 线程索引 | A5 runtime | — |
| [#1593](https://github.com/hw-native-sys/simpler/pull/1593) | 预构建 A5 派发上下文 | A5 runtime | — |
| [#1600](https://github.com/hw-native-sys/simpler/pull/1600) | 在直连 HAL 站点尊重 ASCEND_RT_VISIBLE_DEVICES | Platform·device | ✓ |
| [#1552](https://github.com/hw-native-sys/simpler/pull/1552) | 将 A5 CPU 拓扑回退限定到 x86 标准卡 | Platform·device | — |
| [#1622](https://github.com/hw-native-sys/simpler/pull/1622) | 记录 A5 AICPU 核选择策略 | Platform·device | — |
| [#1613](https://github.com/hw-native-sys/simpler/pull/1613) | 报告 NEXT_LEVEL 预留停滞 | Scheduler·lifecycle | ✓ |
| [#1610](https://github.com/hw-native-sys/simpler/pull/1610) | 让结构性死锁检测具备 scope 感知 | Scheduler·lifecycle | ✓ |
| [#1574](https://github.com/hw-native-sys/simpler/pull/1574) | 可推进的 native-run 生命周期 | Scheduler·lifecycle | — |
| [#1685](https://github.com/hw-native-sys/simpler/pull/1685) | 按 native run 携带 host 回调与启动身份 | Scheduler·lifecycle | — |
| [#1683](https://github.com/hw-native-sys/simpler/pull/1683) | 将设备入队与完成排空分离 | Scheduler·lifecycle | — |
| [#1700](https://github.com/hw-native-sys/simpler/pull/1700) | 让流启动精确化 | Scheduler·lifecycle | — |
| [#1725](https://github.com/hw-native-sys/simpler/pull/1725) | 在 drain 前挂接设备并退休已死的 dep_gen capture API | Scheduler·lifecycle | — |
| [#1694](https://github.com/hw-native-sys/simpler/pull/1694) | 在 child loop 上运行 native progress | Scheduler·lifecycle | — |
| [#1724](https://github.com/hw-native-sys/simpler/pull/1724) | 在 arming 块之外发布 a2a3 流归属 | Scheduler·lifecycle | — |
| [#1695](https://github.com/hw-native-sys/simpler/pull/1695) | 给每次运行自己的 host tensor accessor | Scheduler·lifecycle | — |
| [#1673](https://github.com/hw-native-sys/simpler/pull/1673) | 协作式 init 取消与可重试清理 journal | Scheduler·lifecycle | — |
| [#1689](https://github.com/hw-native-sys/simpler/pull/1689) | 完成可重试的 worker 拆卸 | Scheduler·lifecycle | — |
| [#1663](https://github.com/hw-native-sys/simpler/pull/1663) | 为 register/unregister 加栅栏并让 shutdown 粘滞 | Scheduler·lifecycle | — |
| [#1671](https://github.com/hw-native-sys/simpler/pull/1671) | 关闭剩余的 callable 准入竞争 | Scheduler·lifecycle | — |
| [#1672](https://github.com/hw-native-sys/simpler/pull/1672) | Worker.register() 中 init 后的资格复检 | Scheduler·lifecycle | — |
| [#1541](https://github.com/hw-native-sys/simpler/pull/1541) | 让整轮 FIFO 准入具备失败安全 | Scheduler·lifecycle | — |
| [#1612](https://github.com/hw-native-sys/simpler/pull/1612) | group head 等待时阻塞 scheduler | Scheduler·lifecycle | — |
| [#1558](https://github.com/hw-native-sys/simpler/pull/1558) | 本地早期 sync-start 避免全局排空 | Scheduler·lifecycle | — |
| [#1686](https://github.com/hw-native-sys/simpler/pull/1686) | 依据返回的 slot 指针守卫 tensor producer 解析 | Scheduler·lifecycle | — |
| [#1714](https://github.com/hw-native-sys/simpler/pull/1714) | 释放已准备的 collector 并让 arming 失败安全 | Scheduler·lifecycle | — |
| [#1657](https://github.com/hw-native-sys/simpler/pull/1657) | 依据标记可见性门控设备阶段传输 | Scheduler·lifecycle | — |
| [#1707](https://github.com/hw-native-sys/simpler/pull/1707) | 跳过未用到的 task-timing 尾部回读 | Scheduler·lifecycle | — |
| [#1662](https://github.com/hw-native-sys/simpler/pull/1662) | 用背压保护 args dump arena 复用 | Scheduler·lifecycle | — |
| [#1701](https://github.com/hw-native-sys/simpler/pull/1701) | 为 Core swimlane 重放恢复被标记的 tensor | DFX·logging | ✓ |
| [#1699](https://github.com/hw-native-sys/simpler/pull/1699) | 原子写出每条 sim 设备日志记录 | DFX·logging | ✓ |
| [#1691](https://github.com/hw-native-sys/simpler/pull/1691) | 保持 fork 的 host 日志记录完整 | DFX·logging | ✓ |
| [#1658](https://github.com/hw-native-sys/simpler/pull/1658) | 让 profiler 的 host-ready 交接无损 | DFX·logging | — |
| [#1693](https://github.com/hw-native-sys/simpler/pull/1693) | 在完成时释放 A5 swimlane buffer | DFX·logging | — |
| [#1669](https://github.com/hw-native-sys/simpler/pull/1669) | 无设备的 fake-chip-L3 测试脚手架 + 资格用例 | Test infra | — |
| [#1649](https://github.com/hw-native-sys/simpler/pull/1649) | 证明 sim runner 会发布 launch acceptance | Test infra | — |
| [#1614](https://github.com/hw-native-sys/simpler/pull/1614) | 覆盖重叠的 group 预留 | Test infra | — |
| [#1638](https://github.com/hw-native-sys/simpler/pull/1638) | 在会话超时处理器中串行化 faulthandler dump | Test infra | — |
| [#1636](https://github.com/hw-native-sys/simpler/pull/1636) | 会话超时 HUNG 处理器中的事件驱动排空 | Test infra | — |
| [#1634](https://github.com/hw-native-sys/simpler/pull/1634) | 让会话超时测试在 runner 负载下无竞争 | Test infra | — |
| [#1611](https://github.com/hw-native-sys/simpler/pull/1611) | fixture 拆卸期间排空 scheduler mock | Test infra | — |
| [#1668](https://github.com/hw-native-sys/simpler/pull/1668) | scheduler 测试拆卸期间排空 SUB worker | Test infra | — |
| [#1675](https://github.com/hw-native-sys/simpler/pull/1675) | 持久化 scene-test kernel 编译缓存 | CI·build | ✓ |
| [#1631](https://github.com/hw-native-sys/simpler/pull/1631) | zip(strict=) 破坏 Python 3.9 支持 | CI·build | ✓ |
| [#1652](https://github.com/hw-native-sys/simpler/pull/1652) | 从重放的编译命令中剥离 target triple | CI·build | — |
| [#1687](https://github.com/hw-native-sys/simpler/pull/1687) | 拆分按架构的 NPU/sim 工作流并合并 OS 设置 | CI·build | — |
| [#1640](https://github.com/hw-native-sys/simpler/pull/1640) | 去重可复用的 CI 工作流 | CI·build | — |
| [#1598](https://github.com/hw-native-sys/simpler/pull/1598) | 增加 CPU 应急车道与 /run-cpu 管理按钮 | CI·build | — |
| [#1635](https://github.com/hw-native-sys/simpler/pull/1635) | 对仅改 tests 的变更门控 packaging 与 profiling smoke | CI·build | — |
| [#1607](https://github.com/hw-native-sys/simpler/pull/1607) | 对仅改 examples 的变更停止 packaging/profiling smoke | CI·build | — |
| [#1609](https://github.com/hw-native-sys/simpler/pull/1609) | 把 SDMA 变成声明式能力，删除过时的 ci.yml 引用 | CI·build | — |
| [#1633](https://github.com/hw-native-sys/simpler/pull/1633) | 车道 pre-commit 对 canonical main 与 PR head 做 diff | CI·build | — |
| [#1632](https://github.com/hw-native-sys/simpler/pull/1632) | 恢复车道 T1 venv 步骤中的 pip 升级 | CI·build | — |
| [#1630](https://github.com/hw-native-sys/simpler/pull/1630) | 车道 T1 venv 使用 runner 的 python3 加 pip 缓存 | CI·build | — |
| [#1629](https://github.com/hw-native-sys/simpler/pull/1629) | 车道 T1 job 使用 setup-python 3.10 加 pip 缓存 | CI·build | — |
| [#1628](https://github.com/hw-native-sys/simpler/pull/1628) | 把 /run-cpu 车道结果回报到 PR | CI·build | — |
| [#1627](https://github.com/hw-native-sys/simpler/pull/1627) | 将车道 packaging venv 回退为普通 venv | CI·build | — |
| [#1626](https://github.com/hw-native-sys/simpler/pull/1626) | 从车道 pre-commit 工具链校验中去掉 graphviz 检查 | CI·build | — |
| [#1722](https://github.com/hw-native-sys/simpler/pull/1722) | 从 pod job 去掉多余的 concurrency group | CI·build | — |
| [#1709](https://github.com/hw-native-sys/simpler/pull/1709) | 在 x86 runner 上跳过 A5 SDMA 测试 | CI·build | — |
| [#1601](https://github.com/hw-native-sys/simpler/pull/1601) | 为 golden 限制 torch 线程数，并把 qwen 放回 sweep | CI·build | — |
| [#1684](https://github.com/hw-native-sys/simpler/pull/1684) | 增加文档目录索引 | Docs | — |
| [#1653](https://github.com/hw-native-sys/simpler/pull/1653) | 陈述 B4 之后的 runner 几何、流与 TLS 契约 | Docs | — |
| [#1617](https://github.com/hw-native-sys/simpler/pull/1617) | 让 ci.md 与其描述的门控对齐 | Docs | — |
| [#1621](https://github.com/hw-native-sys/simpler/pull/1621) | 让镜像 CI 的配方带上两次 onboard pytest | Docs | — |
| [#1637](https://github.com/hw-native-sys/simpler/pull/1637) | 让本地 onboard sweep 与 CI 用同样的 marker 形状 | Docs | — |
| [#1620](https://github.com/hw-native-sys/simpler/pull/1620) | 在 testing skill 的配方里用 marker 选择 SDMA 测试 | Docs | — |
| [#1606](https://github.com/hw-native-sys/simpler/pull/1606) | 记录 qwen 406 秒的分解与四个错误答案 | Docs | — |
| [#1605](https://github.com/hw-native-sys/simpler/pull/1605) | 消除双域 L3 示例中 "overlap" 的歧义 | Docs | — |

共 94 个 PR；21 个用户可见 (#1681 #1521 #1648 #1599 #1703 #1704 #1688 #1444 #1661 #1450 #1615 #1602 #1647 #1600 #1613 #1610 #1701 #1699 #1691 #1675 #1631)。

## Naming·API

### [#1681](https://github.com/hw-native-sys/simpler/pull/1681) 应用 Worker/Chip/Core 分层命名约定 · `+9483/-9173, 661f` · ✓

按 codestyle 规则 13 的仓库级改名：`L0TaskArgs`→`CoreTaskArgs`、`L2TaskArgs`→`ChipTaskArgs`、C++/kernel 的 `Tensor` 设备描述符→`ChipTensor`、`--enable-l2-swimlane`→`--enable-chip-swimlane`、`simpler_setup.tools.l0_swimlane`→`core_swimlane`。无兼容别名；wire 布局不变。仓库外的 kernel/orchestration 源码必须迁移。

### [#1676](https://github.com/hw-native-sys/simpler/pull/1676) 定义分层运行时命名 · `+39/-0, 1f` · —

#1681 的纯文档配套：陈述改名所应用的 Worker/Chip/Core 命名约定。

### [#1521](https://github.com/hw-native-sys/simpler/pull/1521) AICPU 架构默认值自动化 · `+128/-208, 101f` · ✓

`aicpu_thread_num` 默认值变为 `0`（自动）—— a2a3 解析为 4 线程，a5 为 5；保留显式覆盖，普通运行下单线程被拒。许多 scene test 删掉了写死的 `aicpu_thread_num`。

### [#1648](https://github.com/hw-native-sys/simpler/pull/1648) 支持 256 个 chip 级 tensor 参数 · `+75/-28, 6f` · ✓

将 chip callable / task storage / L2 容量从 128 提到 256，每个 mailbox 帧从 32 增至 64 KiB，签名溢出时报告请求数与支持数。

## Buffer·Remote

### [#1599](https://github.com/hw-native-sys/simpler/pull/1599) Buffer/Tensor wire ABI 与 owner 侧 create_buffer · `+2083/-21, 15f` · ✓

新增带类型、自描述的 `Buffer`/`Tensor` wire 类型（canonical identity + backend 描述符 + strided 视图）以及基于 POSIX shm 的 `Worker.create_buffer(nbytes)`，配单一的 `validate_tensor` 接收校验。行为中立：`TaskArgs` 仍派发设备 POD，`Tensor` 尚不可提交。

### [#1703](https://github.com/hw-native-sys/simpler/pull/1703) 加固 Buffer/Tensor wire 校验与 create_buffer 子节点检查 · `+317/-38, 7f` · ✓

修复 `tensor_extent_bytes`/`tensors_overlap` 的溢出（回绕的 extent 会让越界视图通过校验，完全重叠的视图却比较为不相交），对 `operator==` 加界，并让 `create_buffer` 的 L3+ 子节点检查计入 L4 next-level SHM 子节点。

### [#1704](https://github.com/hw-native-sys/simpler/pull/1704) 检查此前被信任的 buffer 描述符字段 · `+382/-17, 7f` · ✓

`validate_buffer_descriptor` 现在对缓存命中的导入描述符逐字段比较，校验 POSIX-shm 对象大小是否与声明相符，要求与后端匹配的 body 形状，将 shm 名限制为可打印 ASCII，并要求保留字节为零。

### [#1688](https://github.com/hw-native-sys/simpler/pull/1688) 一个跨两台机器的 L4 示例及其 CI job · `+1763/-104, 30f` · ✓

新增 `examples/workers/l4/vector_add_mixed_l3`，在一次运行中向 fork 的本地 L3 与 TCP 挂接的远端 L3 派发；新 `_st-pod.yml` 驱动一对机器。同时修复 L4 parent 资格判定（遍历冻结拓扑），并将 `simpler-remote-worker` 收窄到 `host_tcp`。

### [#1692](https://github.com/hw-native-sys/simpler/pull/1692) 验证远端启动失败的清理 · `+371/-17, 3f` · —

测试覆盖：针对真实 L4/L3 进程树演练 open-timeout、later-remote-failure 和 endpoint-attach-failure，并在 daemon 复用前断言精确的 PID/PGID/SHM/session 清理。

### [#1583](https://github.com/hw-native-sys/simpler/pull/1583) generation 安全的双帧本地 endpoint · `+4271/-386, 26f` · —

在活动 native run 之后暂存一个后继帧而不越过 launch 栅栏，由一个有界进度所有者以每帧 generation 与派发身份驱动两条车道；保留单帧兼容路径。

### [#1664](https://github.com/hw-native-sys/simpler/pull/1664) 致命 AICore 错误后避免远端拆卸 · `+829/-191, 26f` · —

致命 AICore 拆卸不再去遍历中毒卡无法回收的设备资源（那会让 `Worker.close()` 阻塞在驱动的 remote-event 超时上），而是强制复位并遗忘失败 generation 的句柄。紧急 shutdown 在 join 前先给所有核发信号，共用一个 deadline。

## host_build_graph

### [#1444](https://github.com/hw-native-sys/simpler/pull/1444) 为 host_build_graph 增加图执行 · `+6139/-198, 46f` · ✓

`rt_submit_graph(&fn, args, ...)` 在首次调用时记录一个定形 AIC/AIV/MIX/SPMD DAG，此后作为单个缓存 `GRAPH` 任务重放，仅刷新动态地址补丁。随附 scene tests 及一个三层 Qwen3-14B workload。

### [#1661](https://github.com/hw-native-sys/simpler/pull/1661) 将 a5 host_build_graph 收敛到 host 编排运行时 · `+19675/-3398, 79f` · ✓

a5 `host_build_graph` 现在跑 a2a3 的 host 编排树（六个架构相关文件不同），scene tests 迁移到 `submit_task`/`ChipTensor` ABI，`task_timing` 在 a5 上启用。

### [#1659](https://github.com/hw-native-sys/simpler/pull/1659) init-on-write 有界 SM 上传 + 跳过 orch 块 · `+324/-38, 12f` · —

削减 HBG 每次派发的 host bind：共享内存镜像改为 init-on-write 并按任务数有界上传，runtime-arena 上传中丢弃仅 host 使用的 orchestrator 块（~8.5 MB）。新增 `READY_QUEUE_OVERFLOW` 守卫。

### [#1674](https://github.com/hw-native-sys/simpler/pull/1674) 加固 host-build-graph 校验与拆卸 · `+1528/-2645, 36f` · —

以 `INVALID_ARGS` 拒绝非法的 block/subtask 总数与伪造的 tensor producer ID（而非断言），跨 cluster 保持 128 位 MIX 放置，并仅在最后一个线程完成运行时销毁后才发布清理资格。

### [#1651](https://github.com/hw-native-sys/simpler/pull/1651) 通过 host 视图解析 host 编排器的 tensor 访问 · `+440/-29, 6f` · —

host 编排器中的 `get_tensor_data`/`set_tensor_data` 通过每 tensor 注册的 host 视图解析地址，而非直接解引用 `buffer.addr`，使没有恒等 host 映射的后端（a5，或 `halHostRegister` 失败时的 a2a3）不再段错误。

### [#1587](https://github.com/hw-native-sys/simpler/pull/1587) 让 HBG 后继准备与活动执行重叠 · `+2016/-376, 33f` · —

在前驱执行时，于一个 lease 选定的独立 slot/arena bank 中准备一个 HBG 后继，设备启动仍 FIFO 串行，并在整条流水线中携带 generation 绑定的身份；要求统一的 host-runtime 流水线 ABI。

### [#1655](https://github.com/hw-native-sys/simpler/pull/1655) 让 hbg 文档/注释与轮询运行时模型对齐 · `+30/-37, 6f` · —

纯文档/注释：把过时的引用从已删除的 refcount 依赖模型重定向到当前的 `completed_watermark` 轮询模型，并修正 `task_window` 默认值。

### [#1670](https://github.com/hw-native-sys/simpler/pull/1670) 用 #pragma once 替换传统头文件卫士 · `+60/-92, 15f` · —

将 `src/a5/runtime/host_build_graph/` 下剩余的 13 个 `#ifndef` 卫士转为 `#pragma once`，并删除两处过时的 args-dump 文档引用。

## A5 runtime

### [#1450](https://github.com/hw-native-sys/simpler/pull/1450) 将单设备 TMR 场景与示例移植到 A5 · `+5550/-7, 46f` · ✓

将单设备 a2a3 `tensormap_and_ringbuffer` 覆盖移植到 A5，并新增 `scalar_data`、paged-attention ringbuffer 和 `merge_pipeline_barrier` 示例及一份 A5 InCore 编排指南。排除多设备与 `spmd_paged_attention`。

### [#1615](https://github.com/hw-native-sys/simpler/pull/1615) 默认启用 A5 SDMA workspace · `+106/-337, 17f` · ✓

A5 onboard host 运行时默认预置 SDMA workspace（URMA 作为显式备选保留），默认运行 SDMA 完成示例，并按构建记录/校验固定的 PTO-ISA 版本。

### [#1602](https://github.com/hw-native-sys/simpler/pull/1602) 让 a5 DFX collector 经由 MemoryAllocator · `+44/-24, 1f` · ✓

a5 profiling collector 通过受跟踪的 `MemoryAllocator` 分配设备 buffer（而非裸 `rtMalloc`），使其 HBM 现在被 `committed_device_memory()` 计入，与 a2a3 一致。

### [#1647](https://github.com/hw-native-sys/simpler/pull/1647) 在 a5 L2 swimlane 中暴露 SPMD sub-retire · `+228/-26, 10f` · ✓

从 a2a3 scheduler 移植 `phase_subretire_count` 计数，使非最终 SPMD FIN 在 a5 Complete 阶段保持可见；对齐 swimlane 转换器与开销报告。

### [#1678](https://github.com/hw-native-sys/simpler/pull/1678) 声明 A5 TMR 流水线契约 · `+172/-12, 5f` · —

暴露 A5 TMR 运行时的流水线深度与资源归属，使 `ChipWorker` 正确预置两个在飞 slot，配单元测试校验 ABI 与 arena 拓扑。

### [#1641](https://github.com/hw-native-sys/simpler/pull/1641) 增加 ready sync-start 优先车道 (a5/tmr) · `+202/-124, 6f` · —

将 a5 ready sync-start 队组经由专用的按形状队列路由，使其先于常规 ready 工作占核，镜像 a2a3 的暂存顺序。

### [#1603](https://github.com/hw-native-sys/simpler/pull/1603) 拆分 A5 L2 record 的 reserve 与 commit · `+84/-9, 3f` · —

在 ACK 前预留 A5 L2 task-record slot，执行后提交该确切 slot，使 buffer 轮转不会把 record 挪到更晚的 generation；swimlane DFX 关闭时跳过 AICore timer 读取。

### [#1680](https://github.com/hw-native-sys/simpler/pull/1680) 守卫 A5 TMR AICPU 线程索引 · `+15/-0, 2f` · —

在 a5 `AicpuExecutor::run()` 索引 per-thread 状态之前拒绝非法的 affinity/fallback 线程索引，并在错误路径发布 `runtime_init_ready_` 以释放自旋等待的 scheduler 线程。

### [#1593](https://github.com/hw-native-sys/simpler/pull/1593) 预构建 A5 派发上下文 · `+74/-52, 5f` · —

在调度前初始化不变的 completion/context 指针，将派发写入限定为随任务变化的字段，使冷路径初始化与 deferred-slab 复用与 a2a3 对齐。

## Platform·device

### [#1600](https://github.com/hw-native-sys/simpler/pull/1600) 在直连 HAL 站点尊重 ASCEND_RT_VISIBLE_DEVICES · `+306/-9, 9f` · ✓

在 `ASCEND_RT_VISIBLE_DEVICES` 隔离下，直连的 `hal*`/`dsmi_*` 调用现在经 `acl_to_hal_device_id` 把 ACL 逻辑 id 翻译为驱动可见 id，修复 a2a3 与 a5 上芯片 bring-up 以 `halMemCtl rc=42` 失败。

### [#1552](https://github.com/hw-native-sys/simpler/pull/1552) 将 A5 CPU 拓扑回退限定到 x86 标准卡 · `+195/-5, 5f` · —

仅在 `CPU_TOPO` 不可用时，对已验证的 x86 Ascend950PR_9579 签名使用 OCCUPY 推导的拓扑，其他 host/SoC 保留既有失败行为。

### [#1622](https://github.com/hw-native-sys/simpler/pull/1622) 记录 A5 AICPU 核选择策略 · `+287/-0, 2f` · —

记录拓扑探测契约与场景相关的放置/容量规则（FG、FG+SMT、PG1、PG2），并加入 MkDocs 导航。

## Scheduler·lifecycle

### [#1613](https://github.com/hw-native-sys/simpler/pull/1613) 报告 NEXT_LEVEL 预留停滞 · `+301/-13, 7f` · ✓

当一个被阻塞的 NEXT_LEVEL group head 让一个已预留但空闲的目标等待超过 5 秒时，每个 episode 发一条诊断。仅为观测 —— 不判定死锁、不释放预留、不改变放置。

### [#1610](https://github.com/hw-native-sys/simpler/pull/1610) 让结构性死锁检测具备 scope 感知 · `+372/-172, 18f` · ✓

把任一 open scope 保留的最老任务传给分配器/池路径，使结构性死锁 fatal 只在该 slot 是回收头时立即触发；否则仍由 500 ms 无进展超时裁决，从而消除正常回收期间的虚假 fatal。

### [#1574](https://github.com/hw-native-sys/simpler/pull/1574) 可推进的 native-run 生命周期 · `+2769/-324, 37f` · —

在阻塞式 `simpler_run`/`ChipWorker.run` 契约之下，将 native 执行拆为 prepare/launch/poll-wait/finalize 阶段，用粘滞唤醒承接 launch acceptance，并拒绝陈旧的 slot/lease/epoch 令牌。

### [#1685](https://github.com/hw-native-sys/simpler/pull/1685) 按 native run 携带 host 回调与启动身份 · `+983/-1118, 49f` · —

用一个由放置拥有的 native-run 上下文替代环境式的 runner/slot/bank/identity setter，该上下文按运行绑定完整的 `HostApiOps` 表；准入后以 `run_epoch` 作为身份。

### [#1683](https://github.com/hw-native-sys/simpler/pull/1683) 将设备入队与完成排空分离 · `+1098/-441, 35f` · —

在每个后端暴露真正的非阻塞完成查询，同时把运行拥有的线程/句柄/诊断保留到显式排空阶段；a2a3 完成仅在证实 fence 后发布。

### [#1700](https://github.com/hw-native-sys/simpler/pull/1700) 让流启动精确化 · `+1378/-690, 24f` · —

在 prepare 期间物化平台执行状态，在双提交边界消费一个身份绑定的 launch 许可，仅从完成的 launch 收据发布 acceptance；对不确定的部分启动加毒。

### [#1725](https://github.com/hw-native-sys/simpler/pull/1725) 在 drain 前挂接设备并退休已死的 dep_gen capture API · `+238/-124, 12f` · —

在 `simpler_wait_run`/`simpler_finalize_run` 于 `drain_execution`（会同步/销毁流并按 per-thread CANN 状态读设备内存）之前挂接设备上下文，对此前被静默的 drain `catch (...)` 加日志，并删除已死的 `take_capture`/`adopt_capture`/`destroy_capture` dep_gen API（无生产调用者），在图所在处陈述同线程 capture 不变式。

### [#1694](https://github.com/hw-native-sys/simpler/pull/1694) 在 child loop 上运行 native progress · `+156/-508, 21f` · —

直接从 child 拥有的 launch 路径入队 native run 并从 wait/finalize 排空，去掉每次运行的 executor 交接，同时保留粘滞 acceptance 与 trace span。

### [#1724](https://github.com/hw-native-sys/simpler/pull/1724) 在 arming 块之外发布 a2a3 流归属 · `+17/-10, 2f` · —

将 `mark_submitted()`（一个 query/drain 归属状态变更，而非 arming）移出 arming `catch`，使 rollback-free 不变式局部化，与 a5 一致；在 header 中记录两次 `ExactLaunchTransaction` 提交的 safe-vs-uncertain 规则。

### [#1695](https://github.com/hw-native-sys/simpler/pull/1695) 给每次运行自己的 host tensor accessor · `+465/-247, 13f` · —

用每次运行一个 `HostTensorAccessor` 替代两个文件作用域全局（region 列表 + HostApi 指针），它拥有并平衡自身映射，使两个暂存 tensor 的运行不再相互覆盖 region。

### [#1673](https://github.com/hw-native-sys/simpler/pull/1673) 协作式 init 取消与可重试清理 journal · `+549/-59, 3f` · —

`INITIALIZING` 期间的 `close()` 会协作式地（有界地）取消在飞 init，两条拆卸路径共享的 `CleanupJournal` 保留失败条目以便下次 `close()` 重试。

### [#1689](https://github.com/hw-native-sys/simpler/pull/1689) 完成可重试的 worker 拆卸 · `+547/-202, 5f` · —

启动回滚与 close 共享一条 journal 驱动的资源序列；未回收的子 mailbox 在 `waitpid` 前保持归属，root 通过精确的树命名空间回收嵌套 SHM，公共拆卸强制 init 线程归属。

### [#1663](https://github.com/hw-native-sys/simpler/pull/1663) 为 register/unregister 加栅栏并让 shutdown 粘滞 · `+454/-53, 6f` · —

`register()`/`unregister()` 在发布前取得操作 lease，使竞争的 `close()` 不能在事务中途拆掉树；粘滞的 `MAILBOX_OFF_SHUTDOWN` 字防止子节点的 `CONTROL_DONE` 抹掉并发的 `SHUTDOWN`。

### [#1671](https://github.com/hw-native-sys/simpler/pull/1671) 关闭剩余的 callable 准入竞争 · `+172/-88, 2f` · —

L2 注册在 lifecycle 锁下保持 `NEW` 发布，每个启动后的 unregister 使用 READY-only 操作 lease；竞争测试覆盖本地与远端交叉路径。

### [#1672](https://github.com/hw-native-sys/simpler/pull/1672) Worker.register() 中 init 后的资格复检 · `+52/-49, 4f` · —

每个启动后的动态 `register()` 路径现在应用与 init 时相同的资格规则，当不存在合格派发目标时抛 `ValueError`（L2 豁免；带 chip 能力 L3 子节点的 L4+ 计入）。

### [#1541](https://github.com/hw-native-sys/simpler/pull/1541) 让整轮 FIFO 准入具备失败安全 · `+10564/-1345, 30f` · —

跨调度/执行/拆卸强制有界的整轮 FIFO 顺序，使 run、remote-buffer、CommDomain 与 SHM 归属在中断下具备事务性，并精确一次地发布清理。

### [#1612](https://github.com/hw-native-sys/simpler/pull/1612) group head 等待时阻塞 scheduler · `+389/-102, 9f` · —

用边沿触发的唤醒 generation 替换电平触发的 scheduler 等待谓词（后者在被阻塞的 group head 上以 100% CPU 空转）；每个使排队工作可派发的状态变更都推一个边沿。

### [#1558](https://github.com/hw-native-sys/simpler/pull/1558) 本地早期 sync-start 避免全局排空 · `+1533/-246, 33f` · —

当本地 slot 能容下每个 block 时，将早期 sync-start 队组直接暂存在其所属 scheduler 上，仅把 stop-the-world 排空保留为跨线程回退。

### [#1686](https://github.com/hw-native-sys/simpler/pull/1686) 依据返回的 slot 指针守卫 tensor producer 解析 · `+55/-7, 6f` · —

在 `wait_for_tensor_ready` 中依据返回的 slot 指针而非耦合的 `failed` 标志分支，并把空的 `MixedKernels` active mask 报为 `INVALID_ARGS` 而非断言。

### [#1714](https://github.com/hw-native-sys/simpler/pull/1714) 释放已准备的 collector 并让 arming 失败安全 · `+250/-150, 9f` · —

在每条运行路径（prepare 失败、放弃、launch 提交失败）都释放诊断 collector，并让每个 submit 回调自行捕获 arming 失败，使 launch 事务的异常路径只意味着真正不确定的提交。

### [#1657](https://github.com/hw-native-sys/simpler/pull/1657) 依据标记可见性门控设备阶段传输 · `+171/-56, 12f` · —

对设备阶段 buffer 准备、回读与标记发射使用同一个 capture 谓词，使无法发射设备 STRACE 标记的运行不再付出三次仅为标记的 H2D/D2H 传输。

### [#1707](https://github.com/hw-native-sys/simpler/pull/1707) 跳过未用到的 task-timing 尾部回读 · `+337/-120, 14f` · —

先回读 task-timing 头部与阶段前缀，仅当确有被标记任务派发时才拷贝可选尾部。

### [#1662](https://github.com/hw-native-sys/simpler/pull/1662) 用背压保护 args dump arena 复用 · `+539/-134, 11f` · —

在 args-dump arena 复用前发布并确认 payload 水位，按 AICPU 线程跟踪 writer 完成以防跨线程 ACK，由一个超时预算加界。

## DFX·logging

### [#1701](https://github.com/hw-native-sys/simpler/pull/1701) 为 Core swimlane 重放恢复被标记的 tensor · `+1119/-266, 25f` · ✓

Level-3 args dump 保留完整元数据同时捕获被标记 tensor 载荷；`core_swimlane` 新增 `--restore-arg SLOT`（用捕获字节初始化 A2/A3 重放 tensor，含 strided 视图）与 `--msprof-timeout MINUTES`。A5 载荷恢复暂缓，阻塞于 #1560。

### [#1699](https://github.com/hw-native-sys/simpler/pull/1699) 原子写出每条 sim 设备日志记录 · `+271/-32, 5f` · ✓

将每条 sim AICPU 设备日志记录格式化进一个 buffer 并以单次 `write(2)` 写出，使并发/fork 的 writer 不再交错记录、破坏 `SIMPLER_DFX` 标记。新增多线程 + fork 回归测试。

### [#1691](https://github.com/hw-native-sys/simpler/pull/1691) 保持 fork 的 host 日志记录完整 · `+307/-29, 5f` · ✓

将每条 host 日志记录渲染进栈 buffer 并单次写出，使 fork 的 worker 不能撕裂记录；修复 `parse_spans` 在多行 blob 上丢弃除最后一条外全部 STRACE 记录的问题（`re.MULTILINE`）。

### [#1658](https://github.com/hw-native-sys/simpler/pull/1658) 让 profiler 的 host-ready 交接无损 · `+182/-39, 5f` · —

在弹出 device-ready 条目后保留 buffer 归属，当 host-ready ring 满时等待 collector 容量而非退休 buffer；并让 collector 存活到执行完成。

### [#1693](https://github.com/hw-native-sys/simpler/pull/1693) 在完成时释放 A5 swimlane buffer · `+20/-13, 3f` · —

将 A5 TMR 完成路径接到在其匹配 ACK/FIN 时释放延迟的 AICore profiling buffer，镜像 a2a3，而非等下一次轮转或 run-end 兜底。

## Test infra

### [#1669](https://github.com/hw-native-sys/simpler/pull/1669) 无设备的 fake-chip-L3 测试脚手架 + 资格用例 · `+437/-163, 6f` · —

将三个 ChipWorker fake 收敛为一个 `FakeChipWorker`，配 `fake_chip_l3(monkeypatch)` 助手，可经完整 register/unregister 控制路径立起一个无设备 L3，并将四个 chipless-facade 测试迁到真实 chip 路径。

### [#1649](https://github.com/hw-native-sys/simpler/pull/1649) 证明 sim runner 会发布 launch acceptance · `+122/-0, 1f` · —

新增测试，断言 sim `ChipTask` 的粘滞 acceptance 字在运行越过 launch 边界后被置位 —— 即 #1587 修复的空指针缺陷此前藏身的缺口。

### [#1614](https://github.com/hw-native-sys/simpler/pull/1614) 覆盖重叠的 group 预留 · `+325/-0, 6f` · —

用设备侧握手保持第一个 group，同时让一个目标重叠的第二个 group 排队，验证无关的 single 能推进而被预留的 single 无法越过被阻塞的 group。

### [#1638](https://github.com/hw-native-sys/simpler/pull/1638) 在会话超时处理器中串行化 faulthandler dump · `+27/-21, 1f` · —

逐个给进程发信号并排空到输出稳定后再发下一个，使并发的 faulthandler dump 不再交错、把帧名跨行断裂。

### [#1636](https://github.com/hw-native-sys/simpler/pull/1636) 会话超时 HUNG 处理器中的事件驱动排空 · `+23/-7, 1f` · —

用输出稳定排空（上限 10 s）替换 SIGUSR1 后固定 2 s 的睡眠，使慢速后代的 faulthandler dump 在 SIGTERM 前落入 HUNG 组。

### [#1634](https://github.com/hw-native-sys/simpler/pull/1634) 让会话超时测试在 runner 负载下无竞争 · `+24/-5, 1f` · —

以 grandchild ready-marker 而非固定 3 s 触发会话超时 dump，将会话超时降级为 60 s 兜底，使测试不会在负载下与 pytest 启动竞争。

### [#1611](https://github.com/hw-native-sys/simpler/pull/1611) fixture 拆卸期间排空 scheduler mock · `+42/-1, 1f` · —

将 mock worker 置于仅拆卸的自动完成模式，使失败断言不会在 `Scheduler::stop()` 等待 idle 时留下它们运行。

### [#1668](https://github.com/hw-native-sys/simpler/pull/1668) scheduler 测试拆卸期间排空 SUB worker · `+11/-2, 1f` · —

将 scheduler 测试拆卸排空扩展到 SUB worker。

## CI·build

### [#1675](https://github.com/hw-native-sys/simpler/pull/1675) 持久化 scene-test kernel 编译缓存 · `+1321/-73, 12f` · ✓

在 `build/cache/kernels` 下按内容寻址存放 `ChipCallable` 产物，具备原子发布、按 key 加锁、完整性校验与 14 天清理；两个 onboard CI job 在 NPU 之外预热缓存并经 `actions/cache` 保留。只读 `build/` 降级为进程内编译。

### [#1631](https://github.com/hw-native-sys/simpler/pull/1631) zip(strict=) 破坏 Python 3.9 支持 · `+3/-1, 1f` · ✓

将 `worker.py` 中 3.10 才有的 `zip(strict=True)` 替换为显式长度检查 + 普通 `zip`，恢复声明的 `requires-python >=3.9`。

### [#1652](https://github.com/hw-native-sys/simpler/pull/1652) 从重放的编译命令中剥离 target triple · `+72/-28, 3f` · —

在重写 sim 编译数据库时剥离 target-triple 程序名前缀，使 clang-tidy 不再采用一个匹配不到已装 GCC 的 triple 而在 `#include <cstdint>` 上失败。

### [#1687](https://github.com/hw-native-sys/simpler/pull/1687) 拆分按架构的 NPU/sim 工作流并合并 OS 设置 · `+388/-198, 12f` · —

将 `_st-npu`/`_st-sim`/`_ut-npu` 拆成按平台的文件，使每个 job 只列出自己的步骤（无被跳过的兄弟行），并将 OS 条件的 setup 对合并为 uname 分支步骤。

### [#1640](https://github.com/hw-native-sys/simpler/pull/1640) 去重可复用的 CI 工作流 · `+1454/-1494, 14f` · —

将 `ci.yml`/`ci-self-cpu.yml` 中重复的 job 主体提取为可复用工作流与组合 action，让 caller 聚焦于触发器/拓扑/门控。

### [#1598](https://github.com/hw-native-sys/simpler/pull/1598) 增加 CPU 应急车道与 /run-cpu 管理按钮 · `+608/-0, 3f` · —

新增 `ci-self-cpu.yml`（cpu runner 上的 T1 无硬件、T3 NPU）与一个仅限仓库管理员权限的 `/run-cpu` PR 评论触发，用于 GitHub 托管 runner 拥堵时。

### [#1635](https://github.com/hw-native-sys/simpler/pull/1635) 对仅改 tests 的变更门控 packaging 与 profiling smoke · `+86/-29, 4f` · —

新增 `tests_only` 语料轴，使仅限 `tests/` 的 diff 跳过 `packaging-matrix` 与 `profiling-flags-smoke`；把同一修复同步进 CPU 车道的 `detect-changes`。

### [#1607](https://github.com/hw-native-sys/simpler/pull/1607) 对仅改 examples 的变更停止 packaging/profiling smoke · `+36/-7, 3f` · —

新增 `examples_only` 轴，使仅限 `examples/` 的 diff 跳过两个产品构建 job；把 `profiling-flags-smoke` 从 `st_affected` 移开。

### [#1609](https://github.com/hw-native-sys/simpler/pull/1609) 把 SDMA 变成声明式能力，删除过时的 ci.yml 引用 · `+124/-119, 7f` · —

用 `@pytest.mark.sdma` 替换基于 `--ignore` 路径的 SDMA 隔离，由它驱动 `enable_sdma=True`、L2 池键控与排序靠后；将 `prefetch_async_demo` 转为 scene_test 类。

### [#1633](https://github.com/hw-native-sys/simpler/pull/1633) 车道 pre-commit 对 canonical main 与 PR head 做 diff · `+9/-3, 1f` · —

通过 fetch canonical 仓库的 main 并对 `merge-base(canonical main, HEAD)..ref` 做 diff 修复 CPU 车道的 pre-commit，使两端点在 fork 检出中都存在。

### [#1632](https://github.com/hw-native-sys/simpler/pull/1632) 恢复车道 T1 venv 步骤中的 pip 升级 · `+5/-0, 1f` · —

恢复在 setup-python 重写中丢掉的 `pip install --upgrade pip`，修复因 runner 上古老 pip 复用损坏缓存条目导致的 sympy 哈希不匹配。

### [#1630](https://github.com/hw-native-sys/simpler/pull/1630) 车道 T1 venv 使用 runner 的 python3 加 pip 缓存 · `+32/-44, 1f` · —

CPU 车道 T1 job 用 runner 的 python3（其 HCE 镜像只带 3.9）创建普通 venv 并保留 pip 缓存；T3 NPU job 不变。

### [#1629](https://github.com/hw-native-sys/simpler/pull/1629) 车道 T1 job 使用 setup-python 3.10 加 pip 缓存 · `+92/-35, 1f` · —

在 CPU 车道 T1 job 中镜像 `ci.yml` 的 setup-python 3.10 + pip 缓存模式，使 runner 系统 python 状态无法影响它们。

### [#1628](https://github.com/hw-native-sys/simpler/pull/1628) 把 /run-cpu 车道结果回报到 PR · `+63/-0, 2f` · —

一个 `workflow_run` 观察者解析按钮运行的 PR 号，汇总车道 job，并从 cpu runner 把结果评论到 PR。

### [#1627](https://github.com/hw-native-sys/simpler/pull/1627) 将车道 packaging venv 回退为普通 venv · `+1/-1, 1f` · —

将车道 packaging venv 回退为普通（与 `ci.yml` 一致），使系统 site 的 nanobind 不能让 wheel 构建跳过安装它。

### [#1626](https://github.com/hw-native-sys/simpler/pull/1626) 从车道 pre-commit 工具链校验中去掉 graphviz 检查 · `+10/-7, 1f` · —

去掉错误地中断车道 pre-commit 的 graphviz 检查（dot 属于 st-sim 的 dep_gen smoke），并记录 cpu-runner 供给契约。

### [#1722](https://github.com/hw-native-sys/simpler/pull/1722) 从 pod job 去掉多余的 concurrency group · `+0/-9, 1f` · —

去掉 `st-pod-onboard` 的 concurrency group，因为单个自托管 runner 已经串行化该 job。

### [#1709](https://github.com/hw-native-sys/simpler/pull/1709) 在 x86 runner 上跳过 A5 SDMA 测试 · `+38/-15, 6f` · —

将 A5 SDMA 完成示例标记以便 marker 选择，仅在 x86_64 上取消选择 SDMA，保留 ARM64 覆盖。

### [#1601](https://github.com/hw-native-sys/simpler/pull/1601) 为 golden 限制 torch 线程数，并把 qwen 放回 sweep · `+74/-38, 4f` · —

在 `scene_test.py` 的两个 `compute_golden` 调用处限制 torch 线程数（多核 intra-op 池使 `qwen3_14b_decode` 的 golden 达 359 秒），将该用例降到约 115 秒，使其重新并入通用 a2a3 sweep，并删除其专用的 `--ignore`/步骤/1800 秒预算。Golden 结果逐位一致。

## Docs

### [#1684](https://github.com/hw-native-sys/simpler/pull/1684) 增加文档目录索引 · `+138/-7, 8f` · —

为 hardware、troubleshooting、Remote L3 与设备错误码集合提供按读者意图组织的落地页；将无法识别的 MkDocs 链接提升为警告。

### [#1653](https://github.com/hw-native-sys/simpler/pull/1653) 陈述 B4 之后的 runner 几何、流与 TLS 契约 · `+56/-17, 7f` · —

在 #1587 之后修正注释/诊断：几何在 `activate_launch_shape` 中锁存、`RunStreamSlots` 双线程归属（原子 `created_count_`）以及一个不抛出的 `try_run_selection()`。

### [#1617](https://github.com/hw-native-sys/simpler/pull/1617) 让 ci.md 与其描述的门控对齐 · `+7/-4, 1f` · —

修正 `docs/ci.md`：补上缺失的 `profiling-flags-smoke` job 与 `examples_only` 输出，命名全部四个 detect-changes 轴，并记录 `st-onboard-a2a3` 的 SDMA 拆分。

### [#1621](https://github.com/hw-native-sys/simpler/pull/1621) 让镜像 CI 的配方带上两次 onboard pytest · `+48/-12, 3f` · —

让 `test-all-device`/`test-runtime-device` skill 与 `docs/ci.md` 从 `ci.yml` 读取 marker 表达式并运行第二次 `-m sdma`，与真实的双次调用 job 匹配。

### [#1637](https://github.com/hw-native-sys/simpler/pull/1637) 让本地 onboard sweep 与 CI 用同样的 marker 形状 · `+24/-15, 9f` · —

为九处文档化的全量 sweep 调用加上 `-m "not sdma"`，使本地 a2a3 sweep 复现 CI，而不会让 SDMA 与故障注入测试相撞。

### [#1620](https://github.com/hw-native-sys/simpler/pull/1620) 在 testing skill 的配方里用 marker 选择 SDMA 测试 · `+7/-6, 1f` · —

将 testing skill 里写死的 SDMA 路径列表替换为 `pytest examples tests/st -m sdma`，并把设备不相交的说法更正为顺序。

### [#1606](https://github.com/hw-native-sys/simpler/pull/1606) 记录 qwen 406 秒的分解与四个错误答案 · `+218/-0, 2f` · —

调查记录：qwen `compute_golden` 359 秒（torch intra-op 池按核数放大）是如何被找到的，以及被排除的四个假设；已在 `docs/investigations/README.md` 建索引。

### [#1605](https://github.com/hw-native-sys/simpler/pull/1605) 消除双域 L3 示例中 "overlap" 的歧义 · `+59/-18, 3f` · —

澄清 `dual_domain_overlap` 是在域成员上重叠（而非时间上），记录三次运行的执行形态，并更正 README 中两处错误的顺序/生命周期说法。
