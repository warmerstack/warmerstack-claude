---
name: executive-pipeline-and-credit-brief
description: Compile a strictly read-only executive briefing covering CRM pipeline stages, campaign reply metrics, 6-ESP deliverability health, pending 2PC approvals, and Universal Credit runway in Claude Artifacts.
mcp_tools:
  - workspace_get_overview
  - credits_get_balance_and_quote
  - campaigns_list_and_metrics
  - deliverability_get_pulse
  - deals_list_pipeline
  - proposals_and_memory_status
claude_surfaces:
  - claude.ai
  - Claude Desktop
  - Claude Cowork
  - Claude Code
risk_tier: 0
requires_2pc_for_writes: false
---

# Skill: Executive Pipeline, Approvals & Universal Credit Brief

## 1. When to Activate

Use this skill when a founder, revenue leader, or agency operator asks Claude for a weekly executive status memo, client-ready campaign snapshot, pending human-approval digest, or Universal Credit runway forecast.

## 2. Strictly Read-Only Data Collection (`0` Universal Credits)

1. Call `workspace_get_overview` for workspace sending readiness, active domain/mailbox counts, and operational limits.
2. Call `deliverability_get_pulse` (`window_days: 30`) for 6-ESP primary inbox placement, DMARC alignment, and decoupled StackHeat™ v2 fleet readiness.
3. Call `campaigns_list_and_metrics` (`limit: 50`) for active, draft, paused, and completed sequences with daily send caps and reply metrics.
4. Call `deals_list_pipeline` (`limit: 50`) to aggregate open deal counts and values across stages (`interested`, `meeting_booked`, `proposal_sent`, `negotiation`, `closed_won`, `closed_lost`).
5. Call `proposals_and_memory_status` to list pending 2PC approval proposals awaiting human sign-off (`campaigns_preflight_and_launch`, `leads_promote_corporate_ready`, `placement_run_seed_test`, `unibox_stage_or_send_reply`, or `>25`-Credit enrichment batches).
6. Call `credits_get_balance_and_quote` when the signed-in user holds `member` or `admin` role (`billing:read`); if the caller is a `client_viewer` (`403` / omitted scope), gracefully omit the billing section without error.

## 3. Claude Artifact Brief Structure

Render a crisp 4-section Markdown **Claude Artifact** with tabular figures and zero filler prose:

1. **Pipeline & Sequence Snapshot:** Open deal counts and values by stage alongside active campaign reply performance.
2. **Deliverability & Fleet Health:** 30-day 6-ESP inbox placement summary, DMARC posture, and decoupled StackHeat™ v2 warning or action items only.
3. **Pending Human Sign-Off Queue:** Open 2PC proposal IDs, credit impact, expiry timestamps, and direct `https://www.warmerstack.com/app/approvals/confirm?proposalId=<id>` links.
4. **Universal Credit Runway:** Available credit balance and projected verification (`1` Cr), verified finder (`6` Cr), and 50-inbox seed test (`75` Cr) capacity (omitted automatically for `client_viewer` seats).

## 4. Non-Negotiable Guardrails

- Strictly read-only: execute `0` write tools and consume `0` Universal Credits.
- Enforce RBAC privacy: never infer, guess, or expose billing figures when `credits_get_balance_and_quote` is restricted for a `client_viewer` session.
- Never fabricate deal values, reply rates, or inbox placement numbers not returned by WarmerStack tools.
