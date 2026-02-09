## Big Picture

  - codex-rs is a single Cargo workspace with many crates; the core engine is in codex-rs/core, and everything else is UI, transport, or infrastructure around it. See codex-rs/README.md and codex-rs/Cargo.toml.
  - The core runtime model is Session → Task → Turn, with a UI sending ops and receiving events via a submission/event queue pair (SQ/EQ). 
    - `Session`
        - The `Codex`'s current configuration and state
        - `Session` has at most one `Task` running at a time.
    - `Task`
        - A `Task` is `Codex` executing work in response to user input.
        - Receiving `Op::UserTurn` starts a `Task`
        - A `Task` consists of a series of `Turn`s
    - `Turn`
        - A `Turn` is ``one cycle of iteration in a `Task`
            - A request to the `Model` - (initially) prompt + (optional) `last_response_id`, or (in loop) previous turn output
            - The `Model` streams responses back in an SSE, which are collected until "completed" message and the SSE terminates
            - `Codex` then executes command(s), applies patch(es), and outputs message(s) returned by the `Model`
            - Pauses to request approval when necessary
        - The output of one `Turn` is the input to the next `Turn`
        - A `Turn` yie``lding no output terminates the `Task`
  This is documented in codex-rs/docs/protocol_v1.md.
  - There are three primary front-ends to the engine: the fullscreen TUI, a headless exec CLI, and JSON‑RPC servers for richer clients (VS Code, MCP). See codex-rs/README.md, codex-rs/app-server/README.md, and codex-rs/docs/codex_mcp_interface.md.

## Core Engine + Protocol

  - codex-core is the orchestration layer: it owns sessions, runs turns, streams model output, executes commands, applies patches, and emits events back to the UI. (codex-rs/core)
  - codex-protocol defines the internal op/event types (Op, EventMsg) used between the UI and the engine. (codex-rs/protocol, documented in codex-rs/docs/protocol_v1.md)

## UI / Client Surfaces

  - codex-tui is the fullscreen interactive terminal UI. (codex-rs/tui)
  - codex-exec is the non‑interactive, headless CLI for automation. (codex-rs/exec)
  - codex-cli is the umbrella CLI that exposes subcommands (including tui, exec, app-server, mcp-server). (codex-rs/cli)
  - codex-app-server is a JSON‑RPC 2.0 server over stdio designed for rich clients (e.g., VS Code). It speaks in Thread / Turn / Item primitives and streams item deltas and tool events. (codex-rs/app-server, codex-rs/app-server-protocol, codex-rs/app-server/README.md)
  - codex-mcp-server exposes an experimental MCP‑compatible JSON‑RPC surface to drive a local Codex engine. (codex-rs/mcp-server, codex-rs/docs/codex_mcp_interface.md)

## Model / Provider Adapters

  - The engine talks to model providers via client crates and adapters, including codex-backend-client, codex-client, codex-api, codex-chatgpt, and local/alternate providers like codex-ollama and codex-lmstudio. (codex-rs/backend-client, codex-rs/codex-client, codex-rs/codex-api, codex-rs/chatgpt, codex-rs/ollama, codex-rs/lmstudio)
  - codex-responses-api-proxy provides a proxy layer for Responses‑style APIs. (codex-rs/responses-api-proxy)


## Execution + Sandbox
  - Command execution is split between the engine and sandboxed helpers: codex-exec, codex-exec-server, and policy crates like codex-execpolicy and codex-execpolicy-legacy. (codex-rs/exec, codex-rs/exec-server, codex-rs/execpolicy, codex-rs/execpolicy-legacy)
  - OS‑specific sandboxes live in codex-linux-sandbox, codex-windows-sandbox, with hardening and network helpers in codex-process-hardening and codex-network-proxy.
    (codex-rs/linux-sandbox, codex-rs/windows-sandbox-rs, codex-rs/process-hardening, codex-rs/network-proxy)

## State, Auth, and Support Crates

  - Persistent conversation state lives in codex-state. (codex-rs/state)
  - Auth and secrets are managed via codex-login, codex-secrets, and codex-keyring-store. (codex-rs/login, codex-rs/secrets, codex-rs/keyring-store)
  - User‑facing utilities like file search and telemetry live in codex-file-search and codex-otel. (codex-rs/file-search, codex-rs/otel)
  - codex-utils/* and codex-common provide shared helpers used across the workspace. (codex-rs/utils/*, codex-rs/common)


## Example Flows

Sequence diagram examples of common interactions. In each diagram, some unimportant events may be eliminated for simplicity.

### Basic UI Flow

A single user input, followed by a 2-turn task

```mermaid
sequenceDiagram
    box UI
    participant user as User
    end
    box Daemon
    participant codex as Codex
    participant session as Session
    participant task as Task
    end
    box Rest API
    participant agent as Model
    end
    user->>codex: Op::ConfigureSession
    codex-->>session: create session
    codex->>user: Event::SessionConfigured
    user->>session: Op::UserTurn
    session-->>+task: start task
    task->>user: Event::TurnStarted
    task->>agent: prompt
    agent->>task: response (exec)
    task->>-user: Event::ExecApprovalRequest
    user->>+task: Op::ExecApproval::Allow
    task->>user: Event::ExecStart
    task->>task: exec
    task->>user: Event::ExecStop
    task->>user: Event::TurnComplete
    task->>agent: stdout
    agent->>task: response (patch)
    task->>task: apply patch (auto-approved)
    task->>agent: success
    agent->>task: response<br/>(msg + completed)
    task->>user: Event::AgentMessage
    task->>user: Event::TurnComplete
    task->>-user: Event::TurnComplete
```

### Task Interrupt

Interrupting a task and continuing with additional user input.

```mermaid
sequenceDiagram
    box UI
    participant user as User
    end
    box Daemon
    participant session as Session
    participant task1 as Task1
    participant task2 as Task2
    end
    box Rest API
    participant agent as Model
    end
    user->>session: Op::UserTurn
    session-->>+task1: start task
    task1->>user: Event::TurnStarted
    task1->>agent: prompt
    agent->>task1: response (exec)
    task1->>task1: exec (auto-approved)
    task1->>user: Event::TurnComplete
    task1->>agent: stdout
    task1->>agent: response (exec)
    task1->>task1: exec (auto-approved)
    user->>task1: Op::Interrupt
    task1->>-user: Event::Error("interrupted")
    user->>session: Op::UserTurn w/ response bookmark
    session-->>+task2: start task
    task2->>user: Event::TurnStarted
    task2->>agent: prompt + Task1 last_response_id
    agent->>task2: response (exec)
    task2->>task2: exec (auto-approve)
    task2->>user: Event::TurnComplete
    task2->>agent: stdout
    agent->>task2: msg + completed
    task2->>user: Event::AgentMessage
    task2->>user: Event::TurnComplete
    task2->>-user: Event::TurnComplete
```
