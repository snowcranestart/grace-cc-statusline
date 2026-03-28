# ✿ Kawaii Statusline for Claude Code

A beautiful, info-rich status line for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that works on **Linux**, **macOS**, and **Windows** (Git Bash / MSYS2).

## Features

- **Model indicator** — icon + name (Opus 🎵 / Sonnet 📝 / Haiku 🍃)
- **Project folder** — current working directory name
- **Context window** — animated progress bar with color-coded usage (🌱→🧠→⚡→🔥)
- **Token stats** — cumulative input/output tokens
- **Cache stats** — cache read/write tokens
- **Cost tracker** — session cost in USD
- **Git status** — branch, modified/staged/untracked files, ahead/behind
- **Skills / Plugins / MCP** — counts of installed extensions

## Quick Install

```bash
git clone <this-repo> kawaii-statusline
cd kawaii-statusline
bash install.sh
```

The installer will:
1. Install `jq` if not present (auto-detects your package manager)
2. Copy `statusline.sh` to `~/.claude/`
3. Add the `statusLine` config to `~/.claude/settings.json` (preserves your existing settings)

Then restart your Claude Code session.

## Manual Install

1. Install [jq](https://jqlang.github.io/jq/download/)
2. Copy `statusline.sh` to `~/.claude/statusline.sh`
3. Add to `~/.claude/settings.json`:
   ```json
   {
     "statusLine": {
       "type": "command",
       "command": "bash ~/.claude/statusline.sh"
     }
   }
   ```
4. Restart Claude Code

## Requirements

- **Claude Code** CLI
- **jq** (auto-installed by `install.sh`)
- **Bash** (available on all platforms — Git Bash on Windows)

## Uninstall

```bash
rm ~/.claude/statusline.sh
```

Then remove the `"statusLine"` block from `~/.claude/settings.json`.

## License

MIT
