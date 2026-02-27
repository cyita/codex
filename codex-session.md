# Codex Session 管理完整分析

## 架构概览

Codex 使用**混合持久化模型**管理 session，核心概念是 **Thread**（线程/会话）。

### 1. 核心标识: ThreadId

- 文件: `codex-rs/protocol/src/thread_id.rs`
- 使用 **UUIDv7**（基于时间排序），每个 session 对应一个唯一的 `ThreadId`
- 持久化 session：一个 session = 一个 thread = 一个 rollout 文件（`ephemeral` 会话不落盘）

### 2. Session 元数据

  文件：codex-rs/protocol/src/protocol.rs

  SessionMeta 记录 session 创建时的关键信息：
  - id / forked_from_id（支持 session 分叉）
  - timestamp（创建时间）
  - cwd（工作目录）
  - originator / cli_version（来源客户端信息）
  - source（来源：Cli / VSCode / Mcp / SubAgent 等）
  - model_provider、base_instructions、dynamic_tools

#### Session 来源

```rust
// codex-rs/protocol/src/protocol.rs
pub enum SessionSource {
    Cli,                          // CLI 命令行调用
    VSCode,                       // VSCode 扩展
    Exec,                         // Exec 层
    Mcp,                          // Model Context Protocol
    SubAgent(SubAgentSource),     // 子代理 (Review/Compact/ThreadSpawn)
    Unknown,                      // 回退
}
```

### 3. 持久化层

#### 相关数据结构

  - Rollout JSONL：RolloutLine（timestamp + RolloutItem）
  - SQLite 线程元数据：ThreadMetadata (thread_metadata.rs), 用于快速查询

#### Rollout 文件

  文件：codex-rs/core/src/rollout/recorder.rs

  ~/.codex/sessions/
  ├── 2026/02/
    ├── rollout-2026-02-07T17-24-21-<thread-id>.jsonl   # 每个 session 一个文件
 
  采用 JSONL 追加写入 格式，每行是一个 RolloutLine（timestamp + RolloutItem），type 有：
  - session_meta — 会话元信息
  - response_item — 对话消息（user/assistant）
  - event_msg — 事件记录（token 统计、上下文压缩、回滚等）
  - compacted - 表示上下文被压缩了，包括压缩后的摘要文本和被替换掉的历史项
  - turn_context - 请求的上下文快照，工作目录、审批策略、沙箱策略、模型名、协作模式、推理配置、推理摘要配置、用户指令、开发者指令、截断策略、最终输出 schema

  持久化策略定义在 codex-rs/core/src/rollout/policy.rs中`should_persist_event_msg/should_persist_response_item`，并非所有事件都持久化——TurnStarted、TurnComplete 等临时事件不写入。

### 4. 内存状态管理

  文件：codex-rs/core/src/state/session.rs

  pub struct SessionState {
      pub session_configuration: SessionConfiguration,
      pub history: ContextManager,       // 内存中的对话上下文
      pub latest_rate_limits: Option<RateLimitSnapshot>,
      // ...
  }

  ContextManager（codex-rs/core/src/context_manager/history.rs）维护有序的 ResponseItem 列表，是 LLM 调用时的实际上下文窗口。

### 5. 协议/展示层投影
  SessionConfiguredEvent、ConversationSummary、InitialHistory/ResumedHistory 这类对外或恢复用结构，通常由前两类推导出来。


### 6. 线程管理器

  文件：codex-rs/core/src/thread_manager.rs

  ThreadManager 持有所有活跃线程的 HashMap<ThreadId, Arc<CodexThread>>，通过 RwLock 并发安全地管理多个 session。每个 CodexThread 封装了一个 Codex 实例和对应的 rollout 文件路径。

### 7. Session 恢复流程
文件：codex-rs/core/src/rollout/recorder.rs、codex-rs/app-server-protocol/src/protocol/thread_history.rs

  恢复流程：
  1. 通过 ID 或名称查找 session（session_index.jsonl）
  2. 加载 rollout 文件，解析所有 RolloutItem
  3. 提取 SessionMeta 恢复配置
  4. 重建 ContextManager（从 RolloutItem: ResponseItem/Compacted/ThreadRolledBack 重放）
  5. app-server 可选：从 EventMsg 生成 turns（`build_turns_from_event_msgs`），用于 UI 渲染

  支持两种初始化模式：
  - InitialHistory::Resumed — 恢复已有 session
  - InitialHistory::Forked — 从另一个 session 分叉

### 整体架构分层

```
┌─────────────────────────────────────────────────────────────────┐
│  前端 / UI 层                                                    │
│  (CLI / VSCode / App Server)                                     │
│  接收 Event, 发送 Op                                             │
└───────────────────────┬─────────────────────────────────────────┘
                        │ async_channel<Event> / async_channel<Submission>
┌───────────────────────▼─────────────────────────────────────────┐
│  ThreadManager                         // thread_manager.rs      │
│  ├─ threads: RwLock<HashMap<ThreadId, Arc<CodexThread>>>         │
│  ├─ auth_manager, models_manager, skills_manager                 │
│  └─ start_thread / resume_thread / fork_thread                   │
└───────────────────────┬─────────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────────┐
│  CodexThread                           // codex_thread.rs        │
│  ├─ codex: Codex                                                 │
│  └─ rollout_path: Option<PathBuf>                                │
└───────────────────────┬─────────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────────┐
│  Codex                                 // codex.rs               │
│  ├─ tx_sub / rx_event (双向通信通道)                              │
│  ├─ session: Arc<Session>                                        │
│  └─ submission_loop (tokio::spawn)                               │
│       └─ 处理 Op::UserInput/UserTurn/Interrupt/Shutdown...       │
└───────────────────────┬─────────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────────┐
│  Session                               // codex.rs               │
│  ├─ conversation_id: ThreadId                                    │
│  ├─ state: Mutex<SessionState>                                   │
│  │    ├─ session_configuration: SessionConfiguration             │
│  │    ├─ history: ContextManager       // 内存对话上下文          │
│  │    └─ initial_context_seeded, pending_resume_previous_model    │
│  └─ services: SessionServices                                    │
│       ├─ rollout: Mutex<Option<RolloutRecorder>>                 │
│       ├─ state_db: Option<StateDbHandle>                         │
│       ├─ model_client, auth_manager, exec_policy                 │
│       └─ mcp_connection_manager, otel_manager, ...               │
└───────────────────────┬─────────────────────────────────────────┘
                        │
       ┌────────────────┼────────────────┐
       ▼                ▼                ▼
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│ContextManager│  │RolloutRecorder│  │  StateDb    │
│(内存历史)    │  │(JSONL持久化) │  │ (SQLite)    │
│history.rs    │  │recorder.rs   │  │ state_db/   │
└─────────────┘  └─────────────┘  └─────────────┘
  items: Vec       rollout_writer    ThreadMetadata
  <ResponseItem>   (tokio::spawn)    缓存层
```

