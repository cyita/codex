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
