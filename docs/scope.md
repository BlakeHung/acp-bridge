# acp-bridge Scope

This document is the source of truth for what acp-bridge supports, what it
supports with caveats, and what it deliberately does not implement. Use it
to set expectations when a Client picks acp-bridge from the ACP registry or
launches it as a subprocess.

acp-bridge positions itself as a **minimal ACP adapter for local AI**, not
a full agent runtime. Anything that would require persistence, an external
auth provider, or a hosted control-plane surface is intentionally out of
scope.

## Protocol versions

acp-bridge **supports both ACP v1 and v2** on the same code base. The
Client negotiates the version at `init` time by sending its preferred
`protocolVersion`. acp-bridge picks the highest version both sides support
and emits the corresponding wire shape for every notification and method.

| Client | Wire emitted by acp-bridge |
|---|---|
| Zed, JetBrains, ACP UI, Meuxe, ACP Inspector, Codex CLI adapter (v1) | ACP v1 |
| OpenCode v2 preview, future v2-only Clients | ACP v2 |

The two wire surfaces are not a separate feature flag — every notification
goes through `acp::notify_*_for(version, …)` dispatchers. v1 Clients
see no behavior change from previous versions; v2 Clients receive
spec-shaped v2 payloads.

> **v2 spec pin (2026-11-24).** The v2 documents at
> `agentclientprotocol.com/protocol/v2/` were evaluated on 2026-11-24 —
> the spec site publishes no versioned snapshot, so "current v2" here means
> "the site content on that date". Under that revision, advertising
> `capabilities.session` carries three baseline requirements acp-bridge
> does **not** yet meet: `session/resume` support, `idempotencyKey`
> dedup on `session/prompt`, and `state_update` reporting `running`
> when foreground work starts. v2 also requires accepting or holding
> prompts during active work — acp-bridge currently rejects with
> `turn_in_progress` instead. These are tracked gaps, not bugs; treat
> the v2 wire as preview-quality until they close.

## Supported

### Methods (v1 + v2 baseline)

| ACP surface | Status | Notes |
|---|---|---|
| `initialize` | ✅ | Negotiates v1/v2; emits the corresponding `agentCapabilities` + `agentInfo` shape (v1) or `capabilities` + `info` shape (v2) |
| `session/new` | ✅ | Multi-session with per-session conversation history. `mcpServers` accepted but ignored (acp-bridge does not relay MCP) |
| `session/prompt` | ✅ | Progress via `session/update` notifications (thinking, tool calls, answer chunks). v1 final response carries `stopReason` (`end_turn` / `max_turn_requests`). v2 final response carries `messageId` and the turn end is reported via `state_update` |
| `session/cancel` notification | ✅ | Aborts active LLM requests and reports cancellation on both wire versions. Subprocess tools (bash/git) are killed with their process group on drop; synchronous file tools finish before cancellation takes effect |
| `session/end` (v1) / `session/close` (v2 baseline) | ✅ | Removes the session and frees its history. Both methods share the same implementation |
| `session/list` (v2 baseline) | ✅ | Returns currently active sessions as `{sessions: [{sessionId, cwd}], nextCursor: null}` |
| `session/new` cwd | ✅ | `cwd` is canonicalized and must name an existing directory; anything else is rejected with `-32602` (`data.reason` carries the validation failure). The working directory is never silently rewritten |
| Prompt result `status` | ✅ | Three values: `completed` (model answered within budget), `partial` (tool budget exhausted — model answered via a forced wrap-up; `stopReason: max_turn_requests`), `failed` (error or no usable answer). Automation should branch on `partial` vs `completed`, not on the presence of text |
| Turn `evidence` | ✅ | Structured per-turn counters: v1 prompt responses carry `evidence {rounds, toolCalls, toolsOk, toolsFailed, toolsDenied, toolsTimedOut, outputsTruncated, budgetHit, wallMs}`; v2 carries the same object on the turn-ending `state_update`. `budgetHit` is `null`, `"rounds"`, or `"failure_streak"` |
| Streaming `agent_message_chunk` | ✅ | Typed `content: {type: "text", text: …}`. v1 and v2 use the same discriminator |
| `agent_thought_chunk` | ✅ | Typed `content: {type: "text", text: ""}` — emitted so Clients render the thought bubble |
| `tool_call` (v1) / `tool_call_update` (v1 + v2) | ✅ | Carries the required `toolCallId`, `title`, `kind`, `status`. v1 Clients see `tool_call`; v2 Clients see only `tool_call_update` with `status: "in_progress"` |
| `plan` (v1) / `plan_update` (v2) | ✅ | `plan_update` carries `plan: {type: "items", planId, entries[]}` so v2 Clients can track multiple plans |
| `available_commands_update` (v1 + v2) | ✅ | Slash-command menu: `/read`, `/ls`, `/search`, `/edit`, `/shell` |
| `session_info_update` (v1 + v2) | ✅ | Title defaults to cwd basename, updated to first line of user prompt after each turn |
| `usage_update` (v1 + v2) | ✅ | Estimated `used` (chars / 4 across session history) + `size` from `LLM_MODEL_CONTEXT` (default 32768) |
| `state_update` (v2 only) | ✅ | Emitted at end of each prompt with `state: "idle"` + `stopReason`. v2 Clients ignore unknown discriminators so a v1 Client never sees it |
| Request ID echo | ✅ | Numeric AND string/UUID request ids are echoed verbatim — fixes the issue where Meuxe's UUID ids were silently dropped |
| Stdout framing | ✅ | Newline-delimited JSON, one object per line |

