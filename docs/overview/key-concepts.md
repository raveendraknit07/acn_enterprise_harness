<!-- Generated: added by agent team, 2026-04-08. Not part of the original repository. -->
---
title: Key concepts
description: Glossary of every term used across the agent-skills documentation.
---

# Key concepts

Alphabetical glossary of the terms that appear across the agent-skills docs. If a word shows up elsewhere and isn't obvious, it's defined here.

---

**Agent persona** — A pre-configured specialist role an agent can adopt for a targeted review. Example: the `code-reviewer` persona in `agents/code-reviewer.md` reviews a change through a senior staff engineer's lens using the five-axis rubric.

**Beyonce Rule** — "If you liked it, you shoulda put a test on it." From *Software Engineering at Google*: any behavior a team cares about must be covered by an automated test, or future changes will break it without warning. Example: the `test-driven-development` skill cites the Beyonce Rule to justify writing a regression test alongside every bug fix.

**Chesterton's Fence** — The principle that you should not remove a fence until you understand why it was built. Example: the `code-simplification` skill invokes Chesterton's Fence to block the agent from deleting code it doesn't understand, even when the code looks dead.

**Command (slash command)** — A named entry point (e.g., `/spec`, `/build`) defined under `.claude/commands/` that invokes a specific skill with a known starting prompt. Example: typing `/plan` runs `planning-and-task-breakdown` against the current `SPEC.md`.

**Context engineering** — The practice of feeding an agent the right information at the right time — rules files, pinned context, loaded skills, MCP integrations — rather than dumping everything at once. Example: the `context-engineering` skill tells the agent to load `frontend-ui-engineering` only when the current task touches UI, not on every session.

**Exit criteria** — The checklist at the end of a skill that the agent must satisfy before declaring the task complete. Every checkbox must be verifiable with evidence. Example: the `test-driven-development` skill's exit criteria include "all tests pass (paste output)" and "coverage does not drop."

**Faster is Safer** — The CI/CD principle that shipping small changes frequently is safer than shipping large changes rarely, because small changes are easier to review, test, and roll back. Example: the `ci-cd-and-automation` and `shipping-and-launch` skills both cite Faster is Safer to justify staged rollouts over big-bang deploys.

**Frontmatter** — The YAML block at the top of a `SKILL.md` file declaring the skill's `name` and `description`. The description is what agents use to decide whether the skill applies to the current task. Example:

```yaml
---
name: test-driven-development
description: Red-Green-Refactor workflow with the test pyramid. Use when implementing logic, fixing bugs, or changing behavior.
---
```

**Hook** — A script that runs at a lifecycle event in the host tool (session start, pre-tool-use, etc.) to inject context or run setup. Example: `hooks/session-start.sh` injects the `using-agent-skills` meta-skill into every new Claude Code session.

**Hyrum's Law** — "With a sufficient number of users of an API, all observable behaviors of your system will be depended on by somebody." Example: the `api-and-interface-design` skill uses Hyrum's Law to argue against changing undocumented-but-observable behavior without a deprecation path.

**Lifecycle phase** — One of the six stages skills are organized around: Define, Plan, Build, Verify, Review, Ship. Example: `spec-driven-development` is a Define-phase skill; `shipping-and-launch` is a Ship-phase skill.

**Plugin** — A packaged unit (declared by `.claude-plugin/plugin.json`) that a host tool like Claude Code can install to add commands, skills, agents, and hooks in one step. Example: `/plugin install agent-skills@addy-agent-skills` adds all 19 skills, 7 commands, 3 agents, and the session-start hook at once.

**PRD** — Product Requirements Document. The structured spec produced by `spec-driven-development`, covering objective, commands, project structure, code style, testing strategy, and boundaries. Example: running `/spec` for "add CSV export" produces a `SPEC.md` that is the PRD for that feature.

**Rationalization table** — A table inside a skill listing excuses an agent might use to skip a step, paired with counter-arguments. Without this, agents fluently talk themselves out of rigor. Example: "I'll add tests later" vs. "Later never comes; the test encodes the acceptance criterion, so write it first."

**Red flags** — Observable behaviors inside a `SKILL.md` that indicate the skill is being violated. Useful during self-monitoring and review. Example: the `code-review-and-quality` skill lists "PR exceeds ~400 lines of changed code" as a red flag.

**Reference checklist** — A supplementary Markdown file under `references/` (testing, security, performance, accessibility) that skills pull in on demand for deep detail. Example: `security-and-hardening` references `references/security-checklist.md` for the full OWASP Top 10 walkthrough.

**Session start** — The moment a new agent conversation begins. Agent-skills uses a session-start hook to inject the `using-agent-skills` meta-skill so every session knows the skill pack is available. Example: opening Claude Code in a repo with the plugin installed triggers `hooks/session-start.sh`.

**Shift Left** — Moving quality checks earlier in the development process — from post-deploy back to pre-merge, pre-commit, and pre-type. Example: the `ci-cd-and-automation` skill uses Shift Left to argue for running security scans on every PR rather than on the release branch.

**Skill** — A structured engineering workflow an agent follows. Concretely, a directory under `skills/` containing a `SKILL.md` file and optional supporting files. Example: `skills/test-driven-development/SKILL.md` is the skill that enforces Red-Green-Refactor.

**SKILL.md** — The file format that defines a skill: YAML frontmatter plus standard sections (Overview, When to Use, Process, Rationalizations, Red Flags, Verification). Example: see [skill-anatomy.md](../skill-anatomy.md) for the full spec.

**Spec** — A written specification of what to build, produced before any code. In agent-skills, the spec is a `SPEC.md` at the project root created by the `spec-driven-development` skill. Example: a spec for CSV export lists the export format, the columns, the auth requirements, and the acceptance criteria.

**Test pyramid** — The 80/15/5 distribution of tests: mostly unit (fast, cheap), some integration, few end-to-end. Example: the `test-driven-development` skill enforces the pyramid to prevent the common anti-pattern of an inverted "ice cream cone" where E2E tests dominate and the suite is slow and flaky.

**Trunk-based development** — A Git workflow where everyone commits to a single main branch in small, frequent increments, guarded by CI. Example: the `git-workflow-and-versioning` skill requires trunk-based flow with ~100-line commits rather than long-lived feature branches.

**Verification** — The evidence-producing step at the end of a skill. "Seems right" is never sufficient — the agent must produce test output, build logs, runtime data, or a screenshot. Example: the `debugging-and-error-recovery` skill's verification step requires a regression test that fails before the fix and passes after.

**Vertical slice** — A thin, end-to-end piece of a feature that touches every layer (UI, API, data) for a narrow use case, rather than building each layer fully before moving to the next. Example: `incremental-implementation` builds CSV export as a vertical slice — one column, one row, one working export button — before adding filters or formatting.
