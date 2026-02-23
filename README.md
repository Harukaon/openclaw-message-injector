# openclaw-message-injector

An OpenClaw workspace extension that prepends custom text to every user message before it reaches the agent.

## How it works

Uses the `before_agent_start` hook to inject `prependContext` — your custom text gets prepended to every message the agent receives.

## Installation

1. Copy the extension files to your workspace:

```bash
mkdir -p ~/.openclaw/workspace/.openclaw/extensions/message-injector
cp index.ts openclaw.plugin.json ~/.openclaw/workspace/.openclaw/extensions/message-injector/
```

2. Add configuration to `~/.openclaw/openclaw.json` under `plugins.entries`:

```json
{
  "plugins": {
    "entries": {
      "message-injector": {
        "enabled": true,
        "config": {
          "enabled": true,
          "prependText": "Your custom text here"
        }
      }
    }
  }
}
```

3. Restart the Gateway:

```bash
openclaw gateway restart
```

## Configuration

| Field | Type | Description |
|-------|------|-------------|
| `enabled` | boolean | Enable or disable the injector (default: true) |
| `prependText` | string | Text to prepend before every user message |

## Use cases

- Force the agent to always run `memory_search` before answering
- Inject system-level instructions that can't be ignored
- Add context or reminders to every conversation turn

## License

MIT