### 关键文件索引

| 文件 | 职责 |
|------|------|
| `protocol/src/thread_id.rs` | ThreadId 类型定义 (UUIDv7) |
| `protocol/src/protocol.rs` | SessionMeta, RolloutItem, InitialHistory, ResumedHistory |
| `core/src/codex.rs` | Codex/Session 核心逻辑, spawn/record/resume |
| `core/src/codex_thread.rs` | CodexThread 封装 |
| `core/src/thread_manager.rs` | ThreadManager 线程生命周期管理 |
| `core/src/state/session.rs` | SessionState 内存状态 |
| `core/src/context_manager/history.rs` | ContextManager 对话历史管理 |
| `core/src/rollout/recorder.rs` | RolloutRecorder JSONL 持久化 |
| `core/src/rollout/policy.rs` | 持久化过滤策略 |
| `core/src/rollout/session_index.rs` | Session 名称/ID 索引 |
| `core/src/message_history.rs` | 全局消息历史 (history.jsonl) |
| `state/src/model/thread_metadata.rs` | ThreadMetadata 元数据模型 |

### Session 完整生命周期

```
  创建 → 分配 ThreadId → 写入 SessionMeta → 初始化 RolloutRecorder
    ↓
  活跃 → 追加 ResponseItem/EventMsg → 维护 ContextManager → 更新索引
    ↓
  挂起 → flush 缓冲写入 → 关闭 recorder
    ↓
  归档 → 移至 archived_sessions/ → 标记 archived_at 时间戳
```
关键设计特点

  - 追加写入日志：rollout/index/history 全部使用 JSONL 追加模式，保证写入可靠性
  - 按需加载：线程按需解析，未访问的 rollout 文件不占用内存
  - SQLite 回退：元数据优先从数据库读取，不可用时回退到扫描文件
  - 分叉支持：session 可以从任意节点分叉，支持探索式工作流

### 存储目录结构

```
~/.codex/
├── sessions/
│   └── YYYY/MM/DD/
│       ├── rollout-2025-05-07T17-24-21-<uuid>.jsonl
│       └── rollout-2025-05-07T18-30-45-<uuid>.jsonl
├── archived_sessions/
│   └── [归档的 rollout 文件]
├── session_index.jsonl          # 线程名称/ID 映射索引
├── history.jsonl                # 全局追加消息历史
└── [SQLite 数据库文件]           # ThreadMetadata 缓存
```

---

## 一、Session 存储调用链

### 1. 创建新 Session 的调用链

```
ThreadManager::start_thread(config)
  └─ ThreadManagerState::spawn_thread(config, InitialHistory::New, ...)
       └─ Codex::spawn(config, ..., InitialHistory::New, ...)     // codex.rs:252
            │
            │  // 1. 构建 SessionConfiguration
            │  // 2. 创建 Session
            │
            ├─ Session::new(session_configuration, initial_history, ...)  // codex.rs:817
            │    │
            │    │  // 确定 conversation_id 和 rollout 参数
            │    ├─ match initial_history:
            │    │    New => (ThreadId::default(), RolloutRecorderParams::new(...))
            │    │
            │    │  // 并行初始化
            │    ├─ tokio::join!(
            │    │      RolloutRecorder::new(config, params, state_db, ...)  // recorder.rs:259
            │    │        ├─ create_log_file(config, conversation_id)  // recorder.rs:498
            │    │        │    └─ 创建 ~/.codex/sessions/YYYY/MM/DD/rollout-<timestamp>-<uuid>.jsonl
            │    │        └─ tokio::spawn(rollout_writer(...))  // recorder.rs:330
            │    │             └─ 写入 SessionMetaLine 作为文件第一行
            │    │                 含: SessionMeta + GitInfo
            │    │      history_metadata(config),       // 获取全局 history 元数据
            │    │      auth_and_mcp_fut,               // 认证 + MCP 服务器
            │    │  )
            │    │
            │    │  // 发送 SessionConfigured 事件
            │    ├─ send_event_raw(SessionConfigured { initial_messages: None, ... })
            │    │
            │    │  // 记录初始历史
            │    └─ record_initial_history(InitialHistory::New)  // codex.rs:1160
            │         ├─ build_initial_context(turn_context)  // codex.rs:2043
            │         │    └─ 构建: DeveloperInstructions + UserInstructions + EnvironmentContext
            │         ├─ record_conversation_items(turn_context, items)  // codex.rs:1918
            │         │    ├─ record_into_history(items)   // 写入内存 ContextManager
            │         │    ├─ persist_rollout_response_items(items)  // 写入 rollout 文件
            │         │    │    └─ persist_rollout_items(rollout_items)  // codex.rs:2106
            │         │    │         └─ RolloutRecorder::record_items(items)  // recorder.rs:356
            │         │    │              └─ tx.send(RolloutCmd::AddItems(filtered))
            │         │    │                   └─ rollout_writer 接收 → JsonlWriter::write_rollout_item()
            │         │    └─ send_raw_response_items()    // 发送事件到 UI
            │         └─ flush_rollout()
            │
            └─ ThreadManagerState::finalize_thread_spawn(codex, thread_id)  // thread_manager.rs:455
                 ├─ 接收 SessionConfigured 事件验证
                 ├─ CodexThread::new(codex, rollout_path)
                 └─ threads.insert(thread_id, thread)  // 注册到 HashMap
```

