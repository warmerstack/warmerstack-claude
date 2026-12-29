# WarmerStack for Claude

**Official Claude plugin bundle for [WarmerStack](https://www.warmerstack.com)** — find verified B2B leads, audit sending domain DNS and 6-ESP email deliverability, draft spam-checked outbound sequences, and triage Master Unibox replies with mandatory two-phase human sign-off.

> **Legal Publisher:** **WARMERSTACK LTD** (UK Company No. `17622903`, UK ICO Ref `ZC324262`)  
> **Registered Office:** `71–75 Shelton Street, Covent Garden, London, WC2H 9JQ, United Kingdom`  
> **Remote MCP Endpoint:** `https://mcp.warmerstack.com/mcp`  
> **Setup Guide:** [warmerstack.com/integrations/ai](https://www.warmerstack.com/integrations/ai) · **Docs:** [warmerstack.com/docs](https://www.warmerstack.com/docs) · **Privacy:** [warmerstack.com/privacy](https://www.warmerstack.com/privacy) · **Terms:** [warmerstack.com/terms](https://www.warmerstack.com/terms) · **Security:** [warmerstack.com/security](https://www.warmerstack.com/security)

---

## What This Plugin Does

This plugin pairs WarmerStack's **22-tool OAuth 2.1 Streamable HTTP MCP server** (`https://mcp.warmerstack.com/mcp`) with **5 structured workflow skills** designed for `claude.ai`, Claude Desktop, Claude Cowork, and Claude Code. It executes **zero local code, binaries, or shell scripts** on your machine.

### Included Workflow Skills

1. **[deliverability-and-dns-audit](skills/deliverability-and-dns-audit/SKILL.md)** — Audits SPF, DKIM, DMARC, MX, and tracking SSL alignment, decoupled StackHeat™ v2 sender readiness (zero synthetic warmup), and 6-ESP primary inbox placement.
2. **[icp-lead-discovery](skills/icp-lead-discovery/SKILL.md)** — Previews B2B ICP prospects at `$0`, quotes Universal Credit enrichment (`1:6:75`), enforces UK PECR Reg. 22 corporate `Hold -> Ready` compliance, and builds prospect tables.
3. **[outreach-sequence-drafting](skills/outreach-sequence-drafting/SKILL.md)** — Drafts multi-step plain-text cold email sequences grounded in your positioning, stages spam-checked diffs, and prepares 7-gate launch preflight quotes for 1-click admin approval.
4. **[unibox-reply-triage](skills/unibox-reply-triage/SKILL.md)** — Triages Master Unibox prospect replies under strict untrusted-email taint isolation, stages safe drafts or 1-click send quotes, honours permanent opt-outs immediately, and updates CRM deal stages.
5. **[executive-pipeline-and-credit-brief](skills/executive-pipeline-and-credit-brief/SKILL.md)** — Compiles a strictly read-only (`0` writes, `0` Credits) executive briefing covering CRM pipeline stages, campaign reply metrics, deliverability health, pending approvals, and Universal Credit runway.

---

## Data Sent & Privacy

When you invoke a WarmerStack tool in Claude, Claude sends only the explicit tool call arguments (such as a domain name, ICP filter criteria, draft sequence text, or workspace/campaign ID) over HTTPS (`TLS`) to WarmerStack's first-party remote MCP server at **`https://mcp.warmerstack.com/mcp`**, authenticated with your workspace-scoped **OAuth 2.1 + PKCE (`S256`) + Client ID Metadata Document** access token.

- **No ambient conversation collection:** WarmerStack receives only the structured inputs passed to explicit MCP tool calls — never unrelated chats or memories.
- **No model training on customer data:** Customer workspace data is hosted in the EU (Frankfurt) with PostgreSQL 17 row-level tenant isolation (`FORCE RLS`) and per-organization envelope encryption, and is never used to train foundation models.
- **Two-Phase Human Sign-Off (2PC):** Every outbound email send, campaign launch, UK PECR Reg. 22 corporate promotion, 50-inbox seed test, and `>25`-Credit enrichment batch pauses at `status: "approval_required"` and requires a 1-click confirmation inside WarmerStack (`/app/approvals/confirm`).
- **No fiat billing over MCP:** Domain purchases, mailbox provisioning spend, and subscription billing upgrades are hard-blocked over MCP and require an interactive browser checkout with Stripe 3DS2.
- **Policies & Support:** Review our [Privacy Policy](https://www.warmerstack.com/privacy), [Terms of Service](https://www.warmerstack.com/terms), and [Security Center](https://www.warmerstack.com/security), or email `support@warmerstack.com` / `privacy@warmerstack.com`.

---

## Quick Connect

- **`claude.ai`, Claude Desktop & Claude Cowork:** Install **WarmerStack** from the Claude Directory (or connect `https://mcp.warmerstack.com/mcp` in **Plugins -> Add custom connector**) and sign in via OAuth 2.1 to choose your target WarmerStack workspace.
- **Claude Code:** Run `claude mcp add --transport http warmerstack https://mcp.warmerstack.com/mcp` and approve the OAuth 2.1 consent prompt.

---

## Trademark Notice

Claude is a trademark of Anthropic, PBC. **WarmerStack for Claude** is independently developed and operated by **WARMERSTACK LTD** (UK Company No. `17622903`, UK ICO Ref `ZC324262`) and is not affiliated with or endorsed by Anthropic, PBC.
