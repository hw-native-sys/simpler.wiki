# simpler 每周对外变更（2026-08-21 ~ 2026-08-27）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1. Kernel 与编排源码中的张量类型统一命名为 `Tensor`，不再是 `ChipTensor` — [#1974](https://github.com/hw-native-sys/simpler/pull/1974) [#2032](https://github.com/hw-native-sys/simpler/pull/2032) [#2038](https://github.com/hw-native-sys/simpler/pull/2038) [#2044](https://github.com/hw-native-sys/simpler/pull/2044) [#2027](https://github.com/hw-native-sys/simpler/pull/2027)

**问题：** 一个 128 B 的 `ChipTensor` 承担了两份职责——既是抵达 L2 边界的参数，**又是** runtime 自身的工作态——因此携带了 `owner_task_id`、`version`、`manual_dep` 三个对参数毫无意义的字段。这次融合还把两个 runtime 焊死在一起：57 个场景测试源码实际是在错误的 runtime 下编译的，只因为 `ChipTensor` 在两棵树里字节一致才能工作。而最自然的名字又被占着：`task_interface/buffer.h` 在**全局作用域**声明了 L3+ 的 wire `Tensor`，并且能被每个 kernel 与编排翻译单元看到。

**方案：** 一个类型拆成三个，各回答一个问题；`Runtime::set_orch_args` 是唯一的转换点——在主机侧，编排开始之前。

一个张量从 `torch` 到 kernel 的全链路：

| 阶段 | 类型 | 大小 | 地址 |
| ---- | ---- | ---- | ---- |
| `worker.make_tensor_arg(t)` | `Buffer` + wire `Tensor` | 144 B | 无——descriptor 说明的是如何**找到** backing |
| `TaskArgs` → blob → L3→L2 mailbox | `TaskArgsTpl<Tensor, …>` | — | 无 |
| L2 child materialize，随后 bind 做 H2D 暂存 | `ChipTensor`，装在 `ChipStorageTaskArgs` 中 | **128 → 72 B** | 先是 host VA，经 `device_malloc` + H2D 后变为 device 地址（child memory 直接透传） |
| **`Runtime::set_orch_args`** | `simpler::{hbg,tmr}::Tensor` | 128 B | device |
| 编排 → `TaskPayload` 张量池，stride 128 | 同上 | 128 B | device |
| kernel `reinterpret_cast<__gm__ Tensor *>(args[0])` | 同上 | 128 B | 解引用 `buffer.addr + start_offset` |

| 类型 | 大小 | 回答的问题 |
| ---- | ---- | ---------- |
| wire `Tensor`（`buffer.h`） | 144 B | 去哪找这块内存 |
| `ChipTensor`（`task_interface/tensor.h`） | 72 B | 地址 + 视图 |
| `simpler::{hbg,tmr}::Tensor` | 128 B | runtime 对它的判断 |

```diff
 extern "C" __aicore__ void kernel_entry(__gm__ int64_t *args) {
-    __gm__ ChipTensor *src0_tensor = reinterpret_cast<__gm__ ChipTensor *>(args[0]);
-    __gm__ ChipTensor *src1_tensor = reinterpret_cast<__gm__ ChipTensor *>(args[1]);
-    __gm__ ChipTensor *out_tensor  = reinterpret_cast<__gm__ ChipTensor *>(args[2]);
+    __gm__ Tensor *src0_tensor = reinterpret_cast<__gm__ Tensor *>(args[0]);
+    __gm__ Tensor *src1_tensor = reinterpret_cast<__gm__ Tensor *>(args[1]);
+    __gm__ Tensor *out_tensor  = reinterpret_cast<__gm__ Tensor *>(args[2]);
```

**没有任何东西变大。** 128 B 是**没有变过**的那个尺寸：改动前是一个 128 B 的 `ChipTensor` 独自跨越表中后四行；而 runtime 工作态被 `TASKPAYLOAD_TENSOR_STRIDE` 钉死在 128 B，因为 `TaskPayload` 是按值把张量内嵌在设备 task ring 里的。缩小的只有边界类型，使 `sizeof(ChipStorageTaskArgs)` 从约 33.8 KB 降到 19464 B。若把 wire 形态合并回去，每个张量约 192–216 B，即每个 task slot **+42%~58%**。

本周内改名分两步落地：`ChipTensor` → `TaskTensor`（#1974）→ `Tensor`（#2044），所以周中拉出的分支会带有中间拼写。`ChipTensor` 仍是 Python 用 `ChipTensor.make(...)` 构造的 L2 参数类型；`GlobalTensor` 未受影响。#2032 与 #2038 切断了通往 `buffer.h` 的两条 include 边——正是它们让裸名不合法，#2027 修复了拆分打破的 4 个跨 runtime 源码，`tests/lint/check_kernel_wire_isolation.py` 在 pre-commit 守住这一分离。

---

### 2. 编排 API 与状态码上的 `PTO2` 前缀全部退役 — [#1963](https://github.com/hw-native-sys/simpler/pull/1963) [#1966](https://github.com/hw-native-sys/simpler/pull/1966) [#1969](https://github.com/hw-native-sys/simpler/pull/1969) [#1980](https://github.com/hw-native-sys/simpler/pull/1980) [#2021](https://github.com/hw-native-sys/simpler/pull/2021)

**问题：** `PTO2` 指代不了任何读者能识别的东西——那个 `2` 从来没有表示过版本——但它就坐在本仓库之外的编排源码直接书写的接口上：`PTO2_SCOPE`、`PTO2Runtime *rt`、`PTO2TaskId`，以及整个 `PTO2_ERROR_*` 家族。315 个文件共 5804 处。

**方案：** 一次提交只动一个标识符，读者永远不需要同时记住两种拼写。多数改为 `SIMPLER_` 前缀；若上一层的 host 编排器已占用该裸名，则 chip runtime 改用 `Chip` 前缀。**按明确决策，本次不提供兼容别名**，因此 pypto-lib 与 pypto-serving 需要同步改名，合入顺序有讲究。