### 2. 活跃 Session 中每次事件的存储路径

```
用户发送消息
  └─ submission_loop 接收 Op::UserInput / Op::UserTurn  // codex.rs:2561
       └─ handlers::user_input_or_turn(sess, sub_id, op, ...)
            └─ 处理模型响应流 → 对每个输出项:

  ┌──────────────────────────────────────────────────────────┐
  │  路径A: ResponseItem (消息/工具调用等)                    │
  │  handle_output_item_done(...)                             │
  │    └─ record_conversation_items(turn_context, items)      │
  │         ├─ record_into_history(items)                     │
  │         │    └─ state.history.record_items(items, policy)  │
  │         │         // 写入 ContextManager.items: Vec<ResponseItem>
  │         ├─ persist_rollout_response_items(items)           │
  │         │    └─ RolloutRecorder::record_items(items)       │
  │         │         // is_persisted_response_item 过滤        │
  │         │         // → mpsc channel → rollout_writer task   │
  │         │         //   → JsonlWriter 追加 JSONL            │
  │         │         //   → state_db::apply_rollout_items()   │
  │         └─ send_raw_response_items()                       │
  └──────────────────────────────────────────────────────────┘

  ┌──────────────────────────────────────────────────────────┐
  │  路径B: EventMsg (事件消息)                              │
  │  send_event(turn_context, EventMsg::*)                   │
  │    └─ send_event_raw(Event { id, msg })  // codex.rs:1594 │
  │         ├─ agent_status.send_replace(status)              │
  │         ├─ persist_rollout_items([EventMsg(msg)])          │
  │         │    └─ RolloutRecorder::record_items(items)       │
  │         │         // should_persist_event_msg 过滤:        │
  │         │         //   ✓ UserMessage, AgentMessage,        │
  │         │         //     TokenCount, ContextCompacted,     │
  │         │         //     ThreadRolledBack, TurnAborted...  │
  │         │         //   ✗ TurnStarted, TurnComplete,        │
  │         │         //     AgentMessageDelta, RawResponse... │
  │         └─ tx_event.send(event)  // 发送给前端             │
  └──────────────────────────────────────────────────────────┘
```

### 3. Rollout Writer 异步写入管道

```
RolloutRecorder::record_items(items)  // recorder.rs:356
  │  // 第一步: 过滤
  ├─ is_persisted_response_item(item)  // policy.rs:7
  │    ├─ ResponseItem → should_persist_response_item()
  │    │    ✓ Message, Reasoning, LocalShellCall, FunctionCall,
  │    │      FunctionCallOutput, CustomToolCall, CustomToolCallOutput,
  │    │      WebSearchCall, GhostSnapshot, Compaction
  │    │    ✗ Other
  │    ├─ EventMsg → should_persist_event_msg()
  │    └─ SessionMeta, Compacted, TurnContext → 始终持久化
  │
  │  // 第二步: 发送到异步通道
  └─ tx.send(RolloutCmd::AddItems(filtered))
       │
       │  // rollout_writer task (tokio::spawn)  // recorder.rs:534
       └─ rx.recv() → match RolloutCmd:
            ├─ AddItems(items):
            │    ├─ JsonlWriter::write_rollout_item(item)  // recorder.rs:630
            │    │    ├─ 添加时间戳: { "timestamp": "...", ...item }
            │    │    └─ serde_json::to_string → file.write_all → file.flush()
            │    └─ state_db::apply_rollout_items(...)  // 同步更新 SQLite 元数据
            ├─ Flush { ack }:
            │    └─ file.flush() → ack.send(())
            └─ Shutdown { ack }:
                 └─ ack.send(())
```

## 二、Session 恢复调用链

### 1. 恢复入口

```
ThreadManager::resume_thread_from_rollout(config, rollout_path, auth_manager)
  │                                                    // thread_manager.rs:272
  │  // 第一步: 从文件加载历史
  ├─ RolloutRecorder::get_rollout_history(path)  // recorder.rs:451
  │    └─ load_rollout_items(path)  // recorder.rs:386
  │         │  // 读取整个 JSONL 文件
  │         ├─ tokio::fs::read_to_string(path)
  │         │
  │         │  // 逐行解析
  │         └─ for line in text.lines():
  │              ├─ serde_json::from_str::<Value>(line)
  │              └─ serde_json::from_value::<RolloutLine>(v)
  │                   match rollout_line.item:
  │                     ├─ SessionMeta(meta) → 提取 thread_id (取第一个)
  │                     ├─ ResponseItem(item) → 加入 items
  │                     ├─ Compacted(item) → 加入 items
  │                     ├─ TurnContext(item) → 加入 items
  │                     └─ EventMsg(ev) → 加入 items
  │
  │  // 返回 InitialHistory::Resumed { conversation_id, history, rollout_path }
  │
  │  // 第二步: 用加载的历史创建新线程
  └─ resume_thread_with_history(config, InitialHistory::Resumed(...), auth_manager)
       └─ ThreadManagerState::spawn_thread(config, initial_history, ...)
            └─ Codex::spawn(config, ..., InitialHistory::Resumed(resumed), ...)
```

