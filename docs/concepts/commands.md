<!-- Generated: added by agent team, 2026-04-08. Not part of the original repository. -->

# Commands

Slash commands are the entry points to the agent-skills workflow. Each one is a short Markdown file that, when invoked, activates the right skills for a specific phase of the development lifecycle — so you type `/spec` instead of remembering to load `spec-driven-development` by hand.

## The 7 commands

| Command | Skills activated | When to use |
|---------|------------------|-------------|
| `/spec` | `spec-driven-development` | Starting a new project or feature with no written requirements |
| `/plan` | `planning-and-task-breakdown` | You have a spec and need implementable tasks with acceptance criteria |
| `/build` | `incremental-implementation` + `test-driven-development` (falls back to `debugging-and-error-recovery` on failure) | Implementing the next pending task from the plan |
| `/test` | `test-driven-development` (plus `browser-testing-with-devtools` for UI) | Writing or running tests, proving behavior |
| `/review` | `code-review-and-quality` (plus `security-and-hardening`, `performance-optimization` as needed) | Reviewing a change before merge |
| `/code-simplify` | `code-simplification` | Code works but is harder to read or maintain than it should be |
| `/ship` | `shipping-and-launch` + `ci-cd-and-automation` + `git-workflow-and-versioning` | Preparing to deploy to production |

These seven map to the six lifecycle phases (`Define → Plan → Build → Verify → Review → Ship`) with `/code-simplify` as an extra review-phase entry point that's common enough to deserve its own verb.

## How commands work in Claude Code

A Claude Code slash command is just a Markdown file in `.claude/commands/`. The filename becomes the command name (`spec.md` → `/spec`), and the file's contents become a prompt that gets injected when the user invokes the command. Here's `/build` in full:

```markdown
---
description: Implement the next task incrementally — build, test, verify, commit
---

Invoke the agent-skills:incremental-implementation skill alongside agent-skills:test-driven-development.

Pick the next pending task from the plan. For each task:

1. Read the task's acceptance criteria
2. Load relevant context (existing code, patterns, types)
3. Write a failing test for the expected behavior (RED)
4. Implement the minimum code to pass the test (GREEN)
5. Run the full test suite to check for regressions
6. Run the build to verify compilation
7. Commit with a descriptive message
8. Mark the task complete and move to the next one

If any step fails, follow the agent-skills:debugging-and-error-recovery skill.
```

The frontmatter `description` is what appears in Claude Code's command picker. The body is the instruction the agent receives — it names the skills to invoke and spells out the concrete steps. Commands are orchestration glue: they don't contain engineering knowledge themselves, they just know which skill to reach for and in what order.

Command files are registered through [`.claude-plugin/plugin.json`](../../.claude-plugin/plugin.json), which points Claude Code at the `./.claude/commands` directory.

## Commands vs. loading skills manually

Use a command when:

- You're at a clear phase boundary (new feature → `/spec`, ready to deploy → `/ship`)
- You want the default skill combination for that phase without thinking about it
- You want the agent to treat the workflow as a single atomic step

Load a skill directly when:

- You only need one specific workflow (just debugging, just simplification)
- You're mid-task and the command's full orchestration would be overkill
- You're working in a tool that doesn't support slash commands

Both paths reach the same skills. Commands are ergonomics, not new functionality.

## Output artifacts

Several commands produce durable files in the repository. These are part of the contract — treat them as source-controlled project state, not throwaway scratchpads.

| Artifact | Produced by | What it is |
|----------|-------------|------------|
| `SPEC.md` | `/spec` | Structured specification covering objective, commands, project structure, code style, testing strategy, and boundaries |
| `tasks/plan.md` | `/plan` | Technical implementation plan — components, dependencies, order, risks, verification checkpoints |
| `tasks/todo.md` | `/plan` | Ordered checklist of implementable tasks with acceptance criteria and verification steps |

Managing them:

- **Commit them.** These files belong in version control next to the code they describe. PRs should link back to the spec section they implement.
- **Keep them alive.** When scope or decisions change, update the spec and plan *first*, then the code. An outdated spec is still useful; a silent divergence between spec and code is dangerous.
- **Don't paraphrase them into prose.** The templates exist so reviewers (human and agent) can scan the same structure every time.

## Using commands in other tools

Slash commands are a Claude Code feature. Cursor, Gemini CLI, Windsurf, Copilot, and OpenCode don't have a native equivalent — in those tools, you load skills directly instead:

- **Cursor** — copy `SKILL.md` files into `.cursor/rules/`, or reference the whole `skills/` directory. See [cursor-setup.md](../cursor-setup.md).
- **Gemini CLI** — install skills with `gemini skills install` for auto-discovery. See [gemini-cli-setup.md](../gemini-cli-setup.md).
- **Windsurf** — paste skill contents into Windsurf rules. See [windsurf-setup.md](../windsurf-setup.md).
- **Copilot** — use agent definitions as personas plus `.github/copilot-instructions.md`. See [copilot-setup.md](../copilot-setup.md).
- **OpenCode** — uses agent-driven skill execution via `AGENTS.md` and the `skill` tool. See [opencode-setup.md](../opencode-setup.md).

The workflow stays the same. You just invoke it by referencing the skill name ("follow the `spec-driven-development` skill") instead of typing a slash.
