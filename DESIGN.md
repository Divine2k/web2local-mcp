# `web2local_mcp` — Design Document & Module-Wise Plan (v1)

## 1. Overview & Goals

### Problem Statement
Web-based LLMs such as Claude Web, Gemini Web, and ChatGPT Web can now connect to custom remote tools using the **Model Context Protocol (MCP)**. However, because these models run in the cloud, they cannot read or edit files on your local machine directly.

`web2local_mcp` is a lightweight, security-focused local MCP server that lets a cloud-hosted web LLM inspect, search, and make targeted code edits inside **one** chosen project folder on your computer—without granting full filesystem access, shell access, or visibility into your personal machine details.

### Design Philosophy
- **Barebones v1 first:** Keep the initial version small, predictable, and easy to audit. Ship the core workflow cleanly before adding advanced automation.
- **Secure by default:** Assume the remote model can make mistakes or be steered by untrusted text inside repository files. Every file read, search, diff, and write passes through strict isolation and redaction layers.
- **Clean module boundaries:** Separate transport, authentication, path safety, secret filtering, file storage, and Git inspection so each piece can be tested and extended independently in later iterations.

### Explicit v1 Non-Goals
- No shell or terminal command execution (no `bash`, `powershell`, `npm`, `pytest`, etc.).
- No file deletion or renaming.
- No directory navigation outside the single active project root (no `cd`, no switching projects remotely).
- No built-in cloud relay server or mandatory external account.
- No external identity provider (Auth0, Clerk, Okta, etc.) required.

---

## 2. Web LLM Compatibility & Transport Research Summary

### The Cloud-to-Local Constraint
A web LLM runs on the provider's cloud servers, not inside your browser. As a result, it **cannot** reach `http://localhost` or a private local IP directly. It requires:
1. A **public HTTPS URL** (port `443`) reachable from the cloud.
2. MCP's **Streamable HTTP** transport: a single endpoint (conventionally `/mcp`) that receives JSON-RPC messages via HTTP `POST` and returns either a standard JSON response or a scoped Server-Sent Events (`text/event-stream`) stream.
3. Standard **OAuth 2.1** authorization metadata so the web app can authenticate without relying on static headers typed into a UI.

### Client Requirements Comparison

| Client | Transport & URL | Authentication Requirements | Notable Constraints |
| :--- | :--- | :--- | :--- |
| **Claude Web** | Public HTTPS, Streamable HTTP (`/mcp`) | OAuth 2.1 with **PKCE (`S256`)**, **Dynamic Client Registration** (RFC 7591), **Protected Resource Metadata** (RFC 9728), and HTTP `401` `WWW-Authenticate` challenge | Requires `Origin`/`Host` validation; UI does not accept static API keys for custom connectors |
| **Gemini Web** | Public HTTPS, Streamable HTTP (protocol up to `2025-11-25`) | Dynamic Client Registration OAuth (with **RFC 9207 `iss`** issuer matching and **RFC 8707** resource audience matching), or manual Bearer/API-key header | Consumer custom apps currently carry account/region/history gates on Google's side |
| **ChatGPT Web** | Public HTTPS, Streamable HTTP (`/mcp`) | OAuth 2.1 with **PKCE (`S256`)**, **Authorization Server Metadata** (RFC 8414), RFC 7591, RFC 9728, and RFC 8707 | Connects from OpenAI's cloud; `@` mention triggers tools |

### Why v1 Uses MCP Tools Only
MCP defines multiple primitives (Tools, Resources, Prompts). Across Claude Web, Gemini Web, and ChatGPT Web, **Tool calling** is the most consistently supported and predictable mechanism. In v1, every read, search, edit, and Git inspection capability is exposed as an MCP Tool.

---

## 3. High-Level System Architecture

`web2local_mcp` runs locally and binds **strictly to `127.0.0.1`** (never `0.0.0.0`). When you want to collaborate with a web LLM, you start an external HTTPS tunnel (`cloudflared`, `ngrok`, or Tailscale Funnel) pointing at the local port and pass that tunnel's HTTPS address to `web2local_mcp` via `--public-url`. Stopping either the server or the tunnel immediately cuts off remote access.

