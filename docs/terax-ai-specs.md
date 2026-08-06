# Terax specification

Consolidated product and technical specification for Terax, derived from the codebase at version `0.8.6`.

This document describes **what the system is and what it guarantees**. `TERAX.md` at the repo root is the living architecture doc and remains the source of truth for how to change the code; the guides under `docs/architecture/` elaborate on individual subsystems. If anything here conflicts with `TERAX.md`, `TERAX.md` wins.

- Product name: **Terax**
- Bundle identifier: `app.crynta.terax`
- License: Apache-2.0
- Repository: `crynta/terax-ai`
- Package manager: **pnpm** (never npm/npx/yarn)

---

## 1. Product definition

Terax is an open-source, AI-native terminal emulator and agentic development environment (ADE). It pairs a native PTY backend with an integrated editor, file explorer, source control, web preview, and a first-class AI agent system that runs on the user's own API keys or fully local models.

### 1.1 Design principles

These five principles frame every scope and implementation decision.

1. **AI as a native primitive.** Agents, tools, autocomplete, and voice are part of the terminal surface, not a panel bolted on.
2. **Lightweight always.** Approximately 7-8 MB on disk. Every dependency is justified. Unused features consume zero resources.
3. **Terminal-first.** xterm.js correctness, PTY fidelity, and TUI app compatibility are non-negotiable.
4. **Cross-platform parity.** macOS, Linux, Windows, and WSL. No platform-specific exclusives.
5. **Security by default.** Path guards, SSRF protection, OSC trust gating, and IPC sandboxing are on out of the box.

### 1.2 Non-goals

- Not an IDE replacement. Debuggers, refactoring engines, and IDE-scale project search are out of scope.
- Not a browser. The preview surface is scoped to local dev servers and lightweight document viewing.
- Not a document workspace. Notebooks and document hosting are out of scope.
- No telemetry, no analytics, no accounts. Terax is BYOK and offline-respectful.
- No extension marketplace at IDE scale. Narrowly scoped AI tool and skill bundles may happen; arbitrary UI extensions will not.

### 1.3 Quality bar

A change ships only if it satisfies all of the following, not just "it works":

- **Correctness**: edge cases, failure modes, and concurrent access are handled.
- **Performance**: RAM cost, IPC round-trips, redundant requests, re-renders, and dependency weight are all accounted for.
- **Security**: every boundary (IPC, fs, network, AI tool surface) validates its input. The secret-path deny-list applies on read and write and is never bypassed.
- **UI/UX**: every state and detail is considered.
- **Architecture**: new logic lives in pure, dependency-light functions (functional core); Tauri commands and React components stay thin (imperative shell).

---

## 2. System architecture

### 2.1 Two-process model

Terax runs as two processes with a single hard boundary between them.

```
+-------------------------------------------------------------+
|  Webview (src/)                                             |
|  React 19 + TypeScript + Tailwind v4                        |
|  xterm.js (WebGL) | CodeMirror 6 | AI SDK v6                |
|                                                             |
|  No direct access to FS, processes, shells, or sockets.     |
+---------------------------+---------------------------------+
                            |
                    invoke() / Channel<T> / emit()
                            |
+---------------------------v---------------------------------+
|  Rust host (src-tauri/)                                     |
|  Tauri 2                                                    |
|                                                             |
|  pty | fs | git | shell | lsp | net | secrets | workspace   |
|  agent | history | proc                                     |
|                                                             |
|  Owns every OS capability. Every command is validated.      |
+-------------------------------------------------------------+
```

The webview never touches the file system, processes, or shells directly. Untrusted input (terminal escape sequences, file content, AI tool results) is parsed and validated in Rust or in carefully scoped frontend code, never executed by the renderer.

### 2.2 Technology stack

| Layer | Technology |
| --- | --- |
| Shell / host | Tauri 2, Rust (edition 2021) |
| PTY | `portable-pty` 0.9, ConPTY on Windows |
| Search | `ignore`, `grep-regex`, `grep-searcher`, `globset`, `nucleo-matcher` |
| Network | `reqwest` with `rustls-tls` |
| Secrets | `keyring` 3.6 (apple-native / windows-native, file fallback on Linux) |
| UI | React 19, TypeScript 6, Vite 8 (rolldown), Tailwind v4 |
| Terminal | `@xterm/xterm` 6 with WebGL, fit, search, serialize, web-links addons |
| Editor | CodeMirror 6, `@replit/codemirror-vim`, `@codemirror/merge` |
| AI | Vercel AI SDK v6 (`ai`), `@ai-sdk/*` provider packages |
| State | Zustand, `tauri-plugin-store` |
| Components | shadcn/ui (`radix-luma` style, `mist` base), AI Elements, hugeicons |

Frontend size: roughly 66k lines across 443 TypeScript/TSX files. Rust host: roughly 12.6k lines across 40 modules.

### 2.3 Frontend module layout

Single-window React app plus a separate Settings webview. Path alias `@/*` maps to `src/*`; imports are always `@/...`, never relative across modules. Each module under `src/modules/` is self-contained, exports a thin barrel from `index.ts`, and owns its hooks under `lib/`.

`App.tsx` is a coordinator only. New features go inside the appropriate `modules/<area>/`.