```diff
- PTO2_SCOPE(rt, PTO2_SCOPE_MODE_AUTO);
+ SIMPLER_SCOPE(rt, ScopeMode::AUTO);

- void my_orch(PTO2Runtime *rt, PTO2TaskId id) {
-     rt_report_fatal(PTO2_ERROR_INVALID_ARGS, "...");
+ void my_orch(RuntimeContext *rt, TaskId id) {
+     rt_report_fatal(SIMPLER_ERROR_INVALID_ARGS, "...");
```

同批改名还包括：`PTO2_ERROR_DEP_POOL_OVERFLOW` → `SIMPLER_ERROR_FANIN_CAPACITY_EXCEEDED`（值 4 不变）、`PTO2_MAX_RING_DEPTH` → `CHIP_MAX_RING_DEPTH`，以及被解析的日志行 `"PTO2 runtime failed: ..."` → `"simpler runtime failed: ..."`。106 个头文件与源文件随之改名（`pto_runtime2*.cpp` → `runtime_core.*`）。`pto_isa.pin`、kernel 中的 `pto/...` include 与 `PTO2_MANUAL_MAX_SEQ` 指的是外部 pto-isa 项目，未做改动。三个 `PTO2_RING_*` 环境变量同样落在这次改名的射程内，但它们不能照样改名——见下一条。

---

### 3. ring 尺寸配置从进程级环境变量改为按 task 的 `CallConfig.runtime_env` — [#1980](https://github.com/hw-native-sys/simpler/pull/1980) [#1985](https://github.com/hw-native-sys/simpler/pull/1985)

**问题：** `PTO2_RING_TASK_WINDOW` / `PTO2_RING_HEAP` / `PTO2_RING_DEP_POOL` 按**进程**配置 runtime 资源，重复了 `CallConfig.runtime_env` 早已按 **task** 携带的能力——而按 task 严格更具表达力：同一进程里的两个 task 可以持有不同尺寸，进程级导出永远做不到。环境变量还有一种最糟糕的失效方式：**无法识别的名字会被忽略**，所以导出它的调用方实际跑在编译期默认值上，而它请求的尺寸没有留下任何痕迹，症状是 heap 耗尽死锁——读起来像 runtime 回退，而不是一份从未生效的配置。

**方案：** 整条 env 解析路径是**删除而非改名**，只留下"按 task 配置"覆盖"编译期默认值"两层，中间不再有第三层。`warn_on_retired_ring_env()` 在每次 bind 时点名调用方仍在导出的已退役变量，杜绝静默回退再次发生。

```diff
- export PTO2_RING_HEAP=4294967296          # 进程级；现已被忽略，每次 bind 告警一次
- export PTO2_RING_TASK_WINDOW=16384
+ cfg.runtime_env.ring_heap = 4294967296    # 按 task 生效
+ cfg.runtime_env.ring_task_window = 16384
```

本仓库自己的说明里就埋着这个坑：`.claude/skills/multi-repo-qwen-setup` 曾让读者为 batch-16 qwen prefill 导出 `PTO2_RING_HEAP=4294967296`——4 GiB 对上 256 MB 默认值——现已改为指明 `runtime_env` 字段。在 `host_build_graph` 上 heap 开关则完全不再适用：#1985 连它的编译期默认值 `PTO2_HEAP_SIZE` 也一并删除，因为该 runtime 现在按编排实测结果确定 heap 大小（见第 8 条）。

---

### 4. `TensorCreateInfo` 不再支持初始值填充 — [#1975](https://github.com/hw-native-sys/simpler/pull/1975) [#1978](https://github.com/hw-native-sys/simpler/pull/1978)

**问题：** `tensormap_and_ringbuffer` 允许 `add_output(TensorCreateInfo, 77.0f)` 在隐式 alloc task 内部填充一个新输出，而 `host_build_graph` 不允许——它的 host 编排器无法向 GM heap 的设备地址写入。于是同一个 create-info 头文件在两个 runtime 下有两套 API，针对其中一个写的编排在另一个上根本编译不过。

**方案：** `tensormap_and_ringbuffer` 侧也移除该填充，只留一套接口。播种模式改为"先分配再写入"：alloc task 在编排器内联完成，早于任何生产者与消费者存在，因此 `set_tensor_data` 的写入无需等待、立即生效。

```diff
- // runtime 分配 buffer 并向元素 [0] 写入 77.0
- auto scalar_tensor = add_output(rt, TensorCreateInfo{...}, 77.0f);
+ auto scalar_tensor = alloc_tensors(rt, TensorCreateInfo{...});
+ set_tensor_data(scalar_tensor, /*idx=*/0, 77.0f);
```

按元素的 `set_tensor_data` 不适用于整块初始化（例如把一个大累加器清零）——那应当由一个 task 来写，并用 task 依赖把所有读者与写者排在它之后。

---

### 5. 场景测试与示例的配置会被校验，冗余键被删除 — [#1915](https://github.com/hw-native-sys/simpler/pull/1915)

**问题：** `CASES[*]["config"]` 及其嵌套的 `runtime_env` 是自由字典。键名拼错——或者写了一个早已退役的开关——都会被静默忽略，于是一个自认为申请了更大 ring 的用例，其实跑在默认值上。与此同时，大多数普通用例还携带着仅仅复述默认值的 `aicpu_thread_num`，以及早已无人读取的顶层 `block_dim`。

**方案：** 场景测试类加载时对两个映射按显式键集校验，未知键直接抛错并同时给出冒犯键名与允许集合——发生在任何设备操作之前。冗余默认值从普通 HBG/TMR 用例、示例与 prewarm benchmark 中删除；拓扑相关的线程数保留，并补充说明各自覆盖什么。

```diff
 CASES = [
     {
         "name": "case0",
-        "block_dim": 8,                       # 无人读取，删除
-        "config": {"aicpu_thread_num": 4},    # 本就是默认值
+        "config": {"runtime_env": {"ring_task_window": 16384}},
     },
 ]
```

