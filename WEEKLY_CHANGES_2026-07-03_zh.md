# simpler 每周对外变更（2026-07-03 ~ 2026-07-09）

本文通过示例对比呈现核心接口与特性变更;详情见各 PR。

---

## 一、接口变更

### 1. MIX GM-FIFO kernel — 直接调用 `TPUSH`/`TPOP`/`TFREE`,去掉手动 record/背压 — [#1265](https://github.com/hw-native-sys/simpler/pull/1265)

**Why(为什么):** MIX tile-pipe kernel(`spmd_paged_attention` 等)围绕每次
`TPUSH` 手工搭了整套 FIFO 握手:每次 push 后手动 `prod.record()`,再用
`setRecordStatus(false)` / `setAllocateStatus(false)` / `setFreeStatus(false)`
关掉原语内置的 record 与背压。这套逻辑其实已经在 `TPUSH_IMPL` / `TPOP_IMPL`
内部实现,容易写错,还可能与库自身的 record/allocate/free 路径悄悄产生分歧 ——
没有一个规范的 GM-FIFO kernel 写法。

**How(怎么做):** `TPUSH` / `TPOP` / `TFREE` 已内嵌 record 发射与
allocate/free 背压,因此 kernel 作者只需调用它们即可 —— 冗余的
`prod.record()` 和 `set*Status(false)` 批量调用被移除。流水线的
`set_flag` / `wait_flag` 同步与 TPUSH 的 record 相互独立,予以保留。规范契约
现写入新增的 [`docs/tpush-tpop.md`](docs/tpush-tpop.md) 建议文档。

```diff
     TPUSH<SijPipeT, AccTile_QK, TileSplitAxis::TILE_UP_DOWN>(sij_pipe, cTile_QK);
     set_flag(PIPE_FIX, PIPE_S, EVENT_ID7);
     wait_flag(PIPE_FIX, PIPE_S, EVENT_ID7);
-    sij_pipe.prod.record();
```

```diff
-    sij_pipe.prod.setRecordStatus(false);
-    oi_pipe.prod.setRecordStatus(false);
-    sij_pipe.prod.setAllocateStatus(false);
-    oi_pipe.prod.setAllocateStatus(false);
-    pij_pipe.cons.setFreeStatus(false);
```

这是建议而非强制迁移:仅当某条流水线的 slot 复用论证确有需要时,才保留手动
record/背压。lane 偏移优先用库内置的 `get_subblockid() * tile_bytes` —— 本 PR
另加了一个临时的 `tpipe_lane_byte_offset()` 桥接,规避 pinned pto-isa 在 1C2V
下 `get_subblockid()==0` 的 bug。

---

## 二、新特性

### 1. L3 fork 后零拷贝 host buffer — `Worker.create_host_buffer` / `free_host_buffer` — [#1256](https://github.com/hw-native-sys/simpler/pull/1256)

**Why(为什么):** 在 L3 chip 子进程 fork *之后*(fork 在首次 `run()` 时惰性发生)
创建的 host tensor,对这些子进程不可见。因此 serving 必须在创建 worker *之前*
就把每个 host buffer 预分配并 `share_memory_()` —— 无法在流水线已启动后再惰性
加入一个子进程可见的输入/输出 buffer,而这正是动态尺寸 decode 步骤所需。

**How(怎么做):** `worker.create_host_buffer(nbytes)` 分配一块 *born-shared*
具名 shm,映射进每个 chip 子进程,于是基于其 `memoryview`
(`torch.frombuffer` / `np.frombuffer`)构建的 tensor 在父进程与子进程读写同一
物理页 —— 无需为让内存对子进程可见而做每轮 host 拷贝。纯 Python
(`worker.py` / `orchestrator.py`);simpler 内核保持 framework-free(torch/numpy
只出现在调用方一侧)。`submit_next_level` 会校验每个 in-range host tensor 是否
放得下其 buffer,越界即抛错。

