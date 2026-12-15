# 10 — Known Bugs & Dev History

Root causes found so far, what was fixed, and what is still open. Read this before you investigate a "new" issue. It may already be explained here.

---

## 1. Large-message blob bug: "Invalid UTF-8 start byte 0xba" (INT020, INT031)

**Status:** root cause found. A guard was deployed to DEV (Nov 2026), and PROD is still on the old version. The blob-naming fix is the client's design decision and is still open (ADO #1926).

**What happens:**
1. Messages over ~200 KB are parked in blob storage (`prodmessagestore` / `inbound-largefiles`) by `FWK: Envelope Common Message`.
2. The blob reference stored in `ddp_bloburl` is generated **separately** from the file name actually used for the upload. The two drift apart by 1–3.5 seconds (the upload time).
3. `FWK: De-envelop Common Message` asks for a blob that was never written → **404**.
4. The 404 error body goes straight into **Base64 Decode** with no status check → binary garbage → **`Invalid UTF-8 start byte 0xba`** on the first JSON read.
5. **`CTRL-CHAR code 158` (`0x9E`)** is the same hole reached through an **APIM 504** (hard ~15 s backend timeout).

**What this means for ops:**
- **It is not a bad character in D365.** A "character sanitisation" fix would be wrong and dangerous, because it would turn a failed fetch into a silent bad delivery.
- **A fresh business-event resend fixes it** (new fetch, new upload, the reference happens to match). Re-running the old message never works.
- It also often follows an **Astro SFTP timeout**: the retry needs the blob again and it's gone.
- It's framework-level, so any large-message integration can hit it (INT020, INT031 seen).

**The guard (DEV):** a Decision directly after the Router in `FWK: De-envelop Common Message`: `ddp_http_code` **Matches Wildcards** `2*` → decode normally; otherwise → Exception "Blob fetch failed". It makes the failure loud and named; it does **not** deliver the message. The same gap exists in `Shared Astro De-envelop Astro Common Message` (scope question with the client).

---

## 2. INT027 HTML response parsed as JSON ("'<' code 60")

**Status:** fix built on branch `int027-http-guard` and deployed to DEV (Sep 2026). PROD merge/deploy is the client's decision.

**What happens:** when D365 is down it returns an **HTML 504 page**. `SUB INT027: Validate Dynamics Response` parses it as JSON → `Unexpected character ('<' (code 60))`. A latent false-success existed too: the old decision only tested `== 500`, so a 504 could have taken the success branch.

**The fix:** two decisions at the top of both INT027 validate subs: `ddp_http_code` Matches Wildcards `2*` / Equal To `500`, and a clean exception "D365 Unavailable (Transient)" otherwise. The same unguarded-parse pattern was also seen in the Shared Dynamics Event Listener.

**For ops:** until it's in PROD, INT027 rows with D365 504 + `'<' code 60` = D365 was down. Treat as part of an outage (doc 04 §3).

---

## 3. INT013 failures are silent

- No own queue, no DLQ. The HTTP client returns the D365 error as a document, so the execution ends green.
- Resending everything isn't an option (duplicate VMI orders).
- **Current method:** per-order Boomi re-run with the client's OK (doc 05 §3).
- A targeted "fetch a specific order" resend process has been proposed. It's the same need as reprocessing a specific large INT020 message: one generic **"reprocess a record from source"** function.

---

## 4. Astro SFTP timeout waves

`SFTPClient.getSession … Read timed out` when Boomi writes to the Astro SFTP. Hits INT015b, INT020, INT026, INT030, INT031. **Self-heals on retry (~1 min).** It comes in waves (e.g. 19 Nov, 23–26 Nov, 1 Dec Norway, 9 Dec). It looks like "Process exceeded maximum execution time" in Boomi. **These were once wrongly cited as D365 slowness.** Always check the stack trace. Worth raising with Astro/Consafe through the client when waves are frequent.

---

## 5. Service Bus 500 at inbound

`[500] sbResourceMgrExceptions` on `boomi-message-tracking` or `boomi-fifo-peek-lock` at the **inbound** step. The message is stuck before it reaches a retrying queue, and it doesn't self-heal. Reprocess = **Re-run documents** on the FWK pickup execution, with the client's OK. Happened in batches (Aug 2026).

---

## 6. Dashboard quirks

| Quirk | Effect |
|---|---|
| Summary "Failed" counts attempts | Looks much worse than reality |
| Sticky FAILED | A row keeps an old attempt's status after a later success |
| Rows listed 2–3 times | Count unique IDs only |
| INT032 aggregation | Several legit receipts grouped into one FAILED record |
| INT028/029, INT041/042 always FAILED | Should be "halted"; better statuses are on the client's backlog |
| INT045 one row per flow | The flow can carry several WOs; others are hidden inside |
| No country filter on Summary | Awareness |
| Backend function hangs | Blank dashboard; recovers by itself; Boomi is the fallback |

---

## 7. Other known items

| Item | Detail |
|---|---|
| Leading zeros stripped | Service Bus reads numeric tracked fields as integers (`0003031` → `3031`). Search both forms |
| INT026 cancelled picking list resent on retry | Retry doesn't check cancellation → duplicate in Astro. Warehouse cancels the duplicate |
| INT026 7-character line number | Astro limit (bug 1915). Business aware |
| INT031 retry count | Raised from 10 to 20 for the Astro SFTP write |
| Pipechain flood | Up to ~60 duplicate PO confirmations per order on INT020. Queued safely; don't mass-resend |
| INT041 large SE1 file timeout | A big SO99 file POST to D365 can time out at APIM (504) and never show on the dashboard. Fix = longer timeout / async DMF (client) |
| D365 OData ≠ D365 UI | A record can exist in the UI but return `{"value":[]}` from OData (e.g. return / negative PO confirmations) |
| ServiceMax (INT045) duplicates & missed orders | Known; fixes planned by the client |
| AX (INT015c) | Planned decommissioning early 2027 |

---

## 8. How we investigated (method worth repeating)

1. **Collect real specimens** (dashboard record + times + error text).
2. **Find the failing shape** in Process Reporting (connector tile → document table → Error Message).
3. **Correlate across systems:** App Insights (APIM calls, UTC), storage metrics (GetBlob 404s), dashboard.
4. **Prototype** in a personal sandbox with live connectors removed; build a small test matrix.
5. **Write it up** with evidence and present to the client before any change. The client decides; we never deploy to PROD.