```mermaid
flowchart LR
    LLM["Web LLM Cloud (Claude / Gemini / ChatGPT)"]
    Tunnel["External HTTPS Tunnel (cloudflared / ngrok / Tailscale Funnel)"]
    LocalSrv["Local web2local_mcp Server (127.0.0.1 only)"]
    Auth["Auth & Transport Middleware (OAuth 2.1 + Origin/Host + Rate Limit)"]
    Pipeline["Security Pipeline (Path Jail -> Visibility Policy -> Redactor / Sanitizer)"]
    Engine["Storage, Snapshots & Read-Only Git Engine"]
    Workspace["Single Active Workspace Root (relative virtual paths only)"]
    State["~/.web2local/ (config.toml, snapshots, audit.jsonl)"]

    LLM -- "HTTPS /mcp (Streamable HTTP)" --> Tunnel
    Tunnel -- "Local HTTP" --> LocalSrv
    LocalSrv --> Auth
    Auth --> Pipeline
    Pipeline --> Engine
    Engine --> Workspace
    Engine -. "Outside workspace" .-> State
```

### Tech Stack & Rationale

| Component | Choice | Why It Fits |
| :--- | :--- | :--- |
| **Language / Runtime** | Python 3.11+ | Matches your preference, readable, and easy to extend for local developer workflows |
| **MCP SDK** | Official `mcp` SDK (`FastMCP`) | Native `streamable-http` transport plus built-in `OAuthAuthorizationServerProvider`, `AuthSettings`, and `ClientRegistrationOptions` helpers |
| **HTTP Server** | Starlette + Uvicorn | Lightweight ASGI stack underlying the MCP SDK; clean place for `Host`/`Origin`, body-size, and rate-limit middleware |
| **Validation** | Pydantic v2 | Strict schema validation for tool inputs, tool outputs, and local config |
| **Ignore Matching** | `pathspec` | Reliable Git-style glob matching for `.gitignore`, `.mcpignore`, and denylist rules |
| **CLI** | Typer (or Click) | Clean subcommands (`serve`, `profile`, `history`, `undo`) with clear terminal output |

---

## 4. Authentication & Session Security

Because the tunnel places the MCP endpoint on the public internet, strong authentication is mandatory even for a barebones v1.

