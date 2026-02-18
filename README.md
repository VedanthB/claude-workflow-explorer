# Claude Workflow Explorer

An interactive single-file HTML dashboard for exploring your Claude Code setup — profiles, skills, hooks, MCPs, and memory system.

## Features

- **Graph** — Interactive SVG node graph. Click any node for rich details in the sidebar. Pan + zoom.
- **Profiles** — Side-by-side comparison of all 3 Claude Code profiles with CLI commands.
- **Skills** — 216 skills searchable by name and filterable by 13 categories. Click any skill for details.
- **Hooks** — Full lifecycle timeline (SessionStart → PreCompact). Click any hook for docs + why it matters.
- **MCPs** — 15 MCP servers with tools, config, and documentation links.
- **Memory** — How the claude-mem plugin works, session examples, and team sharing patterns.

## Usage

Just open `index.html` in any browser — no build step, no dependencies.

```bash
open index.html
```

## Stack

Plain HTML + vanilla JS + CSS. Self-contained single file.

## Graph Navigation

- Click **profile nodes** → launch commands, active projects, dev server setup
- Click **Skills** node → all 216 skills by category
- Click **skill category** sub-nodes → filtered skill list → navigate to Skills tab
- Click **Hooks** node → hook lifecycle overview
- Click **hook stage** sub-nodes → hooks at that stage
- Click **MCPs** node → all 15 servers
- Click **MCP** sub-nodes → individual server details
- Click **Memory** → memory system overview

Drag to pan, scroll to zoom.