### 2. Codex::spawn 中恢复路径

```
Codex::spawn(..., InitialHistory::Resumed(resumed), ...)  // codex.rs:252
  │
  │  // 从 resumed history 提取配置
  ├─ base_instructions = config.base_instructions
  │     .or(conversation_history.get_base_instructions())  // 从 SessionMeta 读取
  │     .unwrap_or(model_info.get_model_instructions())
  │
  ├─ dynamic_tools = 从 state_db 或 conversation_history.get_dynamic_tools() 恢复
  │
  └─ Session::new(session_configuration, InitialHistory::Resumed(resumed), ...)
```

### 3. Session::new 恢复路径

```
Session::new(..., InitialHistory::Resumed(resumed_history), ...)  // codex.rs:817
  │
  │  // 确定 rollout 参数 (追加模式)
  ├─ conversation_id = resumed_history.conversation_id
  ├─ rollout_params = RolloutRecorderParams::Resume { path: resumed_history.rollout_path }
  │
  │  // 构建元数据 builder (从已有 items 中提取)
  ├─ state_builder = metadata::builder_from_items(resumed.history, resumed.rollout_path)
  │
  │  // 创建 RolloutRecorder (追加模式, 不写入新的 SessionMeta)
  ├─ RolloutRecorder::new(config, RolloutRecorderParams::Resume { path }, ...)
  │    └─ tokio::fs::OpenOptions::new().append(true).open(&path)  // 打开已有文件追加
  │       // meta = None, 不写入新的 SessionMetaLine
  │
  │  // 查找线程名称
  ├─ session_index::find_thread_name_by_id(codex_home, conversation_id)
  │    └─ scan_index_from_end(path, |entry| entry.id == thread_id)
  │         // 从 session_index.jsonl 尾部向前扫描, 最新的 entry 优先
  │
  │  // 发送 SessionConfigured 事件 (包含初始消息, 供 UI 渲染)
  ├─ initial_messages = initial_history.get_event_msgs()  // protocol.rs:1516
  │    └─ resumed.history.iter()
  │         .filter_map(|ri| match ri { EventMsg(ev) => Some(ev) })
  │         // 提取所有 EventMsg: UserMessage, AgentMessage, TokenCount 等
  │
  ├─ send_event_raw(SessionConfigured { initial_messages, ... })
  │
  │  // 记录初始历史到内存 ContextManager
  └─ record_initial_history(InitialHistory::Resumed(resumed_history))  // codex.rs:1160
       │
       │  // 检测模型变更
       ├─ last_model_name(rollout_items, current)  // 从 TurnContext items 中提取上一个 model
       │    └─ 如果不同, 发送 Warning 事件
       │
       │  // 核心: 从 rollout items 重建内存历史
       ├─ reconstruct_history_from_rollout(turn_context, rollout_items)  // codex.rs:1928
       │    │
       │    │  // 创建临时 ContextManager, 逐项重放
       │    └─ for item in rollout_items:
       │         match item:
       │           ├─ ResponseItem(ri)
       │           │    └─ history.record_items([ri], truncation_policy)
       │           │         // 只添加 is_api_message 的项 (非 system)
       │           │         // 并对 FunctionCallOutput 执行截断
       │           │
       │           ├─ Compacted(compacted)
       │           │    ├─ if replacement_history exists:
       │           │    │    └─ history.replace(replacement_history)  // 直接替换
       │           │    └─ else:
       │           │         └─ compact::build_compacted_history(...)  // 重新构建压缩历史
       │           │
       │           ├─ EventMsg(ThreadRolledBack(rollback))
       │           │    └─ history.drop_last_n_user_turns(rollback.num_turns)
       │           │
       │           └─ _ => {} (跳过 SessionMeta, TurnContext, 其他 EventMsg)
       │
       │  // 将重建的历史加入内存
       ├─ record_into_history(reconstructed_history, turn_context)
       │    └─ state.history.record_items(items, truncation_policy)
       │
       │  // 恢复 token 使用信息
       ├─ last_token_info_from_rollout(rollout_items)
       │    └─ 从末尾查找 EventMsg::TokenCount → 提取 TokenUsageInfo
       │
       │  // initial_context_seeded = false (延迟到第一个 turn)
       └─ flush_rollout()
```

### 4. Fork Session 的特殊路径

```
ThreadManager::fork_thread(nth_user_message, config, path)  // thread_manager.rs:320
  ├─ RolloutRecorder::get_rollout_history(path)  // 加载完整历史
  ├─ truncate_before_nth_user_message(history, n)  // thread_manager.rs:492
  │    └─ truncation::truncate_rollout_before_nth_user_message_from_start(items, n)
  │         // 截取第 n 个 user message 之前的所有 items
  │         // 返回 InitialHistory::Forked(rolled) 或 InitialHistory::New
  │
  └─ spawn_thread(config, InitialHistory::Forked(items), ...)
       └─ Session::new(...)
            │  // conversation_id = 新 ThreadId (不是原来的)
            │  // rollout_params = RolloutRecorderParams::new(..., forked_from_id, ...)
            │  // 创建新 rollout 文件
            │
            └─ record_initial_history(InitialHistory::Forked(rollout_items))
                 ├─ reconstruct_history_from_rollout(...)  // 重建内存历史
                 ├─ record_into_history(reconstructed_history)
                 ├─ persist_rollout_items(rollout_items)  // 将父 session 的 items 写入新文件
                 ├─ build_initial_context(...)  // 追加当前 session 的初始上下文
                 ├─ record_conversation_items(initial_context)
                 ├─ initial_context_seeded = true
                 └─ flush_rollout()
```