允许的 `config` 键为 `aicpu_thread_num`、`runtime_env`、`device_count`、`num_sub_workers`；允许的 `runtime_env` 键为 `ring_task_window`、`ring_heap`、`ring_dep_pool`。

---

### 6. 主机侧 C API 状态码移出设备 latched 码段 — [#1960](https://github.com/hw-native-sys/simpler/pull/1960)

**问题：** 一次失败的 run 返回一个负的 `runtime_status`，公开契约是：它就是设备 latch 的错误码取负。而 C API 自己的码挤在同一段数字里：

| rc | 主机侧含义 | 撞上的设备码 |
| -- | ---------- | ------------ |
| −1 | 所有通用主机失败 | `SCOPE_DEADLOCK` |
| −2 | `PTO_RUNTIME_ERR_UNSUPPORTED` | `HEAP_RING_DEADLOCK` |
| −3 | `PTO_RUNTIME_ERR_PREPARED_INCOMPATIBLE` | `FLOW_CONTROL_DEADLOCK` |

−3 这一行是活跃缺陷：`chip_worker.cpp` 把该值翻译成 `PreparedRunIncompatible` 并走 depth-one 回退，于是一次真实的流控死锁被读成"这个 prepared run 不兼容"，静默重试后**在一块已经卡死的设备上报告成功**。−1 那一行是可用性问题：`failed with code -1` 无法区分设备上的 scope 死锁与主机上的分配失败。

**方案：** C API 的码整体搬到 −1000 及以下。设备 latch 的码编号一个不动，因此既有测试里的 `failed with code -5` 不受影响。

```c
PTO_RUNTIME_LATCHED_CODE_MAX          =   999   // 设备码段为 -1 .. -999
PTO_RUNTIME_ERR_BASE                  = -1000   // 主机码段从这里开始
PTO_RUNTIME_ERR_INTERNAL              = -1000   // 新增——所有通用主机侧失败
PTO_RUNTIME_ERR_UNSUPPORTED           = -1001
PTO_RUNTIME_ERR_PREPARED_INCOMPATIBLE = -1002
```

读 rc 现在只有一条规则：**−1..−999 是设备 latch 的码，−1000 及以下是主机侧失败。** 流控死锁不再被重试而是直接终止；prepare / launch / wait / finalize 任何位置抛出的异常都报 `PTO_RUNTIME_ERR_INTERNAL`，不会再和 scope 死锁同值。

`conftest.py` 的 device-poison 集合随码段一起迁移。有一个例外被明确点名而非掩盖：AICPU executor 裸露的 −1 仍会到达主机 rc 且仍与 `SCOPE_DEADLOCK` 同值——区分办法是 latched 码总是带着 `orch_error_code=` / `error detail:` 成对出现，executor 的则是裸的。

---

### 7. `copy_to` / `copy_from` 支持偏移，设备分配按身份而非地址标识 — [#1953](https://github.com/hw-native-sys/simpler/pull/1953)

**问题：** `worker.malloc()` 和 `orch.allocate_domain()` 返回 `Buffer` 句柄，`copy_to` / `copy_from` 在写入之前会校验这个句柄——这块分配还活着吗？这次拷贝装得下吗？这道校验是调用方与"不属于它的设备内存"之间唯一的屏障：拷贝落在芯片边界之后，字节数超了就会覆盖设备内存里紧邻的东西。而这两个问题此前都是**按句柄的设备地址**去查表回答的，地址却说不出它当前属于哪一次分配。由此有两种静默失效，外加一件 API 根本无法表达的事。

**1. 已释放的句柄仍然可用**，因为设备分配器会复用地址：

```python
a = worker.malloc(1 << 20)
worker.free(a)
b = worker.malloc(1 << 20)      # 分配器把 a 的旧地址又发了出去
worker.copy_to(a, host_data)    # 通过校验——字节写进了 b 的内存
```

**2. 拷贝越出它所指名的 buffer。** `allocate_domain` 把声明的各 buffer 按顺序切在 window 内部，因此**第一个** buffer 的起点就是 window 自己的基址——一个地址，两个范围——而注册表保留了较大的那个。于是边界按 window 判定：任何不超过 4096 字节的拷贝都会被放行进一个 1024 字节的 buffer，多出来的部分落在它后面声明的那些 buffer 上：

```python
with orch.allocate_domain(name="tp", workers=[0, 1], window_size=4096,
                          buffers=[CommBufferSpec(name="in",  ..., nbytes=1024),
                                   CommBufferSpec(name="acc", ..., nbytes=3072)]) as dom:
    orch.copy_to(dom[0].buffers["in"], host_2048)   # 按 window 的 4096 放行；
                                                    # 多出的 1024 字节覆盖了 "acc"
```

而 `acc` 正是另一个 rank 要读的数据，所以故障表现为集合通信结果错误，而不是一条报错。这也不是刻意构造的形状，而是常规写法：仓库自带的 `sdma_async_completion_demo` 就把 window 定为 `max(input_nbytes, 4 * 1024)`，于是任何小于 4 KiB 的载荷都会得到一个比内部 buffer 更宽的 window。

**3. 无法表达子区间。** `copy_to(dst, src)` 只能整块搬运，想写到某个偏移处只能手工构造 `base + offset`。这不是缺陷，是缺失的能力。

**方案：** 逐条对应。

1. 注册表改以 `Buffer` 的**规范身份**为键——`owner_instance_id` + `buffer_id` + `generation`——而不再以地址为键；属主、范围、访问权限、回收方式都从这个已注册的 Buffer 读取。`buffer_id` 在一个 owner 生命期内不重复，`generation` 负责识别槽位复用，因此已释放的 `a` 解析为空，`copy_to(a, ...)` 直接抛错，而不会写进 `b`。
2. window 与切在其基址处的 buffer 现在是两个身份、各有自己的 `nbytes`，边界取自句柄真正指名的那个 Buffer——那次 2048 字节的拷贝会在 1024 处被拒绝。仅仅为掩盖地址混叠而存在的 `max(prior, extent)` 合并也随之删除。
3. `copy_to` / `copy_from` 新增 `dst_offset` / `src_offset` / `nbytes`。这一条不是独立的改动，而是被前两条**逼出来的**：一旦分配按身份标识，`base + offset` 构造出的地址就不指向任何分配，子区间只能作为调用参数来表达。

