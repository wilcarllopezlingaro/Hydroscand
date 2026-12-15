# 14 — Open Items Snapshot (as of 15 Dec 2026)

> This goes stale. **The Ops Tracker on SharePoint is the source of truth.** Refresh this page when you hand over.

## Waiting on others

| Ticket | What | Waiting on | Next check |
|---|---|---|---|
| [HYD]-0094 | **D365 outage 14 Dec 07:57–08:35 UTC**: 50 messages not delivered (INT025 ×25, INT027 ×8, INT030 ×7, INT045 ×7, INT026, INT013 1020122, INT022 PO0096450) | Client: how to reprocess | Client reply in the GC; INT013 1020122 re-run only with the OK |
| [HYD]-0095 | INT045 WO-00168792: D365 500 → 400, rest of the batch fine | Client check of the work order | Client reply |
| [HYD]-0093 | INT015a 17 products, Akeneo 422 (76… batch + gloves 840027xx/840028xx) | Akeneo contact: add suppliers | Reply to the email, then search the products in INT015a |
| [HYD]-0092 | INT022 PO1054691 + PO1055220 PurchTable update conflict | Client | Search the items for a later Success |
| [HYD]-0090 | INT025 4 transfers (NO) not delivered (11 Dec) | Client reprocess | — |
| [HYD]-0089 | INT015c 505040300, 5T25SFAW17SXZ: AX 400 (trailing space) | Data fix in D365 via the client | Search the products |
| [HYD]-0081 | INT015a Akeneo 422 (earlier batch) | Akeneo contact | Search the products |
| [HYD]-0085, 0083 | INT032 "Explode lines" | Client / business manual receipt | — |
| [HYD]-0084 | INT032 0548695 already received | Monitor | Search 0548695 |
| [HYD]-0074, 0076, 0079, 0082 | INT022 update conflicts (Nov) | Client | Search the items |
| [HYD]-0077 | INT022 overdelivery PO1053440 | Business PO-line fix | Search the item |
| [HYD]-0067 | INT029 missing FromWarehouse | Client | — |
| [HYD]-0062 | INT015a 90787712S not redistributed | Client, next cache reset | Search for a new INT015a Success |
| [HYD]-0009, 0019, 0030, 0036, 0038 | Older backlog (INT013 silent failure, SB 500 batch, INT045, INT025 429s) | Client | Weekly follow-up only |

## Also pending

- INT022 PO0096450 (NO): line not found on 11 Dec, then failed in the 14 Dec outage. Recheck by item.
- Ask on the client call: can ops contact Astro (Consafe) directly for INT022 resends?
- Astro SFTP timeout waves (19 Nov, 23–26 Nov, 1 Dec, 9 Dec): worth raising with Astro through the client.
- Dev items with the client: INT027 HTTP guard (DEV, awaiting PROD decision), blob guard (DEV) and blob-naming fix (ADO #1926).
