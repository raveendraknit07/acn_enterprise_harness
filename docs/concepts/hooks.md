<!-- Generated: added by agent team, 2026-04-08. Not part of the original repository. -->

# Hooks

Hooks are session lifecycle automation — shell commands that Claude Code runs at specific points in a session (start, before tool use, after a response, and so on). The agent-skills project ships one hook, `SessionStart`, whose job is to make sure every new session begins with the skill-discovery meta-skill already loaded.

## The SessionStart hook

Configured in [`hooks/hooks.json`](../../hooks/hooks.json) and implemented in [`hooks/session-start.sh`](../../hooks/session-start.sh). The script does three things:

1. **Locates the meta-skill.** Resolves its own directory and walks up to find `skills/using-agent-skills/SKILL.md` — the file that contains the skill discovery flowchart, the operating behaviors (surface assumptions, manage confusion, push back, verify before completing), and the quick-reference table of all 19 skills.

2. **Reads the meta-skill contents.** `cat`s the whole file into a shell variable.

3. **Emits a JSON payload for Claude Code.** Writes a small JSON object to stdout with two fields: `priority: "IMPORTANT"` and `message` — a short preamble followed by the full text of the meta-skill. Claude Code picks up that payload and injects the message into the session so the agent starts with the discovery flowchart already in context.

```bash
#!/bin/bash
SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
SKILLS_DIR="$(dirname "$SCRIPT_DIR")/skills"
META_SKILL="$SKILLS_DIR/using-agent-skills/SKILL.md"

if [ -f "$META_SKILL" ]; then
  CONTENT=$(cat "$META_SKILL")
  cat <<EOF
{
  "priority": "IMPORTANT",
  "message": "agent-skills loaded. Use the skill discovery flowchart to find the right skill for your task.\n\n$CONTENT"
}
EOF
else
  echo '{"priority": "INFO", "message": "agent-skills: using-agent-skills meta-skill not found. Skills may still be available individually."}'
fi
```

If the meta-skill file is missing, the script falls back to an informational message instead of failing the session — individual skills are still discoverable, you just lose the curated entry point.

The practical effect: every session starts with the agent knowing that skills exist, how to pick one, and what the non-negotiable operating behaviors are. No need to remember to load anything manually.

## How hooks are configured

Claude Code reads `hooks/hooks.json`. The format is a dictionary keyed by event name, with each event mapping to a list of hook groups:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/session-start.sh"
          }
        ]
      }
    ]
  }
}
```

Key fields:

| Field | Purpose |
|-------|---------|
| Event name (`SessionStart`, etc.) | The lifecycle moment that triggers the hook |
| `type: "command"` | Tells Claude Code to execute a shell command |
| `command` | The command line to run |
| `${CLAUDE_PLUGIN_ROOT}` | Environment variable Claude Code sets to the plugin's root directory |

Hooks can be stacked — add more entries to the `hooks` array inside a `SessionStart` group, or more groups to the `SessionStart` list, and they'll all run.

## Where hooks run and when

Hooks execute on the machine running Claude Code, with the user's permissions, as ordinary shell processes. They run at the event they're registered for:

- **SessionStart** fires once, when a new Claude Code session begins (including after `/clear`). This is the only event the agent-skills plugin uses.
- Other Claude Code hook events (PreToolUse, PostToolUse, Stop, and so on) are available but unused by this plugin.

The hook's stdout becomes the message Claude Code sees. Non-zero exit codes can fail the session, so keep hooks defensive — notice how `session-start.sh` checks for the meta-skill file before reading it.

## Customizing or extending hooks

Two typical customizations:

**Add your own SessionStart behavior.** Create a new script alongside `session-start.sh`, make it executable, and add another entry to the `hooks` array in `hooks.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          { "type": "command", "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/session-start.sh" },
          { "type": "command", "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/my-extra-hook.sh" }
        ]
      }
    ]
  }
}
```

**Replace the meta-skill injection.** If you want a trimmed or project-specific skill index at session start, fork `session-start.sh` to read a different file. Keep the same JSON output shape (`priority` + `message`) so Claude Code still understands it.

If you're writing a hook that enforces automated behavior ("always run X before commits"), remember: the harness runs the hook, not Claude. Claude can't choose to skip it, which is precisely why hooks are the right place to encode non-negotiable behavior.

## Gotchas

**Hooks run as bash.** The command in `hooks.json` is `bash ${CLAUDE_PLUGIN_ROOT}/hooks/session-start.sh`, not a cross-platform wrapper. On Windows, this means you need a bash runtime available (Git Bash, WSL, Claude Code's bundled shell). Don't rely on PowerShell-only syntax or Windows-only paths.

**Path resolution uses `CLAUDE_PLUGIN_ROOT`.** Never hardcode absolute paths to the plugin directory, and don't assume the current working directory is the plugin root — it usually isn't. Use `${CLAUDE_PLUGIN_ROOT}` in `hooks.json`, and inside scripts resolve paths relative to `$(dirname "$0")` as `session-start.sh` does. A hook that works on your machine and breaks on someone else's is almost always a hardcoded-path bug.

**Stdout is the contract.** Anything your hook prints to stdout becomes part of the message Claude Code processes. Stray `echo` statements or debug output will leak into the session. Redirect diagnostics to stderr (`echo "debug" >&2`) or a log file.

**JSON must be valid.** Malformed JSON from a hook can confuse Claude Code's hook parser. If you're templating a message into JSON, escape embedded quotes and newlines, or use a tool like `jq` to build the payload safely.

**Non-zero exits can block sessions.** A hook that exits with an error might fail the whole `SessionStart` lifecycle. Guard against missing files, missing commands, and unexpected environment states — the agent-skills hook's `if [ -f "$META_SKILL" ]` check is the minimum pattern to follow.
