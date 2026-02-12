# Codex CLI 调用链分析（TUI + app-server + 其他子命令）

本文基于当前仓库源码，梳理 codex CLI 的主要调用链，并给出可视化的 Mermaid 图示。

## 1) CLI 总入口与分发
入口文件：`codex-rs/cli/src/main.rs`

```mermaid
flowchart TD
  A["codex (bin)"] --> B["arg0_dispatch_or_else"]
  B --> C["cli_main: MultitoolCli::parse"]
  C --> D{"Subcommand"}

  D -->|None| TUI["run_interactive_tui"]
  D -->|Resume/Fork| TUI
  D -->|Exec| EXEC["codex_exec::run_main"]
  D -->|Review| EXEC
  D -->|AppServer| AS["codex_app_server::run_main"]
  D -->|AppServer GenerateTs| AS_TS["codex_app_server_protocol::generate_ts_with_options"]
  D -->|AppServer GenerateJsonSchema| AS_JSON["codex_app_server_protocol::generate_json_with_experimental"]
  D -->|McpServer| MCP["codex_mcp_server::run_main"]
  D -->|Mcp| MCPCLI["mcp_cli.run"]
  D -->|Cloud| CLOUD["codex_cloud_tasks::run_main"]
  D -->|Login/Logout| LOGIN["login flow"]
  D -->|Sandbox| SB["debug_sandbox::run_command_under_*"]
  D -->|Apply| APPLY["run_apply_command"]
  D -->|ResponsesApiProxy| RAPI["codex_responses_api_proxy::run_main"]
  D -->|StdioToUds| UDS["codex_stdio_to_uds::run"]
  D -->|Completion| COMP["generate completions"]
  D -->|Features| FEAT["config read/write"]
```

## 2) TUI 调用链（默认交互模式）
核心入口：`codex-rs/cli/src/main.rs` → `codex-rs/tui/src/lib.rs`

```mermaid
flowchart TD
  A["codex cli_main"] --> B["run_interactive_tui"]
  B --> C["codex_tui::run_main"]
  C --> D["App::run"]
  D --> E["ChatWidget::submit_user_message"]
  E --> F["Op::UserTurn"]
  F --> G["core::submission_loop"]
  G --> H["handlers::user_input_or_turn"]
  H --> I["run_turn"]
  I --> J["run_sampling_request"]
  J --> K["ModelClientSession::stream"]
  K --> L["ResponseEvent stream"]
  L --> M["ToolCallRuntime / tool routing"]
  L --> N["EventMsg back to UI"]
  N --> O["AppEvent::CodexEvent to ChatWidget/UI"]
```

关键代码路径：
- `codex-rs/cli/src/main.rs`
- `codex-rs/tui/src/lib.rs`
- `codex-rs/tui/src/app.rs`
- `codex-rs/tui/src/chatwidget.rs`
- `codex-rs/tui/src/chatwidget/agent.rs`
- `codex-rs/core/src/codex.rs`
- `codex-rs/core/src/thread_manager.rs`
- `codex-rs/core/src/client.rs`
- `codex-rs/core/src/tools/router.rs`

### 2.1) TUI 细化：/skills 与 /mcp 的请求链路

```mermaid
flowchart TD
  A["SessionConfigured event"] --> B["ChatWidget::on_session_configured"]
  B --> C["Op::ListSkills force_reload=true"]
  C --> D["core handlers::list_skills"]
  D --> E["EventMsg::ListSkillsResponse"]
  E --> F["ChatWidget::on_list_skills"]

  G["SlashCommand /mcp"] --> H["ChatWidget::add_mcp_output"]
  H --> I["Op::ListMcpTools"]
  I --> J["core handlers::list_mcp_tools"]
  J --> K["EventMsg::McpListToolsResponse"]
  K --> L["ChatWidget::on_list_mcp_tools"]
```

相关文件：
- `codex-rs/tui/src/chatwidget.rs`
- `codex-rs/core/src/codex.rs`

### 2.2) TUI 细化：每轮 Turn 中的技能加载与 MCP 依赖

```mermaid
flowchart TD
  A["ChatWidget::submit_user_message"] --> B["Op::UserTurn"]
  B --> C["core run_turn"]
  C --> D["SkillsManager::skills_for_cwd"]
  C --> E["collect_explicit_skill_mentions"]
  C --> F["maybe_prompt_and_install_mcp_dependencies"]
  C --> G["build_skill_injections"]
  G --> H["record skill items into history"]
  H --> I["run_sampling_request"]
```

