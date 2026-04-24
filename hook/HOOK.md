---
name: agent-hooks
description: "JSON-config-driven agent hooks for tool-call policy enforcement, audit logging, and workflow integration"
homepage: https://docs.openclaw.ai/automation/hooks#agent-hooks
metadata:
  {
    "openclaw":
      {
        "emoji": "🪝",
        "events":
          [
            "command:new",
            "message:received",
            "gateway:startup",
          ],
        "requires": { "bins": ["node"] },
        "install":
          [
            {
              "id": "managed",
              "kind": "managed",
              "label": "Managed hook — ~/.openclaw/hooks/agent-hooks",
            },
          ],
      },
  }
---

# Agent Hooks — `.openclaw/hooks.json`

A JSON-config-driven hook system that enables policy enforcement, audit logging, and custom workflow integration at the agent tool-call and session lifecycle level.

## What It Does

Reads hook definitions from `~/.openclaw/hooks.json` and executes user-defined scripts in sandboxed subprocesses when agent events fire:

- **preToolUse** — Before any tool call. Can approve, block, or modify args.
- **postToolUse** — After any tool call. Receives result + duration.
- **errorOccurred** — When a tool or agent errors.
- **sessionStart** — When a new session begins.

## Hook Script Protocol

Scripts receive JSON context on stdin. They communicate via:

- Exit code 0 = approve/continue
- Exit code 1 = block (preToolUse only)
- Exit code 2+ = error (logged, no block)
- stdout JSON `{ "modifiedArgs": {...} }` = modify tool args (preToolUse only)
- 5-second timeout enforced

## Requirements

- Node.js must be installed
- Hook scripts must be executable (`chmod +x`)

## Configuration

Create `~/.openclaw/hooks.json`:

```json
{
  "version": 1,
  "hooks": [
    {
      "event": "preToolUse",
      "tool": "exec",
      "script": "~/.openclaw/hook-scripts/block-dangerous-exec.sh",
      "enabled": true
    }
  ]
}
```

## See Also

- [Hooks documentation](https://docs.openclaw.ai/automation/hooks)
- [Plugin hooks architecture](https://docs.openclaw.ai/plugins/architecture#provider-runtime-hooks)
