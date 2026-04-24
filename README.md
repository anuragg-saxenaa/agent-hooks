# Agent Hooks System — `.openclaw/hooks.json`

**Task:** ENG-2026-0323-001
**Status:** Complete
**Date:** 2026-03-23

## Overview

A JSON-config-driven hook system for OpenClaw that enables policy enforcement, audit logging, and custom workflow integration at the agent tool-call and session lifecycle level.

Inspired by GitHub Copilot's agent hooks GA (`.github/hooks/hooks.json`), adapted for OpenClaw's architecture.

## Architecture

This system operates as an **OpenClaw managed hook** (`agent-hooks`) that subscribes to existing plugin hook events (`before_tool_call`, `after_tool_call`, `session:start`) and the `agent:error` lifecycle event. It reads hook definitions from `.openclaw/hooks.json` and executes user-defined scripts in sandboxed subprocesses.

```
┌─────────────────────────────────────────────┐
│              OpenClaw Agent Loop             │
│                                             │
│  ┌─────────┐    ┌──────────┐    ┌────────┐  │
│  │ Session  │───▶│ Tool Call │───▶│ Result │  │
│  │  Start   │    │  (exec)  │    │        │  │
│  └────┬─────┘    └────┬─────┘    └───┬────┘  │
│       │               │              │        │
│       ▼               ▼              ▼        │
│  ┌─────────────────────────────────────────┐  │
│  │       agent-hooks managed hook          │  │
│  │  reads .openclaw/hooks.json             │  │
│  │  fires matching hook scripts            │  │
│  │  logs to logs/hooks.jsonl               │  │
│  └─────────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

## File: `.openclaw/hooks.json`

```json
{
  "version": 1,
  "hooks": [
    {
      "event": "preToolUse",
      "tool": "*",
      "script": "~/.openclaw/hook-scripts/audit-all-tools.sh",
      "enabled": true
    },
    {
      "event": "preToolUse",
      "tool": "exec",
      "script": "~/.openclaw/hook-scripts/block-dangerous-exec.sh",
      "enabled": true
    },
    {
      "event": "postToolUse",
      "tool": "*",
      "script": "~/.openclaw/hook-scripts/log-tool-results.sh",
      "enabled": true
    },
    {
      "event": "errorOccurred",
      "tool": "*",
      "script": "~/.openclaw/hook-scripts/notify-errors.sh",
      "enabled": true
    },
    {
      "event": "sessionStart",
      "tool": "*",
      "script": "~/.openclaw/hook-scripts/session-init.sh",
      "enabled": true
    }
  ]
}
```

## Hook Events

| Event | When | Input | Can Block? |
|-------|------|-------|-----------|
| `preToolUse` | Before a tool executes | tool name, args, session context | Yes — exit 1 blocks, stdout can modify args |
| `postToolUse` | After a tool completes | tool name, args, result, duration_ms | No |
| `errorOccurred` | When a tool or agent errors | tool name, args, error message, session context | No |
| `sessionStart` | When a new session begins | session key, agent id, timestamp | No |

## Hook Script Protocol

Scripts receive context as JSON on **stdin** and communicate decisions via:

- **Exit code 0**: approve / continue
- **Exit code 1**: block (preToolUse only — blocks the tool call)
- **Exit code 2+**: error (logged, does not block)
- **stdout**: For preToolUse, JSON with `{ "modifiedArgs": {...} }` to modify tool args
- **Timeout**: 5 seconds — killed with SIGTERM, logged as timeout error

## Logging

All hook executions are logged to `~/.openclaw/logs/hooks.jsonl`:

```jsonl
{"timestamp":"2026-03-23T20:30:00.000Z","event":"preToolUse","tool":"exec","hook":"block-dangerous-exec.sh","result":"blocked","duration_ms":45,"session":"agent:main:main"}
{"timestamp":"2026-03-23T20:30:01.000Z","event":"postToolUse","tool":"web_search","hook":"audit-all-tools.sh","result":"ok","duration_ms":12,"session":"agent:main:main"}
```

## Installation

1. Copy `hook/` to `~/.openclaw/hooks/agent-hooks/`
2. Copy `hooks.json` to `~/.openclaw/hooks.json`
3. Copy example scripts to `~/.openclaw/hook-scripts/`
4. Enable: `openclaw hooks enable agent-hooks`
5. Restart gateway

## Security

- Scripts run in sandboxed subprocesses with 5s timeout
- No network access by default (configurable)
- Scripts cannot modify agent state directly — only via stdout protocol
- All executions logged for audit trail
- preToolUse blocking is explicit (exit code 1 only)
