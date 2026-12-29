---
name: deliverability-and-dns-audit
description: Audit sending domains (SPF, DKIM, DMARC, MX, tracking SSL), decoupled StackHeat v2 mailbox readiness, and 6-ESP inbox placement in WarmerStack across Claude Artifacts, Cowork, and Claude Code.
mcp_tools:
  - workspace_get_overview
  - domains_list_and_check_dns
  - mailboxes_list_and_warmup
  - deliverability_get_pulse
  - placement_list_runs
  - domains_stage_remediation
  - mailboxes_update_warmup_policy
  - placement_run_seed_test
claude_surfaces:
  - claude.ai
  - Claude Desktop
  - Claude Cowork
  - Claude Code
risk_tier: 2
requires_2pc_for_writes: true
---

# Skill: Deliverability, DNS Auth & StackHeat™ v2 Audit

## 1. When to Activate

Use this skill when the user asks in Claude to inspect domain authentication (SPF, DKIM, DMARC, MX, tracking SSL), diagnose 6-ESP inbox placement shifts, adjust safe mailbox daily send caps under decoupled StackHeat™ v2 governance, or quote an independent 50-inbox seed placement check.

## 2. Read-Only Diagnostic Sequence (`0` Universal Credits)

1. Call `workspace_get_overview` to inspect workspace sending status, active limits, and domain/mailbox counts.
2. Call `domains_list_and_check_dns` (with optional `domain` and `limit`) to audit SPF, DKIM, DMARC alignment, MX records, and custom tracking SSL status.
3. Call `mailboxes_list_and_warmup` to review sender inboxes, decoupled StackHeat™ v2 readiness scores (`35/35/30` weights, `score >= 58`, `>= 24h` observation, `6/3/0` pilot cohort, conditional 28-day+ ceiling `35/day`), and daily send caps.
4. Call `deliverability_get_pulse` (`window_days: 7 | 30 | 90`) to render the light-only SEP-1865 Deliverability Pulse view (`ui://warmerstack/deliverability-pulse.html`) and inspect 6-ESP primary inbox vs spam trends.
5. Call `placement_list_runs` (`limit: 10`) to compare recent 50-inbox seed placement measurements across mailbox providers.

## 3. Staged Remediation & Two-Phase Seed Placement

- **DNS Remediation (`riskTier: 1`):** For missing or misaligned SPF, DKIM, or DMARC (`none` / `quarantine` / `reject`), call `domains_stage_remediation` with `{ domain, dmarc_policy }` to generate exact copy-ready DNS records.
- **Safe Daily Cap Adjustment (`riskTier: 1`):** When bounce or placement flags warrant conservative throttling, call `mailboxes_update_warmup_policy` with `{ mailbox_id, warmup_enabled, daily_cap }` within safe daily caps (`1..100`, respecting the conditional 28-day+ `35/day` StackHeat™ v2 ceiling).
- **Independent 50-Inbox 6-ESP Seed Test (`riskTier: 2`, `75` Universal Credits):** Never run a seed check silently. Confirm the `75`-Credit cost first, then call `placement_run_seed_test` with `{ mailbox_id, subject }` and surface the returned 1-click confirmation link (`https://www.warmerstack.com/app/approvals/confirm?proposalId=<id>`).

## 4. Claude Artifacts, Cowork & Claude Code Handoff

- **Claude Artifacts (`claude.ai` / Desktop):** Package staged SPF, DKIM, and DMARC records plus TTLs into a clean Markdown DNS change-control Artifact (`Hostname | Record Type | Value | TTL | Impact`) ready for IT handoff.
- **Claude Code / Infrastructure Repo:** Format staged DNS records as reviewable Terraform or Cloudflare DNS zone snippets without executing live DNS mutations automatically.

## 5. Non-Negotiable Guardrails

- Present **decoupled StackHeat™ v2** readiness and independent 50-inbox seed telemetry accurately; WarmerStack operates `0` synthetic peer-warmup networks and `0` automated spam-folder rescue.
- Never claim `placement_run_seed_test` executed until the user confirms the 2PC approval URL in WarmerStack.
