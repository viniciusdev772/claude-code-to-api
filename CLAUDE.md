# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

An HTTP service that wraps Claude Code headless (`@anthropic-ai/claude-agent-sdk`). `POST /v1/messages` emulates the Anthropic Messages API; `POST /v1/runs` is agent mode, where the harness keeps its own tools. Each request runs on the caller's own Claude token. `docs/DESIGN.md` holds the rationale behind most non-obvious choices; read the relevant section before changing behaviour.

## Commands

```bash
npm install
npm run dev          # tsx watch
npm start            # tsx src/index.ts, binds 127.0.0.1:8787
npm run typecheck    # the only static check; there is no linter
npm run build        # tsc -> dist/ (what the Docker image runs)
./scripts/smoke.sh   # end-to-end suite; SPENDS REAL TOKENS
```

- There are no unit tests, and no way to run a single smoke check. `smoke.sh` is one linear bash script that starts its own service instances (ports 8799 and 8802-8805) and needs a logged-in `claude` CLI, `curl` and `python3`. To exercise one thing, start the service and `curl` it. Validation, auth and metadata routes need no Claude credential.
- `smoke.sh` deletes and recreates `fixture/` and writes `sub/` in the repo root (both gitignored).
- Nothing loads `.env`; export variables yourself.
- For local work, `ALLOW_AMBIENT_CREDENTIAL=1` lets requests omit `x-claude-token` and use the host's `claude` login.
- `WORKDIR` defaults to the current directory, so a local `/v1/runs` call can edit this repo. Set `WORKDIR` to a scratch directory.

## Architecture

Request path: `server.ts` matches a `ROUTES` table whose flags (`anonymous`, `needsCredential`, `metered`) drive service auth, credential checks, rate limiting and the concurrency gate. The route handler validates the body, builds a `TurnContext`, and calls `core/run-turn.ts` (buffered) or `core/stream-turn.ts` (SSE). Both go through `prepareTurn` in `core/options.ts`, then the SDK's `query()`.

`TurnContext.mode` (`'messages'` or `'run'`) is the main fork, in `buildOptions`: `messages` strips and denies every built-in tool; `run` uses `bypassPermissions`, i.e. a shell on the container.

**Tool calling.** Caller-declared tools are registered as an in-process MCP server (`mcp__bridge__<name>`, `core/tools.ts`). A `PreToolUse` hook returns `defer`, which ends the turn with `terminal_reason: 'tool_deferred'` instead of executing. The caller runs the tool and sends a `tool_result` that resumes the session. No process is parked between requests.

**Sessions.** The service keeps no session state; transcripts live in `SESSION_DIR`. Callers get a reference HMAC-signed with a key derived from their token (`types/session-ref.ts`). It returns via `x-session-id`, body `session_id`, or packed inside `tool_use.id` as `<id>~<ref>`. When resuming, only the last user message is sent; on a cold start, `core/prompt.ts` flattens history into text because the harness does not accept assistant messages.

## Invariants

- **Never let a raw harness id or `mcp__bridge__` name reach the caller.** Tool calls go through `exposeToolUse` and session ids through `signSession`. A raw id fails verification on resume and silently starts a new conversation. There are three output paths to keep in step: `runTurn`, `streamTurn`, `streamRun`.
- A reference that does not verify means a fresh session, never an error and never "resume anyway".
- In agent mode, only bridge tool calls are returned to the caller (`isPendingForCaller`); the harness has already executed the others.
- `childEnv` (`core/credentials.ts`) is an allowlist, since agent runs can read their environment. Admit extra variables through `CHILD_ENV_PASSTHROUGH`. It must keep blanking unused credential variables (`ANTHROPIC_API_KEY` outranks the OAuth token) and pointing `CLAUDE_CONFIG_DIR` at `SESSION_DIR`; otherwise an invalid token silently falls back to the host's login. `SESSION_DIR` must never contain a login.
- `messages` mode has three tool-denial layers: `tools: []`, `disallowedTools`, and an `allowedTools` list that is set even when empty. Keep all three.
- Request fields the harness cannot honour are rejected with 400 (`UNSUPPORTED` in `validation/messages.ts`), not dropped. `max_tokens` is the exception: accepted but not enforced, because the API requires it.
- `toApiError` (`http/errors.ts`) classifies failures by matching message text, including the `cwd:` / `path:` prefixes thrown by `core/workspace.ts`. Rewording those messages changes status codes.
- Caller-supplied paths must go through `Workspace`. It checks the path, not the inode, so do not follow symlinks when walking.
- `TurnContext.signal` is optional, so forgetting it is not a type error, but without it a client disconnect does not abort the turn.

`openapi.json` is hand-maintained and served at runtime, resolved relative to the compiled route file; update it with any API change. The Docker base must be glibc, not alpine, because the SDK ships a platform-specific native binary.