| Module | Responsibility |
| --- | --- |
| `terminal/` | xterm mounting, pane tree, renderer pool, OSC handling, block mode |
| `editor/` | CodeMirror stack, diffs, autocomplete, formatting, themes |
| `explorer/` | File tree, icons, fuzzy search, inline rename, context actions |
| `tabs/` | Tab list and active id (source of truth), workspace cwd derivation |
| `spaces/` | Named workspaces/projects with per-space tab persistence |
| `header/` | Top bar, inline search, custom window controls |
| `statusbar/` | Bottom bar, cwd breadcrumb, AI and LSP indicators |
| `sidebar/` | Activity bar and collapsible side panels |
| `source-control/` | Git status, stage, commit, diff workflow |
| `git-history/` | Commit graph rail, refs, per-commit file diffs |
| `preview/` | Auto-detected dev-server preview tab |
| `markdown/` | Markdown preview renderer |
| `lsp/` | Opt-in language server support |
| `ai/` | Agent, tools, sessions, composer, autocomplete, voice |
| `agents/` | Launching and notification routing for built-in and terminal agents |
| `command-palette/` | Modal command palette |
| `shortcuts/` | Keymap registry and global shortcut dispatch |
| `settings/` | Preference store and settings window |
| `theme/` | Theme engine, presets, custom themes, background images |
| `workspace/` | Local and WSL workspace environment switching |
| `updater/` | Auto-updater UI |

---

## 3. Platform and distribution

| Platform | Minimum | Window chrome | Packaging |
| --- | --- | --- | --- |
| macOS | 13.0 | `titleBarStyle: Overlay`, `hiddenTitle`, native traffic lights | `.dmg` / `.app`, entitlements, notarization-ready |
| Linux | webkit2gtk 4.1, GTK 3 | `decorations: false` + `transparent: true`, custom controls | `.deb`, `.rpm`, AppImage (bundles media framework), AUR (`terax-bin`), Nix flake |
| Windows | WebView2 (download bootstrapper) | Custom `WindowControls` | NSIS, `currentUser` install mode (no admin), Authenticode-signed via SignPath |

WSL is a first-class workspace environment on Windows, not a wrapped subprocess. Distro names are validated before being spliced into `\\wsl.localhost\<distro>\` UNC paths (rejecting `..`, separators, `:`, `?`, `*`, control bytes, and empty names).

**Updates.** `tauri-plugin-updater` with a minisign public key; the release manifest is served from `https://github.com/crynta/terax-ai/releases/latest/download/latest.json`. Updater artifacts are generated per release and re-signed after Authenticode signing on Windows.

**File associations.** Terax registers as an editor for roughly 60 text and source extensions. On macOS, "Open With" arrives via `RunEvent::Opened`; paths are canonicalized so the `/tmp` to `/private/tmp` symlink cannot defeat path dedupe against a CLI launch. On Windows, an installer hook adds Explorer context-menu integration.

---

## 4. Functional specification

### 4.1 Terminal

- Native PTY sessions via `portable-pty`, managed by `PtyState` (`RwLock<HashMap<id, Session>>`). Output streams to the webview over a Tauri `Channel<PtyEvent>`.
- Supported shells: zsh, bash, fish, pwsh, PowerShell 5.1, cmd. Windows shell priority is `pwsh.exe`, then `powershell.exe`, then `cmd.exe` (no shell integration on cmd).
- xterm.js with the WebGL renderer, true color, link detection, inline search, and configurable font family/weight/size/letter-spacing/scrollback.
- Split panes: horizontal and vertical, with directional focus and swap. **Maximum 4 panes per tab** (`MAX_PANES_PER_TAB`), aligned with the renderer slot pool.
- Block mode: a GPU-accelerated block-based terminal with an editor-like command input, block decorations, history popover, path completion, and inline suggestions.
- Private tabs: the AI agent cannot read the buffer or context of a tab marked `private`.
- Terminal input sends `\r` (CR) for Enter, never `\n`, because PowerShell requires CR.

#### Shell integration

Shells are bootstrapped through injected init scripts in `src-tauri/src/modules/pty/scripts/`:

- Unix: `zshenv.zsh`, `zprofile.zsh`, `zlogin.zsh`, `zshrc.zsh`, `bashrc.bash`, plus `init.fish` installed to `~/.config/fish/conf.d/terax.fish`.
- Windows: `profile.ps1`, passed via `pwsh -NoLogo -NoExit -ExecutionPolicy Bypass -File <path>`, wrapping the user's existing `prompt` function after their `$PROFILE` runs.

Scripts emit **OSC 7** (cwd) and **OSC 133 A/B/C/D** (prompt boundaries and exit code) so the host tracks cwd and command boundaries without re-parsing the prompt. Fish 4.0+ writes its own OSC 133 markers, so Terax sets `fish_features=no-mark-prompt` and re-asserts its own prompt via `-C` to avoid doubling.

`pty/shell_init.rs` is split into `#[cfg(unix)]` and `#[cfg(windows)]` modules; platform-specific code belongs in the matching arm.

#### Renderer pool invariants