```diff
- worker.copy_to(dst_handle, src_handle)                  # 只能整块
+ worker.copy_to(dst_handle, src_handle,
+                dst_offset=4096, src_offset=0, nbytes=1024)
```

`nbytes` 默认取主机侧偏移之后的剩余长度，因此既有调用与之前完全一致地传输整块主机后备内存。远端 TASK tensor 现在遵循本地 ABI——描述符覆盖整块后备内存，`byte_offset` 是视图原点——所以远端分配的内部视图可以表达了；remote-L3 协议版本两端同步升到 **4**。

---

### 8. `host_build_graph` 从图本身推导 heap 与队列大小 — [#1985](https://github.com/hw-native-sys/simpler/pull/1985) [#2004](https://github.com/hw-native-sys/simpler/pull/2004) [#1982](https://github.com/hw-native-sys/simpler/pull/1982)

**问题：** `host_build_graph` 是全图常驻的——运行中不回收任何东西——但它的 GM heap 大小完全来自配置：默认 256 MB，可由 `PTO2_HEAP_SIZE` / `runtime_env.ring_heap` 覆盖。一个 Worker 不管自己的图需不需要，都按那个数字持有内存：在配置申请 2 GiB 的 dsv4 FLASH decode 用例上，编排实际用了 1.8426 GiB，于是每 rank 有 161 MiB 是某个人猜出来的余量。图放不下时，报错给出的是"去调大某个开关"的建议，而不是字节数。同一个 runtime 还背着一整套 ring 词汇——2 的幂 task window、回收游标、环绕掩码——而这套机制的三条前提全都不成立。

**方案：** 编排从一个虚拟窗口分配，设备区域在编排**测量完成后**才提交，因此 `heap_used_bytes()` 就是精确值，无需任何配置。`PTO2_HEAP_SIZE` 与 hbg 对 `ring_heap` 的读取一并删除，"图放不下"改为一次带精确字节数的提交失败。ring 去掉后，task id 即其表项下标，所以 hbg 的 `runtime_env.ring_task_window` 接受**任意正整数**，而不再要求 ≥ 4 的 2 的幂——那个约束属于真正做掩码的 `tensormap_and_ringbuffer`。#1982 则从 bind 期可达性推导 ready queue 容量，并让超大图在 host 与共享状态两侧一致地上报。

```diff
- # hbg：猜一个够大的 heap，否则死锁
- "config": {"runtime_env": {"ring_heap": 2147483648}}   # hbg 上现在只告警并忽略
+ # hbg 按编排实际用量确定 heap；只有 task 数量还是开关
+ "config": {"runtime_env": {"ring_task_window": 20000}}  # 任意正整数
```

`runtime_env.ring_heap` 对会做回收的 `tensormap_and_ringbuffer` 仍然有效；调用方在 hbg 上设置它时，每次 bind 会告警一次，而不是静默忽略。

---

## 二、新特性

### 1. L3+ 显式 task 依赖 — [#1984](https://github.com/hw-native-sys/simpler/pull/1984)

**问题：** L3 编排此前只能通过数据表达顺序——消费者因为引用了同一个 tensor 才等待生产者。除此之外的需求（两个独立提交之间加一道 barrier，或者让生产者的 task-owned 资源存活到自身完成之后）完全没有接口，于是调用方只能把整个编排串行化来换取顺序。

**方案：** NEXT_LEVEL 提交现在返回不透明、run 作用域的 `TaskHandle`，`TaskArgs` 在其上提供两种建边方式。`add_dep` 建立 `WAIT | RETAIN` 边：消费者等待每个生产者，**并且**把它的 task-owned 资源保活到自身完成。`add_dep_wait` 只建立纯顺序的 `WAIT` 边。归属会被校验，重复边去重且 RETAIN 优先。

```python
from simpler.task_interface import TaskArgs, TaskHandle

producer = orch.submit_next_level(handle_a, args_a, worker=0)
group    = orch.submit_next_level_group(handle_b, args_list, workers=[1, 2])

args_c = TaskArgs()
args_c.add_dep(producer)        # WAIT | RETAIN —— 等待，并保活其资源
args_c.add_dep_wait(group)      # 仅 WAIT —— 只排序，不保活
orch.submit_next_level(handle_c, args_c, worker=3)
```

句柄不透明、调用方无法构造，且必须来自**同一次**编排运行中的 NEXT_LEVEL 提交。

---

### 2. 设备级 HBM 空闲/总量查询 — [#2011](https://github.com/hw-native-sys/simpler/pull/2011)

**问题：** `Worker` 此前只能报告自己分配器已提交的内存量。那回答的是"我申请了多少"，而不是"这张卡还剩多少"——所以按设备规格来规划一次运行，或者诊断由共享机器上另一个进程导致的分配失败，都没有对应的查询接口。

**方案：** `Worker` 上新增基于 `aclrtGetMemInfo` 的查询，返回结构化、可解包的 `DeviceMemoryInfo`。Level 2 询问进程内的 chip worker；Level 3 按逻辑 `worker_id` 路由到对应的 fork 出的 chip child。既有的分配器统计作为独立 API 保留。

```python
info = worker.device_memory_info(worker_id=0)
print(info.free_bytes, info.total_bytes)
free, total = info                         # 可解包

worker.committed_device_memory(worker_id=0)  # 不变，分配器统计
```

模拟器后端不会伪造设备级内存数据，而是抛出 `NotImplementedError`。

---

