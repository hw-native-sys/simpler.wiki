# simpler 每周对外变更（2026-07-17 ~ 2026-07-23）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1. Worker 启动现在是即时且原子的；`close()` 是终结性的 — [#1397](https://github.com/hw-native-sys/simpler/pull/1397) [#1398](https://github.com/hw-native-sys/simpler/pull/1398)

**为什么：** 分层（`level >= 3`）`Worker` 的启动有两个具体问题：

1. **启动是惰性的。** `init()` 在任何子进程被 fork *之前*就返回了——真正的 `os.fork()` 发生在更晚的第一次 `run()` / `create_host_buffer()` / 远程调用（五个惰性触发点之一）。于是 `init()` 看起来已完成，但此时还没有任何子进程存在；一旦 fork 中途失败（例如两个芯片里第二个起不来），已经 fork 出来的第一个芯片和它的 mailbox 共享内存就成了孤儿，且没有任何一处负责回收它们。
2. **`close()` 没有单一的终结契约。** 生命周期由三个各记一部分的标志位（`_hierarchical_start_state` / `_hierarchical_started` / `_initialized`）追踪，它们可能互相矛盾：`close()` 可能读到其中一个、判定"未启动"、于是在子进程仍在运行时返回*成功*——或者被重复驱动到一棵关到一半的树上——而它在 `init()` *进行中*的行为是未定义的。

**如何解决：** 两个 PR，各修一个问题：

- **#1397 —— 即时、原子、递归的 `init()`。** 整棵子树的 `os.fork()` 被移*进* `init()`：一个调用里 fork 出每个子进程、把整棵树带到 READY（L4+ 递归）、预热芯片 callable、启动 C++ 调度器，并提交为恰好 READY 或 FAILED。失败时它回滚已经 fork 出来的子进程（先协作式 `SIGTERM`，再 `killpg`），不留孤儿。五个惰性 `_start_hierarchical()` 触发点被移除——`run()` / `create_host_buffer()` 不再启动任何东西。
- **#1398 —— 一个 5 状态生命周期 + 终结性 `close()`。** 三个标志位合并成一个权威的 `_Lifecycle` 枚举（本 PR 新增 `CLOSED` 状态）。`close()` 现在是单次且终结的：在 INITIALIZING *期间*调用它会快速失败（本 worker 不支持取消进行中的 init），关闭只执行一次，关闭*之后*仍存活的子进程或共享内存会被报告为错误，而不是悄然成功。`init()` 现在还会在某个已注册的 callable 没有可运行它的目标时提前抛出。

来自 #1398 的统一生命周期是一个权威的 **5 状态**机（`_Lifecycle`），取代上面的三个标志位——每一级都用它：

```text
NEW ──init()──► INITIALIZING ──(subtree ready)──► READY ──close()──► CLOSED
                     │                                                 ▲
                     └──(init failed, bounded rollback)──► FAILED ──close()
```

| 状态 | 含义 | 允许的公开 API |
| ------------- | -------------------------------------------- | ------------------------------------- |
| `NEW` | 仅构造完成——尚未 fork / 绑设备 / 起调度器 | `register` / `add_worker`（init 前的准备） |
| `INITIALIZING` | 某个 `init()` 正持有启动 epoch | 无——并发的 `init()` 会抛异常 |
| `READY` | 子树已 fork 并就绪，C++ 调度器运行中 | `run`、`create_host_buffer`、`malloc` / `copy_*` |
| `FAILED` | `init()` 失败并已回滚——没有任何东西在运行 | 仅 `close()` |
| `CLOSED` | `close()` 已提交——终结，永不回到 READY | 无 |

```python
# BEFORE: the first run() had to force the fork/prewarm
-    # 1. Run pre_handle once to force _start_hierarchical (forks chip
-    #    children, runs the CTRL_PREPARE prewarm loop) ...
# AFTER: init() already did it
+    # 1. init() already forked the chip children and prepared the startup
+    #    snapshot, so they are already in _run_chip_main_loop ...

w = Worker(level=3, ...)
w.init()          # eager: whole subtree to READY here, or FAILED atomically
w.close()         # terminal: single-shot; calling during INITIALIZING raises
```