- Slot pool capacity is **5** (`POOL_MAX_SIZE`); one idle slot is kept warm; stale slots are reaped after 10 s stale plus a 45 s grace.
- A hidden leaf with a foreground job (OSC 133 C..D, an agent signal, or `pty_has_foreground_job`) keeps its live grid parked with rendering paused via `display:none`.
- An idle hidden leaf releases its slot; its buffer is retained and serialized lazily only when another leaf steals the slot.
- **Never serialize a leaf that is mid-command.** Replaying incremental TUI repaints over a snapshot corrupts full-screen agents.
- The `DormantRing` (1 MiB byte cap, 16 KiB blocks, no terminal reset on overflow) buffers bytes only for leaves whose slot was stolen or never bound.

#### Windows process lifetime

- ConPTY requires `SPAWN_LOCK` (a Mutex) around `openpty + spawn_command` in `session.rs`. Concurrent spawns otherwise leave one PTY with a stalled output pipe.
- Each ConPTY child is assigned to a per-session **Job Object** with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` (`pty/job.rs`). When the handle drops, the kernel kills every descendant of the shell. Without it, Windows orphans the process subtree because `TerminateProcess` only kills the immediate child.
- macOS and Linux rely on `Drop for Session` calling `killer.kill()`.

### 4.2 Tabs, panes, and spaces

Tabs are a tagged union on `kind` and are **never unmounted on switch**; they are hidden with `invisible pointer-events-none` so PTYs and dev servers keep streaming in the background.

| `kind` | Contents |
| --- | --- |
| `terminal` | Pane tree, active leaf, optional block mode, optional private flag, optional custom title |
| `editor` | Path, dirty flag, transient preview flag, optional language override |
| `preview` | Dev-server or external URL |
| `markdown` | Rendered markdown path |
| `ai-diff` | Original vs proposed content, approval id, `pending`/`approved`/`rejected` status |
| `git-diff` | Repo root, path, `-`/`+` mode, rename origin |
| `git-history` | Repo root |
| `git-commit-file` | Repo root, sha, subject, path, rename origin |

`useTabs` is the source of truth for the tab list and active id. `useWorkspaceCwd` derives the explorer root and the inherited cwd for new tabs from the active tab. Tabs restored from disk are marked `cold` and rendered as placeholders until activated.

**Spaces** are named workspaces (name, root, environment, color) with per-space tab persistence and a switcher.

### 4.3 Code editor

- CodeMirror 6; `EditorStack` mirrors `TerminalStack`. Vim mode is available.
- Buffers live in LF space; the original EOL is detected by majority vote (`lib/eol.ts`) and restored on save. Indent unit and tab size are detected per file (`lib/indent.ts`) through a per-pane compartment.
- Saves are conflict-checked against the disk mtime returned by `fs_read_file`/`fs_write_file`. A mismatch raises a warning toast with an explicit Overwrite action; there is never silent last-writer-wins.
- File size policy: the Rust read cap is 10 MB (`MAX_READ_BYTES`), over which the UI offers "Open anyway" up to a hard cap of 50 MB (`FORCE_READ_LIMIT`). Above 4 MB (`SYNTAX_MAX_BYTES`) syntax highlighting and LSP stay off. Diff panes fall back to a plain view above 256 KB per side.
- Search: Cmd-F routes to CodeMirror's own find/replace/regex panel when an editor tab is active; Ctrl-G opens go-to-line.
- Format on save: `FORMATTERS` registry covering biome, prettier, ruff, rustfmt, gofmt, clang-format, shfmt, `zig fmt`, plus a custom `{file}` command template. `resolveFormatter` applies per-language overrides over the global default, and a global external default only runs on languages its tool understands.
- Diff panes resolve the language before mounting CodeMirror; a late compartment reconfigure leaves merge-view deleted-chunk widgets unhighlighted.
- Markdown editing is GFM based, with fenced-code highlighting through the shared lazy language registry, Cmd/Ctrl+Click URLs, and clickable task checkboxes, all inside the lazy markdown chunk.
- Editor theme is decoupled from the app theme. The `editorTheme` pref is `"auto" | EditorThemeId` (default `"auto"`); in auto mode the editor follows the active app theme's `editorTheme[mode]` pairing. Editor font size (`editorFontSize`) is independent of `terminalFontSize`.

#### AI inline completion

- Sends the buffer's indent unit with the request and normalizes unambiguous tab/space mismatches in responses.
- Trigger is `auto` or `manual`, with `editor.aiComplete` and `editor.codeComplete` shortcuts guarded to editor tabs so the keys fall through to terminals. Tab accepts an open completion popup before the ghost.
- Multi-line ghosts render first-line-inline plus a block widget below the line, never inline `<br>`s. A closers-only line suffix is hidden and re-appended after the block so the preview equals the accept result; a line suffix with real code caps the ghost to one line.
- Suggestions echoing the recent prefix are dropped; multi-line suggestions and closing brackets never start on a line ending with `;`; closer-only lines are reindented from the previous line.

### 4.4 File explorer

Material/Catppuccin icon theme with full file-type coverage, fuzzy search, keyboard navigation, inline rename, context actions, optional git decorations, and optional hidden-file display. Files and selections can be attached directly to the AI composer. Path handling is backslash-aware.

### 4.5 Source control and git history

Full git surface through the Rust `git::commands::*` module, all gated by the workspace authorization registry: status, diff, staged/unstaged diff content, stage, unstage, discard, commit, fetch, pull (fast-forward only), push, log, show commit, per-commit file lists and diffs, panel snapshot, repo resolution, remote URL, branch list, and checkout.

The UI provides stage/unstage by file or hunk, commit with Cmd/Ctrl+Enter, upstream-aware push, branch display including detached HEAD, a commit graph with lane rendering for merges and branches, commit search and filter, and click-through to the remote commit page.

### 4.6 Web preview and markdown

A status-bar pill suggests opening a preview when a localhost URL is detected in terminal output. External URLs render in a native child webview. Image and PDF viewers and a markdown preview renderer are included. The preview surface is sandboxed.

### 4.7 Language servers (LSP)

Opt-in and zero cost until enabled: no process, no PATH check, and nothing in the eager bundle beyond a roughly 14.5 kB shell.

- The Rust side is a dumb JSON-RPC pipe: Content-Length framing plus process lifecycle (`lsp/framing.rs`, pure and tested). Protocol intelligence lives on the frontend.
- Binaries resolve via the captured login-shell environment (`lsp/env.rs`); GUI apps get a bare PATH on macOS. Spawn cwd is gated through the workspace registry.
- Root detection walks up to markers but **never to or above `$HOME`**. No root marker means no session; a dirname fallback once spawned a server per directory and burned gigabytes.
- Resource invariants: hard cap of **4 sessions per server preset**, idle shutdown after **3 minutes**, crash backoff of 2 s / 10 s / 30 s, and give-up plus a toast with the stderr tail after **3 crashes in 5 minutes**. Per-preset `initializationOptions` stay lean (rust-analyzer: `cachePriming` off with a bounded LRU; tsls: capped `maxTsServerMemory`).
- Sessions are keyed by (server, workspace root) and refcount open documents. Unix servers run in their own process group and are group-killed so cargo check and proc-macro children die with the server; Windows children get a `proc::job::ProcessJob`. All sessions are killed on `RunEvent::Exit`.
- Client is `codemirror-languageserver` behind a lazy import, subclassed to add didClose/didSave/shutdown, `textDocument/references` (Shift-F12), and the `publishDiagnostics` capability the library omits (tsls sends no diagnostics without it).
- Presets include typescript, rust-analyzer, pyright, ruff, and gopls; custom stdio servers are configurable in Settings. When several presets claim one language, `serverForLanguage` prefers the enabled candidate.
- `vscode-languageserver-protocol` is aliased to a 4-enum shim in `vite.config.ts`, saving roughly 117 kB. WSL workspaces are excluded for now.

### 4.8 Themes and customization

- Custom theme engine (no `next-themes`). `ThemeProvider` plus `applyTheme` write CSS variables.
- 15 built-in presets: terax-default, claude, kanagawa, kanagawa-dragon, tokyo-night, catppuccin, rose-pine, everforest, nord, gruvbox, dracula, solarized, tide, sage, caffeine. Each may declare an `editorTheme` pairing.
- User themes are created in-app, validated (`validateTheme.ts`), and importable/shareable.
- Background images with adjustable opacity and blur via `bgImageStore.ts` and `SurfaceLayer`.
- The xterm color palette is driven by the central theme engine, not a local table.

### 4.9 Shortcuts and command palette

A single keymap registry (`shortcuts.ts`) defines **44 rebindable actions** across command palette, settings, tab lifecycle, pane splits/focus/swap, terminal control, block navigation, tab and space navigation, search, AI toggles, sidebar and explorer focus, zoom, zen mode, and editor actions. Handlers live in `App.tsx` and are passed by id. Modifier matching is `metaKey || ctrlKey` for cross-platform Cmd/Ctrl. Bindings persist in `prefs.shortcuts`.

The command palette (`cmdk`) exposes actions and navigation, including content search.

---

## 5. AI subsystem

BYOK only. No Terax account, no proxied inference, no telemetry.

### 5.1 Providers and models

**13 providers.** Cloud: OpenAI, Anthropic, Google, xAI, Cerebras, Groq, DeepSeek, Mistral, OpenRouter, plus OpenAI-compatible for any custom base URL. Local / offline (key-optional, model id supplied at runtime): LM Studio, MLX, Ollama.

The registry in `src/modules/ai/config.ts` carries **46 curated models** with per-model capability scores (intelligence, speed, cost on a 1-5 scale), tags (`vision`, `reasoning`, `tools`, `coding`), temperature support, and context limits (`MODEL_CONTEXT_LIMITS`, defaulting to 128k when unlisted).

- `DEFAULT_MODEL_ID` is `gpt-5.4-mini`.
- `DEFAULT_AUTOCOMPLETE_MODEL` is a per-provider map; the default autocomplete provider is Cerebras.
- Named custom endpoints (`CustomEndpoint`: id, name, base URL, model id, context limit) surface as `compat-<endpointId>` model ids, with a one-shot migration from the legacy single OpenAI-compatible config.

### 5.2 Key storage

API keys live in the OS keychain through the `keyring` crate, under service constant `KEYRING_SERVICE = "terax-ai"` with one account per provider. The frontend reads and writes them exclusively through `secrets_get`, `secrets_set`, `secrets_delete`, and `secrets_get_all`. Keys are **never** persisted to disk, the settings store, or `localStorage`. Linux uses a file-based fallback gated behind `#[cfg(target_os = "linux")]`.