### 3. 主机日志有了可配置输出，Python 记录并入其中 — [#1945](https://github.com/hw-native-sys/simpler/pull/1945) [#2001](https://github.com/hw-native-sys/simpler/pull/2001)

**问题：** 两个。

1. **一打开 profiling，运行就变慢，而变慢的部分正好落在你要测的数字里面。** 每条日志都直接写 stderr，而多 rank 运行时每个 rank 的进程共用同一个流。流的缓冲区是有限的：只要读的那一端（终端、pytest 的输出捕获、`tee`）跟不上，缓冲区一满，**写日志的线程就阻塞在 `write(2)` 里**，直到有人把它读走。实测：只做 0.01–0.07 ms 工作的校验步骤，之间却隔着 10.10–18.44 ms 说不清的空白，而这些空白正好落在日志的 flush 边界上。追踪器成了它自己 trace 里的主导项。
2. **一次运行的日志被劈成两半，没法放在一起读。** C++ 的每条记录都带单调时钟和线程 id；Python 的记录走 Python 自带的 `logging`，被挂在 root logger 上的任意 handler 格式化成 `[%(levelname)s] %(message)s`——没有时间戳，也没有线程 id——所以 Python 那句"我提交了这个任务"无法与 C++ 那句"我收到了这个任务"排序，因为其中一条压根没有时间。两者的落地位置也不同。这两套系统唯一达成一致的只有日志级别阈值。

**方案：**

1. logger 接收一个输出目录并写入 `<dir>/host.<pid>.log`——每进程一个文件，rank 之间不再抢同一个流。目录取自 `CallConfig.output_prefix`，它本来就是所有诊断产物的落地目录，因此没有新增开关。每个文件全缓冲，在顶层调用完成时以及任何 WARN/ERROR 上 flush，于是一批记录只付一次写入，而不是每条一次。所有记录种类一并跟随：`LOG_*`、`[STRACE]` span、`[CLOCK_ANCHOR]`、`bind phase=` 汇总。
2. 播种原生阈值时同时在 `simpler` logger 上安装一个 handler，把每条 Python 记录转发给同一个 C++ logger，于是全进程的每条记录共享一套格式、一个时钟、一个文件。

```python
log = logging.getLogger("simpler")   # 必须挂在 simpler 这个名字下
worker.init()                        # 转发 handler 在这里装上
worker.run(handle, args, CallConfig(output_prefix="outputs/run1"))
log.info("batch 3 done")
```

**改动前** —— 各 rank 的记录混在同一个 stderr 上，而 Python 那行没有任何可用于排序的信息，它的格式是 root logger 的 `[%(levelname)s] %(message)s`：

```text
[INFO] batch 3 done
[mono_ns=1837451200][T0x7f2a1c][TIMING] bind_callable_to_runtime_impl: bind phase=host_orch dur_ns=341000
[INFO] batch 3 done          ← 另一个 rank 的同一句；没有任何东西能区分它们
```

**改动后** —— 每进程一个文件，两侧记录同属一套信封 `[mono_ns=…][T0x…][级别] func: message`：

```text
outputs/run1/host.4127.log
[mono_ns=1837451200][T0x7f2a1c][TIMING] bind_callable_to_runtime_impl: bind phase=host_orch dur_ns=341000
[mono_ns=1839002100][T0x7f2a1c][INFO] <module>: batch 3 done
```

第一行来自 C++，第二行来自 Python——同一个时钟、同一个线程 id、同一个文件，可以直接排序。`[STRACE]` span 与 `[CLOCK_ANCHOR]` 也落在这里，因此可以直接把目录交给工具读取：

```bash
python -m simpler_setup.tools.strace_timing outputs/run1 --rounds-table
```

四 rank 直连运行：runner→validate 空隙 p95/max 从 0.150/0.538 ms 降到 0.051/0.164 ms，validation 最大值 16.836 → 7.291 ms。`propagate` 刻意保持不变，所以记录仍会到达控制台，`caplog.at_level(..., logger="simpler")` 继续可用。

---

### 4. 一次 bind 的时间花在哪：`host_build_graph` 的阶段耗时分解成为可信的测量 — [#1964](https://github.com/hw-native-sys/simpler/pull/1964) [#1946](https://github.com/hw-native-sys/simpler/pull/1946) [#1937](https://github.com/hw-native-sys/simpler/pull/1937) [#1957](https://github.com/hw-native-sys/simpler/pull/1957) [#2022](https://github.com/hw-native-sys/simpler/pull/2022) [#2037](https://github.com/hw-native-sys/simpler/pull/2037) [#2040](https://github.com/hw-native-sys/simpler/pull/2040) [#1977](https://github.com/hw-native-sys/simpler/pull/1977)

*bind* 指主机侧的控制面——从"调用方的数据就位"到"设备可以开跑"之间的全部工作：编排、Definition 上传、H2D。开启 `SIMPLER_HBG_BIND_BREAKDOWN_ENABLE=1` 后，一次 bind 会逐段打印 `bind phase=<段名> dur_ns=…`，这就是查这段时间花在哪的手段。本条讲的是**这个测量工具**，不是它所测量的那些代码。

**问题：** 这个工具有四个各自独立的问题。
1. Graph 负载的 host swimlane 读不了：编排中有六个段落根本没有记录，提交 lane 上是长长的无名空隙；而已有的段又只带一个 duration——那无法区分"在干活"、"缺页"、"被抢占"和"阻塞在锁上"。
2. 近期 hbg 工作中的每个数字都靠手工拼同一批开关得来，其中两种出错方式是静默的：多设备用例通过 module runner 运行时子进程输出被捕获，日志里一条 `bind phase=` 都没有而运行仍然**通过**；对各段最小值求和会得到一个任何一趟都没有达到过的总量，足以把分支对比的正负号反过来。
3. 打印出来的数字本身也部分无意义。一个 phase 的 duration 从自己的起点算起，缺页数却是自**上一个** phase 记录以来的增量——比时钟覆盖的跨度更宽。`graph_upload` 的 `bytes=` 计入了 arena H2D 同样计入的一个块。而 `detail_sum` 对一个在十一种记录里有九种存放 task **id** 的字段求和，产出 `detail_sum=16707697590923393163`。
4. 一个开关 `SIMPLER_HBG_BIND_BREAKDOWN_ENABLE` 同时管两件不相干的事——汇总行与逐事件 JSONL 产物——因此只想要汇总行的运行没法拒绝那个产物。