### Built-in tools

| Tool | Description |
|---|---|
| `read_file` | Read a file (sandboxed, max 1 MB) |
| `list_dir` | List directory contents (max 4 levels, max 200 entries) |
| `search_code` | Grep for a literal string in files under the working dir (max 50 matches). Symlinks are skipped; depth is bounded |
| `write_file` | Create or overwrite a file (max 5 MB). `..` escapes and symlinked escapes are rejected; all writes resolve beneath a capability-pinned workspace fd (`cap-std`), so a parent-dir swap mid-write cannot escape |
| `edit` | Replace a unique substring in a file. Fails on missing / ambiguous / empty matches |
| `web_fetch` | HTTP/HTTPS GET with HTML reduction. **Off by default** — requires `LLM_WEB_ALLOWLIST`. Redirects are limited to 5 hops and re-validated against the allowlist on every hop. Body capped at 5 MB enforced *while downloading* (oversized bodies stop feeding memory and return a truncated note) |
| `bash` | Run a bash command with a real wall-clock timeout and process-group kill (`LLM_TOOL_TIMEOUT`, default 120 s). Cancellation kills the process group. Note: no OS-level sandbox (see "Things acp-bridge is not") |
| `git_status` | Compact `git status --short --branch` |
| `git_diff` | Unified diff, optional `path` filter, optional `staged: true` (`--cached`) |
| `git_log` | One-line-per-commit log, `max_count` clamped to 1–200 |
| `git_commit` | Stage listed paths (or `git add -u`) and commit with the supplied message |

### Execution budgets

| Budget | Env var | Default | Behavior |
|---|---|---|---|
| Tool rounds per turn | `LLM_MAX_TOOL_ROUNDS` | 50 | Exhausted → one wrap-up call (no tools) → `partial` status with `stopReason: max_turn_requests`, or `failed` if no usable answer |
| Per-tool wall time | `LLM_TOOL_TIMEOUT` | 120 s | bash/git/web_fetch killed (process group) on expiry; file tools are bounded and synchronous |
| Whole-turn deadline | `LLM_TURN_TIMEOUT` | 0 (off) | Turn aborted as `failed`; async tools killed via the same process-group path |
| Identical-failure streak | `LLM_TOOL_FAILURE_STREAK` | 3 | Same tool+args erroring N times consecutively aborts the loop into the same bounded wrap-up |
| Tool output cap | — | 50 KB | UTF-8-safe truncation with a `[note]` marker; the result carries a `truncated` flag |

### Tool policy (`[policy]` + `LLM_POLICY_*`)

Every tool call is gated by a capability rule before dispatch:

| Capability | Tools | Env var | Default |
|---|---|---|---|
| read | `read_file`, `list_dir`, `search_code` | `LLM_POLICY_READ` | `allow` |
| write | `write_file`, `edit` | `LLM_POLICY_WRITE` | `allow` |
| shell | `bash`, `git_*` | `LLM_POLICY_SHELL` | `audit` |
| web | `web_fetch` | `LLM_POLICY_WEB` | `audit` |

Actions: `allow` executes; `audit` emits a visible `[policy:audit]` notice then executes (a logged proceed); `confirm` executes only with a grant — either a deployment-scope `[policy] grants` / `LLM_POLICY_GRANTS` entry, or a live single-use permit issued by the Client via `session/permit` (capability-scoped, optionally tool-scoped, TTL ≤ 3600s, consumed on first match — a `confirm`-blocked call consumed by a permit emits `[policy:permit]`), else a structured `Denied` result naming how to grant; `deny` returns a structured `Denied` tool error without executing. `LLM_POLICY_DENY_PATHS` / `deny_path_globs` is a workspace-relative glob deny list applied to file tools' `path` argument AND to every path `list_dir`/`search_code` enumerate — `.env` contents cannot leak through a search either. Defaults cover credential-shaped files (`.env`, `*.pem`, `*.key`, `.ssh/**`, `.aws/**`, `.gnupg/**`). `*` does not cross `/`, `**` does; a glob without `/` matches basenames at any depth.

