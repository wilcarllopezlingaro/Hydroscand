# 12 — Case Studies

Real incidents, worked end to end. Times are UTC unless marked.

---

## Case 1: D365 outage, 50 messages across 7 integrations (14 Dec 2026)

**What we saw (daily check the next day):**

| Integration | Count | Error at Shared Azure Call Handler |
|---|---|---|
| INT025 | 25 transfers (22 SE, 3 NO) | 404 ×2, final "Success" still carrying 404 |
| INT027 | 8 picking lists | 504 Gateway Timeout → `'<' code 60` (HTML page) |
| INT030 | 7 picking lists (NO) | 404 → "not well-formed json", 9 attempts each |
| INT045 | 7 work orders in **one** flow | 500 ×3 → 404 on every WO |
| INT026 | 1 (S-1809486) | 404 → bad JSON |
| INT013 | 1 VMI order | 500 ×3 → 404 |
| INT022 | 1 (PO0096450) | 404 |

All between **07:57 and 08:35 UTC** (08:57–09:35 CET, a Monday morning).

**How we worked it:**
1. De-duplicated each Failed list (rows appear 2–3 times).
2. Noticed the **same time window** across integrations → suspected an outage, not 50 separate problems.
3. Expanded 1–2 examples per integration to confirm the error.
4. INT027: split the list. 9 with "Data Validation Error" in the Astro Message column = known noise. 8 with no message, inside the window = outage.
5. INT045: the dashboard showed **one** WO, but the expanded flow held **7**. All failed.
6. Tested **one** D365 → Astro resend (INT030 0565939). It failed with the same 404 → stopped. No further resends.
7. Sent **one** Teams message to the client with the window in CET, counts and IDs per integration, what we tried, and the question "how do you want these reprocessed?"
8. Logged **one** High-priority tracker row with all IDs grouped by integration.

**Lessons:**
- Look at timestamps across integrations before treating failures one by one.
- 404 + "not well-formed json" can mean "record doesn't exist" **or** "D365 is down". The time pattern tells you which.
- Check every work order inside an INT045 flow.
- Make sure the list has finished loading ("Load more", "Finding FAILED transactions…").

---

## Case 2: Akeneo 422, supplier missing (INT015a, Nov–Dec 2026)

**Seen:** products from new batches (e.g. 76… series, nitrile gloves 840027xx/840028xx) failing D365 → Akeneo with **HTTP 422**, the final Success step carrying the error. They retry and keep failing. Other legs (Astro, AX) fine.

**Cause:** Akeneo validation. Usually the **supplier isn't set up in Akeneo**. App Insights doesn't show the field-level reason.

**Action (standing rule from the client integration owner, 10 Dec 2026):** email the Akeneo contact with the product numbers and ask for the suppliers to be added. Log one tracker row per batch. After they confirm, recheck INT015a for those products.

**Lesson:** a resend can't fix a data rejection. Find the data owner.

---

## Case 3: INT031 transfer orders, SFTP timeout and blob loss (9 Dec 2026)

- **TO5382886:** Astro SFTP "Read timed out" on all 10 attempts → retries exhausted. **Fresh business-event resend** → delivered, CorrelationKey 4454964.
- **TO5383233:** SFTP timeout, then all retries **404 → `0xba`** (large-message blob lost). **Fresh business-event resend** → delivered, CorrelationKey 4454987.

**Lesson:** a fresh resend fixes blob loss when Astro is stable. Re-running the old message never does.

---

## Case 4: INT013 VMI order, re-run with the client's OK (Dec 2026)

**Seen:** order 1020054 (SE): 3× D365 503, then the final step carries a 400. Other orders in the same batch delivered.

**Action:** reported to the client (duplicate risk). The client OK'd it and showed us the method: Boomi Process Reporting → `FWK: Common FIFO3 pickup` at the failure time → confirm the order in the Azure Service Bus step → `(Start)` step → **Re-run documents** once. Delivered.

**Lesson:** INT013 is never self-resent. Ask first, then re-run once.

---

## Case 5: INT020 PO lines failed at inbound, resent (11 Dec 2026)

**Seen:** PO0097342 lines 16, 21 and 24 (NO) failed at the inbound step, no later Success.

**Action:** copied each line's business event from the Event Listener "Sent to queue" step, sent each once to `d365-businessevent` with a buddy-check. All three delivered with CorrelationKeys about 3.4 h after the failure.

---

## Case 6: AX 400 from a trailing space (INT015c, Dec 2026)

**Seen:** products 505040300 and 5T25SFAW17SXZ rejected by AX with **400 Bad Request** twice. Cause: a field value with a trailing space in D365.

**Action:** data fix in D365 via the client. Not resendable by us.

---

## Case 7: INT022 update conflicts (recurring)

**Seen:** "Cannot edit a record in Purchase orders (PurchTable). An update conflict occurred…" Someone was editing the PO in D365 at the moment Astro posted the packing slip.

**Action:** next day, search the **item number** (TrackedField2), not the PO. Astro often re-posts and it succeeds. If it's still failed, log it and ask the client (Astro resend or manual receipt). Never press the INT022 "handled" button.

---

## Case 8: "D365 slowness" that was actually Astro SFTP (Sep 2026)

**Seen:** hundreds of INT026/INT030 "Process exceeded maximum execution time" errors, first cited to the D365 partner as evidence of D365 slowness.

**Finding:** the Boomi stack traces showed the **Astro SFTP write** timing out, and the errors self-healed in about a minute. Not D365. The note to the partner had to be corrected.

**Lesson:** "max execution time" is a symptom. Open the stack trace before you blame a system.

---

## Case 9: SO99 "5 of 8 files" (July 2026)

See doc 11 §4. Nothing was stuck in Boomi; SO99 didn't produce the files.

---

## Case 10: INT026 "No data produced from map" (July 2026)

**Seen:** S-1449773/775/936 failing with no data from the SalesOrderHeaders map.

**Finding:** App Insights showed D365 answered 200 with an empty `value`. These were **rental orders**, with nothing to pick. Not a Boomi bug.

**Lesson:** read the raw D365 response before blaming the map.