**方案：**
1. 六个新 phase 类型把提交 lane 铺满、不留无名空隙——`graph_begin`、`recording_wait`、`graph_commit`、`submit_admit`、`record_handoff`、`generated_args`——并且每个 bind 段落用 `getrusage(RUSAGE_THREAD)` 报告自己的 `minflt` / `nivcsw` / `nvcsw`：有缺页意味着内核在供页，非自愿切换意味着被抢占，自愿切换意味着阻塞，三者皆无才意味着它在跑。
2. `simpler_setup.tools.hbg_bind_phases` **随 wheel 发布**，承载分组与统计口径：以 `arena_h2d` 收束一趟，在取任何最小值之前**先在趟内**求控制面总量，并且按 rank 各丢弃一趟冷 bind 而不是总共丢一趟。
3. `bind_phase_begin()` 同时取计数器快照与时间戳，收尾时把自己的结束时刻交给记录路径，使 phase 两端一起闭合；`graph_upload` 用 `defs=` 与 `submissions=` 区分两类总体；`detail_sum` 只对 detail 真的在计数的两种类型打印。
4. 逐事件池获得自己的 `SIMPLER_HBG_HOST_PHASE_RECORDS_ENABLE`，三种视图各有且仅有一个开关。#2040 随后把一个 phase 的墙钟时间拆成 `cpu_ns`（bind 线程自身 CPU 时间）与 `rec_cpu_ns`（所有 recording worker 之和），由新工具 `simpler_setup.tools.phase_time_split` 按 phase 报告；#1977 记录 torch 的 backend-autoload 状态，让性能日志自带测量上下文。

```bash
env SIMPLER_HBG_BIND_BREAKDOWN_ENABLE=1 SIMPLER_SKIP_DEVICE_RUN=1 \
    python examples/a2a3/host_build_graph/deepseek_v4_flash_decode/main.py \
        -p a2a3 --skip-golden --rounds 6 --log-level timing -d 0,1 >bind.log 2>&1

python -m simpler_setup.tools.hbg_bind_phases bind.log --rounds 6
python -m simpler_setup.tools.phase_time_split bind.log
```

**这件事有对应的 skill。** `/hbg-bind-phases` 承载了完整的调用方式——两个案例（dsv4 与 qwen3-14b）、两种模式（统计或时间线），以及报出数字之前必须做的检查。`docs/dfx/hbg-bind-phases.md` 讲各段含义与两分支如何对比；skill 刻意不放任何解读内容，因为它每次使用都会整个加载进上下文。现在一个词干同时命名三个入口：skill、文档，以及 `simpler_setup/tools/hbg_bind_phases.py`。

`dur_ns - cpu_ns` 是离开 CPU 的时间——阻塞**加上**可运行但被抢占——而不只是阻塞。`nvcsw`/`nivcsw` 来自 `RUSAGE_SELF`，统计整个进程（含 recorder），只有 `tminflt` 是线程级的。两个仪表仅 Linux 可用，在 macOS `*sim` 构建上读作 0——工具现在会明说这是"此处不可测"，而非"没有并行工作"。

---

### 5. 每次做了实事的调度循环迭代都有一个主机 span — [#2033](https://github.com/hw-native-sys/simpler/pull/2033)

**问题：** host swimlane 覆盖了 `Scheduler::run()` **周围**的每个决策点，却没有覆盖它内部。一条 trace 能显示某个 task 派发晚了，却说不出调度器是没活干、排空 completion 慢，还是放置慢——三个不同问题，三种不同修法。

**方案：** 每次做了实事的迭代产生一个 `node.scheduler_loop` span，携带 `drained`、`dispatched`、`drain_ns` 与 `spins`。既没排空也没派发的迭代什么都不发——只要还有 worker 在忙，该循环就跳过条件变量等待、以 CPU 速度自旋，其迭代次数不受任何 trace 可预测的量约束。信息并未丢失：调度 lane 上两个 span 之间的空隙本身**就是**等待，而 `spins` 以零条记录的代价报告该空隙包含了多少次空迭代。

**这套东西没有开关。** `[STRACE]` host span 挂在编译期宏 `SIMPLER_HOST_STRACE`（默认开），在 `LOG_TIMING`（默认阈值）发出——反过来，把级别设成 `WARN`、`ERROR` 或 `NUL` 才会关掉它们。给这次运行一个 `output_prefix`，host log 就会落在其它产物旁边，然后渲染 lane：

```bash
python -m simpler_setup.tools.strace_timing outputs/run1 --swimlane host_swimlane.json
```

**不要与 `--enable-chip-swimlane` 混淆**，那是设备侧的仪器（AICPU / AICore）。这里是 **host** 侧的调度器 lane；span 的首个词表示发出它的**层级**——`node` 是 L3，`network1`…`3` 是 L4–L6，永远不会是 `host`，因为 `host` 指的是这些层级共同运行其上的处理器。`role=scheduler` 决定 lane 归属，swimlane 无需改渲染器即可命名它。

该 span 不携带 run key（`inv` 为 0）：一次循环迭代服务的是所有已就绪的 run。

---

### 6. onboard 构建可以携带 profiling 配置 — [#2035](https://github.com/hw-native-sys/simpler/pull/2035)

**问题：** 有四个编译期宏控制 profiling 插桩，其中三个的输出落在**设备日志**里：

