# TwinContext Vault: Zero-Egress Atlassian MCP & NIST FF1 Shield

**v2.3.0** | **100% Runs on Atlassian (`@forge/kvs`)** | **51/51 Tests PASS** | **9/9 NIST FF1 CAVP** | **0 Write Scopes** | **0 External Servers**

TwinContext Vault enables regulated banking (PCI DSS 4.0.1, DORA) and healthcare (HIPAA Safe Harbor) teams to run Rovo and Model Context Protocol (MCP) workflows across Jira, JSM, and Confluence with **0 raw PII bytes** in AI context.

## Architecture (v2.3.0)

- **10-Round NIST SP 800-38G Rev. 1 FF1 Split-KDF:** Verified 9/9 official NIST CAVP vectors. Synthesizes format-valid Luhn PANs, ISO-7064 MOD-97 IBANs (SWIFT ISO 13616), HIPAA MRN, CMS 80840 NPI, US SSN, and HMAC-SHA256 API secret tokens in volatile RAM.
- **Zero-Click Auto-FF1 Radar:** Combines Atlassian Teamwork Graph (`requestTeamworkGraph`, 0 Cypher) with automatic `/rest/api/3/search/jql` and Confluence v2 (`/wiki/api/v2/pages`) correlation so unlinked issues sharing a secret link automatically with title+body FF1 sanitization and NBSP/en-dash normalization.
- **AEC 1.7 Strict Read-Only Least Privilege:** Exactly 5 scopes (`storage:app`, `read:jira-work`, `read:page:confluence`, `read:graph:issue:jira`, `read:graph:page:confluence`), 0 write scopes, 0 outbound remotes.
- **SOC 2 CC6.1 Governance & SIEM:** Maker-Checker dual-control 1x burn (CAS `burnNonce` + atomic `kvs.transact()`) with `Cancel Order`, SHA-256 tamper-evident audit chain, strict OCSF v1.1 (`type_uid: 200401`, `category_name: Findings`, `activity_name: Create`, `status_id`), CEF, DDE-safe CSV, and 4-card RFC 9162 Merkle A4 `%PDF-1.7` release clearance receipts.

## Exposed Atlassian MCP Tools & Skill

Defined in `skills/incident-twin-triage/SKILL.md`:
1. `fetch-sanitized-incident-graph` (`GET`)
2. `verify-ff1-twin-integrity` (`GET`)
3. `issue-release-clearance` (`CREATE`)
4. `export-siem-ocsf-event` (`GET`)

## 3-Click External MCP Setup (Codegeist Judges)

1. **Install Judge Edition (Build A, v2.4.0 prod):** App ID `a3d003b5-6337-44b3-872a-8d19f893647b` onto Jira and Confluence via the Devpost Sharing link.
2. **Enable External MCP Tools:** In your site open `Atlassian Administration -> Connected apps -> TwinContext Vault -> Enable tools`.
3. **Connect & Verify:** Attach Claude Code or Cursor to Atlassian MCP (optional: load `skills/incident-twin-triage/SKILL.md`), or open any Jira issue panel and click `1-Click Seed Regulated Incident` / `Rescan Live`.

## Marketplace Review & Trust Center

- **Commercial Edition (Build B, v2.2.0 prod):** `dev.shuliak.jira.twincontext.vault` (Runs on Atlassian eligible).
- **Marketplace Review Tickets:** `ECOHELP-193809` (Waiting for Support), `ECOHELP-193811` (Open).
- **Documentation & Trust:** https://shuliak.dev/docs | https://shuliak.dev/trust | https://shuliak.dev/privacy

---
*SHULIAK CORP (IE Dmitrii Shuliak, ID: 345866262, Batumi, Georgia). 100% automated COTS software licensed AS IS (non-QSA, non-HIPAA BA, 12-month liability cap).*
