# Enterprise Claude Code Policy

Organization-wide guardrails for Claude Code, enforced through **managed settings** (highest precedence; users and projects cannot override them).

## What it enforces

| # | Control | Enforced by | Source of truth |
|---|---|---|---|
| 1 | Block secrets and `.env` access | `permissions.deny` + `policy_guard.py` hook (file tools **and** Bash) | `policy.json` → `secret_files` |
| 2 | Block dangerous commands | `permissions.deny` + `policy_guard.py` (regex rules) | `policy.json` → `dangerous_commands` |
| 3 | Network and MCP allowlists | `allowedMcpServers` + `policy_guard.py` (WebFetch, curl/wget/iwr in Bash, `mcp__*`) | `policy.json` → `network`, `mcp` |
| 4 | Audit logging | `audit_log.py` (PostToolUse) and guard denials | `policy.json` → `audit` |
| 5 | Written org rules for the model | Managed `CLAUDE.md` | `managed-CLAUDE.md` |

Lockdown settings: `allowManagedHooksOnly` (only these hooks run), `allowManagedPermissionRulesOnly` (users cannot add allow rules), and `disableBypassPermissionsMode`.

## Layout

```
enterprise-policy/
  policy.json                      rules, allowlists, audit config  (edit this)
  managed-settings.template.json   permissions + hook wiring        ({{PYTHON}}, {{POLICY_DIR}} are rendered on install)
  managed-CLAUDE.md                org-wide instructions
  hooks/policy_guard.py            PreToolUse: allow/deny (fails closed)
  hooks/audit_log.py               PostToolUse: JSONL audit trail (redacts secrets)
  install.py                       cross-platform installer
  tests/test_policy_guard.py       unit + end-to-end tests
```

## Deploy

```
python enterprise-policy/install.py --dry-run
python enterprise-policy/install.py            # run as Administrator / root
```

| OS | Install location |
|---|---|
| Windows | `C:\Program Files\ClaudeCode\` |
| macOS | `/Library/Application Support/ClaudeCode/` |
| Linux / WSL | `/etc/claude-code/` |

Installs `managed-settings.json`, `CLAUDE.md` and `policy/`. Make the folder writable only by admins; that is what stops users editing it. For fleet rollout, push the same files with Intune/Jamf/MDM, or use server-managed settings from the Claude admin console. Restart sessions to apply.

## Change the policy

1. Edit `policy.json` (domains, MCP servers, secret patterns, command rules) or `managed-settings.template.json`.
2. `python -m unittest discover -s enterprise-policy/tests -v`
3. Review via pull request (security team as CODEOWNERS), then redeploy with `install.py`.

**Before rollout, replace the placeholders:** `network.allowed_domains`, `mcp.approved_servers` and `allowedMcpServers` (they currently allow only `github`; an empty `allowedMcpServers` list blocks every MCP server).

## Audit log

JSONL, default `~/.claude/enterprise-audit/audit.jsonl` (override with `audit.log_path`). Fields: `ts`, `user`, `session_id`, `cwd`, `tool`, `input` (command/path/url only, never file contents), `decision` (`executed` | `denied`), `reason`. Tokens, passwords and key patterns are redacted. Ship the file to your SIEM; a local log can be deleted by the user, so it is a trail, not tamper-proof evidence.

## Known limitations

- Bash analysis is pattern based. A determined user can obfuscate (`base64 | sh`, variable-built paths). Pair with OS permissions, network egress controls and DLP for real assurance.
- `Glob`/`Grep` are checked by `path` only, not by the search pattern.
- The network check covers `WebFetch` and common download tools. Code the agent writes and runs (for example a Python script making HTTP calls) is not inspected.
- `WebSearch` is not restricted.
- Hooks run on the user's machine with their rights; the guard fails closed on errors but cannot stop someone with admin rights removing the managed files.
- The managed `CLAUDE.md` is guidance the model follows, not a technical control.