## 三、核心数据结构

### 内存层

```rust
// codex-rs/core/src/state/session.rs
pub struct SessionState {
    pub session_configuration: SessionConfiguration,
    pub history: ContextManager,              // 内存中的对话上下文
    pub latest_rate_limits: Option<RateLimitSnapshot>,
    pub server_reasoning_included: bool,
    pub dependency_env: HashMap<String, String>,
    pub mcp_dependency_prompted: HashSet<String>,
    pub initial_context_seeded: bool,         // 初始上下文是否已写入
    pub pending_resume_previous_model: Option<String>,  // 恢复时的模型切换检测
}

// codex-rs/core/src/context_manager/history.rs
pub struct ContextManager {
    items: Vec<ResponseItem>,                 // 有序: oldest → newest
    token_info: Option<TokenUsageInfo>,
}
```

### 持久化层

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

### 协议层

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

## 四、存储文件格式

### Rollout 文件 (JSONL)

路径: `~/.codex/sessions/YYYY/MM/DD/rollout-<timestamp>-<uuid>.jsonl`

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

### Session Index 文件 (JSONL)

路径: `~/.codex/session_index.jsonl`

```jsonl
{"id":"<uuid>","thread_name":"my-session","updated_at":"2024-01-01T00:00:00Z"}
```

- 追加写入，最新 entry 优先
- 查找时从文件尾部向前扫描（每次读取 8192 字节块）

### 全局消息历史 (JSONL)

路径: `~/.codex/history.jsonl`

```jsonl
{"session_id":"<uuid>","ts":1700000000,"text":"hello"}
```

- 使用 `O_APPEND` + advisory file locking 保证原子写入
- 权限: 0o600 (仅 owner 可读写)
- 超过 max_bytes 时按 80% 比例裁剪

## 五、持久化过滤策略

### ResponseItem 过滤 (policy.rs)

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

### EventMsg 过滤 (policy.rs)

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

## 六、关键设计总结

| 方面 | 设计决策 |
|------|---------|
| **写入模型** | 通过 `mpsc channel` + 独立 `tokio::spawn` 的 `rollout_writer` task 异步写入，不阻塞主线程 |
| **过滤策略** | `is_persisted_response_item()` 双层过滤 -- `record_items` 入口过滤一次，`rollout_writer` 再过滤一次 |
| **恢复策略** | 仅重放 `ResponseItem` + `Compacted` + `ThreadRolledBack` 到内存 `ContextManager`，跳过 `SessionMeta`/`TurnContext`/大部分 `EventMsg`（`EventMsg` 主要用于 UI turns） |
| **Fork vs Resume** | Resume 复用原 rollout 文件 (append)，Fork 创建新文件并将截断后的 items 拷贝写入 |
| **延迟初始化** | Resume 时 `initial_context_seeded = false`，初始上下文延迟到第一个 turn 时才通过 `seed_initial_context_if_needed()` 写入 |
| **索引查找** | `session_index.jsonl` 追加写入，查找时从尾部逆向扫描 (每次读取 8192 字节块)，最新 entry 优先 |
| **SQLite 加速** | `state_db` 作为元数据缓存层，`list_threads` 优先查 SQLite，失败回退到扫描 rollout 文件 |
| **线程管理** | `ThreadManager` 持有 `RwLock<HashMap<ThreadId, Arc<CodexThread>>>`，支持并发创建/查询/移除 |

---

## 七、ThreadManager → CodexThread → Codex → Session 关系与生命周期

### 1. 四层架构概览

```
┌──────────────────────────────────────────────────────────────────────────┐
│  ThreadManager                                                          │
│  职责: 线程生命周期管理（创建/查询/移除/fork）                               │
│  生命周期: 与应用进程相同（CLI/VSCode/App Server 启动时创建，退出时销毁）       │
│  持有: ThreadManagerState (Arc 共享)                                      │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  ThreadManagerState                                                │  │
│  │  threads: Arc<RwLock<HashMap<ThreadId, Arc<CodexThread>>>>         │  │
│  │  auth_manager, models_manager, skills_manager, file_watcher        │  │
│  │  thread_created_tx: broadcast::Sender<ThreadId>                    │  │
│  │                                                                    │  │
│  │  ┌──────────────────────────────────────────────────────────────┐  │  │
│  │  │  CodexThread (每个活跃 session 一个)                          │  │  │
│  │  │  职责: Codex 的薄封装，对外暴露 submit/next_event 接口         │  │  │
│  │  │  持有: Codex + rollout_path                                   │  │  │
│  │  │                                                               │  │  │
│  │  │  ┌─────────────────────────────────────────────────────────┐  │  │  │
│  │  │  │  Codex                                                   │  │  │  │
│  │  │  │  职责: 双向通信通道（Op → submission_loop → Event）       │  │  │  │
│  │  │  │  持有: tx_sub, rx_event, session: Arc<Session>            │  │  │  │
│  │  │  │  生命周期: spawn() 创建, Op::Shutdown 终止                │  │  │  │
│  │  │  │                                                          │  │  │  │
│  │  │  │  ┌────────────────────────────────────────────────────┐  │  │  │  │
│  │  │  │  │  Session                                            │  │  │  │  │
│  │  │  │  │  职责: 核心业务逻辑（上下文管理/工具调用/持久化/MCP等） │  │  │  │  │
│  │  │  │  │  持有: state (Mutex<SessionState>)                   │  │  │  │  │
│  │  │  │  │       services (SessionServices)                     │  │  │  │  │
│  │  │  │  │  生命周期: 与 Codex 相同 (Arc 共享引用)               │  │  │  │  │
│  │  │  │  └────────────────────────────────────────────────────┘  │  │  │  │
│  │  │  └─────────────────────────────────────────────────────────┘  │  │  │
│  │  └──────────────────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

### 2. 各组件的数据结构

#### 2.1 ThreadManager / ThreadManagerState

```rust
// codex-rs/core/src/thread_manager.rs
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
    session_source: SessionSource,                               // Cli / VSCode / Exec / Mcp
}
```

**角色**: 全局单例，管理所有活跃 session 的注册表。不直接参与对话逻辑。

#### 2.2 CodexThread

```rust
// codex-rs/core/src/codex_thread.rs
pub struct CodexThread {
    codex: Codex,                     // 内部 Codex 实例
    rollout_path: Option<PathBuf>,    // 持久化文件路径（ephemeral 时为 None）
}
```

**角色**: `Codex` 的**薄包装层**（Thin Wrapper），职责是：
- 对外统一暴露 `submit(Op)` / `next_event()` / `agent_status()` 接口
- 保存 `rollout_path`（Codex 本身不直接暴露此信息）
- 提供 `config_snapshot()` 和 `state_db()` 等便捷方法
- 所有方法都是**直接委托**给内部 `Codex`，无额外逻辑

#### 2.3 Codex

```rust
// codex-rs/core/src/codex.rs
pub struct Codex {
    pub(crate) next_id: AtomicU64,                      // 自增 submission ID
    pub(crate) tx_sub: Sender<Submission>,               // → submission_loop
    pub(crate) rx_event: Receiver<Event>,                 // ← submission_loop
    pub(crate) agent_status: watch::Receiver<AgentStatus>,
    pub(crate) session: Arc<Session>,                     // 核心业务逻辑
}
```

**角色**: 通信枢纽。通过 async_channel 建立双向消息通道：
- **入站**: 外部通过 `submit(Op)` → `tx_sub` 发送操作请求
- **出站**: 内部通过 `rx_event` ← `tx_event` 发送事件响应
- 在 `spawn()` 中通过 `tokio::spawn(submission_loop(...))` 启动后台事件循环

#### 2.4 Session

```rust
// codex-rs/core/src/codex.rs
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

