# simpler —— 全部合入 PR（2026-08-21 ~ 2026-08-27）

窗口内合入的所有 PR 完整清单（内部 + 面向用户）。
`用户可见` ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-08-21.md` 中。
Size = `+added/-deleted, N files`。

## 总览

| PR | 标题 | 分类 | 用户可见 |
| --- | --- | --- | :---: |
| [#2044](https://github.com/hw-native-sys/simpler/pull/2044) | kernel 与编排源码中各 runtime 的工作张量统一命名为 `Tensor` | 张量命名 | ✓ |
| [#2038](https://github.com/hw-native-sys/simpler/pull/2038) | 把 L3+ wire 参数形态从 `task_args.h` 中拆出 | 张量命名 | ✓ |
| [#2032](https://github.com/hw-native-sys/simpler/pull/2032) | 把 `EntryArgsStorage` 移出面向 kernel 的 `tensor.h` | 张量命名 | ✓ |
| [#2027](https://github.com/hw-native-sys/simpler/pull/2027) | 让共享的场景测试源码不再指名某一个 runtime 的 Tensor | 张量命名 | ✓ |
| [#1974](https://github.com/hw-native-sys/simpler/pull/1974) | 把 L2 张量参数与各 runtime 的工作张量拆开 | 张量命名 | ✓ |
| [#2021](https://github.com/hw-native-sys/simpler/pull/2021) | 退役 PTO 品牌名，并用 hook 守住底线 | PTO 命名 | ✓ |
| [#1980](https://github.com/hw-native-sys/simpler/pull/1980) | 完成 PTO2 退役 | PTO 命名 | ✓ |
| [#1969](https://github.com/hw-native-sys/simpler/pull/1969) | 从 runtime 接口上退役五个 PTO2 标识符 | PTO 命名 | ✓ |
| [#1966](https://github.com/hw-native-sys/simpler/pull/1966) | 退役 task-id 类型上的 PTO2 前缀 | PTO 命名 | ✓ |
| [#1963](https://github.com/hw-native-sys/simpler/pull/1963) | 退役状态码与文件名上的遗留 PTO2/pto 命名 | PTO 命名 | ✓ |
| [#1947](https://github.com/hw-native-sys/simpler/pull/1947) | hbg：bind 镜像只上传一次，且只传设备会读的字节 | hbg 控制面 | ✓ |
| [#2020](https://github.com/hw-native-sys/simpler/pull/2020) | 把 Graph recorder 线程池交给 runtime | hbg 控制面 | — |
| [#2019](https://github.com/hw-native-sys/simpler/pull/2019) | 移除 Graph Definition 的内容哈希与整镜像清零 | hbg 控制面 | — |
| [#2015](https://github.com/hw-native-sys/simpler/pull/2015) | 把一个录制 body 的张量打包进一块扁平区域 | hbg 控制面 | — |
| [#2013](https://github.com/hw-native-sys/simpler/pull/2013) | 把 host_build_graph 的 SM 镜像常驻在 runner 上 | hbg 控制面 | — |
| [#2012](https://github.com/hw-native-sys/simpler/pull/2012) | 让每个 runtime 拥有自己的 TaskId 编码 | hbg 控制面 | — |
| [#1988](https://github.com/hw-native-sys/simpler/pull/1988) | hbg 在一块常驻内存中录制并发运 Definition | hbg 控制面 | — |
| [#1981](https://github.com/hw-native-sys/simpler/pull/1981) | recorder 线程拥有自己的录制存储 | hbg 控制面 | — |
| [#1968](https://github.com/hw-native-sys/simpler/pull/1968) | 把 hbg 的 scope 收缩为仅剩深度 | hbg 控制面 | — |
| [#1965](https://github.com/hw-native-sys/simpler/pull/1965) | hbg 不再带 per-ring 维度与 ring-set 包装 | hbg 控制面 | — |
| [#1962](https://github.com/hw-native-sys/simpler/pull/1962) | hbg 的编排器与 TensorMap 归主机所有，不再是 arena 区域 | hbg 控制面 | — |
| [#1958](https://github.com/hw-native-sys/simpler/pull/1958) | hbg 原地构建 Definition 镜像 | hbg 控制面 | — |
| [#1955](https://github.com/hw-native-sys/simpler/pull/1955) | 从图执行中移除 GraphSubmission | hbg 控制面 | — |
| [#1952](https://github.com/hw-native-sys/simpler/pull/1952) | hbg：把 payload 参数迁入以 delta 命名的池 | hbg 控制面 | — |
| [#1985](https://github.com/hw-native-sys/simpler/pull/1985) | hbg 按编排实际用量确定 graph heap 大小 | hbg 规格推导 | ✓ |
| [#2004](https://github.com/hw-native-sys/simpler/pull/2004) | 从 host_build_graph 中移除 ring 设计 | hbg 规格推导 | ✓ |
| [#1982](https://github.com/hw-native-sys/simpler/pull/1982) | 按可达 task 数确定 HBG ready queue 容量 | hbg 规格推导 | ✓ |
| [#1939](https://github.com/hw-native-sys/simpler/pull/1939) | Graph 依赖按写者记录，而非按分配者 | Graph 正确性 | ✓ |
| [#2030](https://github.com/hw-native-sys/simpler/pull/2030) | 修复 hbg Graph 录制 hazard map 的堆溢出，并退役其 ring 名称 | Graph 正确性 | ✓ |
| [#1941](https://github.com/hw-native-sys/simpler/pull/1941) | 为 Graph boundary 标量池边界补回归 UT | Graph 正确性 | — |
| [#1964](https://github.com/hw-native-sys/simpler/pull/1964) | 用 DFX phase 命名 hbg 主机编排的每一个段落 | DFX | ✓ |
| [#1946](https://github.com/hw-native-sys/simpler/pull/1946) | 把 host_build_graph bind-phase 统计作为 wheel CLI 发布 | DFX | ✓ |
| [#1937](https://github.com/hw-native-sys/simpler/pull/1937) | 给 host phase 逐事件记录一个独立开关 | DFX | ✓ |
| [#1957](https://github.com/hw-native-sys/simpler/pull/1957) | `graph_upload` 只计它真正拷贝的字节 | DFX | ✓ |
| [#2022](https://github.com/hw-native-sys/simpler/pull/2022) | 在 bind phase 时钟覆盖的同一跨度上统计缺页 | DFX | ✓ |
| [#2037](https://github.com/hw-native-sys/simpler/pull/2037) | 只对 detail 确实在计数的 phase 求和 | DFX | ✓ |
| [#2040](https://github.com/hw-native-sys/simpler/pull/2040) | 把一个 bind phase 的墙钟时间拆成运行与等待 | DFX | ✓ |
| [#1977](https://github.com/hw-native-sys/simpler/pull/1977) | 记录 torch backend autoload 状态 | DFX | ✓ |
| [#2033](https://github.com/hw-native-sys/simpler/pull/2033) | 为每次做了实事的调度循环迭代生成一个主机 span | DFX | ✓ |
| [#2035](https://github.com/hw-native-sys/simpler/pull/2035) | 让 onboard 构建可以携带 profiling 配置 | DFX | ✓ |
| [#1999](https://github.com/hw-native-sys/simpler/pull/1999) | 移除不可达的 args-dump 覆写上报 | DFX | ✓ |
| [#1940](https://github.com/hw-native-sys/simpler/pull/1940) | 给每个 host phase 记录生产者独立的 lane | DFX | — |
| [#1942](https://github.com/hw-native-sys/simpler/pull/1942) | host phase 池先发布 buffer，再发布 generation | DFX | — |
| [#1875](https://github.com/hw-native-sys/simpler/pull/1875) | 在格式化之前先门控被禁用的 host span | DFX | — |
| [#1989](https://github.com/hw-native-sys/simpler/pull/1989) | 删除两个无人读取的 DFX 产物 schema 版本号 | DFX | — |
| [#1976](https://github.com/hw-native-sys/simpler/pull/1976) | 移除 hbg 根本触达不到的 scope-stats 管道 | DFX | — |
| [#1945](https://github.com/hw-native-sys/simpler/pull/1945) | 给主机 logger 一个可配置的输出 | 日志 | ✓ |
| [#2001](https://github.com/hw-native-sys/simpler/pull/2001) | 让 Python logger 成为主机 logger 的客户端 | 日志 | ✓ |
| [#1984](https://github.com/hw-native-sys/simpler/pull/1984) | 支持 L3 显式 task 依赖 | Worker / L3 | ✓ |
| [#2011](https://github.com/hw-native-sys/simpler/pull/2011) | 暴露设备级 HBM 信息 | Worker / L3 | ✓ |
| [#1953](https://github.com/hw-native-sys/simpler/pull/1953) | 用身份标识设备分配，并以统一词汇判定可达性 | Worker / L3 | ✓ |
| [#1933](https://github.com/hw-native-sys/simpler/pull/1933) | provider 侧 comm region 分配 | Worker / L3 | ✓ |
| [#2039](https://github.com/hw-native-sys/simpler/pull/2039) | 关闭 provider-control SHM 前先释放已导出视图 | Worker / L3 | ✓ |
| [#1990](https://github.com/hw-native-sys/simpler/pull/1990) | 在子进程启动失败期间约束 SIGTERM | Worker / L3 | ✓ |
| [#1918](https://github.com/hw-native-sys/simpler/pull/1918) | 阻止被污染的 chip-run lane 被复用 | Worker / L3 | ✓ |
| [#1973](https://github.com/hw-native-sys/simpler/pull/1973) | 主机张量访问优先走 staging 视图 | Worker / L3 | — |
| [#1996](https://github.com/hw-native-sys/simpler/pull/1996) | 删除 L4-L3 控制命令版本号 | Worker / L3 | — |
| [#1991](https://github.com/hw-native-sys/simpler/pull/1991) | 删除 MPI group mailbox 协议版本号 | Worker / L3 | — |
| [#1960](https://github.com/hw-native-sys/simpler/pull/1960) | 把主机侧 C API 状态码移出设备 latched 码段 | 状态码 | ✓ |
| [#1959](https://github.com/hw-native-sys/simpler/pull/1959) | 为重开后的 HBG drain follower 加保护 | 状态码 | ✓ |
| [#1925](https://github.com/hw-native-sys/simpler/pull/1925) | 支持 64x256x64 paged attention Case3 | Kernel | ✓ |
| [#1972](https://github.com/hw-native-sys/simpler/pull/1972) | 在提交到硬件之前拒绝不支持的 paged-attention shape | Kernel | ✓ |
| [#2018](https://github.com/hw-native-sys/simpler/pull/2018) | dsv4 decode 独立运行，参数放在 child memory 中 | 示例与场景测试 | ✓ |
| [#1915](https://github.com/hw-native-sys/simpler/pull/1915) | 移除冗余的场景运行配置 | 示例与场景测试 | ✓ |
| [#1975](https://github.com/hw-native-sys/simpler/pull/1975) | 从 tensormap_and_ringbuffer 移除 `TensorCreateInfo` 初始值填充 | 示例与场景测试 | ✓ |
| [#2014](https://github.com/hw-native-sys/simpler/pull/2014) | 标注失败的场景用例名，但不替换其异常 | 示例与场景测试 | ✓ |
| [#1927](https://github.com/hw-native-sys/simpler/pull/1927) | 上报失败 SceneTest 的用例上下文 | 示例与场景测试 | — |
| [#1936](https://github.com/hw-native-sys/simpler/pull/1936) | hbg：把 DSv4 的 43 层录制为七个 Graph Definition | 示例与场景测试 | — |
| [#1961](https://github.com/hw-native-sys/simpler/pull/1961) | 将 nanobind 限制在 3 以下，避免 3.9 构建解析到仅支持 3.10 的版本 | 构建 / CI | ✓ |
| [#1986](https://github.com/hw-native-sys/simpler/pull/1986) | 延长 `halMemCtl` EACCES 重试窗口 | 构建 / CI | ✓ |
| [#2000](https://github.com/hw-native-sys/simpler/pull/2000) | 校验 wheel 是否发布了 runtime configure 所需的 cmake include | 构建 / CI | — |
| [#2010](https://github.com/hw-native-sys/simpler/pull/2010) | 统一各打包模式下的编译器身份 | 构建 / CI | — |
| [#2016](https://github.com/hw-native-sys/simpler/pull/2016) | 将 pto-isa pin 升到 be5ccb76 | 构建 / CI | — |
| [#2005](https://github.com/hw-native-sys/simpler/pull/2005) | 加固共享 runner 上的 A3 onboard 作业 | 构建 / CI | — |
| [#1983](https://github.com/hw-native-sys/simpler/pull/1983) | 给 scope-stats 补上另外四项已有的 DFX 冒烟步骤 | 构建 / CI | — |
| [#1970](https://github.com/hw-native-sys/simpler/pull/1970) | 把 DeepSeek 冒烟测试放进一个并行的 a2a3 作业 | 构建 / CI | — |
| [#1949](https://github.com/hw-native-sys/simpler/pull/1949) | 每个 PR 都运行 DeepSeek 设备冒烟测试 | 构建 / CI | — |
| [#2025](https://github.com/hw-native-sys/simpler/pull/2025) | 让依赖环境的墙钟 UT 变得确定 | 构建 / CI | — |
| [#1951](https://github.com/hw-native-sys/simpler/pull/1951) | graph-cache 测试改用 `SelfRelativePtr::set` 赋值 task 槽位 | 构建 / CI | — |
| [#2043](https://github.com/hw-native-sys/simpler/pull/2043) | DCMI 仅 root 可用的主机上，npu-smi 经 task-submit 重试 | 文档 | — |
| [#2036](https://github.com/hw-native-sys/simpler/pull/2036) | hbg 的缺页尾部是预热成本，而"warm"不等于稳态 | 文档 | — |
| [#2034](https://github.com/hw-native-sys/simpler/pull/2034) | 替换一份无法复现的 dsv4 bind-phase 基线 | 文档 | — |
| [#2017](https://github.com/hw-native-sys/simpler/pull/2017) | 删除描述已不存在事物的文档 | 文档 | — |
| [#2002](https://github.com/hw-native-sys/simpler/pull/2002) | 按 chip runtime 实际拥有的类型命名 ring | 文档 | — |
| [#1978](https://github.com/hw-native-sys/simpler/pull/1978) | 把 `scalar_data` 文档同步到 #1975 的先分配再播种流程 | 文档 | ✓ |

合计 85 个 PR；47 个对外可见（#2044 #2038 #2032 #2027 #1974 #2021 #1980 #1969
#1966 #1963 #1947 #1985 #2004 #1982 #1939 #2030 #1964 #1946 #1937 #1957 #2022
#2037 #2040 #1977 #2033 #2035 #1999 #1945 #2001 #1984 #2011 #1953 #1933 #2039
#1990 #1918 #1960 #1959 #1925 #1972 #2018 #1915 #1975 #2014 #1961 #1986 #1978）。

## 张量命名

### [#2044](https://github.com/hw-native-sys/simpler/pull/2044) kernel 与编排源码中各 runtime 的工作张量统一命名为 `Tensor` · `+3085/-3361, 695f` · ✓

四个 runtime 伞头文件导出 `using Tensor = simpler::{hbg,tmr}::Tensor;`，693 个场景测试文件中的 5657 处随之改写。改写按单词边界锚定，`ChipTensor` 与 `GlobalTensor` 不受影响。`tests/lint/check_kernel_wire_isolation.py` 现在会在 pre-commit 拒绝白名单（12 项）之外 include 了 `buffer.h` 或 `task_args_wire.h` 的文件。两个架构、两个 runtime 同步。

### [#2038](https://github.com/hw-native-sys/simpler/pull/2038) 把 L3+ wire 参数形态从 `task_args.h` 中拆出 · `+281/-226, 13f` · ✓

`task_args.h` 把通用参数容器和 L3+ wire 形态捆在一起，而后者的元素是 `buffer.h` 在**全局作用域**声明的 `Tensor`——于是每个编排翻译单元都看得见那个名字。wire 部分迁入 `task_args_wire.h`，11 处 include 变更，无声明搬迁。

### [#2032](https://github.com/hw-native-sys/simpler/pull/2032) 把 `EntryArgsStorage` 移出面向 kernel 的 `tensor.h` · `+89/-18, 13f` · ✓

同一条 include 边的 kernel 一侧：`EntryArgsStorage` 是面向 kernel 的 `tensor.h` 包含 `task_args.h`（进而包含 `buffer.h`）的唯一理由，而它根本没有 kernel 侧消费者。迁入每个 runtime 各自的 `entry_args.h`。

### [#2027](https://github.com/hw-native-sys/simpler/pull/2027) 让共享的场景测试源码不再指名某一个 runtime 的 Tensor · `+396/-51, 10f` · ✓

每个架构有 4 个源码被**两个** runtime 同时编译，而 #1974 之后它们取了 `simpler::tmr::` 拼写，导致 `host_build_graph` 编译不过。由于每 PR CI 跑 `--manual exclude`，这在 CI 里完全不可见。kernel 侧源码改用 runtime 无关的别名；编排无法做到 runtime 无关，因此 `host_build_graph` 获得自己的一份 SPMD 编排副本。

### [#1974](https://github.com/hw-native-sys/simpler/pull/1974) 把 L2 张量参数与各 runtime 的工作张量拆开 · `+20413/-8895, 959f` · ✓

`ChipTensor` 只作为 L2 参数并从 128 B 缩到 72 B；每个 runtime 拥有自己的工作 `Tensor`，保持 `TASKPAYLOAD_TENSOR_STRIDE` 钉死的 128 B 不变，`Runtime::set_orch_args` 是唯一的转换点。`sizeof(ChipStorageTaskArgs)` 从约 33.8 KB 降到 19464 B。此前 57 个被错误 runtime 编译的场景测试源码各自拥有了自己的副本。两个架构、两个 runtime 同步。

## PTO 命名

### [#2021](https://github.com/hw-native-sys/simpler/pull/2021) 退役 PTO 品牌名，并用 hook 守住底线 · `+187/-84, 51f` · ✓

36 个文件中的 38 处 `PTO Runtime2` 文件头，加上 18 处指向并不存在的 `pto_*` 符号的注释（`pto_submit_task` ×16 → `rt_submit_task`）。`tests/lint/check_retired_names.py` 现在会在 pre-commit 拒绝任何新的品牌拼写。所有仍在使用的 `pto_cpu_sim_*` / `pto_sim_*` hook 一律不动——它们由 `dlsym` 获取，改名不会产生编译错误，只会在运行时永远找不到。

### [#1980](https://github.com/hw-native-sys/simpler/pull/1980) 完成 PTO2 退役 · `+5429/-5786, 315f` · ✓

315 个文件、22 次提交，`PTO2` 出现次数 5804 → 62。三个 `PTO2_RING_*` 环境变量是**删除**而非改名，并由 `warn_on_retired_ring_env()` 点名调用方仍在导出的变量。三处宣传了无人读取的开关的诊断被纠正。

### [#1969](https://github.com/hw-native-sys/simpler/pull/1969) 从 runtime 接口上退役五个 PTO2 标识符 · `+2587/-2695, 323f` · ✓

`PTO2_SCOPE` → `SIMPLER_SCOPE`，`PTO2Runtime` → `RuntimeContext`，`PTO2OrchestrationConfig` → `OrchestrationConfig`，`PTO2TaskSlotState` → `ChipTaskSlotState`，`PTO2_MAX_RING_DEPTH` → `CHIP_MAX_RING_DEPTH`。其中三个无法取裸名，因为上一层的 host 编排器已经占用。不提供兼容别名——与 pypto-lib 的合入顺序有讲究。

### [#1966](https://github.com/hw-native-sys/simpler/pull/1966) 退役 task-id 类型上的 PTO2 前缀 · `+2395/-2403, 119f` · ✓

`PTO2TaskId` → `TaskId`，119 个文件共 2462 处。该名字对本仓库之外的编排源码可见，本次不提供兼容别名。

### [#1963](https://github.com/hw-native-sys/simpler/pull/1963) 退役状态码与文件名上的遗留 PTO2/pto 命名 · `+1972/-1947, 475f` · ✓

`PTO2_ERROR_*` → `SIMPLER_ERROR_*`（790 处）；`DEP_POOL_OVERFLOW` → `FANIN_CAPACITY_EXCEEDED`（值 4 不变——hbg 根本没有这个池，并且在 latch 该码的同一处就这么写了）；106 处文件改名（`pto_runtime2*.cpp` → `runtime_core.*`）带动 1035 处引用。被解析的 `"PTO2 runtime failed: ..."` 行改为 `"simpler runtime failed: ..."`，所有消费方在同一提交中同步迁移。

## hbg 控制面与 bind 性能

### [#1947](https://github.com/hw-native-sys/simpler/pull/1947) hbg：bind 镜像只上传一次，且只传设备会读的字节 · `+1998/-635, 43f` · ✓

每次 bind 的 46 次 H2D 传输变成一次 arena 拷贝加一个常驻 Definition 对象，靠一个自相对 `int32` delta 使整个镜像经一次 `memcpy` 即可存活、无需指针修正。顺带暴露三个缺陷：Graph outer 槽位在被认领时未重置；执行存储按每项一个 stride 预留，而物化时是就地构造整个对象；以及一个已 latch 的编排 fatal 没能阻止上传。qwen3-14b decode 上：bind 阶段 H2D −90%，设备内存预留 −25%。

### [#2020](https://github.com/hw-native-sys/simpler/pull/2020) 把 Graph recorder 线程池交给 runtime · `+1042/-576, 23f` · —

8 个 Graph 录制线程此前是 `orchestration_api.h` 中的函数局部静态量，于是每个编排 `.so` 各有一个池——24–40 个线程、127–212 MB，而 8 个线程与约 42 MB 就够。现在池归 runtime 所有，每进程一个。冷 bind 的 `host_orch` minflt 从 1220/1162 降到 1020/989。

### [#2019](https://github.com/hw-native-sys/simpler/pull/2019) 移除 Graph Definition 的内容哈希与整镜像清零 · `+172/-336, 13f` · —

每次 bind 为一个什么都没约束住的完整性哈希遍历 Definition 镜像三遍——设备侧的每次读取本就由 `graph_definition_array` 与 `bind_graph_topology` 约束。dsv4 上每遍约 1 MB，其中一遍还落在第一次 Graph 执行的派发路径上。

### [#2015](https://github.com/hw-native-sys/simpler/pull/2015) 把一个录制 body 的张量打包进一块扁平区域 · `+301/-100, 4f` · —

常驻数组在线程存储创建时就按 per-node 上限立起来；body 的张量参数打包进一块 bump 推进的区域，而不是每个 node 一块 buffer——按上限计算，每 node 一块 buffer 恰好是一页，1679 个 node 就要为约 210 KB 张量触碰 1679 页。打包后约 53 页。`record_node` warm 最小值 1702/3423 → 1239/1563 us。

### [#2013](https://github.com/hw-native-sys/simpler/pull/2013) 把 host_build_graph 的 SM 镜像常驻在 runner 上 · `+299/-19, 15f` · —

82 MB 的主机镜像此前每次 bind 从堆上分配再释放——一次 mmap 加一次必然的 munmap，而 unmap 会以写方式持有 `mmap_lock`，使一次 bind 自身的缺页代价从约 1.7 us 涨到 14–33 us。现在是每流水槽位一块 buffer，按高水位增长并保留到 Worker 终结。

### [#2012](https://github.com/hw-native-sys/simpler/pull/2012) 让每个 runtime 拥有自己的 TaskId 编码 · `+756/-467, 58f` · —

`TaskId` 把布局声明为 `(ring_id << 32) | local_id`，但 hbg 没有 ring，它用高位表示 id 空间——于是一个 GRAPH_NODE 生产者 id 会用打包对去索引 task 表，静默地建出一条指向无关 task 的 fanin 边。`TaskId` 变为不透明的 64 位句柄，布局由各 runtime 自持。

### [#1988](https://github.com/hw-native-sys/simpler/pull/1988) hbg 在一块常驻内存中录制并发运 Definition · `+1114/-319, 23f` · —

为 1.0 MB 数据做的 8 轮"分配-拷贝-释放"变成一块常驻设备块加一块常驻主机 staging 块，录制线程用 compare-exchange 认领后直接在其中构建。稳态 bind 完全不拷贝镜像。`graph_upload` 最小值 0.225 → 0.141 ms、0.282 → 0.106 ms；每次 bind 约 40 次 minor fault → 1 次。

### [#1981](https://github.com/hw-native-sys/simpler/pull/1981) recorder 线程拥有自己的录制存储 · `+612/-180, 7f` · —

2.17 MB 的 hazard map 此前由**提交线程**在 `graph_begin` 内按次录制分配——占每次录制启动开销的 66%。存储现在归长生命周期的 recorder 线程所有，一次录制开始时只是清空已常驻的内容。`graph_begin` −12/−18%，`record_node` −22/−32%，`build_definition` −19/−23%；但 bind 的墙钟并未随之下降，PR 本身也明确说明了这一点。

### [#1968](https://github.com/hw-native-sys/simpler/pull/1968) 把 hbg 的 scope 收缩为仅剩深度 · `+140/-274, 24f` · —

hbg 的 scope 不再界定任何生命周期——`on_scope_end` 是个空桩——所以为它服务的一切都被删除，包括每次 `prepare_task` 的 `scope_tasks_push`，以及每编排器 131 KB 的分配。

### [#1965](https://github.com/hw-native-sys/simpler/pull/1965) hbg 不再带 per-ring 维度与 ring-set 包装 · `+466/-877, 26f` · —

一个 ring 深度为 1 的 runtime 却带着 38 处 `[MAX_RING_DEPTH]` 数组声明与 21 个只跑一次的循环。每个共享内存操作都存在两份：一个填充单元素数组的标量包装，和一个 `_per_ring` 实现。`[STALL]` 语法保留 `ring=` 字段，既有排障 grep 仍能匹配。

### [#1962](https://github.com/hw-native-sys/simpler/pull/1962) hbg 的编排器与 TensorMap 归主机所有，不再是 arena 区域 · `+558/-871, 29f` · —

约 9.3 MB 的纯主机状态此前作为第三个 zone 留在 runtime arena 中，其正确性靠两条顺序约定而非任何类型来保证。runtime 头结构改为按指针持有编排器，并用 `static_assert` 保证其仍可平凡拷贝。

### [#1958](https://github.com/hw-native-sys/simpler/pull/1958) hbg 原地构建 Definition 镜像 · `+446/-340, 5f` · —

13 个 `std::vector` 先 `push_back` 物化、再 resize 加 memcpy 追加——每个字节写两遍。现在一趟布局遍历先确定 `total_bytes`，填充时把每条记录直接写到最终地址。四处此前未校验的索引现在会被提前拒绝。

### [#1955](https://github.com/hw-native-sys/simpler/pull/1955) 从图执行中移除 GraphSubmission · `+624/-720, 24f` · —

这个按次出现的 wire 结构体承担的四项职责里只有一项是真实的。boundary 张量与标量迁入 outer task 的普通参数池——这会突破池的预算，因此 `graph_submit_outer` 在认领槽位之前预检两侧跨度，超额时拒绝走 Graph 路径，与 task window 满时的处理完全一致。

### [#1952](https://github.com/hw-native-sys/simpler/pull/1952) hbg：把 payload 参数迁入以 delta 命名的池 · `+1320/-803, 48f` · —

`sizeof(TaskPayload)` 变为与三个参数上限无关的固定 192 字节，每个区域由 `SelfRelativePtr` 命名。dsv4 上 restack 从 133 次 `memcpy` 降到 8 次；按每 task 上限布局本会预留 16512 个 fanin id，而该次 bind 实际只用 1664 个。

## hbg 规格推导

### [#1985](https://github.com/hw-native-sys/simpler/pull/1985) hbg 按编排实际用量确定 graph heap 大小 · `+1022/-525, 44f` · ✓

编排从虚拟窗口分配，设备区域在测量完成后才提交，因此 `PTO2_HEAP_SIZE` 与 hbg 对 `ring_heap` 的读取都被删除，"图放不下"会给出精确字节数。两个 `always_assert` 接管了分配器 disjointness 断言不再能覆盖的部分。

### [#2004](https://github.com/hw-native-sys/simpler/pull/2004) 从 host_build_graph 中移除 ring 设计 · `+1182/-1334, 59f` · ✓

在一个全图常驻的 runtime 里，ring 的三条前提本就全不成立。task id 现在就是它自己的表项下标，因此 `ring_task_window` 接受任意正整数。共享内存头从 256 字节缩到 192 字节。

### [#1982](https://github.com/hw-native-sys/simpler/pull/1982) 按可达 task 数确定 HBG ready queue 容量 · `+537/-65, 15f` · ✓

从 bind 期可达性推导每队列的有界容量，超大图在 host 与共享状态两侧一致上报。主机侧的容量推导不进入 AICPU；a2a3 与 a5 行为一致。

## Graph 录制正确性

### [#1939](https://github.com/hw-native-sys/simpler/pull/1939) Graph 依赖按写者记录，而非按分配者 · `+391/-54, 7f` · ✓

录制器从被分类为 INTERNAL 的张量参数推导 node 的 fanin，而 INTERNAL 指的是**分配者**而非最后的写者，且录制器完全没有查询 tensor map——于是 `compute_task_fanin` 中整个 tensormap 分支在 body 内是缺失的。1348 条边对普通路径算出的 2143 条。另有两个用例缺陷（`uint64_t` 的通信句柄被按 `int32_t` 读回；以及在只按 key 录制一次的 body 内用主机侧 `if` 判断逐层标量）和一个用了 per-task 上限的 boundary 标量边界。

### [#2030](https://github.com/hw-native-sys/simpler/pull/2030) 修复 hbg Graph 录制 hazard map 的堆溢出，并退役其 ring 名称 · `+647/-401, 39f` · ✓

录制的 node 在 RING 空间中按 `start_local_task_id + node_index` 铸造 id，却直接用该 id 去索引一张 1024 链的 map。现在 node 取 `IN_GRAPH` id，其低位字段只是 node 下标。同时把 `TaskIdSpace::RING` 改为 `GLOBAL`，并纠正 6 条描述该 runtime并不具备的机制的注释。

### [#1941](https://github.com/hw-native-sys/simpler/pull/1941) 为 Graph boundary 标量池边界补回归 UT · `+87/-12, 3f` · —

CI 中已没有任何用例的 boundary 超过 16 个标量，因此 #1939 的修复缺少场景级覆盖。两个 UT 分别钉住边界的两侧。

## DFX 与 profiling

### [#1964](https://github.com/hw-native-sys/simpler/pull/1964) 用 DFX phase 命名 hbg 主机编排的每一个段落 · `+886/-186, 25f` · ✓

六个新 `HostPhaseKind`，使提交 lane 铺满、不留无名空隙；并为每个段落用 `getrusage(RUSAGE_THREAD)` 上报 `minflt`/`nivcsw`/`nvcsw`——这正是让一个长段落可分类的依据。其中三个在 codegen 出的编排 `.so` 中测量，因此 ops 表新增一个 `record_orch_phase` 项。

### [#1946](https://github.com/hw-native-sys/simpler/pull/1946) 把 host_build_graph bind-phase 统计作为 wheel CLI 发布 · `+415/-74, 8f` · ✓

`simpler_setup.tools.hbg_bind_phases` 承载了此前靠手工完成的分组与统计——而对各段最小值求和会把分支对比的正负号搞反。现在只用一个统计量：各趟求和后的最小值。文档、skill 与工具统一到词干 `hbg-bind-phases`。

### [#1937](https://github.com/hw-native-sys/simpler/pull/1937) 给 host phase 逐事件记录一个独立开关 · `+182/-101, 7f` · ✓

`SIMPLER_HBG_BIND_BREAKDOWN_ENABLE` 此前管着两件不相干的事。逐事件池获得 `SIMPLER_HBG_HOST_PHASE_RECORDS_ENABLE`，三种视图各有且仅有一个开关。

### [#1957](https://github.com/hw-native-sys/simpler/pull/1957) `graph_upload` 只计它真正拷贝的字节 · `+154/-82, 10f` · ✓

`bytes=` 把 arena H2D 同样统计的 Graph submission 块也算了进去，同一份数据被两个段落上报——qwen3-14b decode 上报 232640 B，而 Definition 拷贝只有 130240 B。marker 现在用 `defs=` 与 `submissions=` 区分。同批还纠正了四条被证伪的文档/注释断言。

### [#2022](https://github.com/hw-native-sys/simpler/pull/2022) 在 bind phase 时钟覆盖的同一跨度上统计缺页 · `+215/-43, 8f` · ✓

duration 从 phase 自身起点算，缺页数却从**上一个** phase 的记录算起——对 `host_orch` 差距最大，它的计数从 `BindRuntimeInit` 就开始了。现在两端一起闭合。这修的是数字的含义，而不是数值。

### [#2037](https://github.com/hw-native-sys/simpler/pull/2037) 只对 detail 确实在计数的 phase 求和 · `+179/-52, 9f` · ✓

在 11 种记录里有 9 种，`detail` 存的是 task id 或 Graph key，而分解却对它们全部求和——`detail_sum=16707697590923393163`。该列现在只为真正在计数的两种类型打印。`kBindAttrsCapacity` 统一（此前 store 是 224，而调用方按 352 格式化）。

### [#2040](https://github.com/hw-native-sys/simpler/pull/2040) 把一个 bind phase 的墙钟时间拆成运行与等待 · `+678/-86, 8f` · ✓

每个 marker 携带来自 per-thread CPU 时钟的 `cpu_ns`、`rec_cpu_ns` 与 `tminflt`——绝不用 `rusage`，因为它 10 ms 的 tick 会把毫秒级 phase 量化成 0 或整 tick。每个 phase 携带自己的计数器标记，因为在双 bank prepare 下 `bind_callable_to_runtime_impl` 会与自身并发。新增工具 `simpler_setup.tools.phase_time_split`。

### [#1977](https://github.com/hw-native-sys/simpler/pull/1977) 记录 torch backend autoload 状态 · `+377/-14, 7f` · ✓

在依赖 torch 的参数准备之后，每个 SceneTest 解释器产出一条 TIMING 记录，让性能日志自带测量上下文。以独立记录形式暴露在 bind-phase 报告中，缺失时告警。

### [#2033](https://github.com/hw-native-sys/simpler/pull/2033) 为每次做了实事的调度循环迭代生成一个主机 span · `+163/-4, 6f` · ✓

`node.scheduler_loop`，携带 `drained`、`dispatched`、`drain_ns` 与 `spins`。空转迭代不产生任何记录——只要有 worker 在忙，该循环就以 CPU 速度自旋，因此"每次迭代一个 span"相对于单位工作量是无界的。

### [#2035](https://github.com/hw-native-sys/simpler/pull/2035) 让 onboard 构建可以携带 profiling 配置 · `+110/-21, 13f` · ✓

只有模拟器的 `CMakeLists` 调用了 `simpler_configure_profiling`，因此 onboard 上无论请求什么，每个值都回落到默认。每类 onboard 目标都完成接线，包括两个 AICPU 库与 `aicore` 自定义目标。六种开关组合在 a2a3 与 a5 onboard 上均已构建验证。

### [#1999](https://github.com/hw-native-sys/simpler/pull/1999) 移除不可达的 args-dump 覆写上报 · `+55/-102, 13f` · ✓

删除主机侧 arena 覆写检测器及其高水位状态，以及 `overwritten` / `dropped_overwrite` 两个 manifest 字段与其 Python 消费方。DFX 文档改为描述背压下的 payload 保留。

### [#1940](https://github.com/hw-native-sys/simpler/pull/1940) 给每个 host phase 记录生产者独立的 lane · `+607/-197, 9f` · —

一把全局互斥锁保护一个活动 buffer，在 8 个生产者下让发射线程每条记录多付 3.3 us，而这些开销全部发生在记录自身的结束时间戳之后——所以它表现为录制 lane 看上去有 45–66% 空闲。改为每生产者独立 lane 后，开销平坦在 49 ns，也就是两次 `clock_gettime` 本身的代价。dsv4 `host_orch` 1.291 → 0.828 ms。

### [#1942](https://github.com/hw-native-sys/simpler/pull/1942) host phase 池先发布 buffer，再发布 generation · `+12/-4, 1f` · —

`arm()` 先释放了 generation 才写 `buffers`，于是那对 release/acquire 什么都没发布。实践中没有代码依赖这一点，但那个论证依赖的是另一个函数里的存储操作。由 CodeRabbit 在 #1940 上报告。

### [#1875](https://github.com/hw-native-sys/simpler/pull/1875) 在格式化之前先门控被禁用的 host span · `+298/-55, 17f` · —

在时钟、元数据与属性工作之前先查询 TIMING 的实时可见性；可绑定 logger 在进程状态绑定前保持静默。对应 #1792 的第 3、7 项。

### [#1989](https://github.com/hw-native-sys/simpler/pull/1989) 删除两个无人读取的 DFX 产物 schema 版本号 · `+9/-15, 6f` · —

`scope_stats.jsonl` 的 `"version": 6` 与 chip-swimlane `clock_anchors` 的 `"schema_version": 1`。两者都由同一次 checkout、同一次构建产出并消费，且没有任何工具读取。`remote_wire.h` 的 `PROTOCOL_VERSION` 与 `runtime_c_api.h` 的 ABI 版本刻意保留。

### [#1976](https://github.com/hw-native-sys/simpler/pull/1976) 移除 hbg 根本触达不到的 scope-stats 管道 · `+31/-257, 17f` · —

`--enable-scope-stats` 翻转的是那个不会执行的 `.so` 副本里的标志位，因此 hbg 的采样块不可达。`scope_set_site` 链条不只是死代码：由于 `SIMPLER_DFX` 默认为 1，**每个** scope 都要付一次调用点捕获和一次跳进空函数的间接调用。`tensormap_and_ringbuffer` 未受影响。

## 日志

### [#1945](https://github.com/hw-native-sys/simpler/pull/1945) 给主机 logger 一个可配置的输出 · `+558/-19, 10f` · ✓

日志记录同步写 stderr——在带 profiling 的多 rank 运行里那是一条共享管道——因此 0.01–0.07 ms 的拷贝之间夹着 10.10–18.44 ms 的空隙，位置正落在 flush 边界上。logger 现在取 `CallConfig.output_prefix` 并写入 `<dir>/host.<pid>.log`，全缓冲、fork 安全。四 rank 下空隙 p95/max 从 0.150/0.538 降到 0.051/0.164 ms。

### [#2001](https://github.com/hw-native-sys/simpler/pull/2001) 让 Python logger 成为主机 logger 的客户端 · `+348/-9, 6f` · ✓

播种原生阈值时同时安装一个 handler，把每条 `simpler` logger 记录经 `unified_log_*` 转发，于是一套信封、一个时钟、一个去向。`propagate` 保持不变以便 `caplog` 继续可用；转发以主机 logger 已有自己的输出目的地为条件，否则未开诊断的运行会把每条记录打印两遍。

## Worker / L3 / 通信

### [#1984](https://github.com/hw-native-sys/simpler/pull/1984) 支持 L3 显式 task 依赖 · `+476/-96, 17f` · ✓

NEXT_LEVEL 提交返回不透明、run 作用域的 `TaskHandle`；`TaskArgs.add_dep` 建立 `WAIT | RETAIN` 边，`add_dep_wait` 只建 `WAIT` 边。归属会被校验，重复边去重且 RETAIN 优先。Fixes #1954。

### [#2011](https://github.com/hw-native-sys/simpler/pull/2011) 暴露设备级 HBM 信息 · `+343/-2, 17f` · ✓

`Worker.device_memory_info(worker_id)` 基于 `aclrtGetMemInfo` 返回可解包的 `DeviceMemoryInfo`，覆盖 L2 与本地 L3 worker。分配器已提交内存统计仍是独立 API；模拟器后端抛 `NotImplementedError`。Fixes #1878。

### [#1953](https://github.com/hw-native-sys/simpler/pull/1953) 用身份标识设备分配，并以统一词汇判定可达性 · `+2644/-954, 36f` · ✓

设备分配表从 `(worker_id, device_ptr)` 改为以铸造出的 `Buffer` 的规范身份为键，因此一个后备内存已释放、地址被复用的句柄不再通过所有校验。`copy_to`/`copy_from` 新增 `dst_offset`/`src_offset`/`nbytes`。region 规划与 Tensor 物化共用同一个 `select_adapter` 判定。remote-L3 协议版本升到 4。

### [#1933](https://github.com/hw-native-sys/simpler/pull/1933) provider 侧 comm region 分配 · `+9629/-1829, 27f` · ✓

一个逻辑 region 在 `ProviderRegionStore` 这一唯一的 allocate/describe/release 权威之下拥有两块独立物理分配（PAYLOAD、COUNTER）。提交之后允许访问 region 数据面，只有 close 被拒绝。旧的合并 store、原生注册表与 create 编解码器被删除，并有测试断言这些名字不再出现。

### [#2039](https://github.com/hw-native-sys/simpler/pull/2039) 关闭 provider-control SHM 前先释放已导出视图 · `+253/-38, 4f` · ✓

按页补齐的 POSIX 映射保留了一个已导出的前缀 `memoryview`，导致 `close()` 抛 `BufferError`，顶替了真正在回卷的 codec/store 异常。attach 侧关闭失败现在只在已有异常在传播时才记录。

### [#1990](https://github.com/hw-native-sys/simpler/pull/1990) 在子进程启动失败期间约束 SIGTERM · `+131/-32, 2f` · ✓

SIGTERM 仅在 setup 进行中保持协作式，之后直接终止，使取消无法逃出失败发布进入继承而来的父帧。取消是一次性的。Fixes #1948。

### [#1918](https://github.com/hw-native-sys/simpler/pull/1918) 阻止被污染的 chip-run lane 被复用 · `+232/-89, 9f` · ✓

lane poison 与造成它的那次 run 关联，因此更早失败的句柄保留自己的错误，而造成污染的 run 报告终止性的原生失败。poll/finalize lane 失败与粘性设备上下文错误之后，池化 Worker 会被退役。Refs #1832。

### [#1973](https://github.com/hw-native-sys/simpler/pull/1973) 主机张量访问优先走 staging 视图 · `+201/-150, 11f` · —

host graph 绑定本就为主机可见的入口张量保留了调用方 buffer；优先使用它们而不是注册设备分配，避免大输入产生不必要的 SVM 映射。纯输出张量保持不注册——它们在执行前没有有效字节，因此读写都 fail closed。

### [#1996](https://github.com/hw-native-sys/simpler/pull/1996) 删除 L4-L3 控制命令版本号 · `+20/-63, 2f` · —

`GLOBAL_DOMAIN_COMMAND_VERSION` 在全部四条 L4↔L3 控制命令上打了一个字，但两端都是本仓库的 Python，而远端路径把它们作为不透明 blob 装在一个已校验 `PROTOCOL_VERSION` 的帧里。每个头缩短 4 字节。

### [#1991](https://github.com/hw-native-sys/simpler/pull/1991) 删除 MPI group mailbox 协议版本号 · `+7/-24, 7f` · —

该 mailbox 是单主机上按名打开的 POSIX shm，只有 rank 0 打开，且来自同一次安装——版本号只可能读作 1，而 `MAGIC` 本就能拒绝非本 mailbox 的区域。偏移是具名的，因此该字被留空而不必搬动任何东西。

## Runtime 状态与正确性

### [#1960](https://github.com/hw-native-sys/simpler/pull/1960) 把主机侧 C API 状态码移出设备 latched 码段 · `+753/-517, 39f` · ✓

`PTO_RUNTIME_ERR_PREPARED_INCOMPATIBLE` 是 −3，而 `FLOW_CONTROL_DEADLOCK` 也是 −3——于是真实的流控死锁被读成"prepared run 不兼容"、在 depth-one 静默重试，并在已卡死的设备上报告成功。`PTO_RUNTIME_ERR_*` 现自 −1000 向下排列。两条回归防线，修复前均失败。

### [#1959](https://github.com/hw-native-sys/simpler/pull/1959) 为重开后的 HBG drain follower 加保护 · `+158/-0, 7f` · ✓

`handle_drain_mode` 在 ack barrier 之后未做空检查即解引用 `pending_task`；一个在协调者 reopen 清空之后才到达该加载点的迟到线程会读到空指针。每个架构各有一个 cpput 目标精确构造该状态，去掉保护即段错误。Closes #1928。

## Kernel

### [#1925](https://github.com/hw-native-sys/simpler/pull/1925) 支持 64x256x64 paged attention Case3 · `+248/-60, 39f` · ✓

QK、PV 与 online-update 模板按运行期张量 shape 分发，覆盖受影响的 TMR 变体与独立的 A5 host-build-graph 用例。三个 A2/A3 wrapper 恢复 Case3 覆盖；批量 wrapper 获得其 256 宽图所需的 1 GiB graph heap。

### [#1972](https://github.com/hw-native-sys/simpler/pull/1972) 在提交到硬件之前拒绝不支持的 paged-attention shape · `+51/-0, 11f` · ✓

kernel 的兜底分支写死了 `(64, 128, 64)`，16 行分支则从不查看 `head_dim`，因此未被支持的组合会静默算错——这正是 #1832 时隔数月才以一个裸的 `max_diff ≈ 1.0` 暴露出来的原因。`generate_inputs()` 现在对照分发表校验。既有的 102 组用例参数全部通过。Part of #1832。

## 示例与场景测试

### [#2018](https://github.com/hw-native-sys/simpler/pull/2018) dsv4 decode 独立运行，参数放在 child memory 中 · `+1655/-1323, 21f` · ✓

两个 dsv4 目录改为由各自的 `main.py` 驱动一个 L3 Worker，旁边配薄 pytest 包装；每个 per-rank 参数都是首轮之前分配好的 `alloc_child_tensor` buffer。场景测试形态耗时 299 s、fixture 约 85 GiB，这里是 1:53、主机 RSS 峰值 1.35 GiB，且三轮与一轮同价。若干 `scene_test` 辅助函数去掉下划线，使独立用例共享同一份编译缓存与产物目录。

### [#1915](https://github.com/hw-native-sys/simpler/pull/1915) 移除冗余的场景运行配置 · `+192/-57, 40f` · ✓

场景测试类加载时拒绝未知的 `CASES` config 与 `runtime_env` 键。普通用例、示例与 prewarm benchmark 中的默认 `aicpu_thread_num` 与已废弃的顶层 `block_dim` 被删除；拓扑相关的线程数保留并补充说明。

### [#1975](https://github.com/hw-native-sys/simpler/pull/1975) 从 tensormap_and_ringbuffer 移除 `TensorCreateInfo` 初始值填充 · `+81/-121, 7f` · ✓

hbg 在 #1930 就移除了同一填充，因为它的 host 编排器无法向 GM heap 设备地址写入，导致同一头文件在两个 runtime 下有两套 API。`scalar_data` 示例改为 `alloc_tensors` 后接 `set_tensor_data`；golden 不变。

### [#2014](https://github.com/hw-native-sys/simpler/pull/2014) 标注失败的场景用例名，但不替换其异常 · `+62/-4, 2f` · ✓

`run_class_cases` 把每个用例异常包进一个新的 `RuntimeError`，导致断言 `pytest.raises(ValueError, ...)` 的负向场景测试无法通过——自 #1927 起在日常全量扫描中一直是红的。现在用例名被加到正在传播的异常上并裸 `raise` 重抛，保留类型、身份、traceback 以及 `_requires_l2_worker_retirement` 的分类能力。

### [#1927](https://github.com/hw-native-sys/simpler/pull/1927) 上报失败 SceneTest 的用例上下文 · `+61/-1, 2f` · —

为每个用例执行失败附上类限定的用例名，同时保留设备错误标记以便池化 Worker 的污染检测继续工作。（其包装异常的部分在窗口内被 #2014 取代。）Closes #1832。

### [#1936](https://github.com/hw-native-sys/simpler/pull/1936) hbg：把 DSv4 的 43 层录制为七个 Graph Definition · `+2225/-5048, 11f` · —

1131 次提交都来自提交线程，录制几乎无处可重叠；七个 Definition 把提交数降到 129，其余工作转移到录制线程。`host_orch` −44%、`sm_h2d` −85%，但 `graph_upload` +207%，中位数并未改善——这是用可预测的成本换来了更低的下限与更高的上限。recorder 池预热 8 个 worker，使七个 Definition 不再在提交突发中付 `pthread_create`。

## 构建 / CI / 测试基础设施

### [#1961](https://github.com/hw-native-sys/simpler/pull/1961) 将 nanobind 限制在 3 以下，避免 3.9 构建解析到仅支持 3.10 的版本 · `+21/-16, 14f` · ✓

nanobind 3.0.0 于 2026-08-22 04:23Z 发布并要求 Python 3.10，但未声明 `requires-python`——于是 pip 会毫无怨言地把它装到 3.9 上，下限直到 cmake configure 才暴露。`st-network1-onboard-a2a3`（3.9.9，在支持范围内）自那以后每次运行都失败。上界约束落到每一处安装或检查 nanobind 的地方，包括 `verify_packaging.sh`。

### [#1986](https://github.com/hw-native-sys/simpler/pull/1986) 延长 `halMemCtl` EACCES 重试窗口 · `+31/-14, 1f` · ✓

针对竞争主机上偶发 `EACCES` 的平台层重试窗口放宽。

### [#2000](https://github.com/hw-native-sys/simpler/pull/2000) 校验 wheel 是否发布了 runtime configure 所需的 cmake include · `+24/-4, 2f` · —

`verify_packaging.sh` 自称是唯一权威，却只验证了 import 面，因此 #1845 缺失的 install 规则让 `simpler_setup/_assets/cmake` 整整一周没有发布，而所有模式仍报绿。检查改为递归对照仓库的 `cmake/` 目录，新增或嵌套的文件无需改脚本即被覆盖。

### [#2010](https://github.com/hw-native-sys/simpler/pull/2010) 统一各打包模式下的编译器身份 · `+111/-1, 3f` · —

调用方未设置 `CC`/`CXX` 时一次性解析平台默认编译器路径，使 ccache key 在各打包模式与嵌套 runtime 构建之间保持稳定。完整与部分的调用方覆盖均被保留。

### [#2016](https://github.com/hw-native-sys/simpler/pull/2016) 将 pto-isa pin 升到 be5ccb76 · `+1/-1, 1f` · —

仅 pin 升级。

### [#2005](https://github.com/hw-native-sys/simpler/pull/2005) 加固共享 runner 上的 A3 onboard 作业 · `+14/-43, 4f` · —

针对自托管 A3 通道的 workflow 层加固。

### [#1983](https://github.com/hw-native-sys/simpler/pull/1983) 给 scope-stats 补上另外四项已有的 DFX 冒烟步骤 · `+23/-4, 3f` · —

`_validate_scope_stats_artifact` 在没有 `--enable-scope-stats` 时提前返回，而没有任何 workflow 传过它——所以一个什么都不产出、或丢弃全部记录的采集器同样能让 CI 保持绿色。两个新步骤照抄旁边 args_dump 步骤的形状。

### [#1970](https://github.com/hw-native-sys/simpler/pull/1970) 把 DeepSeek 冒烟测试放进一个并行的 a2a3 作业 · `+169/-182, 10f` · —

#1949 把约 9 分钟设备时间放到了 `st-onboard-a2a3` 的关键路径上（353 s → 755 s）。DS 用例恢复 manual，由一个专用并行作业以 `--manual only` 选取，并拥有自己的 kernel 缓存 key 家族，使其部分编译不会饿死主扫描的缓存。回退了 #1949 的 `resource_last` 尾阶段机制。

### [#1949](https://github.com/hw-native-sys/simpler/pull/1949) 每个 PR 都运行 DeepSeek 设备冒烟测试 · `+198/-93, 10f` · —

取消 A2A3 HBG 与 TMR DeepSeek 用例的 manual 标记，使默认的每 PR 扫描会运行两次双 rank 设备运行，并通过一个通用 `resource_last` 标记排在普通 Resource 与 L2 工作之后。（窗口内被 #1970 取代。）

### [#2025](https://github.com/hw-native-sys/simpler/pull/2025) 让依赖环境的墙钟 UT 变得确定 · `+869/-239, 19f` · —

用受控时钟、显式阻塞点与稳定事件序替换依赖调度的 sleep 与耗时断言，并让替换后的观测具备判别力，而不只是变稳定。

### [#1951](https://github.com/hw-native-sys/simpler/pull/1951) graph-cache 测试改用 `SelfRelativePtr::set` 赋值 task 槽位 · `+2/-2, 1f` · —

#1947 有意删除了 `SelfRelativePtr` 的拷贝赋值；#1941 在其评审期间新增了两个调用点，于是两个 PR 各自的 CI 都没有同时编译两半，`test_graph_cache` 自它们合入后就没在 main 上构建成功过。

## 文档

### [#2043](https://github.com/hw-native-sys/simpler/pull/2043) DCMI 仅 root 可用的主机上，npu-smi 经 task-submit 重试 · `+91/-13, 7f` · —

部分共享主机只把 DCMI 授权给 root，因此裸的 `npu-smi info` 返回 "dcmi module initialize failed"——而 agent 规则把 `task-submit` 仅描述为设备锁，使"查询不占卡所以可以跳过"成为一个正确的推理。于是受限主机被读成没有 NPU 的主机，工作静默回落到仿真。`onboard-arch-precheck` 需要的是代码而非文字：其 1 小时缓存过期后，该 gate 根本无法探测硅片。

### [#2036](https://github.com/hw-native-sys/simpler/pull/2036) hbg 的缺页尾部是预热成本，而"warm"不等于稳态 · `+47/-18, 3f` · —

host-orch 调查中每一个 per-bind 缺页数都是挂着稳态标签的预热数字。三次独立运行的测量显示，该尾部在约六次 bind 内衰减到零——所以该条目所归功的四项改动其实什么都没"幸存"，那个悬了三轮未定的机制根本不需要定。测量指南新增两个陷阱说明。

### [#2034](https://github.com/hw-native-sys/simpler/pull/2034) 替换一份无法复现的 dsv4 bind-phase 基线 · `+7/-4, 1f` · —

被引用的基线是一个 commit 加一份未提交的改动，且其 `host_view_close` 数字早于 #1973——高出一个数量级，导致今天做 A/B 的读者会读出一个并不存在的 10 倍回退。

### [#2017](https://github.com/hw-native-sys/simpler/pull/2017) 删除描述已不存在事物的文档 · `+28/-145, 9f` · —

被 #1974 的 `git add -A` 顺手带进来的个人审计 `problems.md`；hbg 文档中的 `last_task_alive` 与 `ring 0`；三份 `scheduler.h` 中的 `pto_runtime2_init`；`buffer-abi.md` 中从未存在过的 `run_from_blob`。`tensormap_and_ringbuffer` 的 ring 文档刻意保留——那里有 162 处真实使用。

### [#2002](https://github.com/hw-native-sys/simpler/pull/2002) 按 chip runtime 实际拥有的类型命名 ring · `+29/-23, 7f` · —

`ChipHeapRing` 与 `ChipTaskRing` 并不存在——`TaskAllocator` 早已把两者合一。#1980 退役 `PTO2` 前缀时把这些提及一并改了名，于是一段自合并起就已过时的描述反而读起来像是当前的。

### [#1978](https://github.com/hw-native-sys/simpler/pull/1978) 把 `scalar_data` 文档同步到 #1975 的先分配再播种流程 · `+16/-14, 8f` · ✓

三处描述已删除的初始值流程，加上一段已无法编译的 API 说明，分布在 README 步骤表、测试 docstring、`kernel_noop` 头注释与 `SCALAR_DATA_ACCESS.md`。无代码改动。
</content>
