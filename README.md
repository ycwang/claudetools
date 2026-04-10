# claude-chat-to-md

Convert Claude Code chat sessions (`.jsonl`) to readable Markdown.

Reads session files from `~/.claude/projects/` and produces clean Markdown output, including subagent conversations.

## Usage

### List sessions

```bash
uv run claude_chat_to_md.py --list
uv run claude_chat_to_md.py -l -p myproject   # filter by project name
```

### Convert a session

```bash
# By UUID prefix
uv run claude_chat_to_md.py 2354ca15

# By index from --list
uv run claude_chat_to_md.py 3

# By title substring
uv run claude_chat_to_md.py "fix auth bug"

# Most recent session
uv run claude_chat_to_md.py --latest

# Most recent for a specific project
uv run claude_chat_to_md.py --latest -p myproject
```

### Output modes

```bash
# Full verbose (default) — all tool calls, results, code blocks, subagents
uv run claude_chat_to_md.py --latest

# Compact — tool calls as one-liners, no results or code blocks
uv run claude_chat_to_md.py --latest --compact

# User only — just the human side of the conversation
uv run claude_chat_to_md.py --latest --user-only
```

### Save to file

```bash
uv run claude_chat_to_md.py --latest -o chat.md
uv run claude_chat_to_md.py --latest -c -o chat_compact.md
```

### Batch convert

```bash
uv run claude_chat_to_md.py --all -d output/
uv run claude_chat_to_md.py --all -p myproject -c -d output/
```

## Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--list` | `-l` | List all discovered sessions |
| `--latest` | | Convert the most recent session |
| `--all` | | Convert all sessions |
| `--project` | `-p` | Filter by project path substring |
| `--output` | `-o` | Write to file instead of stdout |
| `--output-dir` | `-d` | Output directory for `--all` mode |
| `--compact` | `-c` | One-liner tool calls, no results/code blocks |
| `--user-only` | `-u` | Only user messages |
| `--no-subagents` | | Exclude subagent conversations |
| `--no-tool-results` | | Exclude tool result blocks |
