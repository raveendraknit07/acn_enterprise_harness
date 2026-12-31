<!-- Generated: added by agent team, 2026-04-08. Not part of the original repository. -->

# Common issues

Fixes for the problems people hit most often when installing and using agent-skills. Each entry follows the same shape: **symptom** → **cause** → **fix**.

## Claude Code marketplace install fails with SSH error

**Symptom:** Running `/plugin marketplace add addyosmani/agent-skills` prints:

```
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.
```

**Cause:** Claude Code's marketplace clones repositories over SSH by default. If you do not have an SSH key configured on your GitHub account, the clone fails.

**Fix:** Tell git to rewrite `git@github.com:` URLs to HTTPS for fetches. This is also what the project's own CI uses:

```bash
git config --global url."https://github.com/".insteadOf "git@github.com:"
```

Then retry:

```
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills
```

As an alternative, [add an SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

## Plugin not loading after install

**Symptom:** `/spec`, `/plan`, `/build`, `/test`, `/review`, `/code-simplify`, and `/ship` return "Unknown command" after a successful install.

**Cause:** The plugin is registered with the marketplace but was not activated, or a different plugin name was used during install.

**Fix:** Confirm the plugin is installed and enabled:

```
/plugin list
```

You should see `agent-skills@addy-agent-skills` with status `enabled`. If it is missing or disabled, re-run install using the exact plugin name:

```
/plugin install agent-skills@addy-agent-skills
```

Restart the Claude Code session so the new commands register. If `/plugin list` still does not show the plugin, re-add the marketplace:

```
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills
```

## Skills not activating automatically

**Symptom:** The agent ignores skills and does not follow the expected workflow — no spec before code, no failing test before a fix, no verification checklist at the end.

**Cause:** Skill content is not in the agent's context. Skills activate only when the agent can read them — either because they are loaded into the system prompt, referenced in a rules file, or named directly in the conversation.

**Fix:** Choose one of:

- **Reference the skill by name in the prompt:**

  ```
  Follow the test-driven-development skill for this change.
  ```

- **Load the skill into the rules file** so it is in context for every turn:

  ```bash
  # Claude Code
  cat skills/test-driven-development/SKILL.md >> CLAUDE.md

  # Cursor
  cp skills/test-driven-development/SKILL.md .cursor/rules/test-driven-development.md
  ```

- **Start with the meta-skill loaded.** Put `skills/using-agent-skills/SKILL.md` in your rules file so the agent has the decision tree available and can pick the right skill per task.

See the [Choose the right skill](../guides/choose-the-right-skill.md) guide for which skills to load per task type.

## Session start hook fails

**Symptom:** At session start, Claude Code reports an error mentioning `hooks/session-start.sh`, a non-zero exit, or `bash: command not found`.

**Cause:** The hook script is not marked executable, or bash is not on the path at the location the hook expects (common on Windows).

**Fix:**

```bash
# Make the hook executable
chmod +x hooks/session-start.sh
```

If you are on Windows without a POSIX shell, verify that bash is available — install Git Bash or WSL, and ensure `bash` is on the path. Check that `CLAUDE_PLUGIN_ROOT` is set in the session environment; the hook uses it to locate plugin files.

```bash
echo $CLAUDE_PLUGIN_ROOT
```

If it is empty, re-install the plugin so Claude Code sets the variable.

## SKILL.md frontmatter rejected / skill not discovered

**Symptom:** A skill you added or edited does not appear in discovery, or `claude plugin validate .` reports frontmatter errors.

**Cause:** Invalid YAML frontmatter. The most common issues:

- Missing `name` or `description` field
- `description` longer than 1024 characters
- `name` field does not match the directory name
- Unquoted colons or special characters inside the `description`

**Fix:** Open the skill's `SKILL.md` and verify the frontmatter:

```yaml
---
name: my-skill-name
description: "Does the thing. Use when the triggering condition holds."
---
```

Checklist:

```bash
# name must match directory
ls skills/
grep "^name:" skills/my-skill-name/SKILL.md

# description under 1024 chars
awk '/^description:/{print length($0)}' skills/my-skill-name/SKILL.md

# validate the whole plugin
claude plugin validate .
```

If the description contains a colon, wrap it in double quotes. See [Write a skill](../guides/write-a-skill.md) for the full frontmatter template.

## Gemini CLI install fails

**Symptom:** `gemini skills install` errors out with "path not found" or "no skills detected".

**Cause:** The path to the skills directory is wrong. Gemini CLI expects either a git URL with `--path skills` or an absolute/relative path to the local `skills/` directory with a trailing slash.

**Fix:** Install from the repo directly:

```bash
gemini skills install https://github.com/addyosmani/agent-skills.git --path skills
```

Or from a local clone — use a trailing slash so Gemini treats the argument as a directory:

```bash
gemini skills install ./agent-skills/skills/
```

If you cloned to a non-standard location, pass an absolute path:

```bash
gemini skills install /absolute/path/to/agent-skills/skills/
```

See [gemini-cli-setup.md](../gemini-cli-setup.md) for the full setup.

## Skills creating too much context / slow responses

**Symptom:** Responses are slow, the agent seems to ignore instructions partway through, or context runs out mid-task.

**Cause:** Too many skills loaded at once. Every skill consumes tokens, and loading all 19 at the start of a session leaves little room for actual code.

**Fix:** Load 2-3 skills at a time, scoped to the current task. Follow context-specific loading:

| Working on... | Load |
|---|---|
| A new feature | `spec-driven-development`, `planning-and-task-breakdown` |
| Writing code | `incremental-implementation`, `test-driven-development` |
| UI work | `frontend-ui-engineering`, `browser-testing-with-devtools` |
| Bug fix | `debugging-and-error-recovery`, `test-driven-development` |
| Review | `code-review-and-quality`, plus one of `security-and-hardening` / `performance-optimization` |
| Deploy | `git-workflow-and-versioning`, `ci-cd-and-automation`, `shipping-and-launch` |

Swap skills as the task moves between phases rather than keeping them all loaded. Keep the `using-agent-skills` meta-skill loaded throughout — it is small and helps the agent pick what to load next. See [Choose the right skill](../guides/choose-the-right-skill.md) for the full mapping.

## Related

- [Getting started](../getting-started.md)
- [Choose the right skill](../guides/choose-the-right-skill.md)
- [Write a skill](../guides/write-a-skill.md)
- [Skill anatomy](../skill-anatomy.md)
