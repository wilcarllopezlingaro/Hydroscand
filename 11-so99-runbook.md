# 11 — SO99 (INT041 / INT042) Runbook

Use this when someone asks "only X of the usual SO99 files imported, is anything stuck?"

## 1. How SO99 → D365 works

| Fact | Detail |
|---|---|
| What | SO99 (forecasting) produces **suggested purchase orders** (INT041) and **suggested transfer orders** (INT042) = planned PO/TO in D365 |
| Transport | SO99 drops CSV files on SFTP → Boomi fetches, validates, transforms → D365 via **DMF** (Data Management Framework) |
| Countries | SE, NO, CZ, DK. (Estonia goes to AX via another route, not D365) |
| Window | Boomi processes files **05:00–09:00 CET** (≈ 11:00–15:00 / 12:00–16:00 on the Manila dashboard) |
| Trigger rule | A `…_suggested…` file is processed **only if its matching `…_complete…` file exists**, e.g. `CZPO_complete.yyyyMMdd_HHmmss.csv` ↔ `CZPO_suggested…` |
| Order | Sequential, one file at a time |
| Baseline | **8 files/day** = 4 countries × (complete + suggested) |

---

## 2. Reading the dashboard

| You see | Meaning | Action |
|---|---|---|
| "No file found from the SFTP" / Code 400, **distinct Business ID each time, Flows = 1** | Separate empty polls. The file wasn't there | None. Not stuck |
| **Same Business ID retrying many times** (e.g. 39 ↻) | One message genuinely stuck | Escalate. Workaround: move that country's `complete` file to archive so the integration moves on (client) |
| A present file failing at transform/DMF | Real import failure | Investigate payload, escalate |
| Green `inbound - Success` inside a record | A **step** finished (e.g. the fetch found nothing) | Not proof of an import |

The dashboard is a **noisy indicator** for SO99. The reliable count of imported files is on the **D365 side** (D365 application manager).

---

## 3. Investigation steps

1. Pin down the date, expected files, and countries.
2. Dashboard → INT041 and INT042, filter to the morning window on that date.
3. Count record-level **SUCCESS** per country.
4. Open the FAILED rows and apply the discriminator above.
5. Per country: imported / file not delivered by SO99 (supplier side) / stuck in Boomi.
6. Optional: App Insights for the SFTP/DMF calls in the window (`POST /d365/GetExecutionStatus`, `/api/UploadFile`).
7. Answer with the per-country outcome and who owns any gap.

**Golden line:** "No file found from the SFTP" is never a stuck file. It means the file wasn't there.

---

## 4. Worked example (July 2026)

The D365 application manager reported only 5 of 8 files imported. The dashboard showed only distinct single-flow "No file found" polls, so nothing was stuck in Boomi. Root cause: **SO99 didn't produce the files (supplier side)**, which the client confirmed.

Separate gap seen once: a very large SE1 file timed out at APIM (504) on the POST to D365 and never appeared on the dashboard. If a country's file is missing while SO99 says it was produced, check App Insights for a 504 in the window.