### 5.3 Agent loop

`lib/agent.ts` builds an `Experimental_Agent` with `stopWhen: stepCountIs(MAX_AGENT_STEPS)` where `MAX_AGENT_STEPS = 24`, using the system prompt from `config.ts`. Provider branching happens here; the `Agent` / `DirectChatTransport` shape must be preserved because the rest of the system depends on AI SDK v6 chat semantics. Provider SDKs are lazy-imported and each gets its own bundle chunk so unused providers cost nothing.

`prepareAgentPrompt` assembles the system messages (stable system prompt, optional plan instructions) and history. For Anthropic it stamps `cacheControl: { type: "ephemeral" }` on the system message and the last history message to enable prompt caching.

All provider traffic is proxied through the Rust host (`ai_http_request`, `ai_http_stream`) rather than issued from the webview.

### 5.4 Tools

Tools are assembled by `buildTools(ctx)` from per-area builders. The model sees absolute paths only after they are resolved against the active terminal's cwd.

| Tool | Area | Approval |
| --- | --- | --- |
| `read_file` | fs | auto |
| `list_directory` | fs | auto |
| `grep` | search | auto |
| `glob` | search | auto |
| `get_terminal_output` | terminal | auto |
| `suggest_command` | terminal | auto |
| `open_preview` | terminal | auto |
| `read_agent_output` | agent | auto |
| `todo_write` | todo | auto |
| `run_subagent` | subagent | auto |
| `write_file` | fs | **required** |
| `create_directory` | fs | **required** |
| `edit` | edit | **required** |
| `multi_edit` | edit | **required** |
| `bash_run` | shell | **required** |
| `bash_background` | shell | **required** |
| `bash_logs` / `bash_list` / `bash_kill` | shell | auto (management of already-approved processes) |
| `spawn_coding_agent` | agent | **required** |
| `send_to_agent` | agent | **required** |

