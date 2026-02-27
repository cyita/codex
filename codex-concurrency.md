# Codex 并发机制详解

## 概览

Codex 基于 **Tokio 异步运行时**构建，整体遵循以下并发设计原则：

- 核心 event loop **串行**处理 Op，避免竞态
- 工具层通过 `FuturesOrdered` + `RwLock` 实现**受控并行**
- 跨组件通信全部通过**有类型的 channel**（bounded 控背压、unbounded 保吞吐）
- 用 `CancellationToken` + RAII guard 实现**可靠的取消和清理**

---

## 选型速查表

| 场景特征 | 选择 |
|---|---|
| 最新值覆盖旧值，多消费者 | `watch` |
| 每条消息所有消费者都要收到 | `broadcast` |
| 单生产者单消费者，只传一次 | `oneshot` |
| 需要背压控制 | `bounded channel` |
| 发送方不能被阻塞 | `unbounded channel` |
| 高频计数器，无锁 | `AtomicUsize` + CAS |
| 读多写少的共享状态 | `RwLock` |
| 读操作也改状态 | `Mutex` |
| 等待事件，避免 busy-loop | `Notify` |
| 随时取消任意深度的异步树 | `CancellationToken` |
| 并行 N 个任务，收集全部结果 | `JoinSet` |

---

## 各机制详解

### 1. SQ/EQ 队列对

**位置**：`codex-rs/core/src/codex.rs`

**场景**：UI 向引擎发指令（SQ），引擎向 UI 推事件（EQ）。

```
UI  ──→  SQ: async_channel::bounded(64)   ──→  Codex 引擎
UI  ←──  EQ: async_channel::unbounded()  ←──  Codex 引擎
```

**选型原因**：

- **SQ 用 `bounded(64)`**：UI 发送过快时，`send().await` 自动阻塞，形成背压，防止指令无限积压导致 OOM
- **EQ 用 `unbounded()`**：引擎在 event loop 内发事件时不能被阻塞，否则与 UI 等待引擎之间形成死锁；引擎必须"发了就走"
- **用 `async_channel`（MPMC）而非 `tokio::mpsc`**：SQ 可能有多个发送方（多个 VSCode 面板），需要多生产者多消费者支持

---

### 2. 工具调用并行执行

**位置**：`codex-rs/core/src/tools/parallel.rs`

**场景**：模型一次请求执行多个工具，工具并行运行，结果须按原始顺序返回。

```rust
// 并行执行，按序收集
let mut in_flight: FuturesOrdered<...> = FuturesOrdered::new();

// RwLock 控制并发安全性
let _guard = if supports_parallel {
    Either::Left(lock.read().await)   // 并发安全工具：读锁，允许并行
} else {
    Either::Right(lock.write().await) // 非并发安全工具：写锁，独占执行
};
```

**选型原因**：

- **`FuturesOrdered` 而非 `FuturesUnordered`**：模型要求 tool result 与 tool call 顺序严格对应；`FuturesOrdered` 并行执行但按插入顺序依次 yield 结果
- **`RwLock` 而非 `Mutex`**：`Mutex` 完全串行化，浪费并发；`RwLock` 精确表达"并发安全工具可以同时运行，非安全工具需独占"的语义（如 `shell` 可并发，`apply_patch` 写文件需独占）

---

### 3. 多 Agent 并发上限控制

**位置**：`codex-rs/core/src/agent/guards.rs`

**场景**：限制同时运行的 sub-agent 数量不超过上限。

```rust
fn try_increment_spawned(&self, max: usize) -> bool {
    let mut current = self.total_count.load(Ordering::Acquire);
    loop {
        if current >= max { return false; }
        match self.total_count.compare_exchange_weak(current, current + 1, ...) {
            Ok(_) => return true,   // 成功拿到名额
            Err(v) => current = v,  // 被其他线程抢先，重试
        }
    }
}
```

**选型原因**：

- **`AtomicUsize` + CAS 而非 `Mutex<usize>`**：spawn 前检查计数器是高频热路径，`Mutex` 每次需要系统调用，代价高；CAS 是纯用户态原子操作，无锁
- **`compare_exchange_weak` 而非 `strong`**：`weak` 在 ARM 等架构上更快（允许偶发虚假失败），外层 loop 自动处理
- **`SpawnReservation` RAII**：spawn 失败时 `drop` 自动把计数器减回去，防止名额泄漏

---

### 4. 审批等待

**位置**：`codex-rs/core/src/state/turn.rs`

**场景**：工具执行需要暂停，等用户审批一个决定后继续。

```rust
// 工具协程
let (tx, rx) = oneshot::channel();
pending_approvals.insert(id, tx);
let decision = rx.await;  // 暂停在此

// 主循环收到 Op::ExecApproval
pending_approvals.remove(id).unwrap().send(decision);  // 精确唤醒
```

**选型原因**：

- **`oneshot` 而非 `mpsc`**：语义完全吻合——一个发送方、一个接收方、只传一个值；`mpsc` 功能过剩
- **`oneshot` 而非 `Mutex<Option> + Notify`**：代码更简洁，且编译器静态保证只能发送一次

