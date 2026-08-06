# Terax High-Level Design Architecture Document

## 1. Executive Summary and System Purpose

**Terax** is an open-source, AI-native terminal emulator designed for high-performance developer workflows across macOS, Linux, and Windows. Built on Tauri v2 with a Rust core backend (`portable-pty`) and a React 19 + TypeScript + xterm.js WebGL frontend, Terax merges traditional terminal operations, CodeMirror 6 code editing, full Git source control, language server protocol (LSP) capabilities, and Bring-Your-Own-Key (BYOK) AI agent workflows into a unified desktop environment.

### Core Architectural Goals
- **Minimal Footprint**: Native bundle size of ~7-8 MB with ultra-lean memory overhead. Features consume zero background CPU/RAM resources when idle.
- **Two-Process Isolation**: Strict decoupling between the privileged OS layer (Rust backend) and the user interface layer (React Webview). The webview has zero direct access to the filesystem, network sockets, or subshell execution.
- **AI-Native Integration**: Deep integration with multi-provider LLMs (OpenAI, Anthropic, Google, xAI, Cerebras, Groq, DeepSeek, Mistral, OpenRouter, Ollama, LM Studio, MLX) via Vercel AI SDK v6, combined with terminal coding agent support (Claude Code, Codex, Gemini CLI, Pi, OpenCode, Grok).
- **High-Performance Terminal Rendering**: Canvas/WebGL-accelerated xterm.js rendering pooled to a maximum of 5 active WebGL contexts, backed by a lock-free ring-buffer (`DormantRing`) for off-screen tabs.
- **Security-First Architecture**: Path authorization registries, OS keychain secret storage, SSRF-guarded HTTP proxying, sensitive file deny-listing, and explicit user-confirmation cards for mutating AI tool actions.

---

## 2. System Architecture Overview

Terax enforces a functional core and imperative shell pattern operating across two primary processes:

```mermaid
graph TD
    subgraph Frontend ["Frontend Webview (React 19 + TypeScript + Vite)"]
        UI["App Coordinator (App.tsx)"]
        Tabs["Tab State Manager (useTabs)"]
        TermModule["Terminal Subsystem (xterm.js + WebGL)"]
        EditModule["Editor Subsystem (CodeMirror 6)"]
        AiModule["AI Subsystem & Agent Engine (Vercel AI SDK v6)"]
        LspClient["LSP Client Protocol & UI"]
        GitModule["Git & Source Control UI"]
        AgentBridge["Agent Notification & Router Bridge"]
    end

    subgraph IPC ["Tauri v2 IPC Layer (JSON / Binary Channel)"]
        Commands["Tauri Commands (invoke)"]
        Channels["Streaming Channels (Channel<PtyEvent>)"]
        Events["App Events (emit/listen)"]
    end

    subgraph Backend ["Backend OS Host (Rust Core / src-tauri)"]
        PtyEngine["PTY Engine (portable-pty + ConPTY / Job Objects)"]
        FsEngine["FS Engine (tree, grep, search, mutate)"]
        GitEngine["Git Engine (git CLI wrapper)"]
        ShellEngine["Shell Execution (oneshot, bg task, agent shell)"]
        LspHost["LSP Host (Content-Length Framing + Process Lifecycle)"]
        NetProxy["AI HTTP Proxy (reqwest + SSRF Guard)"]
        SecretsEngine["Keychain Secrets (keyring crate)"]
        AgentDetector["Agent Signal Detector & OSC 777 Hooks"]
        WorkspaceRegistry["Workspace Authorization Registry"]
    end

    UI --> Commands
    TermModule <--> Channels
    AgentBridge <--> Events
    Commands --> WorkspaceRegistry
    WorkspaceRegistry --> FsEngine
    WorkspaceRegistry --> GitEngine
    WorkspaceRegistry --> ShellEngine
    WorkspaceRegistry --> PtyEngine
    Commands --> NetProxy
    Commands --> SecretsEngine
    Commands --> LspHost
    Commands --> AgentDetector
```