已在 sim 上验证 a2a3 tmr（init 即时路径）；针对生命周期/`close()` 变更，a2a3 + a5 全量 onboard 矩阵通过。

---

### 2. 分层 / Remote-L3 启动受单一根截止时间约束 — [#1396](https://github.com/hw-native-sys/simpler/pull/1396) [#1420](https://github.com/hw-native-sys/simpler/pull/1420) [#1426](https://github.com/hw-native-sys/simpler/pull/1426) [#1432](https://github.com/hw-native-sys/simpler/pull/1432)

**为什么：**
1. 一个初始化失败或卡住的芯片（L2）或下一级子进程可能**永久死锁启动**——父进程以 `while state != INIT_DONE` 空转，既无超时也无存活性检查（即 #1003/#980 那类挂起）。
2. 增加 N 个 Remote-L3 worker 会**成倍放大**启动预算：每个 remote 都获得一份全新的完整 `session_timeout_s`，因此总启动墙钟时间按 N 倍增长，而运行时截止时间可能被冻结为启动预算的剩余量。
3. `RemoteWorkerSpec.endpoint` 主机名会触发 `getaddrinfo`，而它是无界且不可取消的——在激活过程中解析它可能无限期地拖住启动。

**如何解决：**
1. 每个子进程现在都会发布 `INIT_READY` / `INIT_FAILED`；父进程针对每个子进程按**截止时间加上 `waitpid` 存活性检查**等待，并在失败/超时时抛出有界的 `RuntimeError`（回滚 epoch）。新增每个 `Worker` 的 `startup_timeout_s` 关键字参数（默认 300s，校验为正且有限）。
2. 根进程持有**单一绝对启动截止时间**；每个 remote session 通过新的 `startup_remaining_s` manifest 字段获得*剩余*的时间片，与 `remote_session_timeout_s`（后者仍约束运行时命令 socket）保持分离。#1432 使其成为跨 `parent → daemon → runner → native-attach` 的硬性墙钟，并将 attach 超时与 READY 之后的运行时超时拆分开。
3. `add_remote_worker()` 现在用 `getaddrinfo(..., AI_NUMERICHOST)` 校验主机，并在前期**拒绝主机名**。

```python
# New per-Worker kwarg; invalid values rejected up front (0 / inf / nan)
w4 = Worker(level=4, num_sub_workers=0, startup_timeout_s=10.0)

# Remote endpoints must now be a numeric IP (or "localhost"):
spec = RemoteWorkerSpec(endpoint="node07:5555", ...)   # hostname
worker.add_remote_worker(spec)
# -> ValueError: RemoteWorkerSpec.endpoint host must be a numeric IP address
#    use "10.0.0.7:5555" or "localhost:5555" instead
```