## Supported with caveats

| ACP surface | Caveat | How to enable |
|---|---|---|
| Image content blocks (`ContentBlock::Image`) | Off by default. With support off, image blocks are **dropped before dispatch** and the Client gets a visible text notice (`[note: image content was removed…]`) instead of a provider 400 | Set `LLM_SUPPORTS_IMAGE=true` or `[llm].supports_image = true` |
| `session/prompt` with audio / embedded resource content | Not parsed; audio/resource blocks are silently dropped from the prompt | Out of scope; document if you need it |
| `mcpServers` on `session/new` | Accepted for spec compatibility but **not relayed** to the underlying LLM. The agent uses its own built-in tool set | Future work; tracked but not scheduled |

## Configuration contract

Configuration is strict — startup fails (exit code 2) rather than
silently defaulting when:

- the TOML config file is unreadable or does not parse,
- the file contains an unknown section or field (`deny_unknown_fields`
  on every table — a config written for fields this binary does not know
  is a config error, not a forward-compat hint),
- a present `LLM_*` env var does not parse (non-numeric port/timeout,
  non-boolean flags, non-finite temperature, …).

Env vars override file values; an absent env var or missing config file
falls back to documented defaults. See `config.toml.example` for the
accepted fields.

## Deliberately not implemented

These methods are part of the ACP surface but acp-bridge intentionally
does not implement them. When called, the agent responds with `code: -32601`
(JSON-RPC `Method not found`) carrying a `data: {reason: …}` field that
explains *why*, so Clients can log a clear root cause instead of a generic
error.

| Method | Reason | Error code |
|---|---|---|
| `session/load` / `session/resume` (no `LLM_SESSION_DIR`) | acp-bridge has no persistence layer | `-32001` (`data.reason: "no_persistence"`) |
| `session/load` / `session/resume` (store enabled, unknown id) | No snapshot for the id | `-32002` (`data.reason: "session_not_found"`) |
| `session/load` (store enabled, unreadable snapshot) | Corrupt or unreadable snapshot file | `-32001` (`data.reason: "load_failed"`) |
| `session/delete` (v2 optional) | No persistence to delete from; use `session/close` instead | `-32601` (`data.reason: "not_implemented"`) |
| `session/set_mode` | `session/new` does not return a `modes` array | `-32602` (`data.reason: "no_modes"`) |
| `auth/login` | `initialize` returns `authMethods: []` | `-32601` (`data.reason: "no_auth_methods"`) |
| `auth/logout` | Same | `-32601` (`data.reason: "no_auth_methods"`) |
| `fs/read_text_file`, `fs/write_text_file` | acp-bridge never requests client-side file operations | `-32601` (`data.reason: "agent_does_not_call_client_fs"`) |
| `terminal/*` | Same | `-32601` (`data.reason: "agent_does_not_call_client_terminal"`) |

The Client should consult `agentCapabilities` (v1) / `capabilities`
(v2) to detect these gaps before calling — spec-compliant Clients
(Zed, JetBrains, ACP Inspector) already do this. The error responses
above are a safety net for Clients that don't.

## Things acp-bridge is not

- **Not a session database.** Without `LLM_SESSION_DIR` there is no
  persistence at all. With it set, sessions snapshot to flat JSON files
  at turn boundaries and `session/load` can restore them across
  restarts. Session execution and snapshot writes are single-owner via
  an OS flock on `{id}.lock` (held for the session's lifetime; the
  kernel releases it on process death — a second live process gets
  `session_busy`, not a race). Each turn writes a durable
  `{id}.turn` intent marker before any tool runs; a marker that
  survives to load marks the restored history `interrupted` — never
  replayed. Commits are content-bound: the `{id}.done` manifest names
  the body's sha256, swapped atomically after tmp+fsync+rename, and a
  `{id}.json.prev` rotation keeps the last verifiable generation — a
  save killed mid-commit loads the previous committed state, not a
  guess. Schema is validated on load (format_version, session_id match,
  message_count, required fields). The store itself is bounded: 2 MB
  per snapshot, 500 files, 64 MB total, with quota check+write
  serialized under `store.lock` — over-limit saves are skipped rather
  than truncated. Still honest limits: advisory locks only (bypass
  writers exist outside this API), no cross-machine coordination, no
  compaction, no encryption at rest.