---

### 5. App-Server 三任务管道

**位置**：`codex-rs/app-server/src/lib.rs`

**场景**：stdin 读取、消息处理、stdout 写入三个任务解耦，互不阻塞。

```
VSCode 插件
    ↕ stdio
stdin_reader ──→ mpsc(128) ──→ processor ──→ mpsc(128) ──→ stdout_writer
```

**关闭信号自然传播**：
```
stdin EOF
  → stdin_reader 退出 → incoming_tx drop
  → processor 收到 None → processor 退出 → outgoing_tx drop
  → stdout_writer 收到 None → stdout_writer 退出
```

**选型原因**：

- **三任务解耦**：串行处理时，处理器工作期间无法读取新消息；三任务各自独立 `await`，互不阻塞
- **`bounded(128)` 而非 `unbounded`**：处理器处理慢时形成背压，防止消息无限堆积；128 足够吸收正常突发
- **`mpsc` 而非 `broadcast`**：消息只需被一个下游消费，不需要广播

---

### 6. Agent 状态广播

**位置**：`codex-rs/core/src/codex_thread.rs`

**场景**：Agent 生命周期状态（`PendingInit → Running → Completed`）需要让多个订阅者实时感知。

```rust
let (tx, rx) = watch::channel(AgentStatus::PendingInit);
// 多个消费者各自持有 rx.clone()，随时读取最新状态
```

**选型原因**：

- **`watch` 而非 `broadcast`**：状态是"最新值覆盖旧值"的语义，中间的历史状态无意义（TUI 只关心"现在是什么状态"）；`broadcast` 会积压历史消息，浪费内存
- **`watch` 而非 `Mutex<Status>`**：`watch` 原生支持异步等待变化（`rx.changed().await`），`Mutex` 需要额外的 `Notify` 配合

---

### 7. 新线程创建通知

**位置**：`codex-rs/core/src/thread_manager.rs`

**场景**：新建对话线程时，多个独立订阅者（app-server 处理器、文件监听器等）都需要知道。

```rust
let (tx, _) = broadcast::channel(1024);
// 每个订阅者持有独立的 rx，互不影响
```

**选型原因**：

- **`broadcast` 而非 `watch`**：每个线程创建事件都需要被所有订阅者独立处理，不能覆盖；`watch` 只保留最新值，快速连续创建多个线程时会丢失
- **容量 1024**：`broadcast` 满了慢消费者会收到 `Lagged` 错误（丢消息），1024 提供足够缓冲；代码对 `Lagged` 的处理是 `continue`（容忍丢失，不 panic）

---

### 8. PTY 输出缓冲

**位置**：`codex-rs/core/src/unified_exec/`

**场景**：后台任务持续写 PTY 输出，工具处理器随时来读取。

```rust
struct Process {
    output_buffer: Arc<Mutex<HeadTailBuffer>>,  // 共享输出缓冲
    output_notify: Arc<Notify>,                 // 新数据到达信号
    cancellation_token: CancellationToken,      // 进程退出信号
}

// 工具处理器等待新输出（不 busy-loop）
tokio::select! {
    _ = output_notify.notified() => { /* 读取新数据 */ }
    _ = cancellation_token.cancelled() => { /* 进程已退出 */ }
    _ = tokio::time::sleep(timeout) => { /* 超时 */ }
}
```

**选型原因**：

- **`Mutex` 而非 `RwLock`**：`HeadTailBuffer` 的读操作本身也会移动头部指针（消费数据），没有纯只读的读者，`RwLock` 的并发读优势不存在
- **`Notify` 而非 busy-loop**：工具处理器等待时挂起让出 CPU，后台任务写入后精确唤醒；`tokio::select!` 同时监听数据到达、进程退出、超时三路信号

---

### 9. MCP 服务器并行启动

**位置**：`codex-rs/core/src/mcp_connection_manager.rs`

**场景**：启动多个 MCP 服务器，各服务器独立，需要建立网络连接（耗时较长）。

```rust
let mut join_set = JoinSet::new();
for server in servers {
    join_set.spawn(async move { connect(server).await });
}
let outcomes = join_set.join_all().await;
// 总耗时 = max(最慢的那个)，而非 sum
```

**选型原因**：

- **`JoinSet` 而非顺序启动**：各服务器互不依赖，并行启动总耗时 = 最慢的单个，而非所有耗时之和
- **`JoinSet` 而非手动 `Vec<JoinHandle>`**：`JoinSet` drop 时自动 abort 所有未完成任务，无需手动管理生命周期

---

### 10. 文件监听事件

**位置**：`codex-rs/core/src/file_watcher.rs`

**场景**：OS 文件变更触发事件，通知多个订阅者（SkillsManager、各 Session）刷新缓存。

```rust
struct FileWatcher {
    state: Arc<std::sync::RwLock<WatchState>>,  // 同步 RwLock
    tx: broadcast::Sender<FileWatcherEvent>,     // 多消费者广播
}
// 1 秒节流：合并同一秒内的多个 OS 事件
```

**选型原因**：