| 宏 | 默认 | 控制什么 |
| -- | ---- | -------- |
| `SIMPLER_DFX` | 1 | DFX 采集器总闸，**主机与设备两侧** |
| `SIMPLER_ORCH_PROFILING` | 0 | 编排器计时——`[ORCH_PROFILING]` 行（依赖 `SIMPLER_DFX=1`） |
| `SIMPLER_SCHED_PROFILING` | 0 | 调度器 per-thread `loops` / `tasks_scheduled` |
| `SIMPLER_TENSORMAP_PROFILING` | 0 | TensorMap 计数 |

它们经 `cmake/profiling_config.cmake` 到达目标，而只有**模拟器**的 `CMakeLists` 调用了该函数。**onboard 上无论请求什么，每个值都回落到默认**——于是 `running-onboard.md` 所规定的深挖手段（重编 `SIMPLER_SCHED_PROFILING=1` 后读设备日志）在真机上根本无法执行。`build_runtimes.py` 对非模拟器平台拒绝 `--profiling-*`，看起来像一条策略，其实是症状：那个值根本无处可落。

**方案：** 每类 onboard 目标各自接线。`host` 与模拟器一样是一个共享库；`aicpu` 会构建两个库（`aicpu_kernel` 与 `aicpu_dispatcher`），**两者都要配置**，否则会让一个翻译单元按不同的结构体布局编译；`aicore` 是一个 `add_custom_target`，include 目录经列表传入，因此 `simpler_generate_profiling_header` 为它返回生成目录。

```bash
python -m simpler_setup.build_runtimes --platform a2a3 \
    --profiling-dfx 0 --profiling-orch 1        # onboard 上现在被接受
```

这四个宏必须在一个平台的所有目标上取同一个值，因为 `SIMPLER_DFX` 会往 host 与 AICPU 都会编译的结构体里加字段。完整配置会下发到两个 variant，因此更早一次 profiling 构建的值不会以默认值的形式残留在 CMake cache 里；有效默认值不变，什么都不指定的构建行为与之前一致。

`SIMPLER_HOST_STRACE`——也就是上一条里那些 `[STRACE]` host span 的闸门——是同一个头文件中的第五个宏，且**刻意不属于**这四个：它自己的注释称其独立于 DFX 采集器，`build_runtimes.py` 也没有为它暴露任何开关。

---

### 7. dsv4 FLASH decode 用例可独立运行，参数常驻设备内存 — [#2018](https://github.com/hw-native-sys/simpler/pull/2018)

**问题：** DeepSeek-V4 FLASH decode 用例是一个无 golden 的完成性冒烟测试，但场景测试框架强制它的 78 个每 rank 参数走主机内存：fixture 每 rank 物化 42.6 GiB，`_RehostedTaskArgs` 把它们全部拷进 shm，`--rounds` 再克隆一遍，runtime 每一轮还要 H2D 暂存一次。**这些字节从来没有被校验过。** 三轮运行要付三倍代价，而这毫无理由。

**方案：** 两个目录都改为由自己的 `main.py` 驱动一个 L3 Worker，旁边配一个薄 pytest 包装；每个 per-rank 参数都是一块在首轮之前分配好的 `alloc_child_tensor` buffer——runtime 直通一个设备常驻 tensor，无 malloc、无 H2D 暂存、无回拷，每一轮由同一块设备内存承载。驱动的诊断开关与场景测试 CLI 逐名对齐，包括 `--dump-args` 的 0–3 级别与 `--enable-pmu` 的裸开关默认值，因此 DFX 的既有配方原样可用。

```bash
# CI 采用的模式：1:53 墙钟，1.35 GiB 主机 RSS 峰值
python examples/a2a3/host_build_graph/deepseek_v4_flash_decode/main.py \
    -p a2a3 --skip-golden --rounds 3 -d 0,1

# 逐个参数流式灌入 fixture（默认）：峰值 24.1 GiB
python examples/a2a3/host_build_graph/deepseek_v4_flash_decode/main.py \
    -p a2a3 --rounds 3 -d 0,1
```

场景测试形态耗时 299 s、fixture 约 85 GiB，这里是 1:53，且三轮与一轮同价；dsv4 的 `args` bind phase 从 1.48 s / 45.8 GB 塌缩到 0.045–0.074 ms。新分配的 child memory 不会被任何人清零，因此在 `--skip-golden` 下，被设备当作索引解引用的参数携带的是 HBM 里的残留值——用例 README 记录了这组参数，以及万一某次运行真的踩到，只上传其 127 MiB 就是解法。

---

### 8. comm region：允许提交后访问数据面，payload 与 counter 拆成两块独立分配 — [#1933](https://github.com/hw-native-sys/simpler/pull/1933)

**背景：** *worker-chip region* 是 L3 主机与某个 L2 芯片 worker 之间共享的一块内存，用途是让主机持续喂一个**常驻（persistent）**的 L2 编排任务——它跨轮次一直运行，而不是每轮结束就退出。它分两部分：**payload** 区存放数据，**counter** 区是一小块计数器、两侧靠它发信号（`notify` / `test` / `wait`）。它存在的意义就是下面这个闭环——参见 `examples/workers/l3/worker_chip_orch_comm_stream`：

```text
host: 写输入 → bump data_ready → 等 completion → 读输出
L2:   等 data_ready → 变换      → bump completion
```

**问题：** 同一次 run 中**提交 task 之后，region 访问被一刀切拒绝**——于是上面那个要在 `submit_next_level` **之后**写 payload、bump counter 的闭环，根本写不出来：这个 API 的存在理由被它自己否决了。这条禁令过宽：它之所以存在，是因为提交后的**控制面**调用确实是未定义的（mailbox 与 ready-queue 的顺序问题），但 payload 与 counter 的读写走的是已映射的主机视图，并不受那个顺序约束。

**方案：** 提交后现在只有 `close` 被拒绝，payload 与 counter 的访问放行——这正是旧的一刀切规则所抹平的区别。

公开调用形态全程不变：

