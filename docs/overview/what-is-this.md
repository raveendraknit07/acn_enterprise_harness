<!-- Generated: added by agent team, 2026-04-08. Not part of the original repository. -->
---
title: What is agent-skills?
description: The mental model behind agent-skills — the problem it solves, how it works, and how the pieces fit together.
---

# What is agent-skills?

Agent Skills is a collection of 19 structured engineering workflows — packaged as Markdown files — that AI coding agents load and follow to produce production-quality software instead of prototype-quality output.

## The problem it solves

AI coding agents default to the shortest path. Given a task, an agent will typically jump straight to code: no spec, no failing test first, no review, no rollback plan. The output compiles, the demo works, and the subtle problems — missing edge cases, silent regressions, unreviewed security assumptions, unstaged rollouts — show up later in production.

The root cause isn't capability. It's process. Senior engineers don't write better code because they type better; they write better code because they follow a discipline: clarify the problem before building, slice the work into verifiable chunks, prove each chunk with a test, review the change with fresh eyes, and ship behind a flag. Agents need that same discipline — but only if it's spelled out in a form they'll actually follow.

Agent Skills is that form.

## How it works: skills as workflows, not reference docs

A skill is not documentation the agent reads for knowledge. A skill is a workflow the agent *runs*. Each `SKILL.md` file has:

- A trigger ("use when the user asks you to design an API")
- A numbered process the agent executes
- A table of common excuses the agent might invent to skip steps, paired with counter-arguments
- An exit checklist the agent must satisfy before declaring the task done

This matters because agents are fluent — they can summarize best practices all day and still not apply them. A workflow changes the default behavior: when the trigger fires, the agent enters the process, and the process has checkpoints it cannot skip without rationalizing, which the rationalizations table blocks.

The workflows are organized around a six-phase lifecycle that matches how production software actually gets built:

```
DEFINE  →  PLAN  →  BUILD  →  VERIFY  →  REVIEW  →  SHIP
 Idea      Spec      Code      Test       QA         Go
 Refine    PRD       Impl      Debug      Gate       Live
```

Every skill belongs to one of these phases. The agent moves left-to-right for new work, loops back on failures, and uses the same vocabulary throughout.

## Architecture overview

Agent Skills is five directories that work together:

| Directory | Role |
|---|---|
| `skills/` | The 19 workflow files the agent follows. One `SKILL.md` per skill, organized by phase. |
| `.claude/commands/` | Seven slash commands (`/spec`, `/plan`, `/build`, `/test`, `/review`, `/code-simplify`, `/ship`) that act as named entry points into the right skill. |
| `agents/` | Three specialist personas (code-reviewer, test-engineer, security-auditor) for targeted reviews that need a different lens. |
| `hooks/` | A session-start hook that injects the `using-agent-skills` meta-skill into every new conversation so the agent knows the skill pack exists. |
| `references/` | Four deep-dive checklists (testing, security, performance, accessibility) that skills pull in on demand, keeping the main SKILL.md files small. |

These pieces compose. The session-start hook loads the meta-skill, which maps a task to a skill. A slash command is an express lane into the same skill. An agent persona is a skill-shaped review lens you invoke for a second opinion. A reference is the long-form data a skill cites when it needs more than the inline guidance.

Nothing here is tool-specific. The skills are plain Markdown; they run on Claude Code as a plugin, but they also drop into Cursor rules, a Gemini CLI skill install, a Windsurf ruleset, a Copilot instructions file, or any agent that accepts a system prompt.

## How the pieces fit together: an end-to-end flow

Consider a typical feature — "add export-to-CSV to the reports page." Here's how a well-instrumented agent moves through the system:

1. **Idea → spec.** The user types `/spec`. The command invokes `spec-driven-development`, which asks clarifying questions (objective, users, acceptance criteria, boundaries) and writes `SPEC.md`.
2. **Spec → plan.** The user runs `/plan`. `planning-and-task-breakdown` decomposes the spec into small, ordered tasks with acceptance criteria and dependencies, saved to `tasks/plan.md`.
3. **Plan → build.** `/build` kicks off `incremental-implementation`. The agent takes one thin vertical slice, implements it, and — because `test-driven-development` is loaded alongside — writes a failing test first, then the code to pass it.
4. **Build → verify.** `/test` runs the full suite. If something breaks, `debugging-and-error-recovery` takes over: reproduce, localize, reduce, fix, guard. For browser work, `browser-testing-with-devtools` uses Chrome DevTools MCP to inspect runtime state.
5. **Verify → review.** `/review` loads `code-review-and-quality` and performs a five-axis review. If the change touches auth or user input, `security-and-hardening` runs the OWASP checklist. If performance matters, `performance-optimization` profiles first, optimizes second. The `code-reviewer` agent persona can be invoked for a second pass from a senior-engineer angle.
6. **Review → ship.** `/ship` loads `shipping-and-launch`: pre-launch checklist, feature flag lifecycle, staged rollout, monitoring, rollback plan. `git-workflow-and-versioning` enforces atomic commits. `ci-cd-and-automation` makes sure the pipeline's quality gates ran.

At every step, the agent has a rationalizations table blocking shortcuts ("I'll add tests later," "this is simple enough to skip the spec") and an exit checklist it must satisfy before moving on. The user sees the same feature they asked for — but built with the discipline of a staff engineer.

## What it is not

- **Not a framework.** You're not importing a library or extending a base class. Skills are Markdown files an agent reads.
- **Not a code generator.** Skills don't write your code for you; they change *how* the agent writes it. The output is still your code, in your style, in your repo.
- **Not tool-specific.** It ships as a Claude Code plugin because that's the smoothest install, but the skills themselves are plain Markdown and work with Cursor, Gemini CLI, Windsurf, Copilot, OpenCode, and any agent that accepts instructions.
- **Not a replacement for judgment.** Skills encode the process; a human still owns the decisions. When a skill surfaces a tradeoff, the agent asks — it doesn't pick.
- **Not a linter or CI check.** Skills run at authoring time, inside the agent's loop. They complement CI; they don't replace it.

For the next step, skim the [key concepts](key-concepts.md) glossary and then the [skills overview](../concepts/skills.md) to see the 19 skills in detail.