- **`std::sync::RwLock` 而非 `tokio::sync::RwLock`**：`notify` crate 的 OS 文件监听回调是同步的，不在 async 上下文里，无法 `.await`，必须用标准库同步原语
- **`broadcast` 而非 `mpsc`**：多个独立订阅者（SkillsManager、多个 Session）都需要收到同一事件，`mpsc` 只支持单消费者
- **1 秒节流**：保存一个文件 OS 可能触发 10+ 个底层事件（inode、目录、权限……），节流把 1 秒内的事件合并成一次，避免缓存被无效地反复清理

---

### 11. TUI 帧调度（Actor 模式）

**位置**：`codex-rs/tui/src/tui/frame_requester.rs`

**场景**：多个任务都可能触发界面重绘，需要合并请求，限制最高 120fps。

```
任意任务（多个）
    ↓ mpsc::unbounded
FrameScheduler Actor（唯一）
    → 合并请求，限速 120fps
    → broadcast::Sender 通知 TUI 主循环重绘
```

**选型原因**：

- **Actor 模式**：将帧调度逻辑封装在单一 actor 内，所有重绘请求串行经过它，天然避免并发重绘冲突
- **`mpsc::unbounded` 而非 `bounded`**：帧请求非常轻量（只是一个 `Instant`），速率由 120fps 限制器控制，不需要用 bounded 施加额外背压

---

### 12. TUI Agent 事件缓冲

**位置**：`codex-rs/tui/src/app.rs`

**场景**：Agent 可能快速连续产生大量事件（流式 token 输出），TUI 渲染速度相对较慢。

```rust
const THREAD_EVENT_CHANNEL_CAPACITY: usize = 32768;
let (sender, receiver) = mpsc::channel(THREAD_EVENT_CHANNEL_CAPACITY);
```

**选型原因**：

- **大容量 `bounded(32768)` 而非 `unbounded`**：Agent 高速输出时能充分缓冲，避免阻塞 agent loop；同时有上限，防止极端情况下内存失控
- **有界而非无界**：32768 在实践中几乎不会满，但提供了最坏情况的内存保证

---

### 13. ReadinessFlag（工具调用前置门控）

**位置**：`codex-rs/utils/readiness/src/lib.rs`

**场景**：某些工具调用需要等待前置条件满足（如 ghost snapshot 初始化完成）才能执行。

```rust
struct ReadinessFlag {
    ready: AtomicBool,             // 快速路径检查
    tokens: Mutex<HashSet<Token>>, // 持有 token 的任务都 ready 才算整体 ready
    tx: watch::Sender<bool>,       // 通知等待者
}
```

**选型原因**：

- **`AtomicBool` 做快速检查**：绝大多数情况下条件已满足，原子读一次即可，无需进锁
- **`watch` 做等待通知**：条件未满足时，调用者 `watch_rx.changed().await` 挂起等待，条件满足时精确唤醒

---

### 14. API 重试退避

**位置**：`codex-rs/core/src/util.rs`

**场景**：OpenAI API 请求失败或被限流，需要等待后重试。

```rust
pub fn backoff(attempt: u64) -> Duration {
    let exp = BACKOFF_FACTOR.powi(attempt as i32);
    let base = INITIAL_DELAY_MS * exp as u64;
    let jitter = rand::rng().random_range(0.9..1.1);  // ±10% 抖动
    Duration::from_millis((base as f64 * jitter) as u64)
}
```

**选型原因**：

- **指数退避**：随着重试次数增加，等待时间指数增长，给 API 服务器充分的恢复时间
- **±10% 随机抖动**：多个客户端同时失败后若退避时间完全相同会同时重试（雷群效应），抖动使重试时间分散，避免再次打崩服务器

---

## Channel 类型汇总

| 位置 | Channel 类型 | 容量 | 用途 |
|---|---|---|---|
| `Codex` SQ | `async_channel::bounded` | 64 | UI 指令 → 引擎（有背压） |
| `Codex` EQ | `async_channel::unbounded` | ∞ | 引擎事件 → UI（不阻塞引擎） |
| App-Server 入口 | `tokio::mpsc::bounded` | 128 | stdin → 处理器 |
| App-Server 出口 | `tokio::mpsc::bounded` | 128 | 处理器 → stdout |
| TUI App 事件 | `tokio::mpsc::unbounded` | ∞ | TUI 内部事件总线 |
| TUI Thread 事件 | `tokio::mpsc::bounded` | 32768 | Agent 事件 → TUI |
| ThreadManager | `broadcast` | 1024 | 新线程创建通知 |
| FileWatcher | `broadcast` | 默认 | 文件变更事件 |
| FrameRequester | `mpsc::unbounded` | ∞ | 帧请求 → Actor |
| PTY 输出 | `tokio::sync::broadcast` | — | PTY 字节流 → 订阅者 |
| 审批等待 | `oneshot` | 1 | 工具暂停 → 用户决定 |
| Auth 刷新 | `oneshot` + timeout | 1 | 认证 token 请求/响应 |
| MCP 工具调用 | `oneshot` | 1 | 工具调用结果 |