### Key Architectural Invariants
1. **Privilege Boundary**: All filesystem access, process spawning, Git commands, network requests, and OS key storage pass through registered Tauri `invoke()` commands in [`src-tauri/src/lib.rs`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src-tauri/src/lib.rs).
2. **Workspace Authorization**: All operations requiring current directory paths or tool execution pass through the `WorkspaceRegistry` in [`src-tauri/src/modules/workspace.rs`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src-tauri/src/modules/workspace.rs) to prevent unauthorized traversal.
3. **Tab Lifecycle Preservation**: Frontend tabs use a tagged union (`kind`: `terminal` | `editor` | `preview` | `markdown` | `ai-diff` | `git-diff` | `git-history` | `git-commit-file`). Switching tabs hides DOM nodes with CSS (`invisible pointer-events-none`) rather than unmounting them, ensuring streaming terminal output and dev servers remain active.

---

## 3. Backend Subsystem Architecture (Rust Core)

The backend code lives inside `src-tauri/src/` and is partitioned into domain-specific Rust modules under `src-tauri/src/modules/`.

```
src-tauri/src/
├── lib.rs                   # Tauri application builder, plugin registration & command router
├── main.rs                  # Process entry point
└── modules/
    ├── agent.rs             # Agent hook configuration (OSC 777) and spec registry
    ├── fs/                  # File system operations (tree, grep, file IO, mutate, search)
    ├── git/                 # Git command wrappers, diff, status, history
    ├── history/             # Persistent command history log
    ├── lsp/                 # Language server process hosting, framing, and environment resolution
    ├── net.rs               # AI HTTP client proxy & SSRF security guard
    ├── proc/                # Windows Job Objects & Unix process group management
    ├── pty/                 # PTY session management, shell init scripts, ConPTY locks
    ├── secrets.rs           # OS keychain storage (keyring crate)
    ├── shell/               # Subshell execution (one-shot, background process, persistent)
    └── workspace.rs         # Workspace authorization registry and path authorization
```

### 3.1 PTY Engine and Shell Integration (`pty/`)
- **PTY Session Management**: Manages long-lived interactive PTY sessions using `portable-pty`. Sessions are tracked in global state using `PtyState` (`RwLock<HashMap<u32, Session>>`).
- **Streaming Pipeline**: PTY output bytes are piped asynchronously from worker threads directly to the webview frontend via Tauri `Channel<PtyEvent>`.
- **Shell Bootstrapping & Markers**: Automatically injects init scripts ([`zshenv.zsh`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src-tauri/src/modules/pty/scripts/zshenv.zsh), [`zshrc.zsh`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src-tauri/src/modules/pty/scripts/zshrc.zsh), [`bashrc.bash`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src-tauri/src/modules/pty/scripts/bashrc.bash), [`init.fish`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src-tauri/src/modules/pty/scripts/init.fish), [`profile.ps1`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src-tauri/src/modules/pty/scripts/profile.ps1)) into spawned shells. These scripts emit:
  - `OSC 7`: Reports current working directory updates on navigation.
  - `OSC 133`: Emits markers for prompt start (`A`), command start (`B`), command execution (`C`), and exit status (`D`).