说明要点：
- 每轮都会重新拉取 `cwd` 对应的技能列表（带缓存）；`SkillsChanged` 事件会触发 `EventMsg::SkillsUpdateAvailable`，TUI 再次触发 `Op::ListSkills` 刷新。
- 若技能声明了 MCP 依赖且启用相关特性，会提示安装缺失 MCP（或在“全自动+高权限”模式直接安装），随后刷新 MCP 连接。

## 3) App-server 调用链（JSON-RPC）
入口文件：`codex-rs/app-server/src/lib.rs`

```mermaid
flowchart TD
  A["codex cli_main"] --> B["codex_app_server::run_main"]
  B --> C["stdin reader to JSONRPCMessage"]
  B --> D["stdout writer from OutgoingMessage"]
  B --> E["MessageProcessor::new"]

  C --> F["MessageProcessor::process_*"]
  F --> G["CodexMessageProcessor::process_request"]
  G --> H["ThreadManager + CodexThread"]
  H --> I["thread.submit Op::UserTurn/Review/Interrupt..."]
  I --> J["core::Codex submission loop"]
  J --> K["Event/Notification to OutgoingMessage"]
  K --> D
```

关键代码路径：
- `codex-rs/app-server/src/lib.rs`
- `codex-rs/app-server/src/message_processor.rs`
- `codex-rs/app-server/src/codex_message_processor.rs`
- `codex-rs/core/src/thread_manager.rs`
- `codex-rs/core/src/codex.rs`

### 3.1) App-server 细化：ThreadStart 到 Codex::spawn

```mermaid
flowchart TD
  A["JSON-RPC ThreadStart"] --> B["MessageProcessor::process_request"]
  B --> C["CodexMessageProcessor::thread_start"]
  C --> D["derive_config_from_params"]
  D --> E["ThreadManager::start_thread"]
  E --> F["Codex::spawn"]
  F --> G["SkillsManager::skills_for_config"]
  F --> H["SessionServices init"]
  H --> I["McpConnectionManager::initialize"]
  I --> J["SessionConfigured notification"]
```

### 3.2) App-server 细化：Skills/MCP 管理接口

说明要点：
- `SkillsList`: `skills_for_cwd` 直接从 `SkillsManager` 加载并返回，不经过核心 Op 通道。
- `SkillsRemoteRead/Write`: 走远程技能（下载/列表）逻辑。
- `McpServerStatusList`: `collect_mcp_snapshot` + `group_tools_by_server` 聚合工具/资源/认证状态。
- `McpServerRefresh`: 触发 `ThreadManager::refresh_mcp_servers`，下一次 turn 再刷新连接。
- `McpServerOauthLogin`: 使用 rmcp 客户端完成 OAuth 登录并通知前端。

### 3.3) App-server 细化：加载历史上下文与复用机制

核心要点：
- App-server 的“历史上下文”主要来自 `rollout.jsonl`（`CODEX_HOME/sessions/...`）。
- `ThreadResume` 支持三种来源：显式 `history`、显式 `path`、或仅给 `thread_id`。
- `ThreadRead` 可以直接从 rollout 读取摘要与 turn 列表（不一定要先启动 thread）。
- Core 在 `Codex::spawn` 内重建历史并复用 rollout 中的 response items、工具输出与 token 计数。

#### ThreadResume（继续已有会话）

```mermaid
flowchart TD
  A["JSON-RPC ThreadResume"] --> B["CodexMessageProcessor::thread_resume"]
  B --> C{"history/path/thread_id"}
  C -->|history| D["InitialHistory::Forked (from response items)"]
  C -->|path| E["RolloutRecorder::get_rollout_history"]
  C -->|thread_id| F["find_thread_path_by_id_str + get_rollout_history"]
  D --> G["derive_config_for_cwd (history_cwd)"]
  E --> G
  F --> G
  G --> H["ThreadManager::resume_thread_with_history"]
  H --> I["Codex::spawn (InitialHistory::Resumed or Forked)"]
  I --> J["record_initial_history -> reconstruct_history_from_rollout"]
  I --> K["SessionConfigured.initial_messages"]
  K --> L["ThreadResumeResponse (thread + initial turns)"]
```

补充说明：
- 当 `history` 显式传入时，服务端把它当作“forked history”启动新 thread。
- 当 `path` 或 `thread_id` 传入时，会读 rollout，并把结果作为 “resumed history” 复用。
- `record_initial_history` 会把 rollout 的 response items 重建进 live history，并在 resume 时延迟写入初始上下文，保证新 turn 的覆盖设置生效。

