# Pammi Agents Config

This repository tracks the configuration and workspace files for Pammi agents in the OpenClaw system.

## Structure

```
pammi-agents-config/
├── agents/
│   └── visual-content-pammi/   # Visual content creation agent
└── openclaw-config/
    └── .openclaw/              # OpenClaw system configuration
        └── openclaw.json
```

## How to Sync

The canonical source of truth for these files lives on the system:

| File | Canonical Location |
|------|--------------------|
| `agents/visual-content-pammi/*` | `/data/workspace/agents/visual-content-pammi/` |
| `openclaw-config/.openclaw/openclaw.json` | `/data/.openclaw/openclaw.json` |
| `.openclaw/agents/visual-content-pammi/agent/*` | `/data/.openclaw/agents/visual-content-pammi/agent/` |

This repo is a versioned snapshot. PRs track changes, not live state.

## Agents

### visual-content-pammi 🎨

Visual content creation specialist. Creates diagrams, charts, concept cards, thumbnails, mascots, and infographics. Does NOT write full posts or publish anything.

## Contributing

1. Create a feature branch
2. Make your changes
3. Open a PR
4. After approval, sync the changes to the canonical locations
