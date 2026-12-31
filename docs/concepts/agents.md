<!-- Generated: added by agent team, 2026-04-08. Not part of the original repository. -->

# Agent personas

An agent persona is a pre-configured specialist with a defined role, review lens, and output format. Where a skill is a *workflow* (the steps to follow), a persona is a *viewpoint* (the hat you put on to look at the code) — it tells the agent "be a Staff Engineer reviewing this change" or "be a Security Engineer assessing this for OWASP Top 10".

Personas live in [`agents/`](../../agents/) as standalone Markdown files with YAML frontmatter. There are three.

## The 3 agents

| Agent | Role | Review standard | Use when |
|-------|------|-----------------|----------|
| [code-reviewer](../../agents/code-reviewer.md) | Staff Engineer | Five-axis review (correctness, readability, architecture, security, performance) with "would a staff engineer approve this?" as the bar | You want a thorough pre-merge review that categorizes findings as Critical / Important / Suggestion |
| [test-engineer](../../agents/test-engineer.md) | QA Specialist | Test strategy, coverage analysis, and the Prove-It pattern — tests as evidence, not decoration | You want to evaluate a test suite's effectiveness, find gaps, or design a testing strategy for a feature |
| [security-auditor](../../agents/security-auditor.md) | Security Engineer | Vulnerability detection, threat modeling, OWASP assessment | You want a targeted security review of code touching auth, input handling, data storage, or external integrations |

Each persona file defines the role, the framework the agent should apply, and the output format it should produce. The `code-reviewer`, for example, requires a verdict (APPROVE or REQUEST CHANGES), a categorized list of findings with file:line references, a verification story, and at least one positive observation — specific praise is part of the contract, not optional.

## How to use an agent

Load the persona file and ask your coding agent to review the current change using it. The simplest pattern:

```
Read agents/code-reviewer.md and use that framework to review the diff
in this PR. Follow the output format exactly.
```

In Claude Code, you can point the agent at the file directly. In Cursor, Windsurf, or Copilot, paste the persona into the chat or configure it as a persistent rule. In OpenCode, personas can be wired in via `AGENTS.md`. In Copilot specifically, the `agents/` files double as Copilot persona definitions — see [copilot-setup.md](../copilot-setup.md).

The persona does not replace the underlying skills. A code review that uses `code-reviewer` is still drawing on the process in the `code-review-and-quality` skill; the persona adds the lens ("Staff Engineer") and the output template ("Critical / Important / Suggestion").

## Agents vs. skills

| | Skill | Agent persona |
|---|-------|---------------|
| What it is | A workflow with steps | A viewpoint with a role and output format |
| Typical content | Process, verification, rationalizations | Role description, review framework, output template |
| Activation | Triggered by task type ("I'm writing tests") | Triggered by review type ("review this like a security engineer") |
| Outcome | Work product (code, spec, plan, fix) | Assessment (findings, verdict, recommendations) |
| Enforcement mechanism | Anti-rationalization table, verification checklist | Output format contract (must categorize, must cite file:line) |

Skills and personas compose. A typical flow: implement with `incremental-implementation` + `test-driven-development` skills, then hand the result to the `code-reviewer` persona for pre-merge review, then the `security-auditor` persona if the change touches auth or user input.

## When to use agents vs. skills

Reach for a **skill** when you're doing the work — building a feature, debugging, writing a spec, shipping a release. Skills drive forward motion.

Reach for a **persona** when you're evaluating work — reviewing code, assessing test coverage, auditing for vulnerabilities. Personas drive standards and provide an external lens.

For a single change, you'll often use both: skills to produce the change, then one or two personas to review it from different angles before merge. A large change touching auth might be reviewed by all three (code-reviewer for general quality, test-engineer for coverage, security-auditor for the security surface).

## Creating a custom agent

Follow the format used in [`agents/`](../../agents/). The minimum structure:

```markdown
---
name: your-agent-name
description: One-sentence role description. Use when [triggering review conditions].
---

# [Agent Title]

You are a [role] conducting [type of review]. Your job is to [goal].

## Review Framework

[The axes, checklist, or framework the agent should apply. Be specific.]

## Output Format

[Categorization scheme for findings — e.g. Critical / Important / Suggestion]

## Output Template

```markdown
[The exact format the agent must produce, including sections, verdicts,
file:line references, and any required positive observations.]
```

## Rules

1. [Non-negotiable behaviors — what to read first, what to never approve,
   when to acknowledge uncertainty instead of guessing]
```

Good custom personas are specific about three things: **the role** (Staff Engineer reviewing a PR is different from an SRE reviewing a runbook), **the framework** (which axes, which checklist, which standard), and **the output contract** (what the agent must return and in what shape). Personas that don't pin down the output format tend to produce rambling, unactionable reviews.

Keep personas focused. One clear review lens beats a grab-bag of responsibilities — if you find yourself writing "also checks performance and also documentation and also…", that's two or three personas, not one.
