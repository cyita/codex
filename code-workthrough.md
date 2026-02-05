## End-to-End Flow (default interactive codex)

  1. CLI entrypoint + subcommand routing
     The binary starts in codex-rs/cli/src/main.rs, parses MultitoolCli, 根据subcommand分发，包括Exec（其中有Review）、MCPServer或MCP管理CLI, AppServer, Resume/Fork 参数融合进TUI配置, Login相关的子命令，调试或sandbox操作，阻塞逻辑, and if no subcommand is given it calls run_interactive_tui(...) which forwards into the TUI layer
     via codex_tui::run_main.
     Files: codex-rs/cli/src/main.rs
  2. TUI bootstrap + config resolution
     codex_tui::run_main loads config, handles onboarding/trust/login, resolves resume/fork options, sets up logging/telemetry, and finally calls App::run(...).
     Files: codex-rs/tui/src/lib.rs
  3. App + ChatWidget initialization
     App::run builds a ThreadManager, resolves the active model, and constructs a ChatWidget. The widget immediately calls spawn_agent(...) which starts a new core thread
     and wires two async loops (one for ops → core, one for events → UI).
     Files: codex-rs/tui/src/app.rs, codex-rs/tui/src/chatwidget.rs, codex-rs/tui/src/chatwidget/agent.rs
  4. Thread creation in core
     ThreadManager::start_thread calls Codex::spawn, which creates a Session, initializes tools/config/history, and starts the submission loop. The first emitted event is
     SessionConfigured.
     Files: codex-rs/core/src/thread_manager.rs, codex-rs/core/src/codex.rs, codex-rs/core/src/codex_thread.rs
  5. User input becomes an Op
     When you hit Enter, ChatWidget::submit_user_message builds Op::UserTurn (text, images, mentions, approval/sandbox policy, model selection) and sends it through the op
     channel.
     Files: codex-rs/tui/src/chatwidget.rs
6. Op dispatch → turn creation
     The core submission loop receives Op::UserTurn and routes it to handlers::user_input_or_turn, which creates a new TurnContext and spawns a RegularTask for the turn
     (or injects into an existing task).
     Files: codex-rs/core/src/codex.rs (submission_loop, handlers::user_input_or_turn)
  7. Turn execution (run_turn)
     run_turn records the user message, resolves skills/MCP/app mentions, builds a Prompt, and then calls run_sampling_request to actually talk to the model.
     Files: codex-rs/core/src/codex.rs
  8. Streaming request to the model
     run_sampling_request creates a ToolRouter, then calls ModelClientSession::stream(...), which sends the request over Responses API (WebSocket if enabled, HTTP
     otherwise).
     Files: codex-rs/core/src/codex.rs, codex-rs/core/src/client.rs
  9. Streaming response handling + tool calls
     As ResponseEvents arrive, try_run_sampling_request and handle_output_item_done emit assistant deltas, parse tool calls, and execute tools via ToolCallRuntime. Tool
     outputs are appended to history and may trigger a follow‑up model request in the same turn.
     Files: codex-rs/core/src/codex.rs, codex-rs/core/src/stream_events_utils.rs, codex-rs/core/src/tools/parallel.rs, codex-rs/core/src/tools/router.rs
  10. Events back to the UI
     Core emits EventMsg updates (streaming text, reasoning, tool calls, approvals, completion). The agent loop forwards them to AppEvent::CodexEvent, and ChatWidget
     updates the transcript and UI state.
     Files: codex-rs/tui/src/chatwidget/agent.rs, codex-rs/tui/src/app.rs, codex-rs/tui/src/chatwidget.rs

  Compact call-chain view

  cli main
    -> codex_tui::run_main
      -> App::run
        -> ChatWidget::submit_user_message
          -> Op::UserTurn
            -> submission_loop
              -> handlers::user_input_or_turn
                -> run_turn
                  -> run_sampling_request
                    -> ModelClientSession::stream
                      -> ResponseEvent stream
                        -> ToolCallRuntime (if tool call)
                        -> EventMsg back to UI