# Paseo architecture, illustrated

This page explains how Paseo (`https://github.com/getpaseo/paseo`) works, from the big picture
down to its monorepo packages, protocols, and processes, with a diagram for each idea. It is
written for anyone: a new engineer, a plugin author, a reviewer, or a curious reader. Each section
starts with a short "in simple words" summary, then gives the detail and the place in the code
where it lives.

This page describes the codebase as it stands today (snapshot of `getpaseo/paseo`, v0.19.0-beta.1).
It sets no new contract. When it and the code disagree, the code wins. The engineer's references
in the repository are `docs/architecture.md`, `docs/data-model.md`, `docs/timeline-sync.md`,
`docs/terminal-worker.md`, `docs/plugins.md`, and `SECURITY.md`.

A code pointer names a file path inside the `getpaseo/paseo` repository, and where helpful the
symbol it defines (for example `packages/server/src/server/bootstrap.ts` or
`packages/relay/src/secure-channel.ts: openClientSecureChannel`).

## Contents

1. [The short version](#1-the-short-version)
2. [Words you will meet](#2-words-you-will-meet)
3. [Paseo and the world around it](#3-paseo-and-the-world-around-it)
4. [Inside the system: the layers](#4-inside-the-system-the-layers)
5. [Front doors: the clients](#5-front-doors-the-clients)
6. [Inside the daemon: process model and responsibilities](#6-inside-the-daemon-process-model-and-responsibilities)
7. [One agent run, from prompt to streamed timeline](#7-one-agent-run-from-prompt-to-streamed-timeline)
8. [The life of an agent](#8-the-life-of-an-agent)
9. [Providers: talking to coding agents](#9-providers-talking-to-coding-agents)
10. [Orchestration: agents calling agents](#10-orchestration-agents-calling-agents)
11. [The WebSocket protocol and binary streams](#11-the-websocket-protocol-and-binary-streams)
12. [Timeline sync and owned history](#12-timeline-sync-and-owned-history)
13. [Projects, workspaces, and worktrees](#13-projects-workspaces-and-worktrees)
14. [Terminals: a detached worker that survives restarts](#14-terminals-a-detached-worker-that-survives-restarts)
15. [Remote access: end-to-end encrypted relay](#15-remote-access-end-to-end-encrypted-relay)
16. [Connected hosts and Paseo Hub](#16-connected-hosts-and-paseo-hub)
17. [Permissions, identity, and security boundaries](#17-permissions-identity-and-security-boundaries)
18. [Plugins: extend the daemon and every client at once](#18-plugins-extend-the-daemon-and-every-client-at-once)
19. [Voice, dictation, schedules, and automation](#19-voice-dictation-schedules-and-automation)
20. [Where data lives](#20-where-data-lives)
21. [The package map](#21-the-package-map)
22. [A tour of the repository](#22-a-tour-of-the-repository)
23. [When things go wrong](#23-when-things-go-wrong)
24. [Build, test, and ship](#24-build-test-and-ship)
25. [Where to go next](#25-where-to-go-next)

---

## 1. The short version

> **In simple words.** Paseo is a local-first mission control for AI coding agents. A small
> background server called the **daemon** runs on your machine, spawns coding agents (Claude
> Code, Codex, Copilot, OpenCode, Pi, and others), manages Git worktrees and terminals, and
> streams everything over WebSocket. You connect from the desktop app, phone, browser, CLI, or
> TypeScript SDK—locally or through an optional end-to-end encrypted relay—so your code never
> leaves your machine.

Think of Paseo as a workshop run by a reliable shop manager:

| Workshop role | What it is in Paseo | Package(s) |
|---|---|---|
| The control panels | Desktop app, iOS/Android/web app, CLI, and TypeScript SDK | `packages/desktop`, `packages/app`, `packages/cli`, `packages/client` |
| The shop manager | The daemon: owns agents, workspaces, Git state, timelines, schedules, and RPCs | `packages/server` |
| The shared language | Wire schemas, binary frame codecs, and lifecycle types | `packages/protocol` |
| The craftspeople | Coding-agent providers (Claude, Codex, Copilot, OpenCode, Pi, ACP, plugins) | `packages/server/src/server/agent/providers/` |
| The workbenches | Isolated Git worktrees, directories, diffs, PRs, and file previews | `packages/server/src/server/worktree*`, `workspace-*` |
| The power tools | Detached terminal worker (PTYs that survive daemon restarts) | `packages/server/src/terminal/` |
| The secure courier | End-to-end encrypted relay transport (Noise NK / NaCl box) | `packages/relay` (with `getpaseo/paseo-relay`) |
| The add-on shop | Unsandboxed server + client plugins compiled and served to every client | `packages/plugin`, `plugins/`, `packages/server/src/server/plugins/` |
| The filing cabinet | `$PASEO_HOME`: SQLite for timelines & queues, atomic JSON files for registries | `packages/server/src/server/database/`, `agent-storage.ts` |

```mermaid
flowchart LR
    person["A developer<br/>at desk, on phone, or in terminal"]
    clients["Clients<br/>Desktop, iOS/Android, Web,<br/>CLI, TypeScript SDK"]
    transport["Connection<br/>Local WebSocket, SSH,<br/>or E2EE Relay"]
    daemon["Paseo Daemon<br/>(Node.js on your machine)"]
    providers["Agent Providers<br/>Claude, Codex, Copilot,<br/>OpenCode, Pi, ACP"]
    worktrees["Projects & Worktrees<br/>Git, diffs, files, scripts"]
    pty["Detached Terminal Worker<br/>(PTYs outlive daemon)"]
    plugins["Plugins<br/>daemon subprocess +<br/>client UI bundles"]
    store["$PASEO_HOME<br/>SQLite + atomic JSON"]

    person --> clients --> transport <--> daemon
    daemon <--> providers
    daemon <--> worktrees
    daemon <--> pty
    daemon <--> plugins
    daemon <--> store
```

## 2. Words you will meet

| Word | Plain meaning |
|---|---|
| **Daemon** | The Node.js background server (`packages/server`) running on the machine that holds your code. |
| **Supervisor / Worker** | The daemon runs as a lightweight supervisor (`paseo.pid`) that spawns and restarts the daemon worker process. |
| **Provider** | An adapter around an external coding agent CLI or SDK (Claude Code, Codex, Copilot, OpenCode, Pi, OMP, or ACP). |
| **Agent** | One managed coding-agent session (`ManagedAgent`) with a lifecycle, timeline, permissions, and provider handle. |
| **Project** | A registered root folder on a host (`prj_<16 hex>`), grouping workspaces that belong to it. |
| **Workspace** | One execution directory (`cwd`) inside a project—either a plain directory, a local checkout, or an isolated Git worktree. |
| **Timeline** | The daemon-owned, append-only, sequenced transcript of an agent's prompts, replies, reasoning, and tool calls. |
| **Epoch** | The identity of an agent's stored timeline history; clients use `(epoch, seq)` cursors for gap-free sync. |
| **Session** | A daemon-side logical client session (`server/session.ts`) that may span one or more physical WebSocket sockets. |
| **Owned subscription** | A server-tracked live stream created by a request (`subscribe: {}`) and routed by subscription ID until released. |
| **Terminal worker** | A detached process holding all terminal PTYs and headless xterm state so shells survive daemon restarts and upgrades. |
| **Relay** | An optional zero-knowledge bridge (`getpaseo/paseo-relay`) forwarding end-to-end encrypted frames when a daemon is behind NAT/firewall. |
| **Noise NK** | The protected E2EE handshake (`Noise_NK_25519_ChaChaPoly_SHA256`) providing replay protection over the relay. |
| **Connected host** | Another Paseo daemon registered in a daemon's `hosts.json` so agents and clients can route work across machines. |
| **Paseo Hub** | An optional external orchestration service a daemon connects to outbound (`paseo hub connect`) for GitHub/Slack/Linear triggers. |
| **Principal / Grant** | A durable identity authorized by semantic permissions (`workspace.write`, `daemon.manage`, `hub.execute`, etc.). |
| **Creation journal** | The daemon's idempotent log (`server/creation/`) ensuring workspace/agent creation survives disconnects and retries. |
| **Replica cache** | The app's local demand-driven cache (`packages/app/src/runtime/replica-cache`) reconciled against daemon sequences. |

## 3. Paseo and the world around it

> **In simple words.** Paseo is local-first: the daemon runs where your code lives, and your
> coding agents use their own CLI logins and API keys. Clients reach the daemon directly over
> loopback/LAN/VPN/SSH, or remotely through a zero-knowledge encrypted relay. Optionally, one
> daemon can connect outbound to other daemons or to Paseo Hub.

```mermaid
flowchart LR
    subgraph clients["Who connects to a daemon"]
        desktop["Desktop app<br/>(Electron)"]
        mobile["Mobile app<br/>(Expo iOS & Android)"]
        web["Web UI<br/>(self-hosted or Expo Web)"]
        cli["CLI & SDK<br/>(paseo, @getpaseo/client)"]
    end

    subgraph bridges["Optional bridges"]
        relay["Paseo Relay<br/>(Elixir, zero-knowledge E2EE)"]
        hub["Paseo Hub<br/>(GitHub, Slack, Linear triggers)"]
        peer["Other Paseo Daemons<br/>(Connected Hosts)"]
    end

    subgraph host["Your machine (local or remote VM / Docker)"]
        daemon["Paseo Daemon<br/>+ Detached Terminal Worker<br/>+ Plugin Subprocesses"]
        agents["Installed Agent CLIs / SDKs<br/>Claude, Codex, Copilot,<br/>OpenCode, Pi, Cursor, etc."]
        repo["Your Git repos,<br/>worktrees, & dev tools"]
    end

    subgraph external["External services (called by agents or optional features)"]
        llms["Model Providers<br/>(Anthropic, OpenAI, GitHub, etc.<br/>via agent's own auth)"]
        forges["Git Forges<br/>(GitHub, GitLab, Gitea)"]
        speech["Voice / Speech APIs<br/>(STT, TTS, Realtime)"]
        push["Expo Push Service<br/>(mobile notifications)"]
    end

    desktop -->|"direct / IPC"| daemon
    cli -->|"WS / SSH"| daemon
    web -->|"WS"| daemon
    mobile -->|"direct or E2EE"| relay
    relay <-->|"outbound E2EE WS"| daemon
    daemon <-->|"outbound WS (no relay)"| hub
    daemon <-->|"multiplexed link"| peer

    daemon <--> agents --> llms
    daemon <--> repo
    daemon --> forges
    daemon --> speech
    daemon --> push
```

Key facts:

- **Your code stays on your machine.** Paseo never proxies source code through a cloud backend.
- **Providers own their own auth.** Paseo launches the agent CLIs/SDKs you already authenticated;
  it does not manage model API keys on their behalf.
- **Multi-host by design.** One app can connect to many daemons (your laptop, a workstation, a
  cloud VM, a Docker container), and daemons themselves can connect to other daemons.

## 4. Inside the system: the layers

> **In simple words.** Paseo is a TypeScript monorepo split into clean layers. Shared wire
> schemas sit at the bottom (`protocol`), client/relay transport sits above them (`relay`,
> `client`), the daemon (`server`) and plugin SDK (`plugin`) sit in the middle, and user-facing
> surfaces (`app`, `desktop`, `cli`, `website`) sit on top.

```mermaid
flowchart TB
    subgraph L1["Layer 1: User-facing surfaces"]
        desktop["@getpaseo/desktop<br/>Electron wrapper, multi-window,<br/>in-app browser, managed daemon"]
        app["@getpaseo/app<br/>Expo UI for iOS, Android, Web,<br/>and Desktop renderer"]
        cli["@getpaseo/cli<br/>Commander CLI<br/>(paseo run/ls/attach/daemon...)"]
        website["@getpaseo/website<br/>paseo.sh docs & site"]
    end

    subgraph L2["Layer 2: Daemon & extensibility"]
        server["@getpaseo/server<br/>Daemon, AgentManager, Git/Worktrees,<br/>Terminal Worker, MCP, Plugins, Hub"]
        plugin["@getpaseo/plugin<br/>Plugin SDK (server + client APIs)"]
        workflows["@getpaseo/workflows<br/>Durable workflow state machine & YAML compiler"]
    end

    subgraph L3["Layer 3: Client SDK & encrypted transport"]
        client["@getpaseo/client<br/>PaseoClient / PaseoApi,<br/>WS + Relay + SSH transports"]
        relay["@getpaseo/relay<br/>Noise NK + legacy NaCl box<br/>secure channel"]
    end

    subgraph L4["Layer 4: Shared contracts & UI primitives"]
        protocol["@getpaseo/protocol<br/>Zod WS schemas, binary codecs,<br/>lifecycle & permission types"]
        highlight["@getpaseo/highlight<br/>Syntax highlighting"]
        audio["@getpaseo/expo-two-way-audio<br/>Native bidirectional audio"]
        markdown["react-native-enriched-markdown<br/>Native rich markdown"]
    end

    desktop --> app
    desktop --> cli
    desktop --> client
    desktop --> server
    app --> client
    app --> plugin
    app --> protocol
    app --> highlight
    app --> audio
    app --> markdown
    cli --> client
    cli --> server
    cli --> protocol
    website --> protocol
    server --> client
    server --> plugin
    server --> relay
    server --> protocol
    server --> highlight
    plugin --> client
    plugin --> protocol
    client --> relay
    client --> protocol
```

Two boundary rules keep the monorepo lean:

- **`packages/protocol` never depends on `packages/server`.** All wire messages, binary frame
  formats, and shared config schemas live in `protocol` so clients stay lightweight.
- **Explicit server subpaths.** Desktop and CLI import daemon helpers through narrow subpaths
  (`@getpaseo/server/daemon-control`, `/configuration`, `/process`) instead of the root export, so
  supervisors do not eagerly load daemon bootstrap or WebSocket schemas (guarded by
  `packages/server/src/server/exports.test.ts`).

## 5. Front doors: the clients

> **In simple words.** Whether you open the Electron desktop app, tap the native iOS/Android
> app, load the self-hosted web UI, run `paseo` in a terminal, or script against
> `@getpaseo/client`, every client talks to the daemon over the same WebSocket protocol.

```mermaid
flowchart LR
    subgraph surfaces["Front doors"]
        s1["Desktop app<br/>Electron + embedded Expo web UI<br/>+ auto-managed local daemon"]
        s2["Mobile app<br/>Native iOS & Android (Expo)<br/>push notifications + voice"]
        s3["Self-hosted Web UI<br/>Served by daemon HTTP server<br/>(e.g. Docker :6767)"]
        s4["CLI<br/>paseo run / ls / attach /<br/>daemon / workspace / plugin"]
        s5["TypeScript SDK<br/>createPaseoClient()<br/>scripts, bots, dashboards"]
    end

    subgraph sdk["Shared client layer (@getpaseo/client)"]
        api["PaseoClient / PaseoApi<br/>reconnection, owned subscriptions,<br/>creation adapters, binary routing"]
    end

    daemon["Paseo Daemon<br/>WebSocket + HTTP API"]

    s1 --> api
    s2 --> api
    s3 --> api
    s4 --> api
    s5 --> api
    api <-->|"WS / E2EE Relay / SSH / IPC"| daemon
```

| Front door | Package | Highlights |
|---|---|---|
| Desktop app | `packages/desktop` | Multi-window (`createWindow()` in `src/main.ts`), auto-managed local daemon (`desktopManaged: true` in `paseo.pid`), built-in tabbed browser with isolated Electron session profiles (`persist:paseo-profile-<slug>`), native file access. |
| Mobile & Web app | `packages/app` | Expo Router (`/h/[serverId]/workspace/[workspaceId]`, `/h/[serverId]/agent/[agentId]`), `HostRuntimeController` for multi-host connections, demand-driven `replica-cache` + `directory-sync`, split panes, diffs, PR panel, terminals, voice mode. |
| CLI | `packages/cli` | Docker-style commands (`paseo run`, `paseo ls`, `paseo attach`, `paseo send`, `paseo daemon`, `paseo workspace`, `paseo terminal`, `paseo schedule`, `paseo permit`, `paseo plugin`, `paseo hub`). |
| TypeScript SDK | `packages/client` | `PaseoApi` (capability-only boundary shared with plugins) and `PaseoClient` (adds connection lifecycle). |

## 6. Inside the daemon: process model and responsibilities

> **In simple words.** The daemon is not just one process—it is a small supervisor plus a worker
> process, alongside a detached terminal worker and isolated subprocesses for plugins and coding
> agents. If the daemon worker crashes or restarts for an upgrade, the supervisor restarts it and
> your open terminals keep running untouched.

```mermaid
flowchart TB
    sup["Supervisor<br/>owns paseo.pid & ready endpoint<br/>respawns worker on crash/restart"]
    worker["Daemon Worker (bootstrap.ts)<br/>HTTP/WS server, Session, AgentManager,<br/>Workspace/Git services, SQLite, Relay, Hub"]
    launcher["One-shot Launcher<br/>(exits immediately so worker<br/>leaves daemon process tree)"]
    termw["Detached Terminal Worker<br/>(node-pty + headless xterm)<br/>survives daemon restarts"]
    ptys["User Shells & Dev Servers<br/>(PTY processes)"]
    plugs["Plugin Subprocesses<br/>(index.server.ts over IPC)"]
    agents["Agent Provider Processes<br/>(Claude SDK, Codex AppServer,<br/>Copilot ACP, OpenCode, Pi, ...)"]

    sup -->|"spawns & supervises"| worker
    worker -.->|"first launch"| launcher -.->|"detached"| termw
    worker <-->|"authenticated local socket / named pipe"| termw
    termw --> ptys
    worker <-->|"plugin-process-protocol IPC"| plugs
    worker <-->|"SDK / JSONL-RPC / ACP / HTTP"| agents
```

Key daemon subsystems inside `packages/server/src/server/`:

| Subsystem | Code location | What it owns |
|---|---|---|
| Bootstrap & listeners | `bootstrap.ts`, `listeners.ts`, `daemon-worker.ts` | HTTP server, WebSocket server, optional self-hosted Web UI, PID lock, graceful reload/restart. |
| WebSocket & sessions | `websocket-server.ts`, `session.ts` | Handshake (`hello` → `status.server_info`), physical socket leases, 8 MiB outbound backpressure, owned subscriptions, binary frame routing. |
| Creation journal | `creation/index.ts` | Idempotent workspace and agent creation that survives client disconnects and retries. |
| Agent manager & timeline | `agent/agent-manager.ts`, `agent/timeline/` | `ManagedAgent` state machine, provider sessions, permission requests, SQLite-backed owned history. |
| Directory sync & labels | `directory-sync/`, `workspace-labels/` | Monotonic per-entity sequences for projects, workspaces, agents, and host-local workspace labels. |
| Projects, workspaces & Git | `workspace-registry.ts`, `workspace-git-service.ts`, `paseo-worktree-service.ts`, `workspace-runtime-store/` | Project identity, worktree creation/teardown, refcounted Git watchers, diff cache, forge PR integration. |
| Tools & MCP | `agent/tools/`, `agent/mcp-server.ts` | Transport-neutral Paseo tool catalog exposed natively to capable providers or via `/mcp/agents` MCP fallback. |
| Relay, Hub & connected hosts | `relay-transport.ts`, `hub/`, `connected-hosts/` | Outbound E2EE relay transport, optional Hub WebSocket, and multiplexed links to peer daemons. |
| Plugins | `plugins/runtime.ts`, `plugins/compiler.ts` | esbuild compilation of TS/TSX plugins, server subprocess lifecycle, client bundle delivery. |
| Automation & voice | `schedule/`, `speech/`, `dictation/` | Cron schedules, heartbeats, STT/TTS/realtime voice pipelines. |

## 7. One agent run, from prompt to streamed timeline

> **In simple words.** When you submit a prompt, the daemon journals the creation or message so
> a flaky network cannot duplicate it, launches or resumes the chosen provider session, streams
> every text chunk and tool call into its SQLite timeline while broadcasting live deltas to all
> subscribed clients, and pauses for your approval whenever a provider asks permission.

### The steps at a glance

```mermaid
flowchart TB
    s1["1. Submit<br/>Client sends create_agent_request<br/>(or send_agent_message_request)<br/>with idempotencyKey / messageId"]
    s2["2. Authorize & journal<br/>Session checks workspace.write;<br/>Creation journal / message receipts<br/>record durable identity"]
    s3["3. Resolve provider & tools<br/>ProviderRegistry selects adapter;<br/>attaches Paseo tools (native or MCP)<br/>and plugin lifecycle hooks"]
    s4["4. Start or resume session<br/>AgentManager transitions agent:<br/>initializing -> running"]
    s5["5. Stream & normalize<br/>Provider emits events; tool calls<br/>normalize to ToolCallDetail;<br/>payloads bounded to 64/256 KiB"]
    s6{"Provider asks<br/>permission?"}
    s7["Permission flow<br/>Broadcast agent_permission_request;<br/>plugin or user replies allow / deny"]
    s8["6. Persist & broadcast<br/>AgentTimeline commits to paseo.db;<br/>coalesced agent_stream deltas<br/>broadcast to subscribed sockets"]
    s9["7. Finish & follow up<br/>Agent -> idle; attention flags,<br/>push notifications, finish waits,<br/>and plugin turn-end hooks fire"]

    s1 --> s2 --> s3 --> s4 --> s5 --> s6
    s6 -->|"yes"| s7 --> s5
    s6 -->|"no"| s8
    s5 --> s8 --> s9
```

### Who talks to whom during a run

```mermaid
sequenceDiagram
    autonumber
    actor User as Developer
    participant Client as App / CLI / SDK
    participant Session as Daemon Session
    participant Manager as AgentManager
    participant Timeline as AgentTimeline (SQLite)
    participant Provider as Provider Adapter (e.g. Claude / Codex / Pi)

    User->>Client: Send prompt
    Client->>Session: create_agent_request / send_agent_message_request
    Session->>Manager: Authorize & dispatch (idempotent)
    Manager->>Timeline: Append user prompt row (seq N)
    Timeline-->>Session: Committed row
    Session-->>Client: agent_stream (seq N)
    Manager->>Provider: Start or resume session with prompt + tools
    loop While the agent works
        Provider-->>Manager: Text delta / reasoning / tool call update
        Manager->>Timeline: Commit bounded row (seq N+k)
        Manager-->>Session: Coalesced agent_stream event
        Session-->>Client: Live stream update
        Client-->>User: Renders streaming response & tool cards
        opt Tool requires permission
            Provider->>Manager: Permission request
            Manager-->>Session: agent_permission_request
            Session-->>Client: Show permission prompt (or push notify)
            User->>Client: Allow / Deny
            Client->>Session: Permission response
            Session->>Manager: Resolve permission
            Manager->>Provider: Continue or decline tool
        end
    end
    Provider-->>Manager: Turn complete + session metrics
    Manager->>Manager: Transition running -> idle, update attention
    Manager-->>Session: agent_update (idle, requiresAttention)
    Session-->>Client: Status update / push notification
```

Where in the code: `packages/server/src/server/session.ts`,
`packages/server/src/server/creation/index.ts`,
`packages/server/src/server/agent/agent-manager.ts`,
`packages/server/src/server/agent/agent-stream-coalescer.ts`, and
`packages/server/src/server/agent/timeline/index.ts`.

## 8. The life of an agent

> **In simple words.** Every managed agent is in one of five explicit states. A closed agent is
> not gone—its record and timeline stay on disk and can be resumed later. Archiving is a separate
> soft-delete flag (`archivedAt`) so archived chats stay readable without starting a provider.

```mermaid
stateDiagram-v2
    [*] --> initializing: create / resume
    initializing --> idle: session ready (no initial prompt)
    initializing --> running: initial prompt started
    initializing --> error: startup failed
    idle --> running: prompt sent
    running --> idle: turn finished or stopped
    running --> error: turn or provider failed
    error --> running: retry / new prompt
    error --> idle: recovered
    initializing --> closed: process exited / closed
    idle --> closed: idle cleanup / daemon restart
    running --> closed: process died / terminated
    error --> closed: session torn down
    closed --> initializing: resumed by later prompt
```

Defined in `packages/protocol/src/agent-lifecycle.ts`. `ManagedAgent` is a discriminated union
over these five tags:

- `initializing` — provider session is starting up.
- `idle` — live provider session attached, waiting for the next prompt.
- `running` — actively producing a turn (optionally carries a daemon-owned `turnId`).
- `error` — last attempt failed; session may still be attached and retryable.
- `closed` — no live provider runtime; record and SQLite timeline remain resumable.

If a user sends a prompt while an agent is already `running`, `activeTurnBehavior` controls
whether the daemon uses the provider's native `"steer"` (or interrupts if unsupported) or
`"queue"` (backed by SQLite `agent_message_queue_items` until the current turn finishes).

## 9. Providers: talking to coding agents

> **In simple words.** Paseo does not implement an LLM loop of its own. Instead, it wraps each
> coding agent behind one common TypeScript interface (`AgentClient`), translating each
> provider's native events, modes, models, and tool calls into Paseo's unified timeline.

```mermaid
flowchart LR
    mgr["AgentManager<br/>(unified lifecycle, permissions,<br/>timeline, rewind, switching)"]
    iface["AgentClient interface<br/>(agent-sdk-types.ts)"]

    subgraph builtin["Built-in providers (agent/providers/)"]
        claude["Claude Code<br/>Anthropic Agent SDK"]
        codex["Codex<br/>codex-app-server"]
        copilot["GitHub Copilot<br/>ACP wrapper"]
        opencode["OpenCode<br/>OpenCode server / CLI"]
        pi["Pi<br/>Local Pi RPC process"]
        omp["OMP<br/>RPC protocol session"]
        acp["Cursor, Kimi, Kiro,<br/>Trae & Generic ACP"]
    end

    subgraph plugprov["Plugin providers (plugins/*-provider)"]
        pprov["Antigravity, Muse Code,<br/>fx, Goose, Hermes, Hoplite<br/>(via plugin-provider.ts)"]
    end

    mgr --> iface
    iface --> claude
    iface --> codex
    iface --> copilot
    iface --> opencode
    iface --> pi
    iface --> omp
    iface --> acp
    iface --> pprov
```

What every provider adapter normalizes (`packages/server/src/server/agent/agent-sdk-types.ts`,
`provider-registry.ts`):

- **Unified tool calls:** Provider-specific tool invocations map into a normalized
  `ToolCallDetail` (`shell`, `read`, `edit`, `write`, `search`, etc.) so the UI renders consistent
  tool cards across all providers.
- **Session persistence & resume:** Each provider returns a `PersistenceHandle` (`provider`,
  `sessionId`, `nativeHandle`) stored in the agent's JSON record so sessions survive restarts.
- **Modes & controls:** Provider-specific modes (e.g. plan, default, full-access), model lists,
  thinking/reasoning options, and feature toggles are surfaced via `ProviderSnapshotManager`
  (`provider-snapshot-manager.ts`).
- **Provider switching:** Paseo supports switching providers mid-conversation
  (`agent/provider-switch/`) while preserving the daemon-owned timeline.

## 10. Orchestration: agents calling agents

> **In simple words.** Agents running inside Paseo can act as orchestrators: they can create
> Git worktrees, spawn child agents (even on a different provider or a different connected host),
> send follow-up prompts, inspect status, and receive automatic notifications when a child
> finishes.

```mermaid
flowchart TB
    parent["Parent Agent<br/>(e.g. Claude planning a task)"]
    catalog["Paseo Tool Catalog<br/>(server/agent/tools/paseo-tools.ts)<br/>create_workspace, create_agent,<br/>send_agent_prompt, get_agent_status,<br/>list_hosts, browser_*, ..."]
    native["Native tool injection<br/>(when supportsNativePaseoTools)"]
    mcp["Internal MCP Server<br/>(/mcp/agents)<br/>fallback for MCP-only providers"]
    daemon["Daemon<br/>AgentManager + WorktreeService +<br/>FinishSubscriptions"]
    child1["Child Agent A<br/>(e.g. Codex in worktree-1)"]
    child2["Child Agent B<br/>(e.g. Pi on remote Connected Host)"]

    parent -->|"calls Paseo tools"| native --> catalog
    parent -->|"or via MCP"| mcp --> catalog
    catalog --> daemon
    daemon -->|"spawns & tracks parentage<br/>(paseo.parent-agent-id)"| child1
    daemon -->|"delegates via serverId"| child2
    child1 -.->|"finish notification"| daemon -.-> parent
    child2 -.->|"routed finish notification"| daemon -.-> parent
```

- **One catalog, two transports.** Tools are defined once in
  `packages/server/src/server/agent/tools/paseo-tools.ts`. Providers that support native tool
  definitions receive `launchContext.paseoTools` directly; MCP-only providers receive the exact
  same tools over `packages/server/src/server/agent/mcp-server.ts` at `/mcp/agents`.
- **Orchestration skills.** Bundled skills (`/paseo-handoff`, `/paseo-advisor`,
  `/paseo-committee` in `skills/` and `server/orchestration-skills/`) teach agents how to delegate
  and coordinate work across providers.
- **Durable finish watches.** When a parent spawns or prompts a child, `finish-subscriptions/`
  persists the watch so the parent is notified when the child finishes—even across remote hosts.

## 11. The WebSocket protocol and binary streams

> **In simple words.** All clients speak one WebSocket protocol (`packages/protocol/src/messages.ts`).
> Control messages, agent streams, and RPCs travel as JSON text frames, while high-throughput
> terminal I/O and file transfers travel as compact binary frames on the same socket.

```mermaid
flowchart LR
    client["Client<br/>(@getpaseo/client)"]
    subgraph wire["Single WebSocket connection"]
        direction TB
        text["JSON Text Envelopes<br/>hello | ping/pong | recording_state<br/>| session (RPCs, agent_stream, updates)"]
        bin["Binary Frames (protocol/src/binary-frames/)<br/>Terminal: [opcode(1) | slot(1) | payload]<br/>File transfer: FileBegin / FileChunk(256 KiB) / FileEnd<br/>Host-routed: [route opcode | channelId | original bytes]"]
    end
    server["Daemon WebSocket Server<br/>(websocket-server.ts)"]

    client <--> text <--> server
    client <--> bin <--> server
```

Key protocol rules (`docs/architecture.md`, `docs/protocol-compatibility.md`):

- **Handshake & capabilities:** Client sends `hello` (`clientId`, `clientType`, `protocolVersion`,
  `capabilities`). Daemon replies with `status.server_info` (`serverId`, `hostname`, `version`,
  `features`).
- **Append-only compatibility:** Wire schemas only add optional fields. New enum values are gated
  per physical socket with `session.supports(CLIENT_CAPS.*)`.
- **Owned subscriptions:** Adding `subscribe: {}` to a list/fetch request creates an independent
  server-owned subscription ID. Connecting alone creates zero application-data traffic.
- **Liveness & backpressure:** Clients send JSON `ping` every 10 s (two 5 s probes on mobile
  foreground resume). Every physical socket enforces an **8 MiB** outbound high-water mark so a
  stalled tab or mobile socket is closed without slowing down sibling sockets in the same session.
- **Dotted RPC names:** New RPCs follow `<domain>.<action>.request` / `.response` correlated by
  `requestId`, with errors returned as `rpc_error`.

## 12. Timeline sync and owned history

> **In simple words.** Live WebSocket events give you instant streaming, while paged SQLite
> fetches give you guaranteed completeness. The daemon owns the single source of truth in
> `paseo.db`; if your phone goes offline or drops packets, it catches up page by page using
> `(epoch, seq)` cursors without missing or duplicating a single row.

```mermaid
flowchart TB
    provider["Provider stream"]
    bound["Payload bounding<br/>(64 KiB tool calls,<br/>256 KiB other items)"]
    timeline["AgentTimeline<br/>(serialized per agent + child scopes)"]
    db[("paseo.db (SQLite)<br/>append-only rows, retirements,<br/>open rewind, epoch")]
    live["Live path: agent_stream<br/>(coalesced deltas for immediacy)"]
    auth["Authoritative path:<br/>fetch_agent_timeline_request<br/>(paged whole-turn snapshots)"]
    client["Client Reducer & Replica Cache<br/>(dedup by seq, detect gaps/epoch changes)"]

    provider --> bound --> timeline
    timeline --> db
    timeline --> live --> client
    db --> auth --> client
    client -.->|"gap or reconnect<br/>(direction: after, until hasNewer=false)"| auth
```

Important invariants (`docs/timeline-sync.md`):

- **Append-only history with retirements.** Rewinding a conversation does not delete rows; it
  records a retirement range in the same epoch. Only deleting the agent deletes its timeline.
- **Bounded items.** Every item is bounded before entering storage or the wire (64 KiB for tool
  calls, 256 KiB for other items) so a huge tool output cannot blow up a WebSocket frame.
- **Whole-turn paging.** Opening a chat fetches the latest turns (soft target ~40 projected items)
  without splitting a turn in half; scrolling up loads older turns on demand.
- **Demand-driven app cache.** `packages/app/src/runtime/replica-cache` paints accepted cached
  rows immediately—even offline—then reconciles against daemon sequences once connected.

## 13. Projects, workspaces, and worktrees

> **In simple words.** A **project** is a root folder you add to Paseo. A **workspace** is a
> concrete place to work inside that project—either the folder itself or an isolated Git worktree
> on its own branch. Two workspaces can even point to the same folder: Git diffs and files are
> shared by directory, while review drafts and explorer UI state stay private to each workspace.

```mermaid
flowchart TB
    proj["Project (prj_<16 hex>)<br/>exact root path + projectKey<br/>(groups same repo across hosts)"]
    ws1["Workspace A<br/>(local_checkout)<br/>cwd = /repo"]
    ws2["Workspace B<br/>(worktree)<br/>cwd = /repo-worktrees/feat-x<br/>worktreeRoot = /repo-worktrees/feat-x"]
    ws3["Workspace C<br/>(directory on same cwd)<br/>cwd = /repo"]

    subgraph shared["Directory-backed state (keyed by serverId + cwd)"]
        git["Git status & diffs<br/>(workspace-runtime-store)"]
        pr["Forge PR / MR status<br/>(GitHub, GitLab, Gitea)"]
        files["File preview & listings"]
    end

    subgraph owned["Workspace-owned state (keyed by workspaceId)"]
        agents["Agents & live terminals"]
        drafts["Review draft comments &<br/>composer attachments"]
        ui["File explorer open/expanded state"]
    end

    proj --> ws1
    proj --> ws2
    proj --> ws3
    ws1 --> shared
    ws3 --> shared
    ws1 --> owned
    ws2 --> owned
    ws3 --> owned
```

- **Single provisioning authority.** `WorkspaceProvisioningService` (`workspace-registry.ts`,
  `paseo-worktree-service.ts`) owns directory opens, agent imports, and worktree creation.
- **Refcounted Git observation.** One daemon-level, directory-keyed store
  (`workspace-runtime-store/`) caches the latest Git and forge snapshot so reconnecting clients
  get instant status before refresh finishes.
- **Worktree lifecycle.** Creating a worktree can run setup scripts, copy gitignored files via the
  `worktree-include` built-in plugin (`.worktreeinclude`), and allocate isolated dev-server ports
  (`workspace-service-port-allocator.ts`). Archiving tears down the worktree only after its last
  active workspace reference is gone, and supports undo/recovery.

## 14. Terminals: a detached worker that survives restarts

> **In simple words.** Every terminal you open in Paseo runs inside a separate **terminal worker**
> process that is detached from the daemon's process tree. If the daemon crashes, restarts, or
> upgrades, your running shells and dev servers keep going and replay their screen as soon as the
> new daemon reconnects.

```mermaid
flowchart LR
    client["Client Terminal UI<br/>(binary frames: Output / Input /<br/>Resize / Snapshot)"]
    daemon["Daemon Worker<br/>(terminal-manager.ts)"]
    sock["Authenticated Local Socket<br/>(Unix socket / Windows named pipe<br/>with 0600 per-worker secret)"]
    worker["Detached Terminal Worker<br/>(headless xterm 6 + 10k scrollback<br/>+ node-pty, running from its own copy)"]
    pty["PTY Processes<br/>(zsh, bash, pwsh, dev servers)"]

    client <-->|"WS binary frames"| daemon
    daemon <--> sock <--> worker
    worker <--> pty
```

Key design details (`docs/terminal-worker.md`):

- **Outlives its install.** Before launching a worker, a built daemon copies the bundled worker,
  shell integration, and native `node-pty` binary into `$PASEO_HOME/terminal-worker/<version>-<hash>/`
  so an npm or desktop update never deletes files out from under a running worker.
- **Graceful protocol draining.** When the daemon upgrades `TERMINAL_WORKER_PROTOCOL_VERSION`, a
  one-version-older worker is adopted in drain mode (keeps existing terminals, takes no new ones)
  until its last terminal exits. At most two workers run concurrently.
- **Last-interacting-client-wins sizing.** Passive viewing or re-rendering never resizes a PTY;
  only an explicit viewport resize or focus/tap claims the PTY dimensions.
- **Chunked ANSI replay.** Headless xterm serializes screen state, cursor presentation, SGR mouse
  modes, and input modes (Kitty / Win32) in 64 KiB chunks so reconnecting clients restore cleanly.

## 15. Remote access: end-to-end encrypted relay

> **In simple words.** When your laptop or server is behind a home router or corporate firewall,
> the daemon can open an outbound connection to a relay server. The relay only forwards opaque
> encrypted bytes—it cannot read your prompts, code, or terminal output. Updated peers use a
> modern Noise NK handshake that blocks replay attacks.

```mermaid
sequenceDiagram
    autonumber
    participant Client as Client (Phone / Laptop)
    participant Relay as Paseo Relay (zero-knowledge)
    participant Daemon as Paseo Daemon (behind NAT)

    Note over Daemon,Client: One-time pairing via QR code transfers daemon's X25519 static public key
    Daemon->>Relay: Outbound WebSocket (registers daemon channel)
    Client->>Relay: Connect to daemon via relay
    Client->>Relay: e2ee_hello (Noise NK msg 1: -> e, es + offered params)
    Relay->>Daemon: Forward opaque bytes
    Daemon->>Relay: e2ee_ready (Noise NK msg 2: <- e, ee + selected params)
    Relay->>Client: Forward opaque bytes
    Note over Client,Daemon: Both sides split into ChaCha20-Poly1305 send/recv cipher states with 64-bit counters
    Client->>Relay: Encrypted Paseo WS hello + credentials + RPCs
    Relay->>Daemon: Forward ciphertext (cannot inspect)
    Daemon->>Relay: Encrypted agent streams & binary terminal frames
    Relay->>Client: Forward ciphertext
```

Key security properties (`packages/relay/src/secure-channel.ts`, `docs/relay-endpoint-security.md`):

- **Two modes:** `protected` (`Noise_NK_25519_ChaChaPoly_SHA256`, replay-protected with fresh
  daemon ephemerals and monotonic counters) and `legacy` (X25519 + NaCl `box`, for older peers).
- **Downgrade & pin protection:** Once a client completes a `protected` handshake with a daemon
  public key (or pairs with `minimumSecurityMode: "protected"`), it pins `protected` for that
  daemon identity and refuses any legacy fallback. Daemons can enforce protected-only admission
  via `daemon.relay.requireProtectedSecurity: true`.
- **Disabled by default:** New `$PASEO_HOME` setups keep relay disabled until the user consents
  during pairing. The production relay is a separate Elixir service (`getpaseo/paseo-relay`);
  users can also self-host it or skip the relay entirely using Tailscale/VPN/SSH.

## 16. Connected hosts and Paseo Hub

> **In simple words.** Paseo scales beyond one machine in two optional ways. **Connected hosts**
> let daemon A multiplex connections to daemon B so agents and clients can span multiple machines.
> **Paseo Hub** lets a daemon connect outbound to an external trigger hub (GitHub, Slack, Discord,
> Linear) without using the relay.

```mermaid
flowchart LR
    subgraph user["User's Client"]
        app["Desktop / Mobile / CLI"]
    end

    subgraph hostA["Daemon A (e.g. Laptop)"]
        reg["hosts.json (0600)<br/>saved peer registrations"]
        mux["Multiplexed Host Link<br/>(direct WS / SSH / Relay)"]
        hubc["Outbound Hub Client<br/>(direct WS, no relay)"]
    end

    subgraph hostB["Daemon B (e.g. GPU Workstation)"]
        vsess["Virtual Sessions<br/>(grants = caller ∩ link)"]
        agentB["Remote Workspaces & Agents"]
    end

    subgraph hub["Paseo Hub (optional)"]
        triggers["Triggers: GitHub, Slack,<br/>Discord, Linear, Manual Runs"]
    end

    app <--> hostA
    reg --> mux
    mux <-->|"routed JSON + binary channels<br/>(max 1 hop)"| vsess --> agentB
    hubc <-->|"persisted relationship credential<br/>+ explicit hub.execute grant"| triggers
```

- **Connected hosts (`docs/connected-hosts.md`, `server/connected-hosts/`):** Each enabled peer
  registration shares one physical link carrying isolated virtual sessions. Authority is the
  intersection of caller grants and link authority, routing is strictly single-hop, and saving a
  host grants no reverse access.
- **Paseo Hub (`docs/hub.md`, `server/hub/`):** Strictly opt-in (`paseo hub connect`). By default
  a Hub connection has zero execution permissions until you explicitly grant `hub.execute`. Hub
  uses the exact same idempotent creation and message-receipt RPCs as every other client.

## 17. Permissions, identity, and security boundaries

> **In simple words.** The daemon authorizes **principals** (durable identities) using explicit,
> additive semantic permissions—never by guessing from RPC names. Pairing creates a principal and
> credential; sessions can narrow authority but never widen it.

```mermaid
flowchart LR
    invite["Pairing Invitation<br/>(single-use, expiring)"]
    principal["Principal<br/>(durable identity)"]
    cred["Device or Service Credential<br/>(rotatable, revocable)"]
    grants["Additive Grants<br/>daemon.read | daemon.manage<br/>tunnel.manage | access.manage<br/>workspace.read | workspace.write<br/>workspace.manage | automation.manage<br/>hub.execute"]
    session["Authenticated Session<br/>(equal or narrower grants)"]
    authz["Authorization Gate<br/>(server/authorization/operation-permissions.ts)"]

    invite -->|"creates"| principal
    principal --> cred -->|"authenticates"| session
    principal --> grants --> session --> authz
```

- **Additive allows only (`docs/permissions.md`):** Missing authority always denies. UI presets
  (owner, operator, viewer) expand into explicit permissions at grant time and are never stored as
  opaque roles.
- **Local trust boundary (`SECURITY.md`):** Local CLI/Desktop clients authenticate with a per-run
  `local-credential` file (`0600`) or configured password (`PASEO_PASSWORD`). Remote access adds
  relay E2EE plus daemon admission auth.
- **Unsandboxed plugins & agents:** Both coding agents and installed plugins execute with the
  daemon OS user's permissions; Paseo makes this trust boundary explicit during plugin install and
  tool permission prompts.

## 18. Plugins: extend the daemon and every client at once

> **In simple words.** A Paseo plugin is one TypeScript package installed on the daemon. Its
> server entry runs in a daemon-managed subprocess, while its client entry is compiled by the
> daemon and delivered to every connected desktop, web, iOS, and Android client automatically.

```mermaid
flowchart TB
    src["Plugin Source<br/>paseo-plugin.json +<br/>index.server.ts + index.client.tsx<br/>(registry, Git, local dir, or built-in)"]
    comp["Daemon Plugin Compiler<br/>(esbuild in plugins/compiler.ts)"]
    sub["Server Subprocess<br/>(plugins/plugin-process.ts)<br/>custom RPCs, agent hooks,<br/>custom providers, tunnel providers,<br/>usage sources, worktree hooks"]
    bundle["Compiled Client Bundle<br/>delivered over WebSocket"]
    clients["Every Connected Client<br/>(Desktop, Web, iOS, Android)<br/>screens, sidebar items, panels,<br/>slash commands, composer pills,<br/>timeline items, themes, settings"]

    src --> comp
    comp --> sub
    comp --> bundle --> clients
    sub <-->|"IPC + PaseoApi"| daemon["Daemon Runtime"]
    clients <-->|"Plugin RPCs"| sub
```

- **Built-in plugins (`plugins/`):** Paseo uses its own plugin system for many first-party
  integrations, including `.worktreeinclude` (`worktree-include`), quick tunnels
  (`cloudflared-tunnel`, `tailscale-funnel`), provider adapters (`antigravity-provider`,
  `muse-provider`, `fx-provider`, `goose-provider`, `hermes-provider`, `hoplite-provider`), and
  provider usage-source trackers (`claude-usage-source`, `codex-usage-source`,
  `copilot-usage-source`, etc.).
- **Explicit lifecycle:** User plugins require `pluginsEnabled: true` in `config.json`. Code
  reloads are explicit (`paseo plugin reload <id>`); a failed reload stays failed rather than
  silently running stale code.

## 19. Voice, dictation, schedules, and automation

> **In simple words.** Beyond interactive chat, the daemon includes first-class voice pipelines
> (dictation and two-way realtime voice) and unattended automation (cron schedules, heartbeats,
> and durable workflows).

```mermaid
flowchart LR
    subgraph voice["Voice & Dictation"]
        mic["App Audio<br/>(@getpaseo/expo-two-way-audio)"]
        dict["DictationStreamManager<br/>(server/dictation/)"]
        speech["SpeechRuntime<br/>(server/speech/)<br/>STT, TTS, turn detection"]
        vagent["Realtime Voice Agent<br/>(can call Paseo tools)"]
    end

    subgraph auto["Unattended Automation"]
        sched["ScheduleService<br/>(server/schedule/)<br/>cron expressions + run logs"]
        hb["Heartbeats & Loops<br/>(paseo heartbeat)"]
        wf["@getpaseo/workflows<br/>durable subject-keyed<br/>state machine & YAML compiler"]
        unatt["Unattended Permission Policy<br/>(unattended-permission-policy.ts)"]
    end

    mic --> dict --> speech
    mic <--> vagent
    sched --> unatt --> mgr["AgentManager"]
    hb --> mgr
    wf -.-> mgr
    vagent --> mgr
```

- **Voice (`server/speech/`, `server/dictation/`, `packages/expo-two-way-audio`):** Supports both
  push-to-talk dictation into the composer and hands-free bidirectional voice conversations backed
  by configurable speech providers.
- **Schedules & heartbeats (`server/schedule/`):** Persisted under `$PASEO_HOME/schedules/` and
  managed via `paseo schedule` / `paseo heartbeat` or the app UI.
- **Workflows (`packages/workflows`):** Provides a durable, subject-keyed workflow state machine,
  IR, DSL, and YAML compiler for structured multi-step automations.

## 20. Where data lives

> **In simple words.** Everything the daemon persists lives under `$PASEO_HOME` (default
> `~/.paseo`). High-churn agent timelines and message queues live in one SQLite database
> (`paseo.db`), while configuration, agent records, projects, workspaces, schedules, and keys
> live in Zod-validated, atomically written JSON files.

### The `$PASEO_HOME` layout

```text
$PASEO_HOME/ (default ~/.paseo)
├── paseo.db                             # SQLite (WAL): timelines & agent message queues
├── config.json                          # Mutable daemon configuration
├── server-id                            # Stable daemon ID ("srv_<base64url>")
├── daemon-keypair.json                  # X25519 keypair for relay E2EE (0600)
├── local-credential                     # Per-run local client auth token (0600)
├── hosts.json                           # Saved connected-host registrations (0600)
├── paseo.pid                            # Supervisor PID lock & published bound endpoint
├── daemon.log                           # Rotated daemon logs
├── terminal-worker.log                  # Detached terminal worker stderr
├── terminal-worker/
│   ├── <pid>.json                       # Live worker record (socket path, secret, protocol)
│   └── <version>-<hash>/                # Isolated runtime copy of terminal worker + node-pty
├── agents/
│   └── <sanitized-cwd>/<agentId>.json   # Agent record, config, runtimeInfo, persistence handle
├── projects/
│   ├── projects.json                    # Project registry
│   ├── workspaces.json                  # Workspace registry
│   ├── workspace-labels.json            # Host-local workspace label catalog
│   ├── workspace-labels.transaction.json # Recoverable compound commit journal
│   └── icons/                           # Custom project icons
├── schedules/<scheduleId>.json          # Scheduled-agent definitions
├── plugins/
│   ├── sources.json                     # Managed plugin sources
│   └── <pluginId>/<uuid>/               # Installed plugin checkouts / packages
├── runtime/managed-processes/           # Helper process records reconciled on boot
└── push-tokens.json                     # Mobile Expo push notification tokens
```

### Inside `paseo.db` (SQLite)

```mermaid
erDiagram
    SCHEMA_VERSIONS {
        text namespace
        int version
    }
    TIMELINE_SCOPES ||--o{ TIMELINE_ROWS : "contains"
    TIMELINE_SCOPES ||--o{ TIMELINE_RETIREMENTS : "tracks rewinds"
    TIMELINE_ROWS ||--o| TIMELINE_TEXT : "merged text"
    TIMELINE_ROWS ||--o{ TIMELINE_SOURCE_RANGES : "coalesced seqs"
    TIMELINE_RETIREMENTS ||--o{ TIMELINE_RETIRED_KEYS : "retired prompt keys"
    AGENT_MESSAGE_QUEUE_RECIPIENTS ||--o{ AGENT_MESSAGE_QUEUE_ITEMS : "queued prompts"
```

- **JSON stores** (`docs/data-model.md`) use atomic temp-file-plus-rename writes and runtime Zod
  validation with optional defaults for forward compatibility.
- **SQLite (`packages/server/src/server/database/internal/daemon-database.ts`)** runs in WAL mode
  with a dedicated WAL checkpointer (`wal-checkpointer.ts`) and per-subsystem schema migrations.
  Internal ephemeral agents (such as commit-message generators) use an in-memory timeline backend
  so they leave nothing on disk.

## 21. The package map

> **In simple words.** The monorepo contains 13 packages under `packages/` plus a workspace of
> built-in plugins under `plugins/`. Each package has a clear role and narrow internal
> dependencies.

| Family | Package | Directory | What it does, simply |
|---|---|---|---|
| Core contract | `@getpaseo/protocol` | `packages/protocol` | Zod wire schemas, binary frame codecs, lifecycle, permissions, and config types. |
| Transport | `@getpaseo/relay` | `packages/relay` | Noise NK and legacy NaCl box end-to-end encrypted relay channels. |
| Client SDK | `@getpaseo/client` | `packages/client` | `PaseoClient` / `PaseoApi`, WebSocket + Relay + SSH transports, creation & sync helpers. |
| Daemon | `@getpaseo/server` | `packages/server` | The Paseo daemon: agents, providers, timelines, Git/worktrees, detached terminal worker, MCP, plugins, schedules, voice, Hub, connected hosts. |
| Extensibility | `@getpaseo/plugin` | `packages/plugin` | SDK types and helpers for authoring Paseo server + client plugins. |
| | `@getpaseo/builtin-plugins` | `plugins/` | First-party built-in plugins (`.worktreeinclude`, tunnels, extra providers, usage sources). |
| | `@getpaseo/workflows` | `packages/workflows` | Durable, subject-keyed workflow state machine, IR, DSL, and YAML compiler. |
| Clients | `@getpaseo/app` | `packages/app` | Cross-platform Expo app (iOS, Android, Web, and Desktop renderer). |
| | `@getpaseo/desktop` | `packages/desktop` | Electron desktop shell: multi-window, managed daemon, in-app browser profiles. |
| | `@getpaseo/cli` | `packages/cli` | `paseo` CLI for daemon management, agents, workspaces, terminals, schedules, Hub, and plugins. |
| App primitives | `@getpaseo/highlight` | `packages/highlight` | Shared syntax highlighting used by app and server. |
| | `@getpaseo/expo-two-way-audio` | `packages/expo-two-way-audio` | Native Expo module for two-way audio streaming in voice mode. |
| | `react-native-enriched-markdown` | `packages/react-native-enriched-markdown` | Native rich-text Markdown renderer for React Native. |
| Site | `@getpaseo/website` | `packages/website` | Marketing site and documentation (`paseo.sh`, TanStack Router + Cloudflare Workers). |

## 22. A tour of the repository

```text
paseo/
├── packages/
│   ├── server/          the daemon, providers, terminal worker, SQLite, MCP, plugins
│   ├── protocol/        shared Zod schemas, binary codecs, lifecycle & permission types
│   ├── client/          TypeScript SDK (@getpaseo/client) and low-level daemon driver
│   ├── relay/           E2EE Noise NK + legacy NaCl box secure channel
│   ├── app/             Expo client (iOS, Android, web, desktop UI)
│   ├── desktop/         Electron desktop wrapper & managed daemon launcher
│   ├── cli/             paseo command-line interface
│   ├── plugin/          plugin author SDK (@getpaseo/plugin)
│   ├── workflows/       durable workflow state machine & YAML compiler
│   ├── highlight/       syntax highlighting
│   ├── expo-two-way-audio/             native bidirectional audio module
│   ├── react-native-enriched-markdown/ native rich Markdown renderer
│   └── website/         paseo.sh marketing & docs site
├── plugins/             built-in plugins (tunnels, providers, usage sources, worktree-include)
├── plugin-examples/     example plugins for authors
├── skills/              agent orchestration skills (/paseo-handoff, /paseo-advisor, /paseo-committee)
├── docs/                engineering architecture, protocol, testing, and subsystem specs
├── public-docs/         user-facing documentation published to paseo.sh/docs
├── docker/              Dockerfile and container assets (ghcr.io/getpaseo/paseo)
├── nix/ & flake.nix     Nix packaging and reproducible dev shell
├── fastlane/            iOS / Android release automation
├── scripts/             dev launchers, APK/web-UI builds, drift checks
├── .github/workflows/   CI, desktop/mobile/Docker/Nix/website release pipelines
├── README.md            quickstart, CLI, SDK, and project overview
├── CLAUDE.md            contributor & AI-agent engineering guide (AGENTS.md symlinks here)
└── SECURITY.md          threat model and security boundaries
```

## 23. When things go wrong

> **In simple words.** Networks drop, laptops sleep, providers crash, and daemons restart. Paseo
> separates transport failures from operation outcomes so a dropped socket does not kill an
> active agent or silently duplicate a prompt.

```mermaid
flowchart TB
    fail["Something fails"]
    kind{"What happened?"}
    sock["Socket dropped or<br/>mobile app suspended"]
    sockres["Liveness ping detects dead socket;<br/>client reconnects, restores owned<br/>subscriptions, and catches up timeline<br/>via paged fetch"]
    slow["One client stalls<br/>(> 8 MiB outbound buffer)"]
    slowres["Daemon closes only that physical socket;<br/>agent, terminals, and sibling sockets<br/>keep running"]
    daemon["Daemon crashes or restarts"]
    daemonres["Supervisor respawns worker;<br/>detached terminal worker keeps PTYs;<br/>SQLite timelines & creation receipts<br/>survive in the same epoch"]
    ambig["Disconnect during create or send<br/>(no conclusive receipt)"]
    ambigres["Returns unknown outcome<br/>(agent_request_outcome_unknown /<br/>DAEMON_CONNECTION_LOST);<br/>never blindly duplicates side effects"]
    prov["Provider turn fails"]
    provres["Agent transitions to error with lastError;<br/>timeline stays intact; user can retry<br/>or switch providers"]

    fail --> kind
    kind --> sock --> sockres
    kind --> slow --> slowres
    kind --> daemon --> daemonres
    kind --> ambig --> ambigres
    kind --> prov --> provres
```

- **No silent duplicate prompts:** Idempotency keys (`create_agent_request.idempotencyKey`,
  `workspace.create.request.idempotencyKey`) and per-agent `messageId` receipts ensure retries
  rejoin in-flight work or return an explicit unknown outcome rather than running a task twice.
- **Relay security errors fail closed:** A downgraded or tampered Noise NK record closes the
  channel immediately (`4002` / `4003` on client, `1008` / `1011` on daemon) without delivering
  partial plaintext.

## 24. Build, test, and ship

> **In simple words.** One npm workspaces monorepo builds the server, CLI, web UI, Electron
> desktop apps, native mobile apps, Docker image, and Nix packages. Formatting and linting use
> `oxfmt` and `oxlint`, unit/integration tests use Vitest, and UI tests use Playwright and real
> mobile device harnesses.

```mermaid
flowchart LR
    src["Monorepo Source<br/>packages/* + plugins/*"]
    subgraph checks["Local & CI Verification (ci.yml)"]
        lint["oxfmt + oxlint + knip<br/>+ acp:version-drift:check"]
        tc["npm run typecheck"]
        unit["Vitest unit & real-daemon<br/>e2e suites (real SQLite & fs)"]
        ui["Playwright browser e2e +<br/>mobile device e2e"]
    end
    subgraph artifacts["Shipped Artifacts (.github/workflows/)"]
        npm["npm packages<br/>@getpaseo/cli, @getpaseo/client,<br/>@getpaseo/plugin, ..."]
        desk["Electron Desktop<br/>macOS, Windows, Linux<br/>(desktop-release.yml)"]
        mob["iOS & Android APKs<br/>(deploy-app.yml, android-apk-release.yml)"]
        dock["Docker image<br/>ghcr.io/getpaseo/paseo<br/>(docker.yml)"]
        nix["Nix flake<br/>(nix.yml)"]
        site["paseo.sh<br/>Cloudflare Workers<br/>(deploy-website.yml)"]
    end

    src --> lint --> tc --> unit --> ui
    src --> npm
    src --> desk
    src --> mob
    src --> dock
    src --> nix
    src --> site
```

Key development commands (from `package.json`):

- `npm run dev:server` / `npm run dev:app` / `npm run dev:desktop` — run individual surfaces locally.
- `npm run build:server` — build `protocol`, `client`, `highlight`, `plugin`, `relay`, `server`
  (including the bundled detached terminal worker), and `cli`.
- `npm run typecheck` / `npm run lint` / `npm run format:check` / `npm run knip` — repo-wide
  static checks.
- `npm test` — Vitest suites across workspaces (favoring real SQLite, temp filesystems, and real
  daemon processes over mocks, per `docs/testing.md`).

## 25. Where to go next

| I want to... | Go to (in `getpaseo/paseo`) |
|---|---|
| Read the engineering architecture reference | `docs/architecture.md` |
| Understand every persisted file and schema | `docs/data-model.md` |
| Deep-dive into agent lifecycles and parentage | `docs/agent-lifecycle.md` |
| Understand live streaming vs. paged catch-up | `docs/timeline-sync.md` |
| See how detached PTYs survive restarts | `docs/terminal-worker.md` |
| Add or debug a coding-agent provider | `docs/providers.md`, `docs/custom-providers.md` |
| Build a Paseo plugin (server + client UI) | `docs/plugins.md`, `plugin-examples/` |
| Understand E2EE relay cryptography and threat model | `docs/relay-endpoint-security.md`, `SECURITY.md` |
| Understand permissions, connected hosts, or Hub | `docs/permissions.md`, `docs/connected-hosts.md`, `docs/hub.md` |
| Set up a dev environment and run tests | `docs/development.md`, `docs/testing.md`, `CLAUDE.md` |