**角色**: 核心业务引擎。承担**所有实际工作**：
- 对话历史管理（ContextManager）
- LLM 调用（ModelClient）
- 工具执行审批（ExecPolicyManager + ApprovalStore）
- 持久化（RolloutRecorder）
- MCP 服务器管理
- 压缩/回滚/撤销等操作

#### 2.5 SessionServices（Session 的依赖注入容器）

```rust
// codex-rs/core/src/state/service.rs
pub(crate) struct SessionServices {
    pub(crate) mcp_connection_manager: Arc<RwLock<McpConnectionManager>>,
    pub(crate) unified_exec_manager: UnifiedExecProcessManager,
    pub(crate) analytics_events_client: AnalyticsEventsClient,
    pub(crate) notifier: UserNotifier,
    pub(crate) rollout: Mutex<Option<RolloutRecorder>>,   // 持久化写入器
    pub(crate) user_shell: Arc<Shell>,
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

### 3. 创建调用链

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

### 4. 运行时消息流

```
                   外部调用者 (CLI/VSCode/App Server)
                        │                    ▲
                   submit(Op)           next_event()
                        │                    │
                        ▼                    │
┌──────────── CodexThread ──────────────────────────────────┐
│                   │                    ▲                    │
│              codex.submit(op)    codex.next_event()         │
│                   │                    │                    │
│                   ▼                    │                    │
│  ┌──────── Codex ─────────────────────────────────────┐   │
│  │            │                    ▲                    │   │
│  │       tx_sub.send()       rx_event.recv()           │   │
│  │            │                    │                    │   │
│  │            ▼                    │                    │   │
│  │  ┌─ submission_loop (tokio::spawn) ───────────────┐ │   │
│  │  │                                                 │ │   │
│  │  │  rx_sub.recv() → match Op:                      │ │   │
│  │  │    UserInput/UserTurn →                          │ │   │
│  │  │      handlers::user_input_or_turn(sess, ...)    │ │   │
│  │  │        └─ Session::* 方法调用                    │ │   │
│  │  │             ├─ clone_history / record_into_history │ │   │
│  │  │             ├─ model_client.stream(prompt)       │ │   │
│  │  │             ├─ persist_rollout_items(...)        │ │   │
│  │  │             └─ send_event(EventMsg::*)           │ │   │
│  │  │                  └─ tx_event.send(event) ────────┘ │   │
│  │  │    Interrupt → handlers::interrupt(sess)         │ │   │
│  │  │    Compact → handlers::compact(sess, ...)        │ │   │
│  │  │    Undo → handlers::undo(sess, ...)              │ │   │
│  │  │    Shutdown → handlers::shutdown(sess, ...)      │ │   │
│  │  │      └─ break  (退出循环)                        │ │   │
│  │  │                                                 │ │   │
│  │  └─────────────────────────────────────────────────┘ │   │
│  └─────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

### 5. 生命周期

#### 5.1 创建阶段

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

#### 5.2 活跃阶段（每个 Turn）

