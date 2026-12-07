# claude-state

A lightweight CLI for managing session-scoped state in [Claude Code hooks](https://code.claude.com/docs/en/hooks) and [skills](https://code.claude.com/docs/en/skills).

## Why

Claude Code hooks often need to track state across a session (e.g., "only nudge once", "remember if lint errors were pre-existing"). A skill's script can need the same (e.g., "the ID of the resource this session created"). Without a shared mechanism, each one invents its own marker files, polluting `/tmp` and duplicating logic.

`claude-state` provides a single key-value store per session, scoped automatically by `session_id`.

## Installation

```bash
brew install kym6464/tap/claude-state
```

Or via NPM:

```bash
npm install -g @kym6464/claude-state
```

Then invoke it to make sure it works:

```bash
claude-state --help
```

## Usage

```
claude-state [--session-id <id>] <command> <key> [value]
```

### Commands

| Command           | Description               | Exit code              |
| ----------------- | ------------------------- | ---------------------- |
| has <key>         | Check if a key exists     | `0` if set, `1` if not |
| get <key>         | Print the value of a key  | `1` if not set         |
| set <key>         | Set a flag (boolean true) |                        |
| set <key> <value> | Set a key to a value      |                        |
| delete <key>      | Remove a key              |                        |
| list              | Print all key-value pairs |                        |

### Session ID

`claude-state` resolves the session ID from the first of these that is set:

1. The `--session-id` option.
2. The `CLAUDE_CODE_SESSION_ID` environment variable. Claude Code sets it for hooks, for commands that Claude runs with the Bash tool, and for commands that a skill injects when it loads. In all three cases you don't need to pass anything, and stdin is left unread.
3. The `session_id` field of the hook's JSON input on stdin.

To use a different session than the current one, pass the session ID explicitly:

```bash
claude-state --session-id <id> <command> <key> [value]
```

### Storage

State is stored in `${TMPDIR:-/tmp}/claude-state/<session_id>.json`. Each session gets its own file, automatically created on first write.

## Examples

### Simple hook — only fire once per session

A `PostToolUse` hook that provides feedback to Claude, but only the first time:

```bash
#!/bin/bash
claude-state has migration_warning_sent && exit 0
claude-state set migration_warning_sent
cat <<'EOF'
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "This project uses v2 of the config format. See docs/migration.md before making changes."
  }
}
EOF
```

### Hook that also reads stdin

`claude-state` takes the session ID from the environment, so stdin stays available when your hook needs to inspect the tool input/output:

```bash
#!/bin/bash
claude-state has deprecation_warning_sent && exit 0

if grep -q 'legacyApi'; then
  claude-state set deprecation_warning_sent
  # ... output nudge JSON
fi
```

### Skill script that remembers a value

A script that Claude runs from a skill, which creates a preview environment once per session and reuses it afterwards:

```bash
#!/bin/bash
if ! url=$(claude-state get preview_url); then
  url=$(create-preview-environment)
  claude-state set preview_url "$url"
fi
echo "$url"
```

### Skill that shows stored state when it loads

A skill can [inject](https://code.claude.com/docs/en/skills#inject-dynamic-context) a stored value into its own text, so Claude sees the state of the session without running a command. A failed injected command aborts the skill, and `get` exits 1 when the key is not set, so give it a fallback:

```markdown
Preview environment for this session: !`claude-state get preview_url || echo "none yet"`
```