Approval-gated tools pause the AI SDK on tool-call and surface a `tool-approval-request` part that the UI renders as a confirmation card. Auto-send after approval uses `lastAssistantMessageIsCompleteWithApprovalResponses`.

`edit` and `multi_edit` additionally enforce a **read-before-edit invariant**: the model must have called `read_file` on the path earlier in the session.

### 5.5 Edit diffs

AI-proposed edits open in a side-by-side diff tab (`ai-diff` kind). The user accepts or rejects per hunk before the write tool actually runs. The tab carries the approval id used to resolve the AI SDK approval, so the diff review is the approval surface, not a separate confirmation.

### 5.6 Sub-agents and custom agents

`agents/registry.ts` defines named sub-agents with their own system prompts and tool subsets, invoked by the main agent through `run_subagent`. Built-in types: **explore**, **code-review**, **security**, and **general**, all restricted to the read-only tool set. Users can define custom agents with their own system prompt and tool subset.

### 5.7 Sessions and persistence

Conversations are organized into named sessions persisted via `tauri-plugin-store` at `terax-ai-sessions.json` (session list, `activeId`, and per-session `messages:<id>` keys).

`chatStore.ts` keeps a module-scoped `Map<sessionId, Chat<UIMessage>>`. `getOrCreateChat(apiKey, sessionId)` lazily constructs a `Chat`, seeded from a hydration map populated by a single `hydrateSessions()` call from `App.tsx`. `AgentRunBridge` mirrors active-session messages to disk on every change and derives titles from the first user message. Switching the API key wipes the chat map; sessions persist.

**Auto-compaction** (`lib/compact.ts`) keeps the tail of the conversation (`KEEP_TAIL = 24` messages) intact and elides older tool results in place, marking them `__elided` with a pointer back to the prior tool call in history.

### 5.8 Composer

`lib/composer.tsx` is a React context providing shared input state (text, attachments, voice) for the docked `AiInputBar`, the mini window, and any other surface.

- Attachments come in `image`, `text-file`, and `selection` kinds. Selections arrive through `useChatStore.attachSelection(text, source)`, are drained into chips rather than pasted into the textarea, and are wrapped as `<selection source="terminal|editor">...</selection>` blocks at submit.
- Composer derives `isBusy` from `agentMeta.status` so it can mount before sessions hydrate.
- Input affordances: `#handle` for snippets, `@path` for workspace files, and slash commands (`/init`, `/plan`, `/claude-code`, and more), wrapped with a command marker at submit.
- Voice input is a streamed transcription pipeline, toggled from the composer. STT providers are configurable (Groq Whisper models or a local whisper.cpp base URL).

`AiComposerProvider` is mounted **unconditionally** at the `App.tsx` root. A conditional wrapper would change the parent element type when keys load, remounting the entire tree and re-spawning every PTY the moment `getAllKeys()` resolves.

### 5.9 Live context bridge

`App.tsx` calls `setLive({ getCwd, getTerminalContext, ... })` so tools can read the currently active terminal's cwd and the **last 300 lines** of its buffer. This is lazy by design; nothing is pre-snapshotted. Tabs marked `private` are excluded.

### 5.10 Plan mode, todos, and skills

- **Plan mode** generates a multi-step plan and confirms it before execution, surfaced through `planStore.ts` and `PlanDiffReview.tsx`.
- **Todos** are written by the `todo_write` tool and rendered in a `TodoStrip`.
- **Skills / snippets** are reusable prompt fragments and tool bundles surfaced in the composer via `snippetsStore.ts` and `SnippetPicker.tsx`.
- **Project memory**: `TERAX.md` at the workspace root is loaded as agent memory, the same way `AGENTS.md` / `CLAUDE.md` work for other tools.