```
[外部: submit(Op::UserInput)]
  │
  └─ submission_loop 接收 Op
       └─ handlers::user_input_or_turn(sess, ...)
            │
            │  // 1. 创建 TurnContext（当前 turn 的不可变快照）
            ├─ sess.new_turn(sub_id, config) → TurnContext
            │    包含: model_info, reasoning_effort, cwd, approval_policy, ...
            │
            │  // 2. 检查是否需要自动压缩
            ├─ if total_tokens >= auto_compact_limit:
            │    run_auto_compact(sess, turn_context)
            │
            │  // 3. 注入初始上下文（仅第一个 turn）
            ├─ seed_initial_context_if_needed()
            │
            │  // 4. 将用户输入记录到 ContextManager + Rollout
            ├─ record_conversation_items(turn_context, [user_input])
            │
            │  // 5. 调用 LLM (sampling 循环)
            ├─ loop {
            │    prompt = Prompt { input: history.for_prompt(), ... }
            │    stream = model_client.stream(prompt, ...)
            │    for event in stream:
            │      OutputItemDone(item) →
            │        record_conversation_items([item])  // 记录到内存 + 持久化
            │      Completed { token_usage } →
            │        update_token_usage_info(...)
            │
            │    // 处理工具调用/审批/执行
            │    if needs_follow_up && !token_limit_reached:
            │      continue  // 继续 sampling
            │    else:
            │      break
            │  }
            │
            │  // 6. 发送 TurnComplete 事件
            └─ send_event(TurnComplete)
```

#### 5.3 Shutdown 阶段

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

#### 5.4 关闭所有线程

```
[ThreadManager::remove_and_close_all_threads()]
  │
  ├─ for thread in threads.read().values():
  │    thread.submit(Op::Shutdown)    // 每个线程执行 shutdown 流程
  │
  └─ threads.write().clear()          // 清空注册表
```

### 6. 所有权与引用关系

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
       │                        ├─ Arc<RwLock<McpConnectionManager>>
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

### 7. 各层职责边界总结

| 组件 | 职责 | 不做的事 |
|------|------|---------|
| **ThreadManager** | 创建/查询/移除/fork 线程；持有共享服务（auth/models/skills）；广播新线程创建事件 | 不参与对话逻辑、不直接调用 LLM |
| **CodexThread** | Codex 的 API 包装；暴露 submit/next_event/rollout_path | 不增加任何业务逻辑，纯委托 |
| **Codex** | 维护双向通信通道；启动 submission_loop；管理 submission ID | 不直接处理 Op，全部委托给 Session |
| **Session** | 所有核心业务：上下文管理、LLM 调用、工具执行、持久化、MCP、压缩、回滚 | 不负责线程注册/外部通信通道 |
| **submission_loop** | Op 路由（match Op → handlers::*）；控制 turn 上下文传递 | 是自由函数，不是任何 struct 的方法 |

### 8. AgentControl：子代理回调

`ThreadManagerState` 通过 `Arc::downgrade` 创建 `AgentControl`，注入到每个 `Session` 中。子代理（Review/Compact/ThreadSpawn）可以通过 `AgentControl` 回调 `ThreadManagerState` 来：
- 创建新线程（`spawn_new_thread`）
- 查找线程（`get_thread`）
- 发送 Op（`send_op`）
- 移除线程（`remove_thread`）

```rust
// codex-rs/core/src/agent.rs (概念)
pub(crate) struct AgentControl {
    state: Weak<ThreadManagerState>,   // 弱引用，避免循环引用
}
```

这形成了一个**受控的回调通道**：Session → AgentControl → ThreadManagerState → 新的 CodexThread，使得子代理能够在不直接持有 ThreadManager 的情况下创建兄弟线程。

---

## 八、Memory 系统：长期记忆与短期记忆

Codex 有两套完全独立的 memory 机制：**短期记忆**（当前 session 内的上下文窗口）和**长期记忆**（跨 session 的知识沉淀）。

### 1. 短期记忆：ContextManager（会话内上下文）

**核心文件**: `codex-rs/core/src/context_manager/history.rs`

短期记忆即当前 session 的对话历史，由 `ContextManager` 管理，是 LLM 每次推理时实际发送的上下文。

```rust
// codex-rs/core/src/context_manager/history.rs
pub(crate) struct ContextManager {
    items: Vec<ResponseItem>,          // 有序: oldest → newest
    token_info: Option<TokenUsageInfo>, // 累计 token 使用信息
}
```

**关键操作**:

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

### 2. 全局消息历史：history.jsonl

**核心文件**: `codex-rs/core/src/message_history.rs`

这是一个轻量级的**全局追加日志**，记录所有 session 中用户输入的文本消息。用于支持历史搜索/自动补全等 UI 功能，**不参与 LLM 推理**。

```
路径: ~/.codex/history.jsonl
格式: {"session_id":"<uuid>","ts":<unix_seconds>,"text":"<message>"}
```

**关键特性**:
- **原子写入**: `O_APPEND` + advisory file locking，POSIX 保证 `PIPE_BUF` 内的写入原子性
- **自动裁剪**: 超过 `max_bytes` 时按 80% 软上限（`HISTORY_SOFT_CAP_RATIO = 0.8`）裁剪最旧条目
- **权限控制**: 文件权限 `0o600`（仅 owner 可读写）
- **并发安全**: 通过 `try_lock` 重试（最多 10 次，间隔 100ms）

```
append_entry(text, conversation_id, config)
  ├─ 检查 HistoryPersistence 策略（SaveAll / None）
  ├─ 构建 HistoryEntry JSON 行
  ├─ spawn_blocking:
  │    ├─ try_lock（最多10次重试）
  │    ├─ write_all（单次 syscall）
  │    └─ enforce_history_limit（超限时裁剪）
  └─ 返回
```

### 3. 长期记忆：ThreadMemory（跨 Session 知识）

**核心文件**:
- `codex-rs/state/src/model/thread_memory.rs` — 数据模型
- `codex-rs/state/src/runtime.rs` — SQLite CRUD
- `codex-rs/core/src/memory_trace.rs` — 从 trace 文件构建记忆
- `codex-rs/codex-api/src/endpoint/memories.rs` — API 客户端
- `codex-rs/core/src/state_db.rs` — 封装层

长期记忆通过 **Memory Trace** 机制实现：将 session 历史（trace 文件）发送到远程 API 生成摘要，然后持久化到 SQLite。

