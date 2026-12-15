# 05 — Resend Runbook

## 1. What we may resend

| Direction | Integrations | Who resends |
|---|---|---|
| **D365 → Astro** (business-event driven) | INT020, INT021, INT026, INT030, INT031 (and INT015b) | **Us**, via the `d365-businessevent` queue |
| FactoryTalk → D365 | INT013 | **Us, only after the client integration owner OKs that specific order** (Boomi re-run, §3) |
| Astro → D365 | INT022, INT023, INT024, INT025, INT027, INT028, INT029, INT032, INT033 | **Not us.** Client / Astro / business |
| ServiceMax → D365 | INT045 | Not us. Client |
| SO99 → D365 | INT041, INT042 | Not us. Client |
| D365 → Akeneo / AX | INT015a, INT015c | Not us. Data fix + client redistribution |

---

## 2. D365 → Astro resend (Service Bus)

**Gates (all must be true):**
- [ ] The record is really **not delivered** (doc 03 §3: no later Success, no CorrelationKey).
- [ ] The automatic retries are **finished**.
- [ ] The error is a resend case (doc 04 §2), not a data rejection.
- [ ] You have a teammate for the buddy-check.

**Steps:**
1. **Get the JSON.** In the dashboard, search the ID and expand it. Open the **Shared Dynamics Event Listener** flow → **"outbound – Sent to queue"** step. Copy the whole JSON block.
   - It starts with `{` and `"BusinessEventId"` and ends with `}`.
   - Check the ID inside matches (e.g. `"TransferId": "TO5382886"`, `"PickingRouteId": …`, PO number).
   - **Not** the big `@odata.context` payload. That's the fetched data, not the event.
2. **Open the queue.** Azure portal → `sb-hydroscand-core-prod` → **Queues** → **`d365-businessevent`** → **Service Bus Explorer** → **Send messages**.
   - Confirm it's **prod** (`-prod`), not a dev namespace.
   - Not the per-integration `d365.int0xx` queue.
3. **Fill the form.**
   - Content type: **`application/json`**
   - Body: paste the full JSON
   - **Repeat send: unchecked**
4. **Buddy-check**: right queue, right ID, sent once.
5. Click **Send**. **Once.**
6. **Verify.**
   - About 1 minute later: a **new Event Listener flow** with today's time appears under the ID.
   - 5 to 40 minutes later: the new MAIN flow ends **outbound Success with a CorrelationKey**.
   - The row may still show the old FAILED status. Trust the new flow's detail.
7. **Tracker:** record the new flow ID, the CorrelationKey and the delivery time in UTC. Close the ticket.

**Why it works:** the event makes Boomi fetch the record **fresh** from D365 and re-upload any large message, whereas the automatic retry re-runs the old (possibly broken) stored message.

**If it fails again:**

| Result | Do |
|---|---|
| SFTP timeouts, still retrying | Wait |
| Retries used up again on SFTP timeouts | Try once more later when Astro is stable |
| 404 → 0xba again | **Stop.** Give it to the client |
| D365 404 → "not well-formed json" | **Stop.** The record likely doesn't exist in D365 anymore. Report |

Never send the same message twice in a row, never use Repeat send, and never resend into dev.

---

## 3. INT013 (VMI) re-run in Boomi

INT013 has no queue to resend into. The client integration owner showed us this method (10 Dec 2026).

**Only after the client integration owner OKs that order**, and only after you've checked the order isn't already in D365 (duplicate VMI order risk).

1. Note the order's failure time from the dashboard (convert Manila → the Boomi display timezone).
2. Boomi → **Manage → Process Reporting** → find the **`FWK: Common FIFO3 pickup`** execution around that time.
3. Open the **Microsoft Azure Service Bus** step and confirm the documents show the order:
   - `ddp_trackedfield1` = order number (e.g. 1020054)
   - field 2 = customer, field 4 = country, integration = INT013
4. Go to the **first step, `(Start) Microsoft Azure Service Bus`** → **Re-run documents**. Not Test Mode. Re-run **once**.
5. Check the dashboard for the order: new run, no 500/503, no error line on the last step. Report back in the GC.

The same "Re-run documents" on a FWK pickup execution is also how Service Bus 500 inbound failures get reprocessed. Only do that with the client's OK.

---

## 4. What we never do

- Resend Astro → D365 flows.
- Resend INT013 without the per-order OK.
- Re-run an old message that lost its blob (404/0xba). Send a fresh business event instead.
- Press a "restart" or "handled" button on the dashboard.
- Restart the Boomi atom. That goes through the Lingaro lead → Boomi Support.