### 5.11 External coding agents

The `agents/` module launches and manages terminal coding agents (Claude Code, Codex, Gemini CLI, Pi, OpenCode, Grok) alongside the built-in Terax agent.

- The header launcher persists per-agent start commands in preferences and atomically builds balanced one-to-four-pane tabs.
- A shared store (`agentStore.ts`) and router (`lib/route.ts`) apply one policy: suppress when focused and visible, OS-notify when unfocused, in-app toast when focused but hidden. Both terminal agents and the Terax agent feed the same router.
- Detection is Rust-side (`pty/agent_detect.rs`) on the PTY reader's byte filter, armed on `OSC 133;C;<cmd>` or self-armed by the marker, emitting `terax:agent-signal` transitions (`started`, `working`, `attention`, `finished`, `exited`). Transitions are driven only by OSC sequences, never raw output, so a repainting TUI never flaps. Cost is zero when no agent runs.
- Hook-backed agents converge on the same `OSC 777` marker, installed via `agent_enable_hooks(agent)` / `agent_hooks_status(agent)` with atomic writes that preserve foreign configuration and are idempotent, gated on `TERAX_TERMINAL`. Delivery differs per agent because only Claude's hook protocol can return terminal bytes in the hook response; Codex and Gemini hooks emit the marker from the hook command itself and print `{}` as a JSON no-op, and Pi uses an extension writing its marker to stdout. OpenCode and Grok use OSC 133 process-lifecycle detection without attention hooks.

---

## 6. IPC command surface

All 70+ commands are registered in `src-tauri/src/lib.rs`. Adding one requires: the `#[tauri::command]` function in the right module, registration in `generate_handler!`, a capability entry in `src-tauri/capabilities/default.json` if it uses a plugin API, a typed frontend wrapper in the matching `src/modules/<area>/lib/`, and passage through the existing guards if it touches fs, network, or shell.

| Module | Commands |
| --- | --- |
| `pty` | `pty_open`, `pty_write`, `pty_resize`, `pty_close`, `pty_close_all`, `pty_has_foreground_process`, `pty_has_foreground_job`, `pty_shell_name`, `pty_list_shells` |
| `fs::tree` | `fs_read_dir`, `list_subdirs` |
| `fs::file` | `fs_read_file`, `fs_write_file`, `fs_stat`, `fs_canonicalize` |
| `fs::mutate` | `fs_create_file`, `fs_create_dir`, `fs_rename`, `fs_delete`, `fs_copy` |
| `fs::watch` | `fs_watch_add`, `fs_watch_remove` |
| `fs::search` | `fs_search`, `fs_list_files` |
| `fs::grep` | `fs_grep`, `fs_grep_interactive`, `fs_glob` |
| `git::commands` | `git_resolve_repo`, `git_panel_snapshot`, `git_status`, `git_diff`, `git_diff_content`, `git_stage`, `git_unstage`, `git_discard`, `git_commit`, `git_fetch`, `git_pull_ff_only`, `git_push`, `git_log`, `git_show_commit`, `git_commit_files`, `git_commit_file_diff`, `git_remote_url`, `git_list_branches`, `git_checkout_branch` |
| `shell` | `shell_run_command`, `shell_session_open`, `shell_session_run`, `shell_session_close`, `shell_bg_spawn`, `shell_bg_logs`, `shell_bg_kill`, `shell_bg_list` |
| `lsp` | `lsp_detect`, `lsp_host_pid`, `lsp_resolve_root`, `lsp_spawn`, `lsp_send`, `lsp_kill` |
| `workspace` | `workspace_authorize`, `workspace_current_dir`, `wsl_list_distros`, `wsl_default_distro`, `wsl_home` |
| `net` | `ai_http_request`, `ai_http_stream`, `lm_ping` |
| `secrets` | `secrets_get`, `secrets_set`, `secrets_delete`, `secrets_get_all` |
| `agent` | `agent_enable_hooks`, `agent_hooks_status` |
| `history` | `history_suggest`, `history_commands`, `history_record`, `history_list` |
| root | `get_launch_dir`, `get_launch_files`, `open_settings_window` |

`shell_run_command` is a one-shot subshell exec used by AI tools, distinct from PTY sessions and never the user's interactive terminal. It runs through PowerShell (`-NoProfile -Command`) on Windows and `$SHELL -lc` on Unix, sharing the `build_oneshot_command` helper. `shell_session_*` provides a persistent agent shell with state across calls, and `shell_bg_*` runs long-lived background processes with bounded ring-buffer log capture.

---

## 7. Persistence and data model

| Store | Location | Contents |
| --- | --- | --- |
| Preferences | `tauri-plugin-store` | ~50 typed keys: theme, background, model defaults, editor settings, terminal settings, autocomplete, STT, LSP activation and custom servers, shortcuts, agent launch commands, workspace defaults, zoom |
| AI sessions | `terax-ai-sessions.json` | Session list, `activeId`, per-session `messages:<id>` |
| Spaces | store | Name, root, environment, color, per-space tab layout |
| Custom themes | store | User-authored theme definitions |
| Background images | `bgImageStore` | Image blobs and display settings |
| API keys | OS keychain (`terax-ai` service) | One account per provider |
| Window state | `tauri-plugin-window-state` | Position and size (optional, `restoreWindowState`) |