#### 3.1 数据模型

```rust
// codex-rs/state/src/model/thread_memory.rs
pub struct ThreadMemory {
    pub thread_id: ThreadId,
    pub trace_summary: String,   // trace 本身的结构化摘要
    pub memory_summary: String,  // 提取的可复用知识/经验
    pub updated_at: DateTime<Utc>,
}
```

#### 3.2 构建流程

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

#### 3.3 持久化层（SQLite）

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

#### 3.4 当前集成状态

目前 Memory Trace 系统的核心函数（`build_memories_from_trace_files`、`upsert_thread_memory`、`get_last_n_thread_memories_for_cwd`）已作为 public API 从 `codex-core` 导出，但**尚未从主 session 流程（codex.rs 的 submission_loop）中自动调用**。这意味着：
- 记忆的构建和持久化需要外部调用者（如 app-server 或 CLI 层）显式触发
- 当前是基础设施就绪、等待上层集成的状态

### 4. Memory 架构总览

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

---

## 八、Session 压缩（Compaction）完整分析

### 1. 触发机制

Codex 支持两种压缩触发方式：**自动压缩**和**手动压缩**。

#### 1.1 自动压缩（Auto-Compact）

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

#### 1.2 手动压缩（用户触发的 /compact）

**触发位置**: `codex-rs/core/src/tasks/compact.rs:41`

用户显式发送 compact 命令时，通过 task 系统调用:
```rust
crate::compact::run_compact_task(session, ctx, input).await
```

区别在于手动压缩会额外发送 `TurnStarted` 事件。

### 2. 压缩策略选择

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

### 3. Inline Compaction（本地压缩）

**核心文件**: `codex-rs/core/src/compact.rs`

这是默认的压缩方式，通过将对话历史发送给 LLM 生成摘要来实现。

#### 3.1 压缩 Prompt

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

#### 3.2 摘要前缀

```markdown
# templates/compact/summary_prefix.md (SUMMARY_PREFIX)
Another language model started to solve this problem and produced a summary of
its thinking process. You also have access to the state of the tools that were
used by that language model. Use this to build on the work that has already been
done and avoid duplicating work. Here is the summary produced by the other
language model, use the information in this summary to assist with your own analysis:
```

#### 3.3 完整流程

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

### 4. Remote Compaction（远程压缩）

**核心文件**: `codex-rs/core/src/compact_remote.rs`

远程压缩使用 OpenAI 的 `/compact_conversation_history` 端点，由服务端执行压缩。

#### 4.1 完整流程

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
  │    └─ POST /v1/compact_conversation_history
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

### 5. Inline vs Remote 压缩对比

| 方面 | Inline Compaction | Remote Compaction |
|------|------------------|------------------|
| **适用场景** | 非 OpenAI 模型（默认） | OpenAI 模型 + Feature::RemoteCompaction |
| **压缩执行方** | 本地 LLM 调用 | 远程 API (`/compact_conversation_history`) |
| **Prompt** | 使用 `SUMMARIZATION_PROMPT` 模板 | 由远程服务处理 |
| **保留的用户消息** | 最近 ≤ 20K tokens | 由远程服务决定 |
| **Rollout 持久化** | `Compacted { message: summary, replacement_history: None }` | `Compacted { message: "", replacement_history: Some(items) }` |
| **恢复时重建** | 需要调用 `build_compacted_history()` 重建 | 直接使用 `replacement_history` |
| **上下文溢出处理** | `remove_first_item()` 逐步裁剪 + 重试 | 预先裁剪末尾 codex 生成项 |
| **GhostSnapshot** | 压缩后追加 | 压缩后追加 |

### 6. 压缩在恢复时的重放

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

### 7. 关键常量

| 常量 | 值 | 位置 |
|------|---|------|
| `COMPACT_USER_MESSAGE_MAX_TOKENS` | 20,000 | `compact.rs:36` |
| `auto_compact_token_limit` 默认 | `context_window * 90%` | `openai_models.rs:256` |
| `effective_context_window_percent` 默认 | 95% | `openai_models.rs:247` |

---

## 九、Session 恢复（Resume）完整分析

### 1. 恢复的三种模式

| 模式 | InitialHistory 变体 | 说明 |
|------|---------------------|------|
| 新建 | `InitialHistory::New` | 全新 session |
| 恢复 | `InitialHistory::Resumed(ResumedHistory)` | 继续已有 session，追加到原 rollout 文件 |
| 分叉 | `InitialHistory::Forked(Vec<RolloutItem>)` | 从已有 session 截取部分历史，创建新 rollout 文件 |

### 2. Resume 入口到内存重建的完整链路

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

### 3. Resume 中的延迟初始化

恢复时 `initial_context_seeded = false`，初始上下文（DeveloperInstructions + UserInstructions + EnvironmentContext）**不会**在恢复时写入。而是延迟到用户发送第一条新消息时，由 `seed_initial_context_if_needed()` 注入。

**原因**:
- 避免在恢复时立即更新 `updated_at` 时间戳（用户可能只是查看历史而不操作）
- 确保初始上下文使用最新的配置（而非恢复时的旧配置）

### 4. Fork 与 Resume 的关键差异

| 方面 | Resume | Fork |
|------|--------|------|
| **thread_id** | 复用原 ID | 新 ID |
| **rollout 文件** | 追加到原文件 | 创建新文件（`forked_from_id` 指向原文件） |
| **历史截取** | 加载全部 | `truncate_before_nth_user_message` 截取 |
| **SessionMeta** | 不写入新的 | 写入新的（含 `forked_from_id`） |
| **initial_context_seeded** | false（延迟） | true（立即写入） |
| **rollout 内容** | 仅追加新 items | 先拷贝截取的旧 items，再追加新 items |
