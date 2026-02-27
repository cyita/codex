# Codex Session 架构与实现

> 本文档分析 Codex 的 Session 管理系统，涵盖架构设计、存储、恢复、压缩和内存管理。

## 目录

- [一、架构概览](#一架构概览)
- [二、四层架构详解](#二四层架构详解)
- [三、核心数据结构](#三核心数据结构)
- [四、Session 创建流程](#四session-创建流程)
- [五、Session 恢复与分叉](#五session-恢复与分叉)
- [六、存储与持久化](#六存储与持久化)
- [七、Memory 系统](#七memory-系统)
- [八、Session 压缩机制](#八session-压缩机制)

---

## 一、架构概览

### 1.1 系统分层

Codex Session 采用四层架构，职责清晰分离：

```
ThreadManager          → 全局线程生命周期管理（创建/查询/移除/fork）
    ↓
CodexThread           → Codex 的薄封装层，暴露统一 API
    ↓
Codex                 → 双向通信通道（Op → Event）
    ↓
Session               → 核心业务逻辑（上下文/工具/持久化/MCP）
```

### 1.2 通信模型

- **外部 → Codex**: 通过 `submit(Op)` 发送操作请求（UserInput、Compact、Undo、Shutdown）
- **Codex → 外部**: 通过 `next_event()` 接收事件响应（AgentMessage、TokenCount、TurnComplete）
- **内部通道**:
  - `async_channel` 用于 Op/Event 的双向通信
  - `mpsc` 用于 RolloutRecorder 的异步写入
  - `watch` 用于 AgentStatus 广播

### 1.3 持久化策略

| 组件 | 持久化位置 | 格式 | 用途 |
|------|-----------|------|------|
| **Rollout** | `~/.codex/sessions/YYYY/MM/DD/rollout-<timestamp>-<uuid>.jsonl` | JSONL | Session 完整历史（SessionMeta + ResponseItem + Compacted + TurnContext + 部分 EventMsg） |
| **Session Index** | `~/.codex/session_index.jsonl` | JSONL | 线程 ID → 名称的快速索引（尾部逆向扫描） |
| **Global History** | `~/.codex/history.jsonl` | JSONL | 跨 session 的用户消息（用于搜索/补全，不参与 LLM 推理） |
| **SQLite Metadata** | `~/.codex/state_<version>.sqlite` | SQLite | ThreadMemory（长期记忆）+ ThreadMetadata |

### 1.4 核心流程概览

```mermaid
graph LR
    A[创建 Session] --> B[初始化 Rollout]
    A --> C[构建 SessionServices]
    A --> D[启动 submission_loop]
    D --> E[处理 Op → 调用 LLM → 发送 Event]
    E --> F{Token 超限?}
    F -->|是| G[自动压缩]
    F -->|否| E
    H[恢复 Session] --> I[加载 Rollout]
    I --> J[重建 ContextManager]
    J --> D
```

---

## 二、四层架构详解

### 2.1 ThreadManager / ThreadManagerState

**文件**: `codex-rs/core/src/thread_manager.rs`

```rust
pub struct ThreadManager {
    state: Arc<ThreadManagerState>,
}

pub(crate) struct ThreadManagerState {
    threads: Arc<RwLock<HashMap<ThreadId, Arc<CodexThread>>>>,  // 所有活跃线程
    thread_created_tx: broadcast::Sender<ThreadId>,              // 新线程创建通知
    auth_manager: Arc<AuthManager>,
    models_manager: Arc<ModelsManager>,
    skills_manager: Arc<SkillsManager>,
    file_watcher: Arc<FileWatcher>,
    session_source: SessionSource,                               // Cli / VSCode / Exec / Mcp / SubAgent / Unknown
}
```

**职责**:
- 管理所有活跃 session 的注册表（HashMap）
- 提供 `start_thread`、`resume_thread`、`fork_thread`、`remove_thread` API
- 持有共享服务（AuthManager、ModelsManager、SkillsManager）
- 广播新线程创建事件

**不做的事**: 不参与对话逻辑、不直接调用 LLM

### 2.2 CodexThread

**文件**: `codex-rs/core/src/codex_thread.rs`

```rust
pub struct CodexThread {
    codex: Codex,                     // 内部 Codex 实例
    rollout_path: Option<PathBuf>,    // 持久化文件路径（ephemeral 时为 None）
}
```

**职责**:
- Codex 的**薄包装层**（Thin Wrapper）
- 对外统一暴露 `submit(Op)` / `next_event()` / `agent_status()` 接口
- 提供 `config_snapshot()` 和 `state_db()` 等便捷方法
- 所有方法都是**直接委托**给内部 `Codex`，无额外逻辑

### 2.3 Codex

**文件**: `codex-rs/core/src/codex.rs`

```rust
pub struct Codex {
    pub(crate) next_id: AtomicU64,                      // 自增 submission ID
    pub(crate) tx_sub: Sender<Submission>,               // → submission_loop
    pub(crate) rx_event: Receiver<Event>,                 // ← submission_loop
    pub(crate) agent_status: watch::Receiver<AgentStatus>,
    pub(crate) session: Arc<Session>,                     // 核心业务逻辑
}
```

**职责**:
- 维护双向通信通道（async_channel）
- 在 `spawn()` 中通过 `tokio::spawn(submission_loop(...))` 启动后台事件循环
- 管理 submission ID

**运行时消息流**:

```
外部调用者 (CLI/VSCode/App Server)
    │                    ▲
submit(Op)         next_event()
    │                    │
    ▼                    │
CodexThread.submit() → codex.tx_sub.send(op)
                              │
                              ▼
                    submission_loop (tokio::spawn)
                              │
                         match Op:
                    UserInput/UserTurn → handlers::user_input_or_turn
                    Interrupt → handlers::interrupt
                    Compact → handlers::compact
                    Undo → handlers::undo
                    Shutdown → handlers::shutdown
                              │
                              └─ Session::* 方法调用
                                    └─ tx_event.send(event)
                                           │
                                           ▼
CodexThread.next_event() ← codex.rx_event.recv()
    │
    └─ 返回给外部调用者
```

### 2.4 Session

**文件**: `codex-rs/core/src/codex.rs`

```rust
pub(crate) struct Session {
    pub(crate) conversation_id: ThreadId,
    tx_event: Sender<Event>,                              // 向外发送事件
    agent_status: watch::Sender<AgentStatus>,             // 状态广播
    state: Mutex<SessionState>,                           // 可变状态
    features: Features,                                   // 不可变 feature flags
    pending_mcp_server_refresh_config: Mutex<Option<...>>,
    pub(crate) active_turn: Mutex<Option<ActiveTurn>>,    // 当前正在执行的 turn
    pub(crate) services: SessionServices,                 // 所有服务依赖
    next_internal_sub_id: AtomicU64,                      // 内部 submission ID
}
```

**职责** - 承担**所有实际工作**:
- 对话历史管理（ContextManager）
- LLM 调用（ModelClient）
- 工具执行审批（ExecPolicyManager + ApprovalStore）
- 持久化（RolloutRecorder）
- MCP 服务器管理
- 压缩/回滚/撤销等操作

### 2.5 SessionServices（依赖注入容器）

**文件**: `codex-rs/core/src/state/service.rs`

```rust
pub(crate) struct SessionServices {
    pub(crate) mcp_connection_manager: Arc<RwLock<McpConnectionManager>>,
    pub(crate) mcp_startup_cancellation_token: Mutex<CancellationToken>,
    pub(crate) unified_exec_manager: UnifiedExecProcessManager,
    pub(crate) analytics_events_client: AnalyticsEventsClient,
    pub(crate) notifier: UserNotifier,
    pub(crate) rollout: Mutex<Option<RolloutRecorder>>,   // 持久化写入器
    pub(crate) user_shell: Arc<Shell>,
    pub(crate) show_raw_agent_reasoning: bool,
    pub(crate) exec_policy: ExecPolicyManager,
    pub(crate) auth_manager: Arc<AuthManager>,
    pub(crate) models_manager: Arc<ModelsManager>,
    pub(crate) otel_manager: OtelManager,
    pub(crate) tool_approvals: Mutex<ApprovalStore>,
    pub(crate) skills_manager: Arc<SkillsManager>,
    pub(crate) file_watcher: Arc<FileWatcher>,
    pub(crate) agent_control: AgentControl,               // 子代理控制
    pub(crate) state_db: Option<StateDbHandle>,            // SQLite
    pub(crate) model_client: ModelClient,                  // LLM 客户端
}
```

### 2.6 所有权与引用关系

```
ThreadManager
  └─ Arc<ThreadManagerState>
       ├─ Arc<RwLock<HashMap<ThreadId, Arc<CodexThread>>>>
       │    └─ Arc<CodexThread>
       │         └─ Codex (owned)
       │              ├─ tx_sub: Sender<Submission>        (发送端)
       │              ├─ rx_event: Receiver<Event>         (接收端)
       │              └─ Arc<Session>                      (共享所有权)
       │                   ├─ Mutex<SessionState>
       │                   │    ├─ SessionConfiguration
       │                   │    └─ ContextManager (history)
       │                   └─ SessionServices
       │                        ├─ Mutex<Option<RolloutRecorder>>
       │                        ├─ ModelClient
       │                        └─ ...
       │
       ├─ Arc<AuthManager>       (共享：ThreadManager ↔ Session)
       ├─ Arc<ModelsManager>     (共享：ThreadManager ↔ Session)
       ├─ Arc<SkillsManager>     (共享：ThreadManager ↔ Session)
       └─ Arc<FileWatcher>       (共享：ThreadManager ↔ Session)

submission_loop (tokio::spawn)
  ├─ Arc<Session>                (从 Codex.session clone)
  ├─ Arc<Config>                 (不可变配置)
  └─ rx_sub: Receiver<Submission>(从 Codex 的 rx_sub move 过来)
```

**关键**: `Arc<Session>` 存在三处引用：
1. `Codex.session` — Codex 自身持有
2. `submission_loop` 参数 — tokio task 持有
3. 各 handler/task 中的 `Arc::clone` — 临时持有

当 `Op::Shutdown` 后，submission_loop 退出释放其 Arc；当 CodexThread 被从 HashMap 移除后，Codex 被 drop 释放最后的 Arc，Session 也随之销毁。

### 2.7 各层职责边界

| 组件 | 职责 | 不做的事 |
|------|------|---------|
| **ThreadManager** | 创建/查询/移除/fork 线程；持有共享服务（auth/models/skills）；广播新线程创建事件 | 不参与对话逻辑、不直接调用 LLM |
| **CodexThread** | Codex 的 API 包装；暴露 submit/next_event/rollout_path | 不增加任何业务逻辑，纯委托 |
| **Codex** | 维护双向通信通道；启动 submission_loop；管理 submission ID | 不直接处理 Op，全部委托给 Session |
| **Session** | 所有核心业务：上下文管理、LLM 调用、工具执行、持久化、MCP、压缩、回滚 | 不负责线程注册/外部通信通道 |
| **submission_loop** | Op 路由（match Op → handlers::*）；控制 turn 上下文传递 | 是自由函数，不是任何 struct 的方法 |

### 2.8 AgentControl：子代理回调

`ThreadManagerState` 通过 `Arc::downgrade` 创建 `AgentControl`，注入到每个 `Session` 中。子代理（Review/Compact/ThreadSpawn）可以通过 `AgentControl` 回调 `ThreadManagerState` 来：
- 创建新线程（`spawn_new_thread`）
- 查找线程（`get_thread`）
- 发送 Op（`send_op`）
- 移除线程（`remove_thread`）

```rust
// codex-rs/core/src/agent/control.rs (概念)
pub(crate) struct AgentControl {
    state: Weak<ThreadManagerState>,   // 弱引用，避免循环引用
}
```

这形成了一个**受控的回调通道**：Session → AgentControl → ThreadManagerState → 新的 CodexThread，使得子代理能够在不直接持有 ThreadManager 的情况下创建兄弟线程。

---

## 三、核心数据结构

### 3.1 SessionState（会话可变状态）

```rust
// codex-rs/core/src/state/session.rs
pub(crate) struct SessionState {
    pub(crate) session_configuration: SessionConfiguration, // 会话配置快照
    pub(crate) history: ContextManager,                    // 内存中的对话历史
    pub(crate) latest_rate_limits: Option<RateLimitSnapshot>,
    pub(crate) server_reasoning_included: bool,
    pub(crate) dependency_env: HashMap<String, String>,
    pub(crate) mcp_dependency_prompted: HashSet<String>,
    pub(crate) initial_context_seeded: bool,               // 初始上下文是否已注入
    pub(crate) pending_resume_previous_model: Option<String>,
}

// codex-rs/core/src/codex.rs
pub(crate) struct SessionConfiguration {
    provider: ModelProviderInfo,
    collaboration_mode: CollaborationMode,
    model_reasoning_summary: ReasoningSummaryConfig,
    developer_instructions: Option<String>,
    user_instructions: Option<String>,
    personality: Option<Personality>,
    base_instructions: String,
    compact_prompt: Option<String>,
    approval_policy: Constrained<AskForApproval>,
    sandbox_policy: Constrained<SandboxPolicy>,
    windows_sandbox_level: WindowsSandboxLevel,
    cwd: PathBuf,
    codex_home: PathBuf,
    thread_name: Option<String>,
    original_config_do_not_use: Arc<Config>,
    session_source: SessionSource,
    dynamic_tools: Vec<DynamicToolSpec>,
}
```

### 3.2 ContextManager（短期记忆）

```rust
// codex-rs/core/src/context_manager/history.rs
pub(crate) struct ContextManager {
    items: Vec<ResponseItem>,          // 有序: oldest → newest
    token_info: Option<TokenUsageInfo>, // 累计 token 使用信息
}
```

**关键方法**:

| 方法 | 作用 |
|------|------|
| `record_items(items, policy)` | 逐项添加到历史，同时对 FunctionCallOutput 执行截断 |
| `for_prompt()` | 返回归一化后的历史（补齐缺失的 call/output 对、移除孤立 output、去除 GhostSnapshot） |
| `raw_items()` | 返回原始历史引用 |
| `replace(items)` | 整体替换历史（用于压缩后替换） |
| `remove_first_item()` | 移除最旧的项（上下文溢出时逐步裁剪） |
| `drop_last_n_user_turns(n)` | 回滚最后 n 个用户 turn（用于 ThreadRolledBack 事件） |
| `estimate_token_count()` | 基于字节的粗略 token 估算（非 tokenizer 精确计数） |
| `get_total_token_usage()` | 综合上次 API 返回的 token 数 + 未计入的 reasoning/codex 生成 token |

### 3.3 RolloutRecorder（持久化写入器）

```rust
// codex-rs/core/src/rollout/recorder.rs
pub struct RolloutRecorder {
    tx: Sender<RolloutCmd>,                   // 发送到异步写入 task
    pub rollout_path: PathBuf,
    state_db: Option<StateDbHandle>,
}

pub enum RolloutRecorderParams {
    Create {                                  // 新建 session
        conversation_id: ThreadId,
        forked_from_id: Option<ThreadId>,
        source: SessionSource,
        base_instructions: BaseInstructions,
        dynamic_tools: Vec<DynamicToolSpec>,
    },
    Resume {                                  // 恢复 session
        path: PathBuf,
    },
}

enum RolloutCmd {
    AddItems(Vec<RolloutItem>),
    Flush { ack: oneshot::Sender<()> },
    Shutdown { ack: oneshot::Sender<()> },
}
```

### 3.4 InitialHistory（初始化模式）

```rust
// codex-rs/protocol/src/protocol.rs
pub enum InitialHistory {
    New,                                      // 全新 session
    Resumed(ResumedHistory),                  // 恢复已有 session
    Forked(Vec<RolloutItem>),                 // 从另一个 session 分叉
}

pub struct ResumedHistory {
    pub conversation_id: ThreadId,
    pub history: Vec<RolloutItem>,
    pub rollout_path: PathBuf,
}

pub enum RolloutItem {
    SessionMeta(SessionMetaLine),
    ResponseItem(ResponseItem),
    Compacted(CompactedItem),
    TurnContext(TurnContextItem),
    EventMsg(EventMsg),
}
```

---

## 四、Session 调用链

### 4.1 完整调用链

```
ThreadManager::start_thread(config)                    // thread_manager.rs:252
  │
  └─ ThreadManagerState::spawn_thread(config, InitialHistory::New, ...)  // :409
       │
       ├─ file_watcher.register_config(&config)         // 注册文件监听
       │
       ├─ Codex::spawn(config, auth_manager, models_manager, ...)  // codex.rs:252
       │    │
       │    │  // 1. 创建双向通信通道
       │    ├─ (tx_sub, rx_sub) = async_channel::bounded(64)   // Op 入站通道
       │    ├─ (tx_event, rx_event) = async_channel::unbounded() // Event 出站通道
       │    │
       │    │  // 2. 加载配置：skills、exec_policy、model_info
       │    ├─ skills_manager.skills_for_config(&config)
       │    ├─ ExecPolicyManager::load(...)
       │    ├─ models_manager.get_default_model(...)
       │    ├─ models_manager.get_model_info(...)
       │    │
       │    │  // 3. 构建 SessionConfiguration（从 Config 提取的不可变配置快照）
       │    ├─ SessionConfiguration { provider, collaboration_mode, base_instructions, ... }
       │    │
       │    │  // 4. 创建 Session（核心初始化）
       │    ├─ Session::new(session_configuration, config, ..., initial_history, ...)
       │    │    │                                              // codex.rs:817
       │    │    │  // 4a. 确定 conversation_id 和 rollout 参数
       │    │    ├─ match initial_history:
       │    │    │    New/Forked → ThreadId::default() + RolloutRecorderParams::new(...)
       │    │    │    Resumed → resumed.conversation_id + RolloutRecorderParams::resume(path)
       │    │    │
       │    │    │  // 4b. 并行初始化（减少启动延迟）
       │    │    ├─ tokio::join!(
       │    │    │      rollout_fut      → RolloutRecorder::new(...)  // 持久化
       │    │    │      history_meta_fut → history_metadata(config)   // 全局历史
       │    │    │      auth_and_mcp_fut → auth + MCP 服务器发现       // 认证
       │    │    │  )
       │    │    │
       │    │    │  // 4c. 构建 SessionServices
       │    │    ├─ SessionServices {
       │    │    │    rollout, model_client, exec_policy, mcp_connection_manager,
       │    │    │    otel_manager, auth_manager, skills_manager, ...
       │    │    │  }
       │    │    │
       │    │    │  // 4d. 构建 Arc<Session>
       │    │    ├─ Arc::new(Session { conversation_id, state, services, ... })
       │    │    │
       │    │    │  // 4e. 发送 SessionConfigured 事件
       │    │    ├─ send_event_raw(SessionConfigured { ... })
       │    │    │
       │    │    │  // 4f. 初始化 MCP 服务器连接
       │    │    ├─ mcp_connection_manager.initialize(...)
       │    │    │
       │    │    │  // 4g. 记录初始历史到 ContextManager
       │    │    └─ record_initial_history(initial_history)
       │    │
       │    │  // 5. 启动事件循环（tokio::spawn）
       │    ├─ tokio::spawn(submission_loop(Arc::clone(&session), config, rx_sub))
       │    │
       │    │  // 6. 组装 Codex
       │    └─ Codex { next_id, tx_sub, rx_event, agent_status, session }
       │         → CodexSpawnOk { codex, thread_id }
       │
       └─ finalize_thread_spawn(codex, thread_id)        // thread_manager.rs:455
            │
            │  // 7. 等待 SessionConfigured 事件确认
            ├─ codex.next_event() → 验证是 SessionConfigured
            │
            │  // 8. 包装为 CodexThread 并注册
            ├─ Arc::new(CodexThread::new(codex, rollout_path))
            ├─ threads.write().insert(thread_id, thread)
            │
            └─ NewThread { thread_id, thread, session_configured }
```

### 4.2 生命周期阶段

#### 创建阶段

```
时间线 ────────────────────────────────────────────────────────────►

[ThreadManager::start_thread()]
  │
  ├─ Codex::spawn()
  │   ├─ Session::new()
  │   │   ├─ 并行初始化 (rollout + history + auth/MCP)
  │   │   ├─ 发送 SessionConfigured 事件
  │   │   ├─ MCP 连接初始化
  │   │   └─ record_initial_history()
  │   │
  │   └─ tokio::spawn(submission_loop)  ← 后台任务开始运行
  │
  └─ finalize_thread_spawn()
      ├─ 等待 SessionConfigured 到达
      ├─ 包装为 CodexThread
      └─ 注册到 threads HashMap
```

#### 活跃阶段（每个 Turn）

这是 Codex 处理用户请求的核心流程，包含完整的调用链从外部输入到 LLM 调用再到工具执行。

##### 完整调用链

```
[外部: submit(Op::UserInput)]                      // codex.rs 或 CLI/VSCode
  │
  └─ submission_loop 接收 Op                        // codex.rs:2561
       │
       └─ handlers::user_input_or_turn(sess, sub_id, op, previous_context)  // codex.rs:2776
            │
            │  // 1. 创建 TurnContext（当前 turn 的不可变快照）
            ├─ sess.new_turn_with_sub_id(sub_id, updates)  // :2832
            │    → Arc<TurnContext> {
            │         model_info, reasoning_effort, cwd, approval_policy,
            │         sandbox_policy, tools_config, dynamic_tools, ...
            │      }
            │
            │  // 2. 尝试注入输入到活跃任务（如果有）
            ├─ sess.inject_input(items)               // :2839
            │    └─ 失败 → 创建新任务
            │
            │  // 3. 注入初始上下文（仅第一次）
            ├─ sess.seed_initial_context_if_needed(&turn_context)  // :2840
            │
            │  // 4. 启动任务
            └─ sess.spawn_task(turn_context, items, RegularTask)  // :2854
                 │
                 └─> spawn_task<T: SessionTask>(...)  // tasks/mod.rs:113
                      │
                      │  // 4a. 中止所有旧任务
                      ├─ sess.abort_all_tasks(Replaced)
                      │
                      │  // 4b. 在 tokio::spawn 中运行任务
                      ├─ tokio::spawn(async move {
                      │    task_for_run.run(session_ctx, ctx, input, cancellation_token).await
                      │  })
                      │    │
                      │    └─> RegularTask::run(...)  // tasks/regular.rs:24
                      │         └─> run_turn(sess, turn_context, input, cancellation_token)  // codex.rs:3541
                      │              │
                      │              │  ═══════════════════════════════════════════════════
                      │              │  【Turn 主循环】- 不断调用 LLM 直到不需要后续响应
                      │              │  ═══════════════════════════════════════════════════
                      │              │
                      │              │  // 1. 发送 TurnStarted 事件
                      │              ├─ send_event(TurnStarted { model_context_window, collaboration_mode })  // :3555
                      │              │
                      │              │  // 2. 检查是否需要自动压缩
                      │              ├─ if total_usage_tokens >= auto_compact_limit:  // :3560
                      │              │    run_auto_compact(&sess, &turn_context)
                      │              │
                      │              │  // 3. 收集技能和 MCP 工具
                      │              ├─ skills_manager.skills_for_cwd(&cwd)           // :3564
                      │              ├─ mcp_connection_manager.list_all_tools()       // :3576
                      │              │
                      │              │  // 4. 记录用户输入
                      │              ├─ record_user_prompt_and_emit_turn_item(&turn_context, &input)  // :3642
                      │              │    └─ record_conversation_items([user_input])
                      │              │         ├─ state.history.record_items([item])  // 写入内存 ContextManager
                      │              │         └─ persist_rollout_items([item])        // 写入 rollout.jsonl
                      │              │
                      │              │  // 5. 启动 Ghost Snapshot（可选）
                      │              ├─ maybe_start_ghost_snapshot(turn_context)      // :3650
                      │              │
                      │              │  // 6. 创建 ModelClientSession（复用 WebSocket 连接）
                      │              ├─ let mut client_session = sess.services.model_client.new_session()  // :3660
                      │              │
                      │              │  ════════════════════════════════════════════════════════════
                      │              │  【外层 Turn 循环】- 多轮 sampling 直到任务完成
                      │              │  ════════════════════════════════════════════════════════════
                      │              │
                      │              └─ loop {  // :3662-3789
                      │                   │
                      │                   │  // 6.1. 获取待处理的输入（用户中途提交的消息）
                      │                   ├─ pending_response_items = sess.get_pending_input()  // :3666
                      │                   │    └─ if not empty: record_conversation_items(items)
                      │                   │
                      │                   │  // 6.2. 构建发送给 LLM 的输入
                      │                   ├─ sampling_request_input = sess.clone_history().for_prompt()  // :3694
                      │                   │    └─ ContextManager::for_prompt() → 归一化历史：
                      │                   │         ├─ 补齐缺失的 FunctionCall/Output 对
                      │                   │         ├─ 移除孤立的 Output
                      │                   │         └─ 去除 GhostSnapshot
                      │                   │
                      │                   │  ═══════════════════════════════════════════════════
                      │                   │  【调用 LLM - Sampling 循环】
                      │                   │  ═══════════════════════════════════════════════════
                      │                   │
                      │                   ├─ match run_sampling_request(  // :3708-3718
                      │                   │      sess, turn_context, turn_diff_tracker,
                      │                   │      &mut client_session, sampling_request_input, ...
                      │                   │    ).await
                      │                   │      │
                      │                   │      └─> run_sampling_request(...)  // :3909-4042
                      │                   │           │
                      │                   │           │  // A. 获取 MCP 工具和构建 ToolRouter
                      │                   │           ├─ mcp_tools = mcp_connection_manager.list_all_tools()      // :3919
                      │                   │           ├─ router = ToolRouter::from_config(tools_config, mcp_tools)  // :3941
                      │                   │           │
                      │                   │           │  // B. 构建 Prompt（包含历史 + 工具列表 + base_instructions）
                      │                   │           ├─ prompt = Prompt {                                         // :3956
                      │                   │           │    input: sampling_request_input,
                      │                   │           │    tools: router.specs(),
                      │                   │           │    parallel_tool_calls: model_supports_parallel,
                      │                   │           │    base_instructions: sess.get_base_instructions(),
                      │                   │           │    personality: turn_context.personality,
                      │                   │           │    output_schema: turn_context.final_output_json_schema,
                      │                   │           │  }
                      │                   │           │
                      │                   │           │  // C. 重试循环（处理网络错误、上下文溢出等）
                      │                   │           └─ loop {                                                    // :3966-4041
                      │                   │                │
                      │                   │                └─> try_run_sampling_request(  // :4452-4744
                      │                   │                     router, sess, turn_context, client_session,
                      │                   │                     turn_diff_tracker, prompt, cancellation_token
                      │                   │                   ).await
                      │                   │                     │
                      │                   │                     │  ════════════════════════════════════════════
                      │                   │                     │  【实际 LLM 调用 - 流式响应处理】
                      │                   │                     │  ════════════════════════════════════════════
                      │                   │                     │
                      │                   │                     │  // 1. 持久化 TurnContext
                      │                   │                     ├─ persist_rollout_items([TurnContext {...}])  // :4487
                      │                   │                     │
                      │                   │                     │  // 2. 调用 LLM Stream API
                      │                   │                     ├─ let mut stream = client_session.stream(     // :4492-4504
                      │                   │                     │      prompt,
                      │                   │                     │      &turn_context.model_info,
                      │                   │                     │      &turn_context.otel_manager,
                      │                   │                     │      turn_context.reasoning_effort,
                      │                   │                     │      web_search_eligible,
                      │                   │                     │      turn_metadata_header,
                      │                   │                     │    ).await?
                      │                   │                     │      └─ 返回 Stream<Item = Result<ResponseEvent>>
                      │                   │                     │
                      │                   │                     │  // 3. 创建工具执行运行时
                      │                   │                     ├─ let tool_runtime = ToolCallRuntime::new(    // :4506
                      │                   │                     │      router, sess, turn_context, turn_diff_tracker
                      │                   │                     │    )
                      │                   │                     │
                      │                   │                     │  // 4. 创建工具执行队列
                      │                   │                     ├─ let mut in_flight: FuturesOrdered<...> = FuturesOrdered::new()  // :4512
                      │                   │                     │
                      │                   │                     │  ════════════════════════════════════════════
                      │                   │                     │  【内层流式响应循环】
                      │                   │                     │  ════════════════════════════════════════════
                      │                   │                     │
                      │                   │                     └─ let outcome = loop {                         // :4521-4728
                      │                   │                          │
                      │                   │                          │  // 4a. 接收下一个流式事件
                      │                   │                          ├─ let event = stream.next().await         // :4530-4538
                      │                   │                          │
                      │                   │                          ├─ match event:
                      │                   │                          │
                      │                   │                          │  ═══════════════════════════════════════════════════════
                      │                   │                          │  【事件类型 1: OutputItemDone - 输出完成（可能是工具调用）】
                      │                   │                          │  ═══════════════════════════════════════════════════════
                      │                   │                          │
                      │                   │                          │  case OutputItemDone(item):               // :4556-4601
                      │                   │                          │    │
                      │                   │                          │    └─> handle_output_item_done(ctx, item, previously_active_item).await
                      │                   │                          │         │                           // stream_events_utils.rs:46
                      │                   │                          │         │
                      │                   │                          │         │  // 尝试解析为工具调用
                      │                   │                          │         ├─ match ToolRouter::build_tool_call(sess, item).await:  // :54
                      │                   │                          │         │
                      │                   │                          │         │  ════════════════════════════════════════════════════
                      │                   │                          │         │  【分支 A: 是工具调用】
                      │                   │                          │         │  ════════════════════════════════════════════════════
                      │                   │                          │         │
                      │                   │                          │         │  case Ok(Some(call)):                   // :56-78
                      │                   │                          │         │    │
                      │                   │                          │         │    │  // 1. 立即持久化工具调用
                      │                   │                          │         │    ├─ sess.record_conversation_items(&[item])  // :65
                      │                   │                          │         │    │    └─ 写入内存 ContextManager + rollout.jsonl
                      │                   │                          │         │    │
                      │                   │                          │         │    │  // 2. 创建工具执行 Future（异步执行）
                      │                   │                          │         │    ├─ tool_future = tool_runtime.handle_tool_call(call)  // :70-74
                      │                   │                          │         │    │    └─> ToolCallRuntime::handle_tool_call()  // tools/parallel.rs:50
                      │                   │                          │         │    │         ├─ 在独立 tokio task 中执行（支持取消）
                      │                   │                          │         │    │         ├─ 根据工具类型决定并行或串行执行
                      │                   │                          │         │    │         └─ router.dispatch_tool_call() → 派发到具体 handler
                      │                   │                          │         │    │              └─ Bash/Read/Edit/Write/MCP 等工具处理器
                      │                   │                          │         │    │
                      │                   │                          │         │    │  // 3. 标记需要后续响应（工具结果需要返回给 LLM）
                      │                   │                          │         │    ├─ output.needs_follow_up = true    // :76
                      │                   │                          │         │    │
                      │                   │                          │         │    └─ output.tool_future = Some(tool_future)  // :77
                      │                   │                          │         │
                      │                   │                          │         │  ════════════════════════════════════════════════════
                      │                   │                          │         │  【分支 B: 不是工具调用（普通助手消息）】
                      │                   │                          │         │  ════════════════════════════════════════════════════
                      │                   │                          │         │
                      │                   │                          │         │  case Ok(None):                          // :80-99
                      │                   │                          │         │    │
                      │                   │                          │         │    │  // 1. 发出 TurnItem 完成通知（UI 显示）
                      │                   │                          │         │    ├─ sess.emit_turn_item_completed(&turn_context, turn_item)  // :89
                      │                   │                          │         │    │
                      │                   │                          │         │    │  // 2. 持久化助手消息
                      │                   │                          │         │    ├─ sess.record_conversation_items(&turn_context, &[item])    // :93
                      │                   │                          │         │    │
                      │                   │                          │         │    │  // 3. 提取最后的助手消息（用于返回）
                      │                   │                          │         │    └─ output.last_agent_message = last_assistant_message_from_item(&item)  // :96
                      │                   │                          │         │
                      │                   │                          │         │  ════════════════════════════════════════════════════
                      │                   │                          │         │  【分支 C: 错误处理】
                      │                   │                          │         │  ════════════════════════════════════════════════════
                      │                   │                          │         │
                      │                   │                          │         │  case Err(FunctionCallError::MissingLocalShellCallId):  // :101-128
                      │                   │                          │         │    └─ 生成错误响应 + needs_follow_up = true
                      │                   │                          │         │
                      │                   │                          │         │  case Err(FunctionCallError::RespondToModel(message)):  // :130-150
                      │                   │                          │         │    └─ 生成拒绝响应（如权限被拒） + needs_follow_up = true
                      │                   │                          │         │
                      │                   │                          │         └─ return Ok(output)
                      │                   │                          │
                      │                   │                          │  // 将工具 Future 加入执行队列
                      │                   │                          ├─ if let Some(tool_future) = output_result.tool_future {  // :4595
                      │                   │                          │    in_flight.push_back(tool_future);
                      │                   │                          │  }
                      │                   │                          │
                      │                   │                          │  // 累积 needs_follow_up 标志
                      │                   │                          ├─ needs_follow_up |= output_result.needs_follow_up;  // :4601
                      │                   │                          │
                      │                   │                          │  ═══════════════════════════════════════════════════════
                      │                   │                          │  【事件类型 2: OutputItemAdded - 输出开始】
                      │                   │                          │  ═══════════════════════════════════════════════════════
                      │                   │                          │
                      │                   │                          │  case OutputItemAdded(item):                // :4603-4616
                      │                   │                          │    │
                      │                   │                          │    └─ 发出 TurnItem 开始通知（UI 显示新的输出块）
                      │                   │                          │         emit_turn_item_started(&turn_context, &turn_item)
                      │                   │                          │
                      │                   │                          │  ═══════════════════════════════════════════════════════
                      │                   │                          │  【事件类型 3: OutputTextDelta - 流式文本增量】
                      │                   │                          │  ═══════════════════════════════════════════════════════
                      │                   │                          │
                      │                   │                          │  case OutputTextDelta(delta):               // :4652-4677
                      │                   │                          │    │
                      │                   │                          │    └─ 发送 AgentMessageContentDelta 事件（UI 实时显示）
                      │                   │                          │         send_event(AgentMessageContentDelta { delta, ... })
                      │                   │                          │
                      │                   │                          │  ═══════════════════════════════════════════════════════
                      │                   │                          │  【事件类型 4: Completed - LLM 响应结束】
                      │                   │                          │  ═══════════════════════════════════════════════════════
                      │                   │                          │
                      │                   │                          │  case Completed { token_usage }:            // :4634-4650
                      │                   │                          │    │
                      │                   │                          │    │  // 1. 更新 token 使用统计
                      │                   │                          │    ├─ sess.update_token_usage_info(&turn_context, token_usage)
                      │                   │                          │    │    └─ send_event(TokenCount { info })
                      │                   │                          │    │
                      │                   │                          │    │  // 2. 检查是否有待处理的输入
                      │                   │                          │    ├─ needs_follow_up |= sess.has_pending_input()
                      │                   │                          │    │
                      │                   │                          │    │  // 3. 退出流式响应循环
                      │                   │                          │    └─ break Ok(SamplingRequestResult {
                      │                   │                          │         needs_follow_up,
                      │                   │                          │         last_agent_message,
                      │                   │                          │       })
                      │                   │                          │
                      │                   │                          │  ═══════════════════════════════════════════════════════
                      │                   │                          │  【其他事件类型】
                      │                   │                          │  ═══════════════════════════════════════════════════════
                      │                   │                          │
                      │                   │                          │  case RateLimits(snapshot):                 // :4621
                      │                   │                          │    └─ 更新速率限制信息
                      │                   │                          │
                      │                   │                          │  case ReasoningSummaryDelta { delta }:      // :4679
                      │                   │                          │    └─ 发送推理内容增量
                      │                   │                          │
                      │                   │                          └─ ... 其他事件类型
                      │                   │                          }  // end match event
                      │                   │                        }  // end loop (流式响应循环)
                      │                   │                        │
                      │                   │                        │  ════════════════════════════════════════════
                      │                   │                        │  【等待所有工具执行完成】
                      │                   │                        │  ════════════════════════════════════════════
                      │                   │                        │
                      │                   │                        ├─ drain_in_flight(&mut in_flight, sess, turn_context).await?  // :4730
                      │                   │                        │    └─ 等待所有 tool_future 完成
                      │                   │                        │         for future in in_flight:
                      │                   │                        │           response_input_item = future.await?  // ResponseInputItem::FunctionCallOutput
                      │                   │                        │           record_conversation_items([response_input_item])  // 记录工具输出
                      │                   │                        │
                      │                   │                        │  // 发送 TurnDiff 事件（文件变更统计）
                      │                   │                        ├─ if should_emit_turn_diff:                   // :4732
                      │                   │                        │    send_event(TurnDiff { unified_diff })
                      │                   │                        │
                      │                   │                        └─ return outcome  // SamplingRequestResult { needs_follow_up, last_agent_message }
                      │                   │
                      │                   │  ═══════════════════════════════════════════════════
                      │                   │  【Sampling 请求完成 - 检查是否需要继续】
                      │                   │  ═══════════════════════════════════════════════════
                      │                   │
                      │                   ├─ case Ok(sampling_request_output):                    // :3720-3759
                      │                   │    │
                      │                   │    │  // 解构结果
                      │                   │    ├─ let SamplingRequestResult { needs_follow_up, last_agent_message } = sampling_request_output;
                      │                   │    │
                      │                   │    │  // 检查 token 限制
                      │                   │    ├─ let total_usage_tokens = sess.get_total_token_usage()
                      │                   │    ├─ let token_limit_reached = total_usage_tokens >= auto_compact_limit  // :3726
                      │                   │    │
                      │                   │    ├─ if token_limit_reached && needs_follow_up:      // :3742-3745
                      │                   │    │    run_auto_compact(&sess, &turn_context)
                      │                   │    │    continue  // 压缩后继续下一轮 sampling
                      │                   │    │
                      │                   │    │  ════════════════════════════════════════════════
                      │                   │    │  【Turn 完成 - 退出循环】
                      │                   │    │  ════════════════════════════════════════════════
                      │                   │    │
                      │                   │    └─ if !needs_follow_up:                            // :3747-3757
                      │                   │         │
                      │                   │         │  // 保存最后的助手消息
                      │                   │         ├─ last_agent_message = sampling_request_last_agent_message
                      │                   │         │
                      │                   │         │  // 发送 AgentTurnComplete 通知（telemetry）
                      │                   │         ├─ sess.notifier().notify(&UserNotification::AgentTurnComplete {
                      │                   │         │    thread_id, turn_id, cwd, input_messages, last_assistant_message
                      │                   │         │  })
                      │                   │         │
                      │                   │         └─ break;  // 退出 Turn 循环
                      │                   │
                      │                   │    // 否则: needs_follow_up == true
                      │                   │    continue;  // 继续下一轮 sampling（工具输出已加入历史）
                      │                   │
                      │                   ├─ case Err(CodexErr::TurnAborted):                     // :3761
                      │                   │    └─ break  // 任务被中止
                      │                   │
                      │                   ├─ case Err(CodexErr::InvalidImageRequest):             // :3765
                      │                   │    └─ 清理图片 + 重试或报错
                      │                   │
                      │                   └─ case Err(e):                                         // :3781
                      │                        └─ send_event(Error { message })
                      │                             break  // 退出循环
                      │                   }  // end match run_sampling_request
                      │                 }  // end loop (Turn 循环)
                      │                 │
                      │                 └─ return last_agent_message  // Option<String>
                      │
                      │  ════════════════════════════════════════════════
                      │  【任务完成 - 发送 TurnComplete 事件】
                      │  ════════════════════════════════════════════════
                      │
                      └─ sess.on_task_finished(turn_context, last_agent_message)  // tasks/mod.rs:184
                           │
                           │  // 1. 清理任务状态
                           ├─ active_turn.lock().remove_task(&turn_context.sub_id)
                           │
                           │  // 2. 关闭所有子进程
                           ├─ close_unified_exec_processes()
                           │
                           │  // 3. 发送 TurnComplete 事件
                           └─ send_event(EventMsg::TurnComplete(TurnCompleteEvent {  // :202
                                last_agent_message
                              }))
                                └─ 外部 CodexThread.next_event() 接收到事件
```

##### 核心循环总结

**三层嵌套循环**:

1. **Task 生命周期** (`spawn_task` → `run_turn`)
   - 一个 Turn 对应一个任务
   - 任务结束后发送 `TurnComplete` 事件

2. **Turn 循环** (`run_turn` 内的 `loop`)
   - 不断调用 `run_sampling_request` 直到 `needs_follow_up == false`
   - 处理自动压缩、token 限制检查
   - 每次循环可能包含多轮 LLM 调用 + 工具执行

3. **Sampling 循环** (`try_run_sampling_request` 内的流式响应 `loop`)
   - 处理单次 LLM 调用的所有流式事件
   - 识别工具调用、启动工具执行、等待工具完成
   - 返回 `SamplingRequestResult { needs_follow_up, last_agent_message }`

**needs_follow_up 为 true 的情况**:
- ✅ LLM 返回了 `FunctionCall` / `CustomToolCall`（需要将工具输出返回给 LLM）
- ✅ 工具执行返回了错误消息（需要让 LLM 重试或调整策略）
- ✅ 用户在 LLM 响应过程中提交了新输入（`has_pending_input()`）
- ❌ LLM 返回了普通文本消息（对话结束）

**关键持久化点**:
1. **用户输入**: `record_user_prompt_and_emit_turn_item` (codex.rs:3642)
2. **工具调用**: `record_conversation_items` in `handle_output_item_done` (stream_events_utils.rs:65)
3. **工具输出**: `drain_in_flight` → `record_conversation_items` (codex.rs:4730)
4. **助手消息**: `record_conversation_items` in `handle_output_item_done` (stream_events_utils.rs:93)
5. **TurnContext**: `persist_rollout_items` (codex.rs:4487)

所有持久化操作都通过 `RolloutRecorder` 异步写入到 `rollout-*.jsonl` 文件。

#### Shutdown 阶段

```
[外部: submit(Op::Shutdown)]
  │
  └─ submission_loop 接收 Op::Shutdown
       └─ handlers::shutdown(sess, sub_id)
            │
            │  // 1. 中止所有活跃任务
            ├─ sess.abort_all_tasks(Interrupted)
            │
            │  // 2. 终止所有子进程
            ├─ sess.services.unified_exec_manager.terminate_all_processes()
            │
            │  // 3. 统计 turn 数量（telemetry）
            ├─ history.raw_items().filter(is_user_turn_boundary).count()
            ├─ otel_manager.counter("codex.conversation.turn.count", ...)
            │
            │  // 4. Flush 并关闭 RolloutRecorder
            ├─ rollout.lock().take()  // 从 Session 中取出
            ├─ recorder.shutdown()    // flush 写入 + 关闭文件句柄
            │
            │  // 5. 发送 ShutdownComplete 事件
            ├─ send_event_raw(ShutdownComplete)
            │
            │  // 6. 返回 true → submission_loop break
            └─ return true
                 │
                 └─ submission_loop 退出
                      │
                      └─ tokio::spawn task 结束

[ThreadManager::remove_thread(thread_id)]
  └─ threads.write().remove(thread_id)
       └─ Arc<CodexThread> 被移除
            └─ 如果无其他 Arc 引用 → Codex + Session 被 drop
```

---

## 五、Session 恢复与fork

### 5.1 三种初始化模式

| 模式 | InitialHistory 变体 | 说明 |
|------|---------------------|------|
| 新建 | `InitialHistory::New` | 全新 session |
| 恢复 | `InitialHistory::Resumed(ResumedHistory)` | 继续已有 session，追加到原 rollout 文件 |
| 分叉 | `InitialHistory::Forked(Vec<RolloutItem>)` | 从已有 session 截取部分历史，创建新 rollout 文件 |

### 5.2 Resume 完整流程

```
用户选择恢复 session
  │
  ├─ CLI/UI 找到 rollout 文件路径
  │
  └─ ThreadManager::resume_thread_from_rollout(config, rollout_path, auth_manager)
       │                                                // thread_manager.rs:272
       │
       │  // Step 1: 从 JSONL 文件加载全部历史
       ├─ RolloutRecorder::get_rollout_history(path)    // recorder.rs:451
       │    └─ load_rollout_items(path)                 // recorder.rs:386
       │         ├─ tokio::fs::read_to_string(path)
       │         └─ for line in text.lines():
       │              serde_json::from_str → RolloutLine
       │              match item:
       │                SessionMeta → 提取 thread_id (仅取第一个)
       │                ResponseItem → items.push
       │                Compacted → items.push
       │                TurnContext → items.push
       │                EventMsg → items.push
       │
       │  // Step 2: 创建新线程
       └─ resume_thread_with_history(config, InitialHistory::Resumed(...), auth)
            └─ spawn_thread(config, initial_history, ...)
                 └─ Codex::spawn(config, ..., InitialHistory::Resumed(resumed))
                      │
                      │  // Step 3: 恢复配置
                      ├─ base_instructions = config 或 从 SessionMeta 提取
                      ├─ dynamic_tools = 从 state_db 或 SessionMeta 恢复
                      │
                      └─ Session::new(config, InitialHistory::Resumed(resumed))
                           │
                           │  // Step 4: 以追加模式打开 rollout 文件
                           ├─ RolloutRecorder::new(RolloutRecorderParams::Resume { path })
                           │    └─ OpenOptions::append(true).open(path)
                           │       // 不写入新的 SessionMetaLine
                           │
                           │  // Step 5: 查找 session 名称
                           ├─ session_index::find_thread_name_by_id(codex_home, id)
                           │    └─ 从 session_index.jsonl 尾部逆向扫描
                           │
                           │  // Step 6: 发送 UI 事件（含初始消息历史）
                           ├─ initial_messages = extract EventMsg from rollout_items
                           ├─ send_event(SessionConfigured { initial_messages })
                           │
                           │  // Step 7: 重建内存历史
                           └─ record_initial_history(InitialHistory::Resumed(resumed))
                                │
                                │  // 检测模型变更
                                ├─ last_model = last_model_name(rollout_items)
                                │    if current != last_model:
                                │      send Warning 事件
                                │      pending_resume_previous_model = Some(last_model)
                                │
                                │  // 核心: reconstruct_history_from_rollout
                                ├─ for item in rollout_items:
                                │    match item:
                                │      ResponseItem(ri) →
                                │        history.record_items([ri], truncation_policy)
                                │
                                │      Compacted(compacted) →
                                │        if replacement_history.is_some():
                                │          history.replace(replacement_history)  // Remote
                                │        else:
                                │          build_compacted_history(...)           // Inline 重建
                                │
                                │      EventMsg(ThreadRolledBack(rollback)) →
                                │        history.drop_last_n_user_turns(rollback.num_turns)
                                │
                                │      _ → skip (SessionMeta, TurnContext, 其他 EventMsg)
                                │
                                │  // 将重建的历史写入内存
                                ├─ record_into_history(reconstructed)
                                │
                                │  // 恢复 token 统计
                                ├─ last_token_info_from_rollout(rollout_items)
                                │    └─ 从末尾查找 EventMsg::TokenCount
                                │
                                │  // 不立即注入初始上下文
                                ├─ initial_context_seeded = false
                                │    // 延迟到第一个 turn 时 seed_initial_context_if_needed()
                                │
                                └─ flush_rollout()
```

### 5.3 延迟初始化

恢复时 `initial_context_seeded = false`，初始上下文（DeveloperInstructions + UserInstructions + EnvironmentContext）**不会**在恢复时写入。而是延迟到用户发送第一条新消息时，由 `seed_initial_context_if_needed()` 注入。

**原因**:
- 避免在恢复时立即更新 `updated_at` 时间戳（用户可能只是查看历史而不操作）
- 确保初始上下文使用最新的配置（而非恢复时的旧配置）

### 5.4 Fork 完整流程

```
用户选择从第 N 条用户消息开始分叉
  │
  └─ ThreadManager::fork_thread(nth_user_message, config, path)
       │                                                // thread_manager.rs:320
       │
       │  // 1. 加载并截取历史
       ├─ history = RolloutRecorder::get_rollout_history(&path)
       ├─ truncated = truncate_before_nth_user_message(history, nth_user_message)
       │    └─ 统计用户消息数量，截取到第 N 条之前
       │    └─ 返回 InitialHistory::Forked(items)
       │
       │  // 2. 创建新线程
       └─ spawn_thread(config, InitialHistory::Forked(truncated), ...)
            └─ Session::new(config, InitialHistory::Forked(rollout_items))
                 │
                 │  // 3. 创建新 rollout 文件
                 ├─ conversation_id = ThreadId::default()  // 生成新 ID
                 ├─ forked_from_id = 从历史中提取原 thread_id
                 │
                 ├─ RolloutRecorder::new(
                 │    conversation_id,
                 │    forked_from_id,  // 指向原 session
                 │    ...
                 │  )
                 │    └─ 创建新文件: rollout-<timestamp>-<new_uuid>.jsonl
                 │    └─ 写入 SessionMeta（含 forked_from_id）
                 │
                 │  // 4. 重建内存历史并立即写入初始上下文
                 └─ record_initial_history(InitialHistory::Forked(rollout_items))
                      │
                      ├─ 重建 ContextManager (与 Resume 相同)
                      │
                      ├─ 【关键】立即构建并注入初始上下文
                      │    initial_context = build_initial_context()
                      │    record_into_history(initial_context)
                      │    initial_context_seeded = true
                      │
                      └─ 将截取的旧历史逐条写入新 rollout 文件
                           for item in rollout_items:
                             persist_rollout_items([item])
```

### 5.5 Fork vs Resume 对比

| 方面 | Resume | Fork |
|------|--------|------|
| **thread_id** | 复用原 ID | 新 ID（`ThreadId::default()`） |
| **rollout 文件** | 追加到原文件 | 创建新文件（`forked_from_id` 指向原 thread_id） |
| **历史截取** | 加载全部 | `truncate_before_nth_user_message` 截取前 N 条 |
| **SessionMeta** | 不写入新的 | 写入新的（含 `forked_from_id`） |
| **initial_context_seeded** | false（延迟） | true（立即写入） |
| **rollout 内容** | 仅追加新 items | 先写入 SessionMeta，再拷贝截取的旧 items，再写入 initial_context |
| **SessionConfigured 事件** | 含 `initial_messages`（UI 显示历史） | 不含 `initial_messages`（新 session） |
| **持久化时机** | 恢复时不写入历史，仅重建内存 | Fork 时立即将旧历史 + 初始上下文写入新文件 |

### 5.6 关键实现差异

#### Resume 的特点
- **只读旧文件**：以追加模式打开原 rollout 文件，不修改已有内容
- **延迟初始化**：`initial_context_seeded = false`，等到用户发送第一条新消息时才写入 initial_context
- **UI 展示历史**：`SessionConfigured` 事件包含 `initial_messages`，UI 可以显示对话历史

#### Fork 的特点
- **创建新文件**：生成新 thread_id 和新 rollout 文件路径
- **立即初始化**：`initial_context_seeded = true`，立即写入 initial_context（因为是新 session，需要完整的起始状态）
- **拷贝旧历史**：将截取后的旧历史逐条写入新文件（`persist_rollout_items` 循环）
- **独立 session**：新 session 与原 session 完全独立，除了 `forked_from_id` 引用

---

## 六、存储与持久化

### 6.1 Rollout 文件格式 (JSONL)

**路径**: `~/.codex/sessions/YYYY/MM/DD/rollout-<timestamp>-<uuid>.jsonl`

```jsonl
// 第1行: SessionMeta (始终第一行)
{"timestamp":"2026-02-07T17:24:21.123Z","type":"session_meta","payload":{"id":"<uuid>","forked_from_id":null,"timestamp":"...","cwd":"/path","originator":"...","cli_version":"0.1.0","source":"cli","model_provider":"anthropic","base_instructions":{"text":"..."},"dynamic_tools":null,"git":{"commit_hash":"abc123","branch":"main","repository_url":"..."}}}

// ResponseItem 行
{"timestamp":"...","type":"response_item","payload":{"type":"message","role":"user","content":[{"type":"input_text","text":"hello"}]}}
{"timestamp":"...","type":"response_item","payload":{"type":"message","role":"assistant","content":[{"type":"output_text","text":"Hi!"}]}}

// EventMsg 行 (仅持久化的)
{"timestamp":"...","type":"event_msg","payload":{"type":"user_message","message":"hello"}}
{"timestamp":"...","type":"event_msg","payload":{"type":"agent_message","message":"Hi!"}}
{"timestamp":"...","type":"event_msg","payload":{"type":"token_count","info":{...}}}

// Compacted 行 (上下文压缩后)
{"timestamp":"...","type":"compacted","payload":{"message":"<summary>","replacement_history":[...]}}

// TurnContext 行
{"timestamp":"...","type":"turn_context","payload":{"model":"claude-sonnet-4-5-20250929","cwd":"/path",...}}
```

### 6.2 Session Index 文件 (JSONL)

**路径**: `~/.codex/session_index.jsonl`

```jsonl
{"id":"<uuid>","thread_name":"my-session","updated_at":"2024-01-01T00:00:00Z"}
```

- 追加写入，最新 entry 优先
- 查找时从文件尾部向前扫描（每次读取 8192 字节块）
- 仅在线程被命名/重命名时写入；未命名的环境可能没有该文件

### 6.3 全局消息历史 (JSONL)

**核心文件**: `codex-rs/core/src/message_history.rs`

**路径**: `~/.codex/history.jsonl`

```jsonl
{"session_id":"<uuid>","ts":1700000000,"text":"hello"}
```

**特性**:
- 使用 `O_APPEND` + advisory file locking 保证原子写入
- 权限: 0o600 (仅 owner 可读写)
- 超过 max_bytes 时按 80% 比例裁剪
- **用途**: 跨 session 的用户消息搜索/自动补全，**不参与 LLM 推理**

### 6.4 持久化过滤策略

#### ResponseItem 过滤 (policy.rs)

| 类型 | 是否持久化 |
|------|-----------|
| Message | Yes |
| Reasoning | Yes |
| LocalShellCall | Yes |
| FunctionCall / FunctionCallOutput | Yes |
| CustomToolCall / CustomToolCallOutput | Yes |
| WebSearchCall | Yes |
| GhostSnapshot | Yes |
| Compaction | Yes |
| Other | No |

#### EventMsg 过滤 (policy.rs)

| 类型 | 是否持久化 |
|------|-----------|
| UserMessage, AgentMessage, AgentReasoning, AgentReasoningRawContent | Yes |
| TokenCount, ContextCompacted | Yes |
| EnteredReviewMode, ExitedReviewMode | Yes |
| ThreadRolledBack, UndoCompleted, TurnAborted | Yes |
| ItemCompleted (仅 Plan 类型) | Yes |
| TurnStarted, TurnComplete | No |
| AgentMessageDelta, AgentReasoningDelta | No |
| RawResponseItem, SessionConfigured | No |
| McpToolCallBegin/End, ExecCommandBegin/End | No |
| 所有其他 Delta/Begin/End 事件 | No |

### 6.5 关键设计决策

| 方面 | 设计决策 |
|------|---------|
| **写入模型** | 通过 `mpsc channel` + 独立 `tokio::spawn` 的 `rollout_writer` task 异步写入，不阻塞主线程 |
| **过滤策略** | `is_persisted_response_item()` 双层过滤 -- `record_items` 入口过滤一次，`rollout_writer` 再过滤一次 |
| **恢复策略** | 仅重放 `ResponseItem` + `Compacted` + `ThreadRolledBack` 到内存 `ContextManager`，跳过 `SessionMeta`/`TurnContext`/大部分 `EventMsg`（`EventMsg` 主要用于 UI turns） |
| **Fork vs Resume** | Resume 复用原 rollout 文件 (append)，Fork 创建新文件并将截断后的 items 拷贝写入 |
| **延迟初始化** | Resume 时 `initial_context_seeded = false`，初始上下文延迟到第一个 turn 时才通过 `seed_initial_context_if_needed()` 写入 |
| **索引查找** | `session_index.jsonl` 追加写入，查找时从尾部逆向扫描 (每次读取 8192 字节块)，最新 entry 优先 |
| **SQLite 加速** | `state_db` 作为元数据缓存层，`list_threads` 优先查 SQLite，失败回退到扫描 rollout 文件 |

---

## 七、Memory 系统

Codex 有三套独立的 memory 机制：**短期记忆**（当前 session 内的上下文窗口）、**全局消息历史**（跨 session 的用户消息记录）和**长期记忆**（跨 session 的知识沉淀）。

### 7.1 短期记忆：ContextManager（会话内上下文）

**核心文件**: `codex-rs/core/src/context_manager/history.rs`

短期记忆即当前 session 的对话历史，由 `ContextManager` 管理，是 LLM 每次推理时实际发送的上下文。

```rust
pub(crate) struct ContextManager {
    items: Vec<ResponseItem>,          // 有序: oldest → newest
    token_info: Option<TokenUsageInfo>, // 累计 token 使用信息
}
```

**写入时的处理（`process_item`）**:
- `FunctionCallOutput` / `CustomToolCallOutput`: 按 `TruncationPolicy * 1.2` 截断（预留序列化开销）
- 其他类型: 直接 clone

**归一化（`normalize_history`）**: 调用 `for_prompt()` 时执行
1. `ensure_call_outputs_present`: 每个 FunctionCall/CustomToolCall 必须有对应 Output
2. `remove_orphan_outputs`: 移除没有对应 Call 的 Output

**Token 估算逻辑**:
- 普通 item: `serde_json::to_string` → `approx_token_count`（字节/4 的估算）
- Reasoning（加密内容）: Base64 解码长度估算 `(encoded_len * 3/4 - 650)`
- GhostSnapshot: 0 tokens（不计入上下文）

### 7.2 全局消息历史：history.jsonl

见 [6.3 全局消息历史](#63-全局消息历史-jsonl)

### 7.3 长期记忆：ThreadMemory（跨 Session 知识）

**核心文件**:
- `codex-rs/state/src/model/thread_memory.rs` — 数据模型
- `codex-rs/state/src/runtime.rs` — SQLite CRUD
- `codex-rs/core/src/memory_trace.rs` — 从 trace 文件构建记忆
- `codex-rs/codex-api/src/endpoint/memories.rs` — API 客户端
- `codex-rs/core/src/state_db.rs` — 封装层

长期记忆通过 **Memory Trace** 机制实现：将 session 历史（trace 文件）发送到远程 API 生成摘要，然后持久化到 SQLite。

#### 数据模型

```rust
// codex-rs/state/src/model/thread_memory.rs
pub struct ThreadMemory {
    pub thread_id: ThreadId,
    pub trace_summary: String,   // trace 本身的结构化摘要
    pub memory_summary: String,  // 提取的可复用知识/经验
    pub updated_at: DateTime<Utc>,
}
```

#### 构建流程

```
build_memories_from_trace_files(client, trace_paths, model_info, effort, otel)
  │                                               // memory_trace.rs:36
  │  // 1. 准备 trace 数据
  ├─ for path in trace_paths:
  │    └─ prepare_trace(index, path)
  │         ├─ load_trace_text(path)              // 支持 UTF-8 BOM 解码
  │         ├─ load_trace_items(path, text)       // JSON 数组 或 JSONL 格式
  │         │    └─ normalize_trace_items(items)  // 只保留允许的类型
  │         │         └─ is_allowed_trace_item:
  │         │              ├─ message (role: assistant/system/developer/user) ✓
  │         │              ├─ message (role: tool) ✗
  │         │              └─ 其他类型 ✓
  │         └─ build_trace_id(index, path)        // "trace_{index}_{file_stem}"
  │
  │  // 2. 调用远程 API 生成摘要
  ├─ client.summarize_memory_traces(traces, model_info, effort, otel)
  │    └─ MemoriesClient::trace_summarize_input(input, headers)
  │         └─ POST /v1/memories/trace_summarize
  │              body: { model, traces: [{id, metadata, items}], reasoning? }
  │              response: { output: [{trace_summary, memory_summary}] }
  │
  │  // 3. 组装结果
  └─ zip(prepared, output) → Vec<BuiltTraceMemory>
       BuiltTraceMemory { trace_id, source_path, trace_summary, memory_summary }
```

**API 请求数据结构**:

```rust
// codex-rs/codex-api/src/common.rs
pub struct MemoryTraceSummarizeInput {
    pub model: String,
    pub traces: Vec<MemoryTrace>,
    pub reasoning: Option<Reasoning>,  // 可选的推理配置
}

pub struct MemoryTrace {
    pub id: String,                    // "trace_1_filename"
    pub metadata: MemoryTraceMetadata, // source_path
    pub items: Vec<Value>,             // 归一化后的 trace items
}

pub struct MemoryTraceSummaryOutput {
    pub trace_summary: String,         // 这个 trace 做了什么
    pub memory_summary: String,        // 从中提取的可复用经验
}
```

#### 持久化层（SQLite）

```rust
// codex-rs/state/src/runtime.rs
impl StateRuntime {
    // 获取单个线程的记忆
    pub async fn get_thread_memory(thread_id) -> Option<ThreadMemory>

    // 插入或更新记忆（总是更新 updated_at）
    pub async fn upsert_thread_memory(thread_id, trace_summary, memory_summary) -> ThreadMemory

    // 按工作目录查询最近 N 条记忆（精确路径匹配，不做前缀匹配）
    pub async fn get_last_n_thread_memories_for_cwd(cwd, n) -> Vec<ThreadMemory>
}
```

**注意**: SQLite 中的 `thread_memory` 表与 `thread_metadata` 表通过 `thread_id` 关联。`upsert_thread_memory` 会校验 thread 存在性，不存在时返回 "thread not found" 错误。

#### 当前集成状态

目前 Memory Trace 系统的核心函数（`build_memories_from_trace_files`、`upsert_thread_memory`、`get_last_n_thread_memories_for_cwd`）已作为 public API 从 `codex-core` 导出，但**尚未从主 session 流程（codex.rs 的 submission_loop）中自动调用**。这意味着：
- 记忆的构建和持久化需要外部调用者（如 app-server 或 CLI 层）显式触发
- 当前是基础设施就绪、等待上层集成的状态

### 7.4 Memory 架构总览

```
┌────────────────────────────────────────────────────────────────────┐
│                        Memory 分层架构                              │
├─────────────────┬──────────────────┬───────────────────────────────┤
│  短期记忆        │  全局消息历史      │  长期记忆                       │
│  (Session 内)   │  (跨 Session)    │  (跨 Session 知识)              │
├─────────────────┼──────────────────┼───────────────────────────────┤
│  ContextManager │  history.jsonl   │  ThreadMemory (SQLite)         │
│  内存 Vec       │  JSONL 追加文件   │  trace_summary + memory_summary│
├─────────────────┼──────────────────┼───────────────────────────────┤
│  参与 LLM 推理   │  不参与推理       │  可注入推理上下文                 │
│  随 session 结束 │  按 max_bytes    │  持久化到 SQLite                │
│  而丢弃(除非持久化│  自动裁剪         │  按 cwd 精确匹配查询             │
│  到 rollout)    │                  │                                │
├─────────────────┼──────────────────┼───────────────────────────────┤
│  压缩机制：      │  裁剪机制：       │  构建机制：                      │
│  Compaction     │  enforce_limit   │  Memory Trace Summarize API    │
│  (见第八节)      │  (80% soft cap)  │  POST /v1/memories/trace_sum.  │
└─────────────────┴──────────────────┴───────────────────────────────┘
```

### 7.5 长期记忆 vs Rollout 的本质区别

#### 核心概念

**ThreadMemory 包含两个摘要**:
```rust
pub struct ThreadMemory {
    pub thread_id: ThreadId,
    pub trace_summary: String,      // session 做了什么（结构化摘要）
    pub memory_summary: String,     // 提取的可复用知识/经验
    pub updated_at: DateTime<Utc>,
}
```

- **trace_summary**: "这个 session 的任务是什么，进行了哪些步骤，结果如何"
- **memory_summary**: "从这个 session 中学到了什么可以在未来复用的知识、技巧、陷阱"

#### 对比表格

| 维度 | Rollout（短期记忆） | ThreadMemory（长期记忆） |
|------|-------------------|------------------------|
| **存储内容** | 原始对话历史（ResponseItem、FunctionCall、Output） | LLM 提炼的**知识摘要** |
| **存储位置** | `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` | SQLite (`state_2.sqlite`) |
| **生命周期** | 单个 session，session 结束后成为**历史档案** | 跨 session 持久化，可在**新 session 中复用** |
| **查询方式** | 按 thread_id 精确查找 | 按 **cwd（工作目录）** 查询相关记忆 |
| **使用场景** | 恢复当前 session、/undo、压缩 | **注入到新 session 的初始上下文** |
| **信息密度** | 低（逐字记录，可能几千行） | 高（压缩提炼，几百字） |
| **语义提取** | 无（原始数据） | 有（LLM 理解后的知识提取） |

#### 具体例子

假设在项目 `/home/user/myapp` 中解决了 "Next.js 部署时的 `EADDRINUSE` 端口冲突问题"：

**Rollout 记录的内容**（原始历史，几十条记录）:
```jsonl
{"type":"response_item","payload":{"role":"user","content":"部署 Next.js 时报错 EADDRINUSE"}}
{"type":"response_item","payload":{"role":"assistant","content":"让我检查端口占用..."}}
{"type":"response_item","payload":{"type":"function_call","name":"bash","args":"lsof -i :3000"}}
{"type":"response_item","payload":{"type":"function_call_output","content":"node 12345 user..."}}
// ... 继续几十条记录
```

**ThreadMemory 记录的内容**（知识摘要，压缩精炼）:

**trace_summary**:
```
用户遇到 Next.js 部署时的 EADDRINUSE 错误。通过 lsof -i :3000
定位到残留的 node 进程 (PID 12345)，使用 kill -9 终止后成功部署。
还修改了 package.json 的 dev 脚本添加 --port 3001 作为备用端口。
```

**memory_summary**:
```
[项目配置] 该项目使用 Next.js 14，默认端口 3000
[常见问题] EADDRINUSE 通常由开发服务器未正常退出导致
[解决方案] 使用 lsof -i :<port> 查找占用进程，kill -9 <PID> 终止
[最佳实践] 在 package.json 添加 "predev": "lsof -ti :3000 | xargs kill -9 2>/dev/null || true"
[环境特征] macOS 系统，使用 pnpm 作为包管理器
```

#### 长期记忆的核心价值：跨 Session 知识注入

**理想的使用场景**（当前未实现）:

当在同一工作目录创建**新 session** 时，应该自动注入历史经验：

```rust
// 应该在 build_initial_context 中查询历史记忆
pub(crate) async fn build_initial_context(
    &self,
    turn_context: &TurnContext,
) -> Vec<ResponseItem> {
    let mut items = Vec::new();

    // 现有的逻辑...
    items.push(DeveloperInstructions::from_policy(...).into());

    // ❌ 当前缺失：查询和注入长期记忆
    if let Some(state_db) = &self.services.state_db {
        let memories = state_db::get_last_n_thread_memories_for_cwd(
            &turn_context.cwd,
            3  // 获取最近 3 条相关记忆
        ).await;

        for memory in memories {
            items.push(DeveloperInstructions::new(format!(
                "## 项目历史经验\n{}\n\n## 已知最佳实践\n{}",
                memory.trace_summary,
                memory.memory_summary
            )).into());
        }
    }

    // 其余逻辑...
    items.push(EnvironmentContext::new(...).into());
    items
}
```

这样 LLM 在新对话开始时就能：
- ✅ 知道这个项目之前遇到过什么问题
- ✅ 了解哪些解决方案有效
- ✅ 记住项目的特殊配置和环境
- ✅ 避免重复犯错

#### 当前实现状态

**文件**: `codex-rs/core/src/codex.rs:2043-2104` (`build_initial_context`)

当前的 `build_initial_context` 只注入：
- ✅ DeveloperInstructions（权限策略）
- ✅ UserInstructions（用户指令）
- ✅ EnvironmentContext（环境变量、路径等）
- ✅ CollaborationMode（协作模式）
- ✅ Personality（个性化设置）

**❌ 缺少**: 查询和注入 `ThreadMemory`

#### 完整生命周期（理想状态 vs 当前状态）

| 阶段 | 理想状态 | 当前状态 |
|------|---------|---------|
| **1. Session 执行** | ✅ 记录到 Rollout | ✅ 已实现 |
| **2. Session 结束** | 🔄 自动调用 Memory Trace API | ❌ 未自动化 |
| **3. 生成摘要** | 🔄 LLM 生成 trace_summary + memory_summary | ❌ 需手动触发 |
| **4. 存储到 SQLite** | 🔄 调用 upsert_thread_memory | ❌ 未集成 |
| **5. 新 Session 创建** | ✅ build_initial_context | ✅ 已实现 |
| **6. 查询历史记忆** | 🔄 get_last_n_thread_memories_for_cwd | ❌ 未调用 |
| **7. 注入到上下文** | 🔄 添加到 DeveloperInstructions | ❌ 未实现 |

**图例**: ✅ 已实现 | 🔄 基础设施就绪但未集成 | ❌ 未实现

#### 系统架构缺口

```
┌─────────────────────────────────────────────────────────────┐
│                    当前实现边界                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Session → Rollout → 文件系统                          │  │
│  │  ✅ 完整实现                                            │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Rollout → Memory Trace API → ThreadMemory → SQLite   │  │
│  │  ❌ 未自动调用（手动触发可用）                            │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  SQLite → build_initial_context → 新 Session          │  │
│  │  ❌ 未实现查询和注入                                     │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

#### 关键 API 就绪情况

| API | 状态 | 说明 |
|-----|------|------|
| `build_memories_from_trace_files` | ✅ 可用 | 从 Rollout 生成记忆摘要 |
| `upsert_thread_memory` | ✅ 可用 | 存储到 SQLite |
| `get_last_n_thread_memories_for_cwd` | ✅ 可用 | 按工作目录查询记忆 |
| 自动触发机制 | ❌ 未集成 | Session 结束后不会自动生成记忆 |
| 自动注入机制 | ❌ 未集成 | 新 Session 不会自动注入记忆 |

#### 总结

**长期记忆的本质** = LLM 对 Rollout 的**语义理解和知识提炼**，并在**跨 session** 时按**工作目录**注入，让 AI 拥有"项目记忆"。

**当前 Codex 状态**: 有眼睛（能记录 Rollout）、有大脑（Memory Trace API）、有仓库（SQLite），但**眼睛和大脑没有连接**（未自动调用），也**没有嘴巴说出来**（build_initial_context 不注入）。

这是一个典型的"基础设施就绪，等待上层集成"的状态。即使启用了 SQLite 功能（`Feature::Sqlite`），长期记忆也不会自动工作，需要手动调用相关 API。

---

## 八、Session 压缩机制

### 8.1 触发机制

Codex 支持两种压缩触发方式：**自动压缩**和**手动压缩**。

#### 自动压缩（Auto-Compact）

**触发位置**: `codex-rs/core/src/codex.rs:3552-3561`

```rust
// 在每个 turn 开始时和每次 sampling 完成后检查
let auto_compact_limit = model_info.auto_compact_token_limit().unwrap_or(i64::MAX);
let total_usage_tokens = sess.get_total_token_usage().await;

if total_usage_tokens >= auto_compact_limit {
    run_auto_compact(&sess, &turn_context).await;
}
```

**token 阈值计算** (`codex-rs/protocol/src/openai_models.rs:255`):
```rust
pub fn auto_compact_token_limit(&self) -> Option<i64> {
    self.auto_compact_token_limit.or_else(|| {
        // 默认: context_window 的 90%
        self.context_window.map(|cw| (cw * 9) / 10)
    })
}
```

**触发时机**（两个检查点）:
1. **Turn 开始时**: `handle_user_input_turn` 在发送 `TurnStarted` 事件后立即检查
2. **Sampling 循环中**: 每次 sampling response 完成后，若 `token_limit_reached && needs_follow_up`，执行压缩后 continue 继续处理

#### 手动压缩（用户触发的 /compact）

**触发位置**: `codex-rs/core/src/tasks/compact.rs:41`

用户显式发送 compact 命令时，通过 task 系统调用:
```rust
crate::compact::run_compact_task(session, ctx, input).await
```

区别在于手动压缩会额外发送 `TurnStarted` 事件。

### 8.2 压缩策略选择

```rust
// codex-rs/core/src/codex.rs:3794
async fn run_auto_compact(sess, turn_context) {
    if should_use_remote_compact_task(sess, &turn_context.provider) {
        run_inline_remote_auto_compact_task(sess, turn_context).await;
    } else {
        run_inline_auto_compact_task(sess, turn_context).await;
    }
}

// codex-rs/core/src/compact.rs:38
fn should_use_remote_compact_task(session, provider) -> bool {
    provider.is_openai() && session.enabled(Feature::RemoteCompaction)
}
```

| 条件 | 使用的压缩方式 |
|------|--------------|
| OpenAI 模型 + Feature::RemoteCompaction 启用 | Remote Compaction |
| 其他所有情况 | Inline (Local) Compaction |

### 8.3 Inline Compaction（本地压缩）

**核心文件**: `codex-rs/core/src/compact.rs`

这是默认的压缩方式，通过将对话历史发送给 LLM 生成摘要来实现。

#### 压缩 Prompt

```markdown
# templates/compact/prompt.md (SUMMARIZATION_PROMPT)
You are performing a CONTEXT CHECKPOINT COMPACTION. Create a handoff summary
for another LLM that will resume the task.

Include:
- Current progress and key decisions made
- Important context, constraints, or user preferences
- What remains to be done (clear next steps)
- Any critical data, examples, or references needed to continue

Be concise, structured, and focused on helping the next LLM seamlessly continue the work.
```

#### 摘要前缀

```markdown
# templates/compact/summary_prefix.md (SUMMARY_PREFIX)
Another language model started to solve this problem and produced a summary of
its thinking process. You also have access to the state of the tools that were
used by that language model. Use this to build on the work that has already been
done and avoid duplicating work. Here is the summary produced by the other
language model, use the information in this summary to assist with your own analysis:
```

#### 完整流程

```
run_compact_task_inner(sess, turn_context, input)      // compact.rs:72
  │
  │  // 1. 发出压缩开始信号
  ├─ emit_turn_item_started(ContextCompaction)
  │
  │  // 2. 准备输入: 克隆当前历史 + 注入压缩 prompt 作为用户消息
  ├─ history = sess.clone_history()
  ├─ history.record_items([compact_prompt_as_user_input])
  │
  │  // 3. 持久化 TurnContext（记录这是一次压缩 turn）
  ├─ persist_rollout_items([TurnContext])
  │
  │  // 4. 重试循环: 将历史发送给 LLM 生成摘要
  ├─ loop {
  │    prompt = Prompt { input: history.for_prompt(), ... }
  │    match drain_to_completed(sess, turn_context, prompt):
  │      ├─ Ok(()) → break  // 成功获得摘要
  │      ├─ Err(ContextWindowExceeded) →
  │      │    if turn_input_len > 1:
  │      │      history.remove_first_item()  // 裁剪最旧项
  │      │      truncated_count += 1
  │      │      continue
  │      │    else: 报错返回
  │      ├─ Err(Interrupted) → return
  │      └─ Err(other) → 重试 (max_retries) 或报错
  │  }
  │
  │  // 5. 从 LLM 响应中提取摘要文本
  ├─ summary_suffix = get_last_assistant_message_from_turn(history)
  ├─ summary_text = "{SUMMARY_PREFIX}\n{summary_suffix}"
  │
  │  // 6. 收集用户消息（用于保留在压缩后的历史中）
  ├─ user_messages = collect_user_messages(history)
  │    └─ 过滤: 跳过 summary 消息、session prefix、非 user role
  │       保留: 真正的用户输入 + turn_aborted 标记
  │
  │  // 7. 构建压缩后的新历史
  ├─ new_history = build_compacted_history(initial_context, user_messages, summary_text)
  │    │  // initial_context = DeveloperInstructions + UserInstructions + EnvironmentContext
  │    │
  │    └─ build_compacted_history_with_limit(history, user_messages, summary, 20_000)
  │         │  // 从最近的用户消息向前选择, 总共不超过 20K tokens
  │         ├─ for message in user_messages.iter().rev():
  │         │    if tokens <= remaining: selected.push(message)
  │         │    else: selected.push(truncate_text(message, remaining)); break
  │         ├─ selected.reverse()
  │         │
  │         │  // 将选中的用户消息追加到 initial_context
  │         ├─ for msg in selected: history.push(user_message(msg))
  │         │
  │         │  // 追加摘要作为最后一条用户消息
  │         └─ history.push(user_message(summary_text))
  │
  │  // 8. 保留 GhostSnapshot（用于 /undo 功能）
  ├─ ghost_snapshots = history.filter(GhostSnapshot)
  ├─ new_history.extend(ghost_snapshots)
  │
  │  // 9. 替换内存历史 + 重算 token
  ├─ sess.replace_history(new_history)
  ├─ sess.recompute_token_usage()
  │
  │  // 10. 持久化压缩记录到 rollout
  ├─ persist_rollout_items([Compacted { message: summary_text, replacement_history: None }])
  │    // 注意: inline compaction 不存 replacement_history（因为可以从 summary 重建）
  │
  │  // 11. 发出完成信号 + 警告
  ├─ emit_turn_item_completed(ContextCompaction)
  └─ send_event(Warning: "Long threads and multiple compactions can cause less accuracy...")
```

**压缩后的上下文结构**:
```
[DeveloperInstructions]      ← initial_context
[UserInstructions]           ← initial_context
[EnvironmentContext]         ← initial_context
[User Message N-k]           ← 从最近 k 条选取, 总 ≤ 20K tokens
[User Message N-k+1]
...
[User Message N]
[SUMMARY_PREFIX + LLM摘要]   ← 压缩摘要
[GhostSnapshot ...]          ← 如果有
```

### 8.4 Remote Compaction（远程压缩）

**核心文件**: `codex-rs/core/src/compact_remote.rs`

远程压缩使用 Compact 端点（`responses/compact`），由服务端执行压缩。

#### 完整流程

```
run_remote_compact_task_inner_impl(sess, turn_context)  // compact_remote.rs:45
  │
  │  // 1. 发出压缩开始信号
  ├─ emit_turn_item_started(ContextCompaction)
  │
  │  // 2. 裁剪历史以适应上下文窗口
  ├─ history = sess.clone_history()
  ├─ trim_function_call_history_to_fit_context_window(&mut history, turn_context, base_instructions)
  │    │  // 从历史末尾移除 codex 生成的项（FunctionCallOutput / CustomToolCallOutput / developer message）
  │    │  // 直到 estimated_token_count <= context_window
  │    └─ while estimate > context_window && last is codex_generated:
  │         history.remove_last_item()
  │
  │  // 3. 保留 GhostSnapshot
  ├─ ghost_snapshots = history.filter(GhostSnapshot)
  │
  │  // 4. 调用远程 API
  ├─ new_history = model_client.compact_conversation_history(prompt, model_info, otel)
  │    └─ POST responses/compact
  │         input: 完整对话历史 + base_instructions
  │         output: 压缩后的 Vec<ResponseItem>
  │
  │  // 5. 恢复 GhostSnapshot + 替换历史
  ├─ new_history.extend(ghost_snapshots)
  ├─ sess.replace_history(new_history.clone())
  ├─ sess.recompute_token_usage()
  │
  │  // 6. 持久化（包含完整的 replacement_history）
  ├─ persist_rollout_items([Compacted {
  │    message: "",  // 远程压缩不保存本地摘要文本
  │    replacement_history: Some(new_history)  // 直接保存替换后的完整历史
  │  }])
  │
  └─ emit_turn_item_completed(ContextCompaction)
```

### 8.5 Inline vs Remote 压缩对比

| 方面 | Inline Compaction | Remote Compaction |
|------|------------------|------------------|
| **适用场景** | 非 OpenAI 模型（默认） | OpenAI 模型 + Feature::RemoteCompaction |
| **压缩执行方** | 本地 LLM 调用 | 远程 API (`responses/compact`) |
| **Prompt** | 使用 `SUMMARIZATION_PROMPT` 模板 | 由远程服务处理 |
| **保留的用户消息** | 最近 ≤ 20K tokens | 由远程服务决定 |
| **Rollout 持久化** | `Compacted { message: summary, replacement_history: None }` | `Compacted { message: "", replacement_history: Some(items) }` |
| **恢复时重建** | 需要调用 `build_compacted_history()` 重建 | 直接使用 `replacement_history` |
| **上下文溢出处理** | `remove_first_item()` 逐步裁剪 + 重试 | 预先裁剪末尾 codex 生成项 |
| **GhostSnapshot** | 压缩后追加 | 压缩后追加 |

### 8.6 压缩在恢复时的重放

**位置**: `codex-rs/core/src/codex.rs:1928` (`reconstruct_history_from_rollout`)

```rust
// 恢复时遇到 Compacted 项的处理:
RolloutItem::Compacted(compacted) => {
    if let Some(replacement_history) = compacted.replacement_history {
        // Remote compaction: 直接替换
        history.replace(replacement_history);
    } else {
        // Inline compaction: 需要重建
        compact::build_compacted_history(initial_context, user_messages, &compacted.message);
    }
}
```

### 8.7 关键常量

| 常量 | 值 | 位置 |
|------|---|------|
| `COMPACT_USER_MESSAGE_MAX_TOKENS` | 20,000 | `compact.rs:36` |
| `auto_compact_token_limit` 默认 | `context_window * 90%` | `openai_models.rs:256` |
| `effective_context_window_percent` 默认 | 95% | `openai_models.rs:247` |

---

## 附录：关键文件索引

| 组件 | 文件路径 |
|------|---------|
| ThreadManager | `codex-rs/core/src/thread_manager.rs` |
| CodexThread | `codex-rs/core/src/codex_thread.rs` |
| Codex / Session | `codex-rs/core/src/codex.rs` |
| SessionServices | `codex-rs/core/src/state/service.rs` |
| ContextManager | `codex-rs/core/src/context_manager/history.rs` |
| RolloutRecorder | `codex-rs/core/src/rollout/recorder.rs` |
| Inline Compaction | `codex-rs/core/src/compact.rs` |
| Remote Compaction | `codex-rs/core/src/compact_remote.rs` |
| Memory Trace | `codex-rs/core/src/memory_trace.rs` |
| ThreadMemory 模型 | `codex-rs/state/src/model/thread_memory.rs` |
| SQLite Runtime | `codex-rs/state/src/runtime.rs` |
| Global History | `codex-rs/core/src/message_history.rs` |
| Memories API Client | `codex-rs/codex-api/src/endpoint/memories.rs` |
| Protocol Types | `codex-rs/protocol/src/protocol.rs` |
| OpenAI Models | `codex-rs/protocol/src/openai_models.rs` |