Canonical path form on the frontend is **forward-slash**. `homeDir()` returns backslashes on Windows and is converted at the boundary. OSC 7 already arrives forward-slash after `parseOsc7` strips the `/C:` prefix. Anywhere a path may originate from OSC 7, the explorer, or the OS, separators are split with `.split(/[\\/]/)`, never `.split("/")`. Anything that passes `tab.cwd` to a Rust fs command on Windows must normalize separators or accept both forms.

---

## 8. Security specification

### 8.1 IPC boundary

The webview has no ambient OS authority. `src-tauri/capabilities/default.json` is the allowlist for plugin APIs. The CSP restricts `script-src` to `'self' 'wasm-unsafe-eval'`, `object-src` to `'none'`, and `connect-src` to self, IPC, HTTPS, and localhost.

### 8.2 Workspace authorization registry

`WorkspaceRegistry` holds the set of authorized roots with a canonicalization cache. Every PTY spawn, git command, LSP spawn, and AI shell invocation resolves its cwd through `authorize_spawn_cwd` (rejects unauthorized paths, missing paths, and symlink escapes) or `authorize_user_spawn_cwd` (registers a user-initiated path). Subdirectories of an authorized root are accepted; everything else is refused.

### 8.3 AI tool path guard

`src/modules/ai/lib/security.ts` is a deny-list applied on **both** read and write paths and never bypassed.

- **Secret basename patterns**: `.env` and `.env.<suffix>`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.asc`, `*.gpg`, `*.keystore`, `*.jks`, `id_rsa`/`id_dsa`/`id_ecdsa`/`id_ed25519` with backup suffixes, `known_hosts`, `authorized_keys`, `htpasswd`, `.netrc`/`_netrc`, `credentials`, `.pgpass`, `.npmrc`, `.pypirc`, `secrets.{json,yaml,toml,env}`, `service-account*.json`. Patterns tolerate trailing dots, spaces, and NTFS alternate-data-stream suffixes (`.env.`, `.env::$DATA`) that a `$`-anchored regex would miss.
- **Protected directories**, matched as exact path or prefix-with-separator (never raw substring): `.ssh`, `.gnupg`, `.aws`, `.azure`, `.kube`, `.docker`, `.config/gh`, `.config/git`, `.config/gcloud`, `.config/op`, `.git`, `.terraform.d`, macOS keychains and cookies, plus system directories on write.
- Matching lowercases only the comparison surface; the original path is preserved for basename checks and error messages. Windows drive prefixes are stripped so Unix-style root checks behave identically on both platforms.
- Callers additionally validate the **canonical** path after symlink resolution with a second `checkReadable` pass, so a symlink at an innocent path cannot point into a protected directory.

This is defense in depth, not a sandbox. The user-confirmation UI for write and exec is the real safety net; the deny-list guarantees that auto-approving read tools can never silently exfiltrate obvious secrets.

### 8.4 Network egress (SSRF guard)

`src-tauri/src/modules/net.rs` fronts all AI HTTP traffic.

- URL validation rejects non-HTTP(S) schemes, embedded userinfo, and cloud metadata hostnames.
- Hostnames are resolved and every resulting IP is classified as public, private, loopback, or blocked (link-local, metadata ranges, unspecified, broadcast, multicast, IPv6 unique-local `fc00::/7`). Private and loopback destinations require explicit `allow_private_network` opt-in, which is how local model servers are reached.
- The client is built pinned to the pre-resolved safe IPs, so reqwest's own DNS lookup cannot return a different (private or metadata) address. This closes DNS rebinding.
- Outbound headers are sanitized: CRLF injection is rejected and hop-by-hop headers are stripped via `HEADER_BLOCKLIST`.

### 8.5 Terminal escape sequence trust

Only OSC 7 and OSC 133 markers drive host behavior; agent state transitions are derived exclusively from OSC sequences, never raw output. OSC 7 payloads are normalized (Windows drive letters `/C:/Users/foo` become `C:/Users/foo`) before use. A Device Attributes filter (`pty/da_filter.rs`) sits on the reader path.

### 8.6 Secrets handling

Keys are read from the keychain on demand and are never written to disk, the settings store, or `localStorage`. `lib/redact.ts` scrubs secrets from anything surfaced in logs or error reporting.

### 8.7 Preview sandboxing

The preview surface is a sandboxed iframe for local content and a native child webview for external URLs, with no navigation history, bookmarks, or dev tools.

---

## 9. Performance budgets and resource invariants

| Budget | Limit | Enforced by |
| --- | --- | --- |
| Eager startup JS (gzip) | 540 KB | `pnpm size` in CI |
| Total client JS (gzip) | 1500 KB | `pnpm size` in CI |
| Installed size | roughly 7-8 MB | Release profile and dependency review |
| Renderer slots | 5 concurrent | `POOL_MAX_SIZE` |
| Panes per tab | 4 | `MAX_PANES_PER_TAB` |
| Dormant buffer per leaf | 1 MiB | `DormantRing` |
| Terminal snapshot scrollback | 5000 lines | `SNAPSHOT_SCROLLBACK_CAP` |
| LSP sessions per preset | 4 | `MAX_SESSIONS_PER_PRESET` |
| LSP idle shutdown | 3 minutes | `IDLE_SHUTDOWN_MS` |
| Editor file read | 10 MB soft, 50 MB hard | `MAX_READ_BYTES`, `FORCE_READ_LIMIT` |
| Editor syntax + LSP | off above 4 MB | `SYNTAX_MAX_BYTES` |
| Agent steps per run | 24 | `MAX_AGENT_STEPS` |
| Agent conversation tail kept verbatim | 24 messages | `KEEP_TAIL` |
| Terminal context sent to AI | last 300 lines | `useAiLiveBridge` |

Bundle strategy: each AI provider SDK, each CodeMirror language pack, and xterm get their own named chunk so unused code never enters the eager graph. Vite's preload helper and the ubiquitous styling utils (`clsx`, `tailwind-merge`, `class-variance-authority`) are pinned to the always-eager react chunk to stop Rollup hoisting them into a heavy lazy chunk. `console.debug/info/trace` are marked pure so DCE strips them in production.

Rust release profile: `codegen-units = 1`, `lto = "fat"`, `opt-level = "s"`, `panic = "abort"`, `strip = true`.

---

## 10. Quality gates

### 10.1 Local verification

Frontend:

```
pnpm lint          # biome
pnpm check-types   # tsc --noEmit
pnpm test          # vitest run
```

Rust:

```
cd src-tauri && cargo clippy --all-targets --locked -- -D warnings
cd src-tauri && cargo nextest run --locked      # fallback: cargo test --locked
```

### 10.2 CI

- **Frontend job**: dependency audit (advisory), lint, type-check, test, React Compiler healthcheck (advisory), build, size budget, knip dead-code scan (advisory).
- **Rust job (Linux)**: `cargo check`, `cargo clippy -D warnings`, `cargo machete` (advisory), `cargo nextest`.
- **Rust matrix**: `cargo check` and `cargo nextest` on macOS and Windows with retries.
- **Coverage**: `cargo llvm-cov nextest` producing an lcov artifact.

### 10.3 Testing contract

Current coverage: 69 frontend test files and 231 Rust `#[test]` functions across 32 modules.