- **Windows ConPTY Protections**:
  - `SPAWN_LOCK`: Protects `openpty` + `spawn_command` against ConPTY race conditions that stall output pipes during rapid tab creation.
  - **Windows Job Objects**: Every Windows shell child process is assigned to a Job Object configured with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` to guarantee that entire process subtrees (e.g. `npm run dev`) terminate when Terax closes or crashes.

### 3.2 File System Engine (`fs/`)
- **Core Operations**: High-performance file reading, writing, stat checking, canonicalization, directory creation, renaming, and atomic deletion.
- **Search & Grep**: Integrates `ignore`, `grep-searcher`, `grep-regex`, and `nucleo-matcher` crates for ultra-fast, multi-threaded workspace file searches and content grepping, bypassing `.gitignore` files automatically.
- **Security Check**: Enforces canonical path checks against the `WorkspaceRegistry` to guarantee operations stay within authorized workspace root directories.

### 3.3 Shell & Process Execution (`shell/`)
- **One-shot Subshells** (`shell_run_command`): Used by AI agent tools to execute isolated shell commands. Executed via `$SHELL -lc` on Unix and `pwsh -NoProfile -Command` on Windows.
- **Persistent Agent Shells** (`shell_session_*`): Maintains persistent agent shell sessions preserving environment variables across calls.
- **Background Tasks** (`shell_bg_*`): Manages long-running background tasks (e.g. dev servers) with bounded ring-buffer log capturing to prevent memory exhaustion.

### 3.4 Language Server Host (`lsp/`)
- **Dumb JSON-RPC Host**: Rust provides a pure, zero-overhead process runner and Content-Length byte framer ([`lsp/framing.rs`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src-tauri/src/modules/lsp/framing.rs)). Protocol logic stays entirely in TypeScript.
- **Environment & PATH Resolution**: Captures login shell environment ([`lsp/env.rs`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src-tauri/src/modules/lsp/env.rs)) to ensure GUI launches on macOS locate binary paths installed via Homebrew, nvm, asdf, or cargo.
- **Process Group Isolation**: Subprocesses run in dedicated Unix process groups to ensure language servers and all spawned child processes (such as `cargo check` macro expansion workers) are killed cleanly on shutdown.

### 3.5 Network & AI Proxy (`net.rs`)
- **SSRF Guard & HTTP Client**: Routes AI provider requests through `reqwest` in Rust.
- **Security Safeguard**: Restricts outbound connections, validates URL schemes (`http`/`https`), blocks private network ranges when proxying external APIs, and sanitizes Host headers to eliminate webview SSRF vulnerabilities.

### 3.6 Secret Key Storage (`secrets.rs`)
- **OS Keychain Integration**: Uses the `keyring` crate to store API keys securely in macOS Keychain or Windows Credential Manager under the service name `terax-ai`.
- **Linux Fallback**: Implements an encrypted file-based key store for Linux environments missing DBus SecretService.

### 3.7 Terminal Coding Agent Subsystem (`agent.rs`)
- **Detection Engine**: Scans incoming PTY output streams for process boundaries (`OSC 133;C;`) and hook signals (`OSC 777`).
- **Hook Integration**: Manages atomic injection of hooks for terminal agents including Claude Code, Codex, Gemini CLI, Pi, OpenCode, and Grok. Hooks trigger structured state transitions (`started`, `working`, `attention`, `finished`, `exited`) sent via `terax:agent-signal` events.

---

## 4. Frontend Subsystem Architecture (React 19 Webview)

The frontend is structured in [`src/modules/`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src/modules) with self-contained feature barrels.

```
src/
├── app/
│   ├── App.tsx             # Root coordinator component
│   └── components/         # App-level layout structures
├── modules/
│   ├── agents/             # Terminal agent detection, launcher panel & bell UI
│   ├── ai/                 # Vercel AI SDK engine, sub-agents, composer & tools
│   ├── command-palette/    # Modal command palette & keyboard shortcuts
│   ├── editor/             # CodeMirror 6 editor stack, Vim mode & themes
│   ├── explorer/           # Workspace file tree with Material icons
│   ├── git-history/        # Commit graph visualization & commit file diffs
│   ├── header/             # Navigation header, search target router & CSD
│   ├── lsp/                # LSP client protocol, definition picker & diagnostics
│   ├── markdown/           # Markdown live viewer tab
│   ├── preview/            # Localhost dev-server preview tab
│   ├── settings/           # Settings store & deep-linking settings window
│   ├── shortcuts/          # Global keyboard shortcuts registry
│   ├── sidebar/            # Collapsible side panels (Explorer, Git, History)
│   ├── source-control/     # Git staging, diff, and commit workflow
│   ├── spaces/             # Multi-project workspace context switcher
│   ├── statusbar/          # Dynamic bottom status bar & AI status
│   ├── tabs/               # Tab management state & tagged union logic
│   ├── terminal/           # xterm.js stack, renderer pool & DormantRing
│   ├── theme/              # Central CSS theme engine & custom palette validator
│   ├── updater/            # Tauri auto-updater dialog
│   └── workspace/          # Local & WSL workspace distros engine
```

### 4.1 Application Coordinator (`App.tsx`)
- Orchestrates global application state, tab synchronization, shortcut listeners, active theme application, live context snapshot bridges, and modal notifications.
- Dynamically loads launch directories and initial command-line file arguments parsed from process launch parameters.

### 4.2 Terminal System (`modules/terminal/`)
- **WebGL Rendering**: Employs `@xterm/xterm` paired with `@xterm/addon-webgl` for hardware-accelerated rendering.
- **Slot Pooling**: Limits active WebGL contexts to a maximum of 5 concurrent instances (`rendererPool.ts`). Hidden terminal tabs yield their WebGL contexts while maintaining buffer states.
- **DormantRing**: Unbound hidden terminals write incoming data streams into a 1 MiB `DormantRing` buffer. Output is lazily replayed only when the user selects the tab, avoiding expensive off-screen DOM serializations and preventing TUI repainting glitches.

### 4.3 Code Editor System (`modules/editor/`)
- **CodeMirror 6 Core**: Powered by a customizable CodeMirror 6 assembly supporting language syntax highlighting, vim bindings (`@replit/codemirror-vim`), fold guards, and line numbers.
- **File Integrity & Format-on-Save**: Performs disk modification timestamp (`mtime`) checks on file save. If an external process modified the file, Terax prompts the user with an overwrite confirmation toast. Supports configurable external formatters (e.g. `prettier`, `biome`, `rustfmt`, `gofmt`, `ruff`).
- **AI Autocomplete**: Renders non-intrusive inline completion ghosts driven by multi-line indentation parsing (`lib/autocomplete/`).

### 4.4 AI Subsystem (`modules/ai/`)
- **BYOK Multi-Provider Architecture**: Powered by Vercel AI SDK v6 (`ai`, `@ai-sdk/*`). Supports custom OpenAI-compatible endpoints alongside major cloud and local LLM providers.
- **Agent Loop & Sub-Agents**: Operates an interactive agent execution loop (`lib/agent.ts`). Main agents can delegate specialized tasks to isolated sub-agents ([`agents/registry.ts`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src/modules/ai/agents/registry.ts)).
- **Live Context Bridge**: Captures active terminal buffers (last 300 lines), active editor selections, open tabs, and file trees in real time without continuous snapshot overhead.
- **Tool Confirmation & Security**: Read-only tools (`read_file`, `list_directory`, `fs_search`, `fs_grep`) run automatically. Mutating tools (`write_file`, `create_directory`, `rename`, `delete`, `run_command`, `shell_session_run`, `shell_bg_spawn`) pause for explicit user authorization in the UI.

### 4.5 Language Server Protocol Client (`modules/lsp/`)
- **Multi-Server Client**: Wraps `codemirror-languageserver` to support language servers including `typescript-language-server`, `rust-analyzer`, `pyright`, `ruff`, and `gopls`.
- **Refcount Lifecycle**: Manages server lifecycles automatically: spawns on document open, refcounts active documents, and shuts down after 3 minutes of inactivity.

---

## 5. End-to-End Data Flow and Sequences

### 5.1 Interactive Terminal PTY Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Webview as React (TerminalStack / xterm.js)
    participant IPC as Tauri Channel IPC
    participant RustPTY as Rust PtyState (portable-pty)
    participant Shell as OS Subshell (zsh / bash / pwsh)

    User->>Webview: Keystroke in Terminal
    Webview->>RustPTY: pty_write(id, bytes) via invoke()
    RustPTY->>Shell: Standard Input Write
    Shell-->>RustPTY: Standard Output Read (OSC 7 / 133 / text)
    RustPTY-->>IPC: Channel<PtyEvent>::send(Output)
    IPC-->>Webview: On PTY Event Data Listener
    alt WebGL Slot Active
        Webview->>Webview: Render directly to Canvas WebGL
    else Tab Hidden / Dormant
        Webview->>Webview: Append to DormantRing Buffer
    end
```

### 5.2 AI Agent Execution with Security Tool Approval

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Composer as AI Composer UI
    participant AgentEngine as AI Agent Engine (Vercel SDK)
    participant Proxy as Rust AI Proxy (net.rs)
    participant LLM as External Provider (Anthropic / OpenAI)
    participant Security as Security Deny-List (security.ts)
    participant ToolCard as Interactive Confirmation Card
    participant RustFS as Rust FS Engine

    User->>Composer: Prompt: "Refactor database client in src/db.ts"
    Composer->>AgentEngine: Submit Prompt with Live Context
    AgentEngine->>Proxy: AI Stream Request (ai_http_stream)
    Proxy->>LLM: Secure HTTPS API Call
    LLM-->>AgentEngine: Tool Call: write_file("src/db.ts", contents)
    AgentEngine->>Security: Validate Path ("src/db.ts")
    Security-->>AgentEngine: Path Approved (Not in Secret Deny-List)
    AgentEngine->>ToolCard: Intercept & Pause Execution (needsApproval)
    ToolCard-->>User: Display Diff Preview & Approve/Reject Buttons
    User->>ToolCard: Click "Approve"
    ToolCard->>RustFS: fs_write_file("src/db.ts", contents)
    RustFS-->>AgentEngine: Write Succeeded
    AgentEngine->>Proxy: Submit Tool Output to LLM
    Proxy->>LLM: Next Agent Step Request
    LLM-->>Composer: Complete Response Stream
```

---

## 6. Security Model and Boundaries

Terax enforces security across multiple isolation barriers:

```
+-------------------------------------------------------------------------+
|                           User Webview Context                          |
|  - No Node.js environment                                               |
|  - No direct FS, Process, or Network sockets                            |
+-------------------------------------------------------------------------+
                                    |
                        Tauri IPC Command Gate
                                    |
+-------------------------------------------------------------------------+
|                         Security Verification                           |
|  1. Workspace Registry Gate: Is path within authorized root?           |
|  2. Secret Deny-List Gate: Does path match sensitive file patterns?    |
|  3. SSRF Guard: Is destination URL safe and validated?                  |
+-------------------------------------------------------------------------+
                                    |
+-------------------------------------------------------------------------+
|                            Rust OS Execution                            |
|  - Process Group / Windows Job Object Isolation                         |
|  - OS Keychain API (Service: terax-ai)                                  |
+-------------------------------------------------------------------------+
```

### Security Directives
1. **Secret Deny-List Guard**: Blocks read and write operations targeting sensitive files (`.env*`, `.ssh/`, AWS credentials, keychain directories, SSH keys) across all filesystem commands and AI tool invocation paths ([`src/modules/ai/lib/security.ts`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src/modules/ai/lib/security.ts)).
2. **SSRF Guard**: Proxies all AI HTTP calls through Rust using a strict HTTP client ([`src-tauri/src/modules/net.rs`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src-tauri/src/modules/net.rs)). Blocks requests targeting forbidden IP ranges, metadata endpoints, and non-HTTP protocols.
3. **Workspace Authorization Registry**: Maintains a strict registry of allowed roots (`workspace_authorize`). Prevents directory traversal outside approved project boundaries ([`src-tauri/src/modules/workspace.rs`](file:///Users/cra/ph-wip/ph-testing-projects/terax-ai-worktrees/slot-3/src-tauri/src/modules/workspace.rs)).
4. **Tool Approval Enforcement**: Enforces user confirmation cards for destructive actions (`write_file`, `delete`, `run_command`, `shell_session_run`). Edits open interactive side-by-side diff previews before modifying disk state.

---

## 7. Performance Invariants and Memory Architecture

Terax maintains extreme performance standards across all subsystems:

- **Minimal Executable Footprint**: Production builds use Link-Time Optimization (`lto = "fat"`), `opt-level = "s"`, symbol stripping (`strip = true`), and panic abortion (`panic = "abort"`), resulting in an installer footprint of ~7-8 MB.
- **Terminal WebGL Renderer Pooling**: Limits active WebGL rendering instances to a maximum pool of 5 (`rendererPool.ts`). Inactive background terminal tabs release WebGL contexts while buffering streaming output into an in-memory `DormantRing`.
- **Lazy Module Bundling**: Features like CodeMirror language grammars, markdown preview renderers, and LSP client libraries are loaded lazily via Vite dynamic imports to keep the initial application bundle lean.
- **Conflict-Free File Handling**: File writes verify disk timestamps (`mtime`) before saving to prevent silent concurrent overwrites. Large files (>10 MB) prompt confirmation before opening, and syntax highlighting is disabled above 4 MB to prevent UI freezes.

---

## 8. Cross-Platform Abstraction Layer

Terax runs seamlessly on macOS, Linux, and Windows:

| Platform Subsystem | macOS | Linux | Windows |
| :--- | :--- | :--- | :--- |
| **Window Frame & CSD** | Native traffic lights with overlay titlebar (`Overlay`). | Custom client-side decorations (CSD) with custom `WindowControls`. | Custom window frame via `WindowControls` component. |
| **Shell Integration** | `zsh`, `bash`, `fish` with injected init scripts. | `zsh`, `bash`, `fish` with injected init scripts. | `pwsh.exe` (PS7+) / `powershell.exe` with ConPTY wrapper script. |
| **Process Lifecycle** | Process cleanup handled via `Drop` implementation in Rust. | Subprocesses run in dedicated Unix process groups. | Subprocesses bound to per-session Windows **Job Objects**. |
| **Secret Storage** | macOS Keychain via `apple-native` keyring backend. | File-backed secret store fallback. | Windows Credential Manager via `windows-native` keyring backend. |
| **Path Normalization** | Posix forward slashes (`/`). | Posix forward slashes (`/`). | Drive letter normalization (`C:/Users/...`) and slash conversion. |
