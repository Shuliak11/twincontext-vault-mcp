---
name: incident-twin-triage
description: >-
  Zero-egress regulated incident triage across Jira,
  JSM, and Confluence using deterministic NIST SP
  800-38G FF1 synthetic twins (PAN, IBAN, MRN, NPI,
  SSN, API secrets), RFC 9162 Merkle clearance, and
  OCSF SIEM export inside Atlassian Forge KVS.
---

# Incident Twin Triage Skill (TwinContext Vault)

## Operational Protocol
1. Call `fetch-sanitized-incident-graph` with target
   `issueKey` to correlate Jira, JSM, and Confluence
   strictly via NIST FF1 synthetic twins.
2. Verify any PAN, IBAN, MRN, NPI, or SSN twin via
   `verify-ff1-twin-integrity` (checksum + KVS).
3. Call `issue-release-clearance` to seal an RFC 9162
   Merkle receipt in tenant `@forge/kvs`.
4. Call `export-siem-ocsf-event` to produce OCSF v1.1
   JSON and CEF payloads for Atlassian Automation.

## Zero-Egress Read-Only Boundary
- 0 write scopes, 0 external servers, 0 egress.
- 100% automated COTS software (AS IS, non-QSA).