```python
region = orch.create_worker_chip_region(worker_id=0, payload_bytes=..., counter_bytes=128)
orch.submit_next_level(handle, args, worker=0)    # 常驻的 L2 任务

region.payload_write(offset, data)                # 现在允许——数据面
region.counter(offset).wait(seq, WaitCmp.GE)
# 提交后的 region.free() 仍被拒绝                  —— 控制面
```

**同批还有一项结构性改动，但其背后没有已报告的失效。** 旧的 region 是一块原生分配、内含两个 `RegionPartSpan{offset, nbytes}`，每次访问都由 Python 侧的 `validate_range` 做边界检查——也就是说 payload 与 counter 的隔离由一条软件不变量保证。现在它们是单一权威 `ProviderRegionStore` 之下的两块独立分配：SIM 下各是一个 POSIX shm 对象，onboard 下各是一次 VMM 分配与导出。隔离手段从"一条未来可能被绕过的检查"变成"两个不同的原生句柄，跨越在结构上不可能"。调用方的写法没有任何变化。

在这些原语之上还有一层有序 SPSC 消息队列（`orch.create_worker_chip_queue`，见 `docs/l3-l2-message-queue.md`），它补上了裸 region 留给调用方自行处理的 STOP/drain 协议与 abort 标志；上述两项它一并继承。

---

## 三、用户可见的缺陷修复

| PR | 修复描述 |
| ----------- | ---------------------------------------------------------------- |
| [#1939](https://github.com/hw-native-sys/simpler/pull/1939) | DeepSeek-V4 43 层 decode 在 `host_build_graph` 下于设备上失败，报 `sched_error_code=100 SCHEDULER_TIMEOUT`，背后是一次 AIV MTE 总线错误——录制出的 Graph body 回放的 DAG 并非该 body 真实的 DAG（1348 条边对 2143 条），于是某个消费者跑在了填充其输入的 task 之前 |
| [#2030](https://github.com/hw-native-sys/simpler/pull/2030) | 任何在一次运行的前 1024 个 task 之后才开始的 `host_build_graph` Graph——decode 负载的常规形态——都会越过 hazard map 末尾写入，ASAN 在 `graph_record_submit_node` 处报告的 8 KB 堆溢出 |
| [#1961](https://github.com/hw-native-sys/simpler/pull/1961) | 自 2026-08-22 起，所有 Python 3.9 解释器上的 `pip install` 都失败于 `nanobind requires Python 3.10 or newer (found Python 3.9.9)`——nanobind 3.0.0 未声明 `requires-python`，而工程的 `nanobind>=2.0.0` 没有上界 |
| [#1959](https://github.com/hw-native-sys/simpler/pull/1959) | 基于陈旧 gate 快照进入 HBG drain 路径的线程解引用了空的 `pending_task` 并段错误 |
| [#1925](https://github.com/hw-native-sys/simpler/pull/1925) [#1972](https://github.com/hw-native-sys/simpler/pull/1972) | paged attention 在 `(q_tile, head_dim, block_size)` 组合未被支持时——`head_dim=192/512`，或 `head_dim=256` 配 `block_size=128`——静默算出错误结果；64×256×64 的 Case3 现在能正确分发，其余不支持的组合会在任何设备操作之前由 `generate_inputs()` 抛出 `ValueError` |
| [#1947](https://github.com/hw-native-sys/simpler/pull/1947) | 已 latch 的编排 fatal（heap 或 tensormap 耗尽、fanin 溢出）没有阻止上传，于是一个被截断的图照样启动，运行报出的是调度器超时而真实原因藏在其后；现在 bind 会在启动之前直接以 latched 码失败。同时使 qwen3-14b decode 的 bind 阶段 H2D 减少 90%、设备内存预留从 361 MB 降到 271 MB |
| [#1990](https://github.com/hw-native-sys/simpler/pull/1990) | chip child 启动失败期间到达的 SIGTERM 会逃出失败发布、进入继承而来的父进程栈帧，且第二次 SIGTERM 会打断 setup 的回卷 |
| [#1918](https://github.com/hw-native-sys/simpler/pull/1918) | 失败运行的 lane poison 被归到了无关句柄上，导致更早的失败丢失自己的错误信息，而被污染的池化 Worker 会被后续测试复用 |
| [#2039](https://github.com/hw-native-sys/simpler/pull/2039) | 关闭 provider-control region 时，一个仍被导出的按页补齐 `memoryview` 前缀抛出 `BufferError`，顶替了真正在回卷的 codec 或 store 异常 |
| [#2014](https://github.com/hw-native-sys/simpler/pull/2014) | 断言自身编排所抛异常的场景测试无法通过——`pytest.raises(ValueError, ...)` 看到的是一个 `RuntimeError` 包装；现在用例名被加到正在传播的异常上，原异常裸 `raise` 重抛 |
| [#1986](https://github.com/hw-native-sys/simpler/pull/1986) | 竞争主机上偶发的 `halMemCtl` `EACCES` 失败现在会在更长的窗口内重试，而不是直接让运行失败 |
| [#1999](https://github.com/hw-native-sys/simpler/pull/1999) | args-dump manifest 一直声明着 `overwritten` 与 `dropped_overwrite` 两个计数器，而没有任何代码路径能让它们非零，DFX 文档也在描述一个并不会运行的检测器 |
| [#1980](https://github.com/hw-native-sys/simpler/pull/1980) | 两处诊断指向了无人读取的环境变量：`tools/benchmark_rounds.sh --serial-orch-sched` 设置的是 `PTO2_SERIAL_ORCH_SCHED`，而 runtime 读的是 `SIMPLER_TMR_SERIAL_ORCH_SCHED_ENABLE`，于是它的"串行"分支跑的仍是并行路径，通过该开关做的任何测量都是无效的；`error_hint(SCHEDULER_TIMEOUT)` 提示用户调大 `PTO2_SCHEDULER_TIMEOUT_MS` 而非 `SIMPLER_SCHEDULER_TIMEOUT_MS`，照做没有任何效果，使一个慢 kernel 看起来像死锁 |
</content>