- **Not an auth provider.** No login flow, no token storage, no user
  identity. If you need per-user sessions, route through a Client that
  gates on its own identity.
- **Not an MCP server.** acp-bridge ignores `mcpServers` in `session/new`.
  Built-in tools are the only tool surface.
- **Not a v1-only agent.** acp-bridge supports both ACP v1 and v2
  on the same code base. See "Protocol versions" above.
- **Not a web transport.** Transport is stdio JSON-RPC only — there is no
  HTTP / WebSocket / SSE surface. Use a proxy (e.g. `acp2api`) if you
  need to expose acp-bridge to a browser.
- **Not a hardened `bash` sandbox.** `bash` runs whatever it is told with
  the working dir as cwd. There is no `seccomp` / `firecracker` / `bubblewrap`
  boundary. Don't run acp-bridge as root; don't trust untrusted prompts.

## Roadmap

- **Optional MCP relay.** Opt-in via config to honor `mcpServers` in
  `session/new`.
- **ACP v2 `agent_message` upsert.** Currently acp-bridge emits the
  `agent_message_chunk` variant only. The v2 RFD allows chunk-only
  emission; an upsert path can be added later without breaking
  spec-compliant Clients.
- **ACP v2 `terminal_update` / `terminal_output_chunk`.** Agent-owned
  terminal output is not currently emitted — acp-bridge returns tool
  results as text content.

## How to verify a Client works against this scope

The `tests/clients/` integration tests spawn acp-bridge as a subprocess
and drive it through the protocol sequences emitted by named Clients.
Init payloads are pulled directly from each Client's source code, not
guessed:

- `tests/clients/zed_style.rs` — Zed / JetBrains style: full client
  capabilities declared, image + text in the prompt, `session/load` and
  `session/set_mode` called and gracefully rejected.
- `tests/clients/inspector_style.rs` — ACP Inspector style: minimal
  capabilities, request-id fuzz (numeric + UUID + null), prompt with
  `ContentBlock::ResourceLink`.
- `tests/clients/minimal_style.rs` — Codex CLI adapter style: minimal
  capabilities, bare tool-call round-trip, session-end at finish.
- `tests/clients/notifications.rs` — spec notification shapes
  (`available_commands_update`, `session_info_update`, `usage_update`).
- `tests/clients/protocol_version.rs` — v1 / v2 wire-shape dispatch.

Run them with:

```sh
cargo test --test clients -- --test-threads=1
```

These tests are the contract. If you find a real Client whose
expectations diverge from what the tests assert, the test is wrong, not
the Client — open an issue and we will update both.
## Security boundaries and replay limitations

The 2026-12-15 Hange R1 independent test falsified a runtime-wide “out-of-scope rejection has zero side effects” claim: file tools enforced their boundary, but an allowed `bash` command created a file outside the working directory. The guarantee applies to bounded file tools, not shell execution.

- `bash` and `git_*` run with the bridge process user's permissions. A cwd is only a starting directory. The default `audit` policy logs and executes; `allow` executes too. Neither constrains paths or network access, and file deny globs do not inspect shell commands.
- Existing restriction option: `LLM_POLICY_SHELL=deny` disables the entire shell capability, including `git_*`. `confirm` is an authorization gate, not isolation: a granted command remains unrestricted. To retain shell execution with confinement, use external OS/container filesystem and egress controls. A future scoped-shell option would require OS-enforced isolation, fail-closed startup on unsupported platforms, and escape tests for absolute paths, symlinks, subprocesses, and network access; command-string filtering is insufficient. This option is not implemented.
- `write_file` retains its existing leading-slash normalization: `/tmp/example.txt` writes workspace-relative `tmp/example.txt`. Its success message now includes the workspace-qualified destination and the relative path to use with `read_file`. Absolute paths outside the artifact store are not accepted by `read_file`.
- `toolsDenied` counts both policy and filesystem-scope refusals. It remains a subset of `toolsFailed` (all error results), preserving the evidence API. Consumers must not add these two counters together; execution errors excluding denials are `toolsFailed - toolsDenied`.
- After successful session recovery under the ownership lock, a surviving `.turn` marker is durably marked `interrupted`. It remains evidence of unverified side effects until a subsequent turn completes durably. Merely inspecting a stored snapshot does not change its marker.
- Tool journal deduplication is scoped to tool-call delivery within a turn. It does not implement request-level `idempotencyKey` support: resending a prompt in the same session, or after process restart and load, can execute side effects again. Both Hange replay scenarios remain acceptance cases for future request-level deduplication; this fix does not claim exactly-once execution.