```python
buf_h = worker.create_host_buffer(tokens * hidden_size * 4)   # born-shared, post-fork
buf_o = worker.create_host_buffer(batch * vocab * 4)
for _ in range(runs):
    hidden = torch.frombuffer(buf_h.buffer, dtype=torch.float32).view(tokens, hidden_size)
    out    = torch.frombuffer(buf_o.buffer, dtype=torch.float32).view(batch, vocab)
    # ... submit work that reads hidden / writes out ...
worker.free_host_buffer(buf_h)   # drop every tensor over buf.buffer first
worker.free_host_buffer(buf_o)
```

需要一个已 `init()`、已 fork chip 子进程的 level ≥ 3 `Worker`。稳态 `run()`
不变(每轮开销中性);唯一的持续开销是每次 submit 一次 µs 级的 host 指针重写。
生命周期 / 可见性契约见 `docs/comm-domain.md`。

### 2. AllReduce 示例 — `bidirectional_ring` 与 `ibing` 模式 — [#1271](https://github.com/hw-native-sys/simpler/pull/1271)

**Why(为什么):** L3 `allreduce_distributed` 示例此前只有 `onephase` /
`twophase` / `ring`。单向 ring 只驱动一个 HCCS 方向,rank 间的两条链路半空闲,
AllReduce 吞吐受限,且树内没有可对比的替代实现。

**How(怎么做):** 两个新 `--mode` 选项。`bidirectional_ring` 在两个数据半区上
同时跑两个互不相交的 ring(顺时针 + 逆时针),每个 `RoundBarrier` 步搬运的数据
翻倍 —— 已在 NPU(910B2)上对 P=2 与 P=4 验证。`ibing` 是 IBing P−1 交错双向
ring AllReduce(Zong 等,ACM TACO 2025)的忠实移植 —— 已在 NPU 上对 P=2 验证。

```diff
-        choices=["onephase", "twophase", "ring"],
+        choices=["onephase", "twophase", "ring", "bidirectional_ring", "ibing"],
```

```bash
python main.py -p a2a3 -d 0-3 --mode bidirectional_ring
```

`bidirectional_ring` 要求 `ALLREDUCE_COUNT % (2 × nranks) == 0`。`ibing`
**仅支持 P=2** —— 在 simpler 的 push 模型 `TPUT`(收发共享同一工作数组)下,其
⌊P/2⌋ 的 reduce 步数在 P≥4 时算法上不足;P≥4 请用 `bidirectional_ring`。

### 3. L3–L2 消息队列 — 有序消息队列 API + host-buffer staging + a5 真机 — [#1130](https://github.com/hw-native-sys/simpler/pull/1130) [#1187](https://github.com/hw-native-sys/simpler/pull/1187) [#1277](https://github.com/hw-native-sys/simpler/pull/1277)

**Why(为什么):** 1. L3↔L2 orch-comm 层(#1015,更早合入)已能让一个 L2(片上
AICPU)任务保持**常驻**,并在其运行期间由 L3(主机)与它交换裸 payload 字节 +
signal counter —— 但调用方得手动摆弄 region 偏移、descriptor 与 counter;缺少
有序的*消息*抽象(入队一条、按序出队一条、STOP 哨兵、背压),而这正是在线
serving 循环所需。2. 每块 host buffer 仍必须是已注册的 `orch.alloc(...)` tensor
才能跨到设备,普通的调用方自有 host 内存无法入队。3. 这整条路在 a5 onboard 上被
门控关闭,a5 用户根本没有可运行的 L3→L2 路径。

