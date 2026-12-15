# Hydroscand OPS Knowledge Base

Team knowledge base for running **Hydroscand AB** integration support (Boomi + Azure). It covers how the platform works, the daily check, how to read the dashboard, what each error means, how to resend safely, who to contact, and how to keep the Ops Tracker.

> **New to Hydroscand?** Read in this order: **01 → 03 → 04 → 05**. That is enough to run a shift. The rest is reference.

---

## Contents

| # | Doc | Use it for |
|---|---|---|
| 01 | [Overview & architecture](01-overview-and-architecture.md) | What the systems are and how messages move between them |
| 02 | [Integration catalog](02-integration-catalog.md) | Every INT code: direction, what it carries, how to recover it |
| 03 | [Daily check runbook](03-daily-check-runbook.md) | The shift routine, step by step, and how to read a dashboard row |
| 04 | [Error patterns & actions](04-error-patterns-and-actions.md) | "I see this error, what do I do?" Known noise vs. real problems |
| 05 | [Resend runbook](05-resend-runbook.md) | How to resend D365 → Astro messages, and the INT013 re-run |
| 06 | [Escalation & communication](06-escalation-and-comms.md) | Who owns what, how to message the client, templates |
| 07 | [Ops Tracker guide](07-ops-tracker-guide.md) | How to log, update and close tickets |
| 08 | [Azure monitoring runbook](08-azure-monitoring.md) | Service Bus, APIM, storage, functions, SQL: what to check and what is normal |
| 09 | [Boomi investigation guide](09-boomi-investigation.md) | Process Reporting, finding a document, re-running, framework blind spots |
| 10 | [Known bugs & dev history](10-known-bugs-and-dev-history.md) | Root causes found so far, fixes in progress, platform gaps |
| 11 | [SO99 (INT041 / INT042) runbook](11-so99-runbook.md) | "Are any SO99 files stuck?" investigations |
| 12 | [Case studies](12-case-studies.md) | Real incidents worked end to end: what we saw, what we did, why |
| 13 | [Glossary](13-glossary.md) | Plain-language definitions of every system and term |
| 14 | [Open items snapshot](14-open-items.md) | Tracker state at the time of writing (goes stale, refresh it) |

---

## The 10 rules that matter most

1. **Read the last step and its error line.** A green "Success" with an error line under it is a **false success: not delivered**.
2. **The Summary "Failed" number counts attempts, not stuck records.** The real list is *Dashboard → integration → status Failed*.
3. **Dashboard time is Manila (UTC+8). Tracker time is UTC. The client talks in CET (UTC+1).**
4. **We only resend D365 → Astro flows**, via the `d365-businessevent` queue, **once**, with a buddy-check.
5. **Never resend Astro → D365 flows**, and never resend **INT013** without the client integration owner's OK for that specific order.
6. **If a resend fails the same way again, stop.** Escalate. Do not retry.
7. **Don't raise known errors** (see doc 04) to the client.
8. **Many integrations failing in the same window = target system outage**, not many separate problems. Report it as one incident.
9. **Never click "Allowlist IP"** on the Azure SQL server, never run SQL changes on PROD, never press the INT022/INT032 "handled" buttons, never restart the Boomi atom.
10. **One consolidated message per batch** to the client, with IDs, times in CET, and the exact question.

---

## Access the team needs

| System | Access level | Requested from |
|---|---|---|
| Integration Dashboard (shows production data) | Login | Client integration owner |
| Azure portal (`integration-prod-rg`) | Reader + Application Insights + **Service Bus Data Sender** on `sb-hydroscand-core-prod` | Client Azure/Entra admin |
| Boomi AtomSphere | Reader (Build view + Process Reporting) | Client integration owner |
| SharePoint (Ops Tracker), Azure DevOps | Member | Client integration owner |
| Teams: client GC "Lingaro Hydroscand Ops", internal "Internal Hydroscand Support" | Member | Lingaro lead |

**Support window:** Monday–Friday, **07:00–16:00 CET** (= 14:00–23:00 Manila in winter, 13:00–22:00 in summer).

---

## Keeping this KB useful

- When you learn something new on shift (a new error, a new rule from the client), add it to the right doc in the same PR as your note.
- Date every rule that came from the client: *"(client integration owner, 10 Dec 2026)"*.
- Never commit secrets, passwords, connection strings, subscription IDs, IP addresses or personal phone numbers.
- [14-open-items.md](14-open-items.md) is a snapshot. The **Ops Tracker on SharePoint is the source of truth** for open tickets.