### Primary Mode: Built-in Minimal OAuth 2.1 (Zero External Services)
`web2local_mcp` acts as both a minimal **OAuth 2.1 Authorization Server** and the **Resource Server** guarding `/mcp`. It implements the discovery and flow standards required by Claude, Gemini, and ChatGPT web:
- **RFC 9728** — Protected Resource Metadata (`/.well-known/oauth-protected-resource`)
- **RFC 8414** — Authorization Server Metadata (`/.well-known/oauth-authorization-server`)
- **RFC 7591** — Dynamic Client Registration (so web clients register themselves automatically)
- **RFC 8707** — Resource Indicators (binds tokens strictly to your tunnel's `--public-url`)
- **RFC 9207** — Issuer (`iss`) parameter included in authorization redirects
- **PKCE (`S256` required)** — Proof Key for Code Exchange protects the authorization code even if intercepted

### Terminal Pairing Code Flow
When you start `web2local serve`, the server prints a short-lived, one-time **pairing code** directly in your local terminal. No external password database or third-party account is needed. Anyone who guesses your tunnel URL cannot authorize a client without reading your terminal screen.

```mermaid
sequenceDiagram
    participant Client as "Web LLM Client"
    participant Server as "web2local_mcp (via HTTPS tunnel)"
    participant Browser as "Your Browser"
    participant Term as "Local Terminal"

    Client->>Server: "POST /mcp (no token)"
    Server-->>Client: "401 Unauthorized + WWW-Authenticate (RFC 9728)"
    Client->>Server: "GET /.well-known/oauth-protected-resource & auth metadata"
    Client->>Server: "POST /register (Dynamic Client Registration)"
    Server-->>Client: "client_id"
    Term-->>Browser: "Shows one-time pairing code locally"
    Client->>Browser: "Opens /authorize (with PKCE S256 challenge)"
    Browser->>Server: "Submits pairing code & approves scope"
    Server-->>Client: "Redirect with authorization code + iss (RFC 9207)"
    Client->>Server: "POST /token (code + PKCE verifier)"
    Server-->>Client: "Short-lived access token (in memory only)"
    Client->>Server: "POST /mcp (Authorization: Bearer <token>)"
```

Key properties of the pairing and token layer:
- **Single-use pairing code & lockout:** Invalid guesses are rate-limited and temporarily locked out after a small number of failures (e.g., 5 attempts). The code expires after a short window (e.g., 10 minutes) or upon first successful use, with a fresh code generated if you explicitly approve another client locally.
- **In-memory ephemeral tokens:** Access tokens (e.g., 1-hour lifetime) and refresh tokens live in memory only. Restarting or stopping the server immediately revokes every active session.
- **Exact URL matching:** `--public-url` sets the canonical issuer and resource identifier so RFC 8707 and RFC 9207 checks pass cleanly behind the tunnel.

### Dev / Testing Mode (`--auth-mode bearer`)
For local testing with the MCP Inspector or clients that allow custom headers, `--auth-mode bearer` disables OAuth and generates a random high-entropy Bearer token for that single run (printed once in your terminal).

### Transport Hardening & Read-Only Mode
- **`Host` and `Origin` validation:** Reject requests whose `Host` header does not match the configured `--public-url` host or `127.0.0.1:<port>`, and reject unexpected browser `Origin` headers to mitigate DNS rebinding attacks.
- **Request size caps & rate limiting:** Limit HTTP body size (e.g., 1 MB) and apply basic per-client/per-IP request rate limits so a runaway loop or unauthenticated scanner cannot tie up disk I/O.
- **`--read-only` flag:** When passed at startup, `write_file` and `edit_file` are not registered at all—the LLM cannot even see write tools, making code reviews risk-free.

---

## 5. Workspace Scoping & Named Profiles

Configuration lives outside every project repository at `~/.web2local/config.toml` (with restrictive user-only file permissions where the OS supports them).

### Example `config.toml`
```toml
[defaults]
max_file_bytes = 262144        # 256 KB
max_read_lines = 500
max_tree_entries = 500
max_search_results = 80
respect_gitignore = true

[profiles.my-api]
root = "D:/projects/my-api"
extra_ignore = ["data/", "*.sqlite"]

[profiles.docs-site]
root = "D:/projects/docs-site"
read_only = true
```

### Strict Single-Active-Root Rule
- You choose one profile locally at startup: `web2local serve --profile my-api --public-url https://...`.
- The server loads **only** that profile's root directory for the lifetime of the process.
- The LLM never receives the list of other profiles, cannot switch profiles, cannot inspect parent folders, and never sees real OS paths. Every path exchanged over MCP is a POSIX-style relative virtual path such as `src/app.py`.

---

## 6. Security & Leakage Prevention Model

Security is enforced as a **five-layer pipeline** that runs on every tool call regardless of what the LLM asks for.

### Layer 1: Path Jail (Virtual-to-Real Containment)
Every incoming path goes through strict normalization and canonicalization (the process of resolving a path to its single true absolute location on disk) before any filesystem call:
1. Normalize separators to `/` and strip leading `./` where harmless.
2. Reject empty control characters or null bytes (`\x00`).
3. Reject absolute paths (`/etc/passwd`), Windows drive-letter paths (`C:\...`, `D:file.txt`), UNC network paths (`\\server\share`), and parent traversal segments (`..`).
4. Reject **Windows reserved device names** (`CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`, with or without extensions) so file operations cannot hit OS devices.
5. Resolve the target with `os.path.realpath` and verify containment using `os.path.commonpath([real_root, real_target]) == real_root`.
6. **Block symlinks and Windows junctions/reparse points** in v1 (both when walking directories and when opening files) so a link inside the repo cannot point outside it.
7. Re-validate the resolved path immediately before opening or replacing a file to reduce time-of-check/time-of-use gaps.

### Layer 2: File Visibility Policy
A file must pass all visibility checks before it can appear in `list_tree`, `search_text`, `read_file`, `git_status`, or `git_diff`—or be targeted by `write_file`/`edit_file`:
- **Non-overridable hardcoded denylist** (always blocked, even if un-ignored in `.gitignore`):
  - `.git/`, `.web2local/`
  - `.env`, `.env.*`
  - Private keys and certificates: `*.pem`, `*.key`, `*.p12`, `*.pfx`, `id_rsa*`, `id_ed25519*`
  - Auth/credential files: `.npmrc`, `.pypirc`, `.netrc`, `*credentials*`, `*secret*`
- **Project ignore files:** Respects `.gitignore` (when enabled) and an optional `.mcpignore` for files you want Git to track but the web LLM to ignore. Because the hardcoded denylist runs *first* and cannot be negated, a `!.env` line in `.gitignore` still cannot expose `.env`.
- **Binary & size caps:** Detect binary files via null-byte checks and UTF-8 decode validation, refusing to return binary blobs. Enforce strict caps on file size (`256 KB` default), read window (`500` lines), tree output (`500` entries), and search hits (`80` matches).

### Layer 3: Outbound Secret Scanner & Redactor
Before any text leaves the server (`read_file`, `search_text`, `git_diff`), it passes through a secret scanner combining:
- **Curated regex rules** for common credential formats (cloud access keys, API tokens, private key blocks, JWTs, bearer tokens, database connection strings containing passwords).
- **High-entropy assignment detection** for suspicious variable assignments (e.g., `api_key = "..."`, `password = "..."`, `token: "..."`).

Detected values are replaced inline with typed placeholders such as `[REDACTED:API_KEY]`, `[REDACTED:PRIVATE_KEY]`, or `[REDACTED:DB_URL]`. The response includes `redacted: true` and a count of redactions so the LLM knows text was masked.

### Layer 4: Redacted-File Edit Protection (Preventing Silent Corruption)
A subtle failure mode occurs when an LLM reads a redacted file, sees `API_KEY="[REDACTED:API_KEY]"`, and then writes that placeholder back over the real secret on disk. To prevent this:
- **`write_file` full overwrite** is **blocked** on any existing file where the secret scanner detects secrets.
- **`edit_file`** scans the raw file on disk to record which line numbers contain secrets, and **rejects** the entire edit if:
  - any `new_text` contains the literal `[REDACTED:` marker, or
  - any requested replacement touches a line containing a detected secret.

In both cases, the tool returns a clear, non-leaking error telling the LLM to leave credential lines unchanged.

### Layer 5: Error & Metadata Sanitization
All tool handlers run inside a central error sanitizer. Internal exceptions (`PermissionError`, `OSError`, `FileNotFoundError`, subprocess failures) are converted into clean, structured error messages referencing **only** virtual relative paths and error codes—never OS usernames, hostnames, absolute directory paths, environment variables, or Python tracebacks.

---

## 7. Barebones v1 Tool Specification

All 8 tools use strict Pydantic input schemas and return structured JSON payloads. Write tools (`write_file`, `edit_file`) are omitted when the server runs with `--read-only`.

| Tool | Mode | Purpose |
| :--- | :--- | :--- |
| `workspace_info` | Read | Returns active profile alias, `read_only` flag, configured limits, and whether Git is available |
| `list_tree` | Read | Lists filtered directory structure using virtual paths |
| `search_text` | Read | Searches text or regex across visible files and returns redacted matches |
| `read_file` | Read | Reads a line range from a file with line numbers, `content_hash`, and redaction flag |
| `write_file` | Write | Creates a new file or atomically overwrites an existing file with a hash check |
| `edit_file` | Write | Applies one or more exact search-and-replace edits atomically |
| `git_status` | Read | Shows filtered working-tree status without arbitrary shell execution |
| `git_diff` | Read | Shows filtered, redacted Git diff with line caps |

### Detailed Tool Contracts

1. **`workspace_info`**
   - **Input:** none.
   - **Output:** `{ profile, read_only, git_available, limits: { max_file_bytes, max_read_lines, max_tree_entries, max_search_results } }`.
   - **Rule:** Never returns the real OS root path or other profile names.

2. **`list_tree`**
   - **Input:** `path: str = "."`, `max_depth: int = 3`, `glob: str | None = None`.
   - **Output:** `{ entries: [{ path, type: "file" | "dir", size_bytes? }], truncated: bool }`.
   - **Rules:** Enforces Path Jail, Visibility Policy, symlink skip, and `max_tree_entries`.

3. **`search_text`**
   - **Input:** `query: str`, `path: str = "."`, `is_regex: bool = False`, `glob: str | None = None`, `max_results: int = 50`.
   - **Output:** `{ matches: [{ path, line_number, text, redacted }], truncated: bool }`.
   - **Rules:** Skips ignored/binary/oversized files; runs Redactor on every matched line before returning; caps regex execution complexity/length to avoid slowdowns.

4. **`read_file`**
   - **Input:** `path: str`, `start_line: int = 1`, `end_line: int | None = None`.
   - **Output:** `{ path, content, start_line, end_line, total_lines, content_hash, truncated, redacted, redaction_count }`.
   - **Rules:** `content_hash` is the **SHA-256** digest of the raw file bytes on disk (used for safe follow-up edits). Output lines are numbered and bounded by `max_read_lines`.

5. **`write_file`** *(omitted in `--read-only`)*
   - **Input:** `path: str`, `content: str`, `expected_hash: str | None = None`.
   - **Output:** `{ path, created: bool, content_hash, snapshot_id }`.
   - **Rules:** Creating a new file requires the target not to exist (or `expected_hash` omitted and file absent). Overwriting an existing file requires `expected_hash` to match the current raw file SHA-256, and is rejected if the existing file contains detected secrets or if `content` contains `[REDACTED:`.

6. **`edit_file`** *(omitted in `--read-only`)*
   - **Input:** `path: str`, `edits: list[{ old_text: str, new_text: str }]`, `expected_hash: str`.
   - **Output:** `{ path, content_hash, snapshot_id, diff_preview }`.
   - **Rules:** `expected_hash` must match the current raw file SHA-256. Each `old_text` must match **exactly once** (preventing ambiguous replacements). All edits are applied in memory first; if any edit fails or hits a secret-protected line, nothing is written to disk.

7. **`git_status`**
   - **Input:** none.
   - **Output:** `{ available: bool, entries: [{ path, status }] }`.
   - **Rules:** Runs fixed `git status --porcelain=v1 -z` with `shell=False` and `cwd` set to the validated workspace root. Drops entries blocked by the Visibility Policy and returns virtual paths only.

8. **`git_diff`**
   - **Input:** `path: str | None = None`, `staged: bool = False`, `max_lines: int = 400`.
   - **Output:** `{ diff: str, truncated: bool, redacted: bool }`.
   - **Rules:** If `path` is supplied, it is validated by the Path Jail and Visibility Policy first, then passed strictly after `--` (`git diff [--cached] -- <rel_path>`) so a filename starting with `-` can never be interpreted as a Git flag. Hunks for ignored/denylisted files are stripped, outbound text passes through the Secret Redactor, and output is capped at `max_lines`.

---

## 8. Write Safety, Rollback & Audit Trail

### Optimistic Concurrency (`expected_hash`)
Because you may also have the project open in your editor, every overwrite or edit requires the SHA-256 hash returned by the most recent `read_file`. If the file changed on disk in the meantime, the write fails cleanly with a conflict error telling the LLM to re-read first.

### Atomic Writes & Line-Ending Preservation
To prevent half-written files on crashes or interruptions, writes go to a temporary file inside the same directory and swap into place via `os.replace`. Existing files keep their detected line endings (`\r\n` vs `\n`), which matters especially on Windows so diffs stay clean.

### Automatic Local Rollback Snapshots
Before every `write_file` or `edit_file` modifies the disk, the original file (or a `"created"` marker for brand-new files) is saved **outside** the workspace at:

```text
~/.web2local/snapshots/<profile>/<session_id>/<seq>/
├── manifest.json    # virtual path, action ("create"|"modify"), timestamp, old/new hashes
└── original.bak     # raw bytes prior to modification (omitted for "create")
```

Two local-only CLI commands manage recovery—even if the workspace is not a Git repository:
- `web2local history [--profile <name>]` — lists recent sessions and file changes.
- `web2local undo <snapshot_id>` — restores the backed-up file (or removes a newly created file after local confirmation).

### Append-Only Audit Log
Every tool call appends a structured JSON line to `~/.web2local/logs/audit.jsonl` recording: timestamp, session ID, tool name, virtual path, outcome (`ok` / `blocked` / `error`), snapshot ID (if written), and redaction count. It **never** logs secret values, full file contents, or pairing codes.

---

## 9. Module-Wise Architecture & Repository Layout

```text
web2local_mcp/
├── DESIGN.md
├── pyproject.toml
├── src/
│   └── web2local_mcp/
│       ├── __init__.py
│       ├── config.py                  # Module 1: profile store & settings
│       ├── security/
│       │   ├── path_jail.py           # Module 2: virtual-to-real containment
│       │   ├── policy.py              # Module 3: denylist, ignores, binary/size checks
│       │   └── redactor.py            # Module 4: secret scanning, redaction, error sanitizer
│       ├── storage/
│       │   ├── files.py               # Module 5a: hashing, line endings, atomic I/O, patch engine
│       │   ├── snapshots.py           # Module 5b: local rollback snapshots & undo
│       │   └── audit.py               # Module 5c: metadata-only JSONL audit logger
│       ├── git_readonly.py            # Module 6: safe read-only Git wrapper
│       ├── auth/
│       │   └── oauth_provider.py      # Module 7a: OAuth 2.1 + DCR + PKCE + pairing UI
│       ├── transport/
│       │   └── middleware.py          # Module 7b: Host/Origin, body cap, rate limiter
│       ├── server/
│       │   └── mcp_app.py             # Module 8a: FastMCP tool wiring & error wrapper
│       └── cli.py                     # Module 8b: serve, profile, history, undo commands
└── tests/
    ├── test_path_jail.py
    ├── test_policy.py
    ├── test_redactor.py
    ├── test_files_and_snapshots.py
    ├── test_git_readonly.py
    └── test_oauth_and_transport.py
```

### Module Breakdown

| # | Module | Responsibility | Key Invariants | Dependencies |
| :- | :--- | :--- | :--- | :--- |
| 1 | `config` | Load/validate `~/.web2local/config.toml`, resolve a single named profile, manage default limits and CLI overrides | Only one profile active per server run; config lives outside workspace | `tomllib`, Pydantic |
| 2 | `security/path_jail` | Normalize virtual paths, reject Windows/POSIX escapes, block symlinks/reparse points, confirm containment with `commonpath` | Every filesystem call receives a `ResolvedPath` minted by this module | stdlib (`os`, `pathlib`, `stat`) |
| 3 | `security/policy` | Enforce non-overridable denylist, `.gitignore`, `.mcpignore`, binary detection, and size limits | Hardcoded denylist runs first and cannot be negated by ignore files | `pathspec`, `config`, `path_jail` |
| 4 | `security/redactor` | Regex + entropy secret scanning, typed placeholder replacement, secret line tracking, safe error conversion | Raw secret text never leaves the server; internal OS paths never enter error strings | stdlib (`re`, `math`) |
| 5 | `storage/*` | SHA-256 hashing, atomic temp-file writes, CRLF/LF preservation, unique-match patching, backup snapshots, JSONL audit log | Failed writes leave the original file untouched; every successful write produces a snapshot | `path_jail`, `policy`, `redactor` |
| 6 | `git_readonly` | Run fixed read-only `git status` / `git diff` commands with `shell=False` and `--` separators | No arbitrary Git commands or flags; output filtered and redacted identically to file tools | `subprocess`, `path_jail`, `policy`, `redactor` |
| 7 | `auth/*` & `transport/*` | Implement `OAuthAuthorizationServerProvider` (RFC 7591/8414/8707/9207/9728, PKCE `S256`, terminal pairing screen, ephemeral tokens), Bearer fallback, `Host`/`Origin`, body limit, and rate limits | Unauthenticated calls always receive `401` with metadata header; tokens live in memory only | `mcp` SDK, Starlette |
| 8 | `server/mcp_app` & `cli` | Register the 8 FastMCP tools (omitting writes in `--read-only`), wire audit logging and error sanitization, provide local CLI commands | Zero stack traces returned to MCP clients; binds strictly to `127.0.0.1` | All modules above, Uvicorn, Typer |

---

## 10. Phased Implementation Plan

### Phase 1: Foundation, Security Core & Storage
- **Modules:** `config`, `security/path_jail`, `security/policy`, `security/redactor`, `storage/files`, `storage/snapshots`, `storage/audit`.
- **Goal:** A solid, thoroughly tested local library with zero network code yet.
- **Verification:**
  - Path traversal tests (`../`, `C:\Windows`, `\\server\share`, `CON`, `NUL`, null bytes).
  - Windows symlink / junction escape tests confirming links cannot escape the root.
  - Policy tests confirming `.env`, `.git/config`, and `*.pem` stay hidden even if negated in `.gitignore`.
  - Redactor tests covering API keys, private key blocks, JWTs, DB URLs, and **redacted-file edit guards** (verifying `write_file` and `edit_file` refuse to overwrite secrets with `[REDACTED:...]` placeholders).
  - Atomic write, CRLF preservation, `expected_hash` conflict, and snapshot undo tests.

### Phase 2: Tool Layer & Read-Only Git
- **Modules:** `git_readonly`, `server/mcp_app`.
- **Goal:** All 8 MCP tools working cleanly with full error sanitization and audit logging.
- **Verification:**
  - `git_status` and `git_diff` tests inside both Git and non-Git folders.
  - Flag-injection test passing a path like `--output=foo` to `git_diff` (must be rejected or treated safely after `--`).
  - Verify `git_diff` strips ignored/denylisted files and redacts secrets.
  - Verify `--read-only` omits `write_file` and `edit_file` from tool listing.

### Phase 3: Local OAuth 2.1, Middleware & Streamable HTTP
- **Modules:** `auth/oauth_provider`, `transport/middleware`.
- **Goal:** Secure, web-LLM-compatible HTTP endpoint on `127.0.0.1`.
- **Verification:**
  - Discovery endpoint checks (`/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server`).
  - End-to-end Dynamic Client Registration + PKCE `S256` + pairing code flow (including wrong-code lockout and expired-code rejection).
  - `Host`/`Origin` spoofing tests returning `403`.
  - Connect **MCP Inspector** over Streamable HTTP in both OAuth mode and `--auth-mode bearer` mode.

### Phase 4: CLI Polish & Live Web LLM Verification
- **Modules:** `cli`, packaging (`pyproject.toml`), user setup guide.
- **Goal:** Smooth daily workflow and confirmed compatibility with real web clients.
- **Verification:**
  - Test `web2local profile add/list`, `web2local serve`, `web2local history`, and `web2local undo`.
  - Start an HTTPS tunnel (`cloudflared` or `ngrok`), pass `--public-url`, and run live read -> search -> edit -> `git_diff` -> local `undo` cycles from Claude Web, Gemini Web, and ChatGPT Web (noting any client-specific quirks discovered).

---

## 11. Key Risks, Edge Cases & v2 Iteration Roadmap

### Risks & Mitigations
- **Changing tunnel URLs:** Free quick tunnels (`cloudflared` / `ngrok`) generate a new URL each run, which requires re-registering the connector URL in the web LLM. *Mitigation:* Document optional named/static tunnel domains for regular use while keeping quick tunnels working seamlessly.
- **Web LLM tool timeouts:** Cloud clients can abort slow tool calls. *Mitigation:* Keep all tools fast and non-blocking (no interactive terminal approval prompts during tool calls); cap search/tree/diff sizes.
- **False positives in secret scanning:** Entropy checks can occasionally flag harmless hashes or long base64 strings. *Mitigation:* Tune patterns during Phase 1/4 and allow explicit profile-level non-secret tuning in v2 without weakening the hardcoded file denylist.
- **Windows line endings and case sensitivity:** Windows paths are case-insensitive while POSIX virtual paths are case-sensitive. *Mitigation:* Normalize comparisons consistently when checking denylist rules and reserved device names, and preserve existing `\r\n` vs `\n` on write.

### Planned v2 Enhancements
1. **Optional approval / staging mode:** Write edits to a temporary preview area and apply them via a local web or terminal diff viewer.
2. **Allowlisted test & lint runner:** Run strictly pre-approved commands (e.g., `pytest`, `ruff`, `npm test`) with no arbitrary shell arguments, capped output, and timeouts.
3. **Safe `delete_file` and `rename_file`:** Move deleted files into `~/.web2local/snapshots/...` (recoverable trash) instead of permanently deleting them.
4. **Multi-file transactional edits:** Apply coordinated edits across several files as a single atomic batch with one rollback snapshot ID.
5. **Built-in tunnel helper:** Optional convenience flag to launch and cleanly shut down `cloudflared` automatically alongside `web2local serve`.