A change to a **core subsystem** (terminal or shell spawn, workspace authorization, git, fs, IPC, or the AI tool surface) requires a test that locks the invariant. Pure functions in the functional core are the unit of testing; commands and components stay thin enough not to need one.

### 10.4 Conventions

- **Comments**: default to none. Where genuinely needed, one or two lines on *why*, never *what*.
- **No em-dash** anywhere: code, comments, commits, docs.
- **No emojis** anywhere.
- **Imports**: always `@/...` on the frontend, never relative across modules.
- **pnpm only**.
- shadcn/ui primitives in `src/components/ui/` and AI Elements in `src/components/ai-elements/` are generated, not hand-edited. Composition wrappers belong in `modules/<area>/components/`.
- Tailwind v4 config lives in `src/App.css` via `@theme`; there is no `tailwind.config.*`.
- HOME and cache directories come from the `dirs` crate, never raw `$HOME` or `%USERPROFILE%`.

---

## 11. Known constraints

- **React 19 strict mode** double-mounts `useEffect` in dev, so terminals spawn twice on first render. The first PTY is cleaned up almost immediately; `SPAWN_LOCK` serializes it. `pty opened id=1` followed by `pty closed id=1` in dev logs is expected.
- **Windows descendant processes**: `killer.kill()` from `portable-pty` only kills the immediate child. The per-session Job Object covers Terax-process death; an explicit `pty_close` from JS kills the immediate child and relies on the Job for the rest.
- **Dev-time orphans on Unix**: `Ctrl-C` on `cargo run` skips destructors, so orphans are possible in development. Accepted, dev only.
- **LSP under WSL** is not yet supported.
- **`tab.cwd` separator normalization** is handled by `apply_common` in `pty::shell_init` for PTY spawn; other call sites must do their own.

---

## 12. Direction

Near-term work per `ROADMAP.md`: SSH support (PTY auth and known_hosts first), history-based inline terminal auto-suggestions, expanded theming and keybinding customization, project-aware AI autocomplete, drag and drop into terminal and AI panel, agent meta-orchestration (the Terax agent spawning and managing external coding agents), more slash commands and skills, approval-flow improvements (auto-approve, project-scoped policies, per-tool trust), persistent terminal sessions with layout restore, and expanded test coverage.

Longer horizon: release automation, further bundle optimization, selective TypeScript to Rust migration where the profiler shows measurable wins, installable AI tool/skill bundles, and live filesystem updates in the explorer and editor.

Scope and direction decisions are made by [@crynta](https://github.com/crynta).

---

## Related documents

- [TERAX.md](../TERAX.md) - architecture source of truth
- [CONTRIBUTING.md](../CONTRIBUTING.md) - contribution workflow and quality bar
- [ROADMAP.md](../ROADMAP.md) - direction, shipped, planned, out of scope
- [SECURITY.md](../SECURITY.md) - vulnerability reporting
- [architecture/two-process-model.md](architecture/two-process-model.md)
- [architecture/pty-shell-integration.md](architecture/pty-shell-integration.md)
- [architecture/security-model.md](architecture/security-model.md)
- [architecture/ai-subsystem.md](architecture/ai-subsystem.md)
- [architecture/terminal-renderer-pool.md](architecture/terminal-renderer-pool.md)
- [contributing/testing.md](contributing/testing.md)