**How(怎么做 —— 是机制,不只是示例):** 1. **#1130 在 #1015 的 orch-comm 原语之上
加入队列层** —— 面向那个常驻 L2 任务的有序双向 SPSC 消息队列:新增
`orch.create_l3_l2_queue(...)`、`L3L2Queue` 封装(`input.enqueue` /
`output.dequeue_into`)、L2 AICPU 队列 endpoint,以及 STOP / timeout / abort /
poison 生命周期语义与描述符 ABI(`docs/l3-l2-message-queue.md`)。2. **#1187 在其上
加入惰性 host-buffer staging**:普通可读 host buffer 可 `enqueue`、可写的可接收
输出(队列透明地经自己的设备可见 arena 中转),而已注册的 `orch.alloc(...)`
tensor 仍走无 staging 快路 —— 并给出首个可运行的 DATA/STOP 示例。3. **#1277 移除
a5 `DeviceRunner` 负门控**,使 a5 onboard 走公共通信路径,并把示例迁到平台中立
目录,标记四平台均支持(`a2a3sim`、`a2a3`、`a5sim`、`a5`)。

```python
queue = orch.create_l3_l2_queue(worker_id=0, depth=4,
                                input_arena_bytes=1 << 20, output_arena_bytes=1 << 20)
orch.submit_next_level(l2_handle, l2_args, cfg, worker=0)   # 启动常驻 L2 任务
for _ in range(rounds):
    queue.input.enqueue(host_input, nbytes=nbytes, timeout=5.0)   # 普通 host buffer —— 走 staging
    queue.output.dequeue_into(host_output, timeout=5.0)
queue.input.enqueue(stop_msg, ...)   # STOP:让常驻任务收工退出
```

```bash
python examples/workers/l3/l3_l2_message_queue/test_l3_l2_message_queue.py -p a5 -d 0-1
```

`try_enqueue` 是非阻塞形式(ring/arena 满时返回 `False` —— 普通背压,不会污染
队列)。`examples/a2a3/tensormap_and_ringbuffer/l3_l2_*` 下的旧路径已删除;示例现
位于 `examples/workers/l3/`。

### 4. L2 swimlane — Scheduler View 新增 SPMD complete-flow 箭头 + setup 时长 — [#1300](https://github.com/hw-native-sys/simpler/pull/1300)

**Why(为什么):** 用户在 L2 swimlane trace 里看 SPMD(MIX AIC/AIV)任务时,几处
可观察信息缺失或含混:1. 依赖锚点没把 MIX 的 AIC 与 AIV 任务区分开;2. 每个 task
的 **complete** 流箭头只出现在 Worker View(pid=4),在 Scheduler View(pid=3)里
点同一 task 什么都看不到;3. AIC/AIV 的 setup 时长看不到。

**How(怎么做):** 1. 按 `func_id` + `task_id`、取最早开始的 subtask 折叠 SPMD 依赖
锚点,使 MIX AIC/AIV 任务保持区分。2. 把每 task 的 complete 流镜像到 Scheduler
View(pid=3)与 Worker View(pid=4):pid=3 的箭头锚在 AICPU dispatch→finish 条,
并共享同一 pid=2 complete-phase 端点,因此在任一视图点该 task 都能看到箭头,且不
改变 completion 归属;resolve 改渲染到独立的 scheduler lane。3. 把 AIC/AIV setup
preview 折进 Worker View 任务条,kernel 与 setup 时长保留在 hover args 里。

```bash
# 采集 L2 swimlane 后打开 trace —— SPMD 任务里会出现新的 pid=3 complete 箭头
# 以及 hover 里的 setup/kernel 时长
python -m pytest <case> --platform a2a3 --enable-l2-swimlane 4 --enable-dep-gen
```

对 swimlane 的展示纯属新增,completion 归属与既有 lane 不变。新 lane/anchor 语义
见 `docs/dfx/l2-swimlane-profiling.md`。

---

## 三、用户可见的 Bug 修复

_本窗口无 —— 2026-07-03 ~ 2026-07-09 合入的修复均为内部性质(调度器
early-dispatch、L2-swimlane collector、pto-isa checkout、a5 cache 操作、AICore
握手性能、CI、注释修正)。全部 31 个 PR 的完整清单见 `WEEKLY_ALL_PRS_2026-07-03.md`。_
