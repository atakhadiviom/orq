# orq — AI CLI Orchestrator

**One prompt. Five AI tools. Claude manages, the others execute.**

`orq` is a Claude Code skill + CLI that acts as an orchestration manager for all the AI coding tools on your machine. Instead of choosing which AI to use, you describe the task — Claude reasons about the best tool for each subtask and dispatches them automatically.

---

## How it works

```
You → orq "build an auth module with tests and docs"
              ↓
        Claude (manager) reads your workspace
              ↓
    Decomposes into subtasks → dispatches to specialists:

    codex exec "implement auth.py" --full-auto
    codex exec "write test_auth.py" --full-auto
    gemini -p "generate AUTH.md" -y
    gh copilot -- -p "write commit message" --allow-all-tools
              ↓
        Claude synthesizes all outputs → final summary
```

No static routing. Claude reasons from the actual task and codebase context.

---

## Tool roster

| Tool | Best for |
|---|---|
| **codex** | Code generation, bug fixes, unit tests, refactoring |
| **opencode** | Multi-step features, full-stack, complex agentic sessions |
| **gh copilot** | Git tasks — commit messages, PR summaries, diffs |
| **gemini** | Long-context analysis, docs, README generation |
| **claude** | Architecture decisions, security audits, code review |

---

## Requirements

All 5 tools must be installed:

```bash
# Codex
npm install -g @openai/codex

# Gemini CLI
brew install gemini-cli   # or: npm install -g @google/gemini-cli

# OpenCode
brew install opencode

# GitHub Copilot CLI
gh extension install github/gh-copilot

# Claude Code (you're already here)
npm install -g @anthropic-ai/claude-code
```

---

## Install

### Option A — Claude Code skill (`/orq` slash command)

1. Download [`skills/orq/SKILL.md`](skills/orq/SKILL.md)
2. Place it at:
   ```
   ~/.claude/skills/orq/SKILL.md
   ```
3. Restart Claude Code — `/orq` will appear in your skill list

### Option B — CLI (`orq` command in terminal)

```bash
curl -fsSL https://raw.githubusercontent.com/atakhadiviom/orq/main/bin/orq \
  -o ~/.local/bin/orq && chmod +x ~/.local/bin/orq
```

Make sure `~/.local/bin` is in your `$PATH`:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
```

---

## Usage

### As a Claude Code skill
```
/orq create a todo Flutter app
/orq add rate limiting to this API with tests and docs
/orq review the auth module for security issues then write a commit message
```

### As a CLI
```bash
orq "create a todo Flutter app"
orq --dry-run "add rate limiting with tests"   # preview without running
orq --list-tools                                # show the routing table
```

---

## Real example

**Prompt:** `orq "create a todo Flutter app"`

| Subtask | Tool | Output |
|---|---|---|
| Scaffold + implement full app | opencode | `main.dart` with Todo model, home screen, FAB, swipe-to-delete, Material 3 |
| Widget tests | codex | 5 tests — all passing ✅ |
| README | gemini | Project README with features, setup, structure |

---

## Architecture

The `bin/orq` script sends your task to `claude -p` with a system prompt that defines all 5 tools and their strengths. Claude reads the workspace, decomposes the task, and invokes the other CLIs via Bash — sequentially or in parallel as appropriate.

The `skills/orq/SKILL.md` does the same thing but as a Claude Code skill triggered by `/orq`.

---

## License

MIT