#### ThreadRead（读取历史，不一定加载线程）

```mermaid
flowchart TD
  A["JSON-RPC ThreadRead"] --> B["find_thread_path_by_id_str"]
  B -->|found| C["read_summary_from_rollout"]
  B -->|not found| D["thread_manager.get_thread (ephemeral only)"]
  C --> E{"includeTurns"}
  E -->|true| F["read_event_msgs_from_rollout"]
  F --> G["build_turns_from_event_msgs"]
  C --> H["ThreadReadResponse"]
  D --> H
```

相关文件：
- `codex-rs/app-server/src/codex_message_processor.rs`
- `codex-rs/core/src/thread_manager.rs`
- `codex-rs/core/src/rollout/recorder.rs`
- `codex-rs/core/src/codex.rs`

## 4) 其他子命令调用链（简化）

### 4.1 Exec / Review（非交互）
入口：`codex-rs/exec/src/lib.rs`

```mermaid
flowchart TD
  A["codex cli_main"] --> B["codex_exec::run_main"]
  B --> C["Config load + ThreadManager"]
  C --> D["start_thread / resume_thread"]
  D --> E["thread.submit Op::UserTurn/Review"]
  E --> F["EventProcessor"]
  F --> G["Human output or JSONL output"]
```

### 4.2 MCP Server
入口：`codex-rs/mcp-server/src/lib.rs`

```mermaid
flowchart TD
  A["codex cli_main"] --> B["codex_mcp_server::run_main"]
  B --> C["stdin reader to JSON-RPC"]
  C --> D["MessageProcessor"]
  D --> E["tool/approval handling"]
  E --> F["stdout writer"]
```

### 4.3 Cloud Tasks
入口：`codex-rs/cloud-tasks/src/lib.rs`（`run_main`）

### 4.4 Sandbox / Apply / Login / Features / Completion
入口统一在 `codex-rs/cli/src/main.rs` 中分发到对应模块函数。

## 5) Skills 加载机制（核心）

关键流程：
- `SkillsManager::new` 会安装内置 system skills（`CODEX_HOME/skills/.system`）。
- `skills_for_config` / `skills_for_cwd` 通过 config layer 计算技能根目录并扫描 `SKILL.md`。
- 技能根目录按优先级排序并去重，优先级：Repo > User > System > Admin。

技能根目录来源（简化）：
- Repo: `<project>/.codex/skills` 或 `<project>/.agents/skills`
- User: `CODEX_HOME/skills` 与 `$HOME/.agents/skills`
- System: `CODEX_HOME/skills/.system`
- Admin: `/etc/codex/skills`

相关文件：
- `codex-rs/core/src/skills/manager.rs`
- `codex-rs/core/src/skills/loader.rs`
- `codex-rs/core/src/file_watcher.rs`

## 6) MCP 加载与刷新（核心）

关键流程：
- `effective_mcp_servers` 由 config 的 `mcp_servers` 加上内置 `codex_apps`（apps 功能开启时）组成。
- `Codex::spawn` 里构造 `SandboxState` 并调用 `McpConnectionManager::initialize` 初始化 MCP 连接。
- `McpServerRefresh` 或技能依赖安装后会触发 `refresh_mcp_servers`，在下一轮 turn 生效。

相关文件：
- `codex-rs/core/src/mcp/mod.rs`
- `codex-rs/core/src/mcp_connection_manager.rs`

## 7) Sandbox 与 Skills/MCP 的关系

关键点：
- sandbox policy 来自 config（CLI / app-server 参数会覆盖），注入到 `TurnContext`。
- 每次 turn 可能更新 sandbox policy，更新时会通知 MCP 服务器 `notify_sandbox_state_change`。
- 工具执行时由 `tools::orchestrator` 统一执行审批与 sandbox 选择；shell/apply_patch/unified_exec 都走同一机制。
- 技能声明 MCP 依赖时，若是“高权限全自动”模式（`AskForApproval::Never` + `DangerFullAccess/ExternalSandbox`），会直接安装缺失 MCP；否则提示用户确认。

相关文件：
- `codex-rs/core/src/tools/orchestrator.rs`
- `codex-rs/core/src/sandboxing/mod.rs`
- `codex-rs/core/src/mcp/skill_dependencies.rs`
