---
name: icp-lead-discovery
description: Parse B2B ICP criteria ($0), preview workspace leads, quote Universal Credit enrichment, enforce UK PECR Reg. 22 corporate compliance, and assemble prospect tables in Claude Artifacts or Cowork.
mcp_tools:
  - leads_parse_icp_preview
  - leads_list_and_filter
  - credits_get_balance_and_quote
  - leads_enrich_and_verify_batch
  - leads_promote_corporate_ready
  - suppressions_add_optout
claude_surfaces:
  - claude.ai
  - Claude Desktop
  - Claude Cowork
  - Claude Code
risk_tier: 2
requires_2pc_for_writes: true
---

# Skill: Verified B2B ICP Lead Discovery & Compliance Review

## 1. When to Activate

Use this skill when the user wants to translate an Ideal Customer Profile (ICP) brief from a Claude Project or chat turn into verified B2B prospects, check existing workspace leads first, estimate Universal Credit spend, or stage audited UK/global corporate `Hold -> Ready` promotions.

## 2. Zero-Spend ICP Preview & Credit Quote Sequence

1. Call `leads_parse_icp_preview` (`$0` / `0` Universal Credits) with `{ icp_prompt, country_code }` to parse role, industry, headcount, and geography filters and render `ui://warmerstack/lead-icp-batch.html`.
2. Call `leads_list_and_filter` (`status`, `query`, `limit`) to inspect matching prospects already stored in the workspace before spending Universal Credits on net-new enrichment.
3. Call `credits_get_balance_and_quote` with `{ verifications, lead_finds, placement_tests }` to show available Universal Credits alongside an exact quote (`1` Credit per verification, `6` Credits per verified B2B email finder hit).

## 3. Metered Enrichment & UK PECR Reg. 22 Corporate Compliance

- **Enrich & Verify (`leads_enrich_and_verify_batch`):** Pass `{ mode: "find_and_verify" | "verify_only", lead_count, icp_query, idempotency_key }`.
  - Micro-batches up to `25` Universal Credits per call (within the `125`-Credit delegated connection cap) execute when allowed by workspace policy.
  - Any batch exceeding `25` Universal Credits per call or `125` Credits per connection returns `status: "approval_required"` with a 1-click confirmation URL at `https://www.warmerstack.com/app/approvals/confirm?proposalId=<id>`. Display the exact credit quote and confirmation link.
- **Audited Corporate Promotion (`leads_promote_corporate_ready`):** For `GB` targets and UK PECR Reg. 22 corporate subscriber checks, never bypass `hold` status. Pass `{ lead_ids }` to mint an `admin`-gated `Hold -> Ready` approval URL.
- **Permanent Opt-Out (`suppressions_add_optout`):** Immediately suppress any excluded competitor domain or opted-out contact via `{ email_or_domain, reason }`.

## 4. Claude Artifacts & Projects Handoff

Render a clean CSV or Markdown table Artifact with exact columns:
`Lead ID | Full Name | Title | Company | Domain | Work Email | Country | Readiness Status | ICP Fit | Compliance Note`
Exclude `suppressed` and `excluded` records unless explicitly auditing suppressions, and mark `hold` rows as `Pending Admin Corporate Review`.

## 5. Non-Negotiable Guardrails

- Never invent or guess prospect email addresses outside WarmerStack tool responses.
- Never report `>25`-Credit batches or `Hold -> Ready` promotions as completed until human sign-off at `/app/approvals/confirm`.