挂起/死亡的子进程现在会抛出有界错误而非死锁；增加更多 remote 不再成倍放大根预算。（Daemon 每连接的发送失败隔离——[#1427](https://github.com/hw-native-sys/simpler/pull/1427)——加固了同一个 Remote-L3 控制 daemon，使得一个超时的父进程不再杀掉到该主机的后续所有 session。）Sim / 无设备控制面。

---

### 3. NEXT_LEVEL 调度需要精确的目标 worker id — [#1436](https://github.com/hw-native-sys/simpler/pull/1436)

**为什么：** `submit_next_level` 过去接受一个可选的 `worker=-1`"无约束"亲和性，让调度器挑选任意合格的 worker，并通过 `int(worker)` 强制转换 id——因此布尔值、浮点数和数字字符串都被悄然接受。这种非确定性使得 next-level 放置在多次运行间不可预测，而这种强制转换掩盖了调用方的错误（类型错误的 id 仍能"生效"）。

**如何解决：** 现在对单个和分组提交，NEXT_LEVEL 的 worker id 都是**强制且精确**的。Python `submit_next_level(..., *, worker)` 去掉了 `=-1` 默认值（现在是必需的仅关键字参数），并通过 `operator.index` 校验（拒绝 bool / float / str，要求 `>= 0`）；`submit_next_level_group(..., workers)` 要求每个成员对应一个唯一且合格的 id。C++ 的 `submit_next_level` / `submit_next_level_group` 签名去掉了它们的 `worker=-1` / `workers={}` 默认值。READY 单任务通过每个 worker 的 FIFO 路由；只有当一个分组的完整精确目标集合都空闲时才会派发。SUB API（不接受 worker id）保持不变。

```python
# before — worker optional, -1 = scheduler picks
orch.submit_next_level(chip_handle, chip_args, cfg)
# after — exact stable worker id required; omitting it now raises TypeError
orch.submit_next_level(chip_handle, chip_args, cfg, worker=0)
```

---

### 4. `TaskArgsBuilder` 拒绝重复的参数名 — [#1422](https://github.com/hw-native-sys/simpler/pull/1422)

**为什么：** scene-test 的命名参数容器在两个参数共享同一名称时（tensor/tensor、scalar/scalar 或 tensor/scalar）会悄然*覆盖*一个条目。由于 `_RehostedTaskArgs._originals` 以相同的名称作为键，重复项会破坏 rehost 回滚映射——部分构造失败可能恢复*错误的* tensor。

**如何解决：** 在唯一的 `_add_tensor` / `_add_scalar` 接口处、任何变更之前运行唯一性检查，因此被拒绝的添加是原子的（被拒绝的重复 scalar 不会翻转 `_has_scalar`）。复用了名称的测试/示例作者现在必须重命名。

```python
# simpler_setup/scene_test.py — now rejected before any mutation
builder.add_tensor(a, "x")
builder.add_scalar(1, "x")     # -> ValueError: duplicate argument name 'x'
#                                 (was a silent overwrite before)
```

---

## 二、新特性

### 1. 通过 `Worker(enable_sdma=...)` 选择启用异步 SDMA workspace — [#1406](https://github.com/hw-native-sys/simpler/pull/1406)

**为什么：** 那 48 条仅设备可用的 STARS 异步 SDMA 流位于设备的 fault/sync 域中，因此*任何*在已配置 SDMA 的设备上发生的 fault 都要付出数分钟的 CANN 拆除代价（#1425）。该 workspace 过去是按需驱动的，使**每个** Worker 即便从未使用异步 SDMA 也暴露于这种慢速拆除风险之下。

**如何解决：** 新增选择启用的构造参数 `enable_sdma`（默认 `False`）。在 a2a3 onboard 上当其为 `True` 时，运行时在 init 时一次性配置这 48 条流，并将 workspace 地址注入每个核的 `GlobalContext`；默认 `False` 让普通 Worker 保持无流状态，具备快速（约 0.3s）的 fault 恢复。a5 / sim / host_build_graph 没有 SDMA 提供者，因此在那里 `enable_sdma=True` 会快速失败。

```python
# before
w = Worker(level=2, device_id=dev_id, platform=st_platform, runtime=runtime)
# after — opt in to the async-SDMA workspace (a2a3 onboard only)
w = Worker(level=2, device_id=dev_id, platform=st_platform, runtime=runtime,
           enable_sdma=True)
```

---

### 2. `host_build_graph`（a2a3）的谓词化派发 — [#1434](https://github.com/hw-native-sys/simpler/pull/1434)

**为什么：** 一个静态物化的任务无法基于仅由*前序*任务产出的值有条件地被跳过，除非编排器停下来读取该值。`tensormap_and_ringbuffer` 已具备此能力（源自 #1314）；`host_build_graph` 是最后一个缺少它的 a2a3 运行时（动因场景：MoE"跳过空专家"）。

**如何解决：** 新增 `Arg::set_predicate(L0TaskPredicate{operand, op, target})`。提交时将（tensor, indices）操作数解析为 GM 地址并设置 `PTO2_SUBTASK_FLAG_HAS_PREDICATE`；调度器在派发时求值该谓词，并将 FAIL 任务路由到 `dummy_ready_queue`（通过仅依赖路径内联退休）。契约：谓词 tensor 的生产者必须是被谓词化任务的依赖。

```cpp
// orchestration C++ — attach a dispatch predicate to an hbg task
enum class PredicateOp : uint8_t { NONE = 0, EQ, NE, GT, LT, GE, LE };
args.set_predicate({gate_tensor, idx, PredicateOp::NE, 0});   // skip if gate == 0
```

---

### 3. a5 `tensormap_and_ringbuffer` 早期派发对齐 — [#1423](https://github.com/hw-native-sys/simpler/pull/1423)

**为什么：** a5/tmr 缺少 a2a3 用于将消费者的启动与生产者的尾部重叠的早期派发推测性暂存路径——因此 a5 用户无法表达或从 `allow_early_resolve` 调度中受益。

**如何解决：** 新增 a5 `L0TaskArgs::set_allow_early_resolve()` / `require_sync_start` 访问器；该 hint 在提交时被锁存进 slot-state，并在每个 ready-routing 点被读取，将合格任务暂存到 a5 调度器的早期派发 / sync-start 队列上（prepare/publish、DMB high32 doorbell 门控、Phase-4b 推测性暂存）。新增 a5 st 场景 `spmd_sync_start_early_dispatch` 和 `spmd_sync_start_mix_spill`。

```cpp
// a5 orchestration now accepts the hint (was a2a3-only)
L0TaskArgs args;
args.add_inout(out);
args.launch_spec.set_core_num(core_num);
args.set_allow_early_resolve(early_on);        // <-- newly available on a5/tmr
return rt_submit_aic_task(FUNC_SPMD_WRITE_AIC, args).task_id();
```

---

### 4. A5 URMA 为 `tensormap_and_ringbuffer` 提供延迟完成 — [#1392](https://github.com/hw-native-sys/simpler/pull/1392) [#1421](https://github.com/hw-native-sys/simpler/pull/1421)

**为什么：** A5 没有用于延迟完成传输的 URMA transport——`UrmaTget` / `UrmaTput` 只能阻塞，而无法通过既有的 async-wait 框架异步完成。

**如何解决：** #1392 添加了后端：面向 TGET/TPUT 的 AICore 侧 URMA 请求提交、注册为延迟完成 token 的 URMA 异步事件、AICPU 侧 URMA CQ 轮询 + 任务退休，以及 PTO-ISA URMA workspace 初始化。受新的 `SIMPLER_ENABLE_PTO_URMA_WORKSPACE` 构建选项 / 环境变量门控（默认 OFF，与 SDMA overlay 互斥）。#1421 添加了可运行的双 rank demo。

```cpp
// examples/a5/.../urma_deferred_completion_demo — deferred TGET from a peer rank
UrmaTget(local_global, remote_global,
         reinterpret_cast<__gm__ uint8_t *>(comm_ctx->workSpace), peer_rank);
// producer/consumer submitted via rt_submit_aiv_task; consumer depends on `out`
```

需要 `SIMPLER_ENABLE_PTO_URMA_WORKSPACE`（以及 `PTO_ISA_ROOT`）；除非启用了 URMA overlay，否则该 demo 的 pytest 用例会被跳过。

---

### 5. allreduce：仅邻居 barrier + 异步 IBing 前向 — [#1383](https://github.com/hw-native-sys/simpler/pull/1383)

**为什么：** `ring` / `bidirectional_ring` allreduce kernel 只与其直接邻居通信，因此每轮一个全网状 `RoundBarrier` 是随 rank 数增长而浪费的同步流量。

**如何解决：** ring kernel 将 `RoundBarrier` 换成 `NeighborBarrier`（每轮只通知/等待其左右邻居——同步流量 O(P)→O(1)，收益随 P 增大）。IBing 前向/allgather 轮次额外仅在 CPUSIM 上使用 `TPUT_ASYNC` + `WaitAll`；NPU 保持同步的 `TPUT<AtomicNone>`（async 被门控关闭——AIV 上的 SDMA async 会产生 AICore loader 拒绝的未解析重定位，#900）。

```cpp
// allreduce_ring_kernel.cpp — neighbor-only barrier per round (was full-mesh)
- RoundBarrier(commCtx, signal_base + (step-1)*kMaxSupportedRanks, my_rank, nranks);
+ NeighborBarrier(commCtx, signal_base + (step-1)*kMaxSupportedRanks, my_rank, left, right);
```

---

### 6. `child_memory`（kind4）设备指针来源校验 — [#1430](https://github.com/hw-native-sys/simpler/pull/1430)

**为什么：** 一个 `child_memory`（kind4）设备指针是无所有者的裸 `int`，而裸设备 VA 并非全局唯一。一旦这样的指针进入 `TaskArgs`，它可能被释放、拷贝，或在一个从未分配它的 worker 上被派发——因此 worker B 可能悄然触碰 worker A 的（或非法的）设备内存。

**如何解决：** `Worker` 上有一个带类型的 `(worker_id, ptr)` 来源表，在 native alloc 后记录、在 native free 前撤销，并校验每个 kind4 消费者——`malloc`/`free`/`copy_to`/`copy_from`、`submit_next_level[_group]` 以及 `CommDomain` window/buffer 指针。在非拥有者 worker 上使用的指针，或将两个成员解析到同一 worker 的分组，现在都会被拒绝。仅 Python 层；无 wire/ABI 变更；a2a3 与 a5 均适用。

```python
# child_memory: you opt out of automatic lifecycle, but the pointer's
# (worker_id, ptr) provenance is now validated on every copy_* and dispatch —
# it cannot be freed, copied, or run on a worker that did not allocate it.
# A group dispatching two members to the SAME worker now raises.
```

---

### 7. 示例：带任务内跨核 barrier 的合并 3 阶段流水线 — [#1442](https://github.com/hw-native-sys/simpler/pull/1442)

**为什么：** 展示如何用一个片上跨核忙等 barrier 在*单个 SPMD 任务内*对流水线阶段排序，避免调度三个独立依赖任务的开销（融合式 MoE 流水线的一个动因模式）。

**如何解决：** 新增 a2a3-onboard 示例 `merge_pipeline_barrier/`，把 `x+1 -> *2 -> +1 = 2x+3` 作为**一个** `block_num=8` 的 AIV SPMD 任务运行——三段全在同一批 8 个 co-resident 的 block 上，段间用**任务内跨核 barrier**（GM 上的标量 `ld_dev` / `st_dev`）排序，而不是三个带任务间依赖的调度任务。各段工作量不均（A：block 0 上 8 个 tile；B：block 0..3 各 2 个；C：全 8 个各 1 个），但每个 block 都要撞每个 barrier（空闲 block 也来报到），所以每个 barrier 都等齐 8 个。kernel 附带两个编译期 barrier 变体，并用 `get_sys_cnt` 各自计时：

```cpp
// orchestration：整条流水线是一个任务
p.launch_spec.set_block_num(8);
rt_submit_aiv_task(0, p);

// merge_pipeline.cpp：编译期选择跨核 barrier
#ifndef MERGE_BARRIER_COUNTER
#define MERGE_BARRIER_COUNTER 1              // default
#endif
#if MERGE_BARRIER_COUNTER
    barrier_counter(sync, n, epoch);         // atomic_add + poll ONE counter -> O(1)  (~1us)
#else
    barrier_slots(sync, n, i, epoch);        // write own slot + poll ALL n slots -> O(n)  (~10us)
#endif
```

8 个 block 必须 co-resident（`block_dim >= block_num`），否则忙等 barrier 会死锁——和 NEXT_LEVEL group 一样的齐射要求。单计数器 barrier 比 8-slot 轮询约快 10 倍。

---

### 8. DFX：可选择的任务计时 slot — [#1359](https://github.com/hw-native-sys/simpler/pull/1359)

**为什么：** 过去无法在不打开完整 L2 swimlane 采集器（线程 + 每任务 AICore 记录）的情况下获得轻量的每任务 dispatch/finish 计时，而后者会扰动你想测量的那次运行本身，且在生产 `SIMPLER_DFX=0` 构建中不可用。

**如何解决：** 在轻量的 device-phase transport 上提供 16 个每次运行的任务计时 slot。编排为任务打上 slot id（0..15）；调度器将该任务的 AICPU dispatch/finish 周期折叠进该 slot，主机将每个完整 slot 作为设备时钟 `[STRACE]` span `simpler_run.runner_run.device_wall.task_slot_N` 输出。在 L2 swimlane 关闭以及 `SIMPLER_DFX=0` 构建中均可工作；未打标的任务只付出一次 cache-hot 的哨兵检查。覆盖 a2a3/a5、onboard/sim、两个运行时。

```text
# onboard [STRACE], device clock (ns): distinct slots recover finish-dispatch
task_slot_0 ts=270620 dur=8280
task_slot_1 ts=284260 dur=7979   # whole-chain 21619
```

---

### 9. DFX：主机日志现在打印错误码的*含义* — [#1353](https://github.com/hw-native-sys/simpler/pull/1353)

**为什么：** 一次失败的运行只显示一个裸整数（`orch_error_code=1`、`507018`），没有含义。这些含义散落在 conftest 注释和 rules 文件中，却从未进入日志，而 `aclGetRecentErrMsg()` 在整个仓库中从未被调用。

**如何解决：** 两张名称表（可独立单元测试）加上薄发射器，为 PTO2 错误码（1–11 / 100–103）和 CANN ACL 码（例如 507018）标注名称、提示以及 `aclGetRecentErrMsg()`，打印在逐字节保持不变的机器可读失败行*之后*的独立行上。新增文档 `docs/troubleshooting/device-error-codes.md`。三个打印点全覆盖（a2a3-trb、a5-trb、a2a3-host_build_graph）。

```text
[ERROR] PTO2 runtime failed: orch_error_code=1 sched_error_code=0 runtime_status=-1
[ERROR] error detail: orch_error_code=1 SCOPE_DEADLOCK - tasks submitted in one
        scope reached the ring task-window cap; ...
[ERROR] error hint: raise ring_task_window (PTO2_RING_TASK_WINDOW) or split the
        scope; See docs/troubleshooting/device-error-codes.md
```

---

### 10. DFX：关键路径 Perfetto trace — [#1413](https://github.com/hw-native-sys/simpler/pull/1413)

**为什么：** 过去没有内置方式查看一次运行的延迟关键路径——究竟是哪条任务与停顿链决定了 makespan——因此用户只能手工分析或用肉眼看 swimlane，且数据无法导出到 Perfetto。

**如何解决：** 新增随 wheel 发布的工具 `simpler_setup.tools.critical_path`，对一次 L2-swimlane 运行做后处理（需要 `l2_swimlane_records.json` + `deps.json` + `name_map*.json`），计算 Static-CPM 与 Observed 关键路径，写出每 rank/设备的 `critical_path_report.md`，并且（当存在同级 `merged_swimlane*.json` 时）写出 `CPM_static.json` / `CPM_observed.json` 两份 Perfetto trace，其中只淡化非关键的 Worker-View 条。纯后处理，无需设备。

```bash
python -m simpler_setup.tools.critical_path outputs/<case>_<ts>
python -m simpler_setup.tools.critical_path build_output/<case> \
    --report critical_path_report.md --top 25 --stdout
```

---

### 11. DFX：`deps_viewer` 扇入/扇出计数 + 惯例手势 — [#1393](https://github.com/hw-native-sys/simpler/pull/1393) [#1395](https://github.com/hw-native-sys/simpler/pull/1395)

**为什么：** HTML 依赖图每个节点只显示身份——要回答"有多少东西喂给这个任务，各是什么类型"就得用肉眼追踪边。另外，裸滚轮缩放不符合惯例，使鼠标滚轮或触控板滑动与用户对抗（每次滚动都重新缩放图）。

**如何解决：** #1393 在每个节点标签后追加 `↓fanin ↑fanout` 唯一 peer 计数，点击会打开一个详情面板，按 `name_hint` 对前驱/后继分桶（计数最多的在前）。#1395 重映射手势：裸滚轮 / 双指滑动为**平移**，Ctrl+滚轮 / 触控板捏合为**围绕光标缩放**（缩放按事件夹紧以限制灵敏度）。仅工具，全架构。

```text
# node label now reads:
t42 · aic_pv_matmul ↓3 ↑2
# click -> panel: predecessors {aiv_softmax_prepare: 2, alloc: 1}

Browser controls:  scroll / two-finger swipe -> pan
                   Ctrl+scroll / trackpad pinch -> zoom about cursor
```

---

### 12. DFX：async-wait 时间拆分为独立的调度器阶段 — [#1363](https://github.com/hw-native-sys/simpler/pull/1363)

**为什么：** async-wait 轮询（`async_wait_list.poll_and_complete`）运行在 Complete 阶段的 span 内，因此 `complete(x)` 悄然吸收了 async-wait 延迟（SDMA/RoCE/URMA/CCU），无法在 swimlane 上单独归因。

**如何解决：** 在 AICPU Scheduler 视图上新增 `async_poll` 外层调度器阶段（渲染为黄色）——每次迭代的分类从五个外层阶段增长到六个。`sched_overhead_analysis` 将其计为一个工作阶段，冷路径摘要打印一行 `async_poll`。a2a3/a5 tensormap_and_ringbuffer。

```python
# sched_overhead_analysis.py phase labels
"async_poll": "AsyncPoll (async-wait completion: SDMA/RoCE/URMA/CCU)",
```

---

### 13. DFX：在 L2 swimlane 中标注被谓词跳过的派发 — [#1419](https://github.com/hw-native-sys/simpler/pull/1419)

**为什么：** 一个派发谓词求值为*假*的真实任务会被内联退休且在 swimlane 上无任何表示——看起来它从未存在，因此你无法看到哪些被谓词化的任务被跳过，也无法在 trace 中锚定它们的依赖箭头。

**如何解决：** 一个独立的 `predicated_skip` 阶段渲染在 Worker-View 的 `AICPU_N` lane 上，使用任务的常规函数名，并在其 Perfetto args 中携带 `predicated_pass: false`（通过的任务保持不变）。依赖箭头可锚定在这些 skip 切片上。a2a3 + a5 tensormap_and_ringbuffer。

```text
Worker View AICPU_N marker: aic_pv_matmul   {predicated_pass: false}
```

（一个后续编译修复——[#1445](https://github.com/hw-native-sys/simpler/pull/1445)——在 #1410 移动了访问器之后，将这些 skip 站点重新指向 `TaskAttrs::has_predicate()`；无可观测变化。）

---

## 三、用户可见的缺陷修复

| PR | 修复描述 |
| ----------- | ----------------------------------------------------------- |
| [#1412](https://github.com/hw-native-sys/simpler/pull/1412) | 失败的执行现在会暴露详细的设备运行时状态，而不是一个通用的 runner/stream 错误，并且不再从失败的运行中把 tensor 拷回。 |
| [#1401](https://github.com/hw-native-sys/simpler/pull/1401) | `Worker.init(prewarm_config=...)` 在即时 arena 预热期间不再因空 runner 解引用而崩溃（sim + onboard）。 |
| [#1390](https://github.com/hw-native-sys/simpler/pull/1390) | 在芯片存在之后分配的 `create_host_buffer` 现在对 L3 SubWorker 可见——在某个 subworker 上引用该 buffer 地址的任务能正确解析，而不是命中未映射/错误的地址。 |
| [#1362](https://github.com/hw-native-sys/simpler/pull/1362) | L2 swimlane AICPU Scheduler 视图中的 `release(n)` 条现在报告实际排空的延迟释放 slot 数，而不是总是显示 `0`。 |
| [#1394](https://github.com/hw-native-sys/simpler/pull/1394) | 被 Perfetto 悄然丢弃的 L2 swimlane 依赖箭头（逆时间流）得以恢复——现在在 Worker 和 Scheduler 视图中流都从 bar-start → bar-start 运行。 |
| [#1448](https://github.com/hw-native-sys/simpler/pull/1448) | 默认（INFO）设备日志不再为 fanin/fanout 超过 16 的图发出无可操作性的"dense dependency" WARN 刷屏——每任务的诊断被降级为 DEBUG（a2a3 + a5 tmr）。 |
