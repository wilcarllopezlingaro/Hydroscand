# 04 — Error Patterns & Actions

**Golden rule:** both transient errors and data rejections can show as HTTP 500. **The status code alone tells you nothing.** Always expand the row and read the error line of the **last** step before deciding.

Three families:

| Family | What it means | Will a resend fix it? |
|---|---|---|
| **Transient** | Timeout, brief outage, target busy | Often yes, and it usually self-heals on retry |
| **Data rejection** | The target refuses the data (missing supplier, closed PO line, bad value) | **No.** Someone has to fix the data first |
| **Validation stop** | Boomi's own business check failed (address incomplete, Data Validation Error). The warehouse is emailed automatically | No. The business handles it |

---

## 1. Known issues: no action needed

**Don't raise these to the client.**

| Integration | Error | Why it's OK |
|---|---|---|
| INT015b, INT020, INT026, INT030, INT031 | Astro SFTP **"Unable to get Session … Read timed out"** followed by a later Success | Astro SFTP is unstable in waves (often Norway evenings). Retries heal it |
| INT020 | "Cannot set quantity to 0. Use cancel transaction instead" | Qty-0 line. Confirmed OK error |
| INT020 | Return order (negative amount): "No data produced from map" | Returns are handled manually, not in Astro. By design |
| INT025 | HTTP 500, quantity 0 | Stock movement with qty 0. Confirmed OK error |
| INT026 | "Address is not complete" / "Your reference" too long | Business data. Warehouse is emailed and fixes it |
| INT026 | Rental orders: "No data produced from map SalesOrderHeaders" | Nothing to pick |
| INT026 | Order line number > 7 characters | Astro limit. Business aware |
| INT027, INT027 line | **"Data Validation Error"** (Shared Error Email Sender) | Business rule. The warehouse is emailed automatically |
| INT028 / INT029 | Empty packing material, `"Lines" : [ ]`, "missing in company", header-only | Known noise. Can come in large bursts |
| INT041 / INT042 | "No file found from the SFTP" / Code 400 | Empty polls. See doc 11 |
| INT045 | HTTP 400, missing country / legal entity in ServiceMax | Confirmed OK error |
| INT013 | "No VMISalesOrders to update" on its own | Empty poll |
| INT022 | "Purchase order line is not in 'Open order' status" | Line already received/closed |
| INT022 | **Overdelivery** ("allows overdelivery of 100 percent") / line number not found | Data. Usually clears on Astro's next run. Log only if it sticks |
| INT015a/b/c | Thousands of records in one day, old IDs retried | Mass redistribution by the client. Spot-check, then close the tracker items it fixed |

---

## 2. Errors that need action

| Integration | Error | What to do |
|---|---|---|
| INT020, INT031 (D365 → Astro) | SFTP timeouts until **all retries are used up**, no later Success | **Resend** (doc 05) |
| INT020, INT031 | SFTP timeout → **404 Not Found → "Invalid UTF-8 start byte 0xba"** | The stored large message was lost (doc 10). **Resend once** with a fresh business event. Re-running the old message never works. If the fresh resend fails the same way → client |
| INT020 | 504 → "CTRL-CHAR code 158" | **Resend** (doc 05) |
| INT026 / INT030 | 404 from D365, then "Unable to create JSON … not well-formed json" | The record no longer exists in D365 (cancelled / replaced), **or** D365 was down. Check the time pattern (§3). A resend fails the same way if the record is gone. Report to the client |
| INT022 | PurchTable **"update conflict"** ("another user process deleting the record or changing one or more fields") | Someone edited the PO in D365 at the same moment. Next day, search the **item** for a later Success (Astro often re-posts). Still failed → log it and ask the client (Astro resend or manual receipt). Never press "handled" |
| INT015a | **HTTP 422** from Akeneo | Akeneo rejected the product, usually because **the supplier is missing in Akeneo**. Resending won't fix it. **Email the Akeneo contact** (doc 06) with the product numbers and ask for the supplier to be added. Standing rule from the client integration owner (10 Dec 2026) |
| INT015a | 503 then "No data produced from map 'Map_D365_Akeneo_Category'" | Needs a cache reset / redistribution → client |
| INT015a | 429 or 503 on its own | Usually transient. Check for a later Success |
| INT015c | AX **400 Bad Request** (e.g. trailing space in a field) | Data issue in D365 → client |
| INT013 (VMI) | D365 500/503, then a final step carrying 400/404 → not delivered | Report to the client first (duplicate-order risk). Re-run only after their OK for that order (doc 05 §3) |
| INT025, INT027, INT045, INT022 (into D365) | D365 404/500/503/504 | Not resendable by us. Report to the client. Check first whether it's an outage (§3) |
| INT045 | One WO fails with 500 ×3 → 400 while the others in the same batch succeed | Data issue on that work order → report |
| INT032 | "Receive update the transfer order with the parameter Explode lines selected" | Business must receive manually → client |
| Inbound step (any) | **Service Bus 500** (`boomi-message-tracking` / `boomi-fifo-peek-lock`, "sbResourceMgrExceptions") | Azure-side blip. Stuck at inbound, no automatic retry. Report; reprocess = Boomi "Re-run documents" on the pickup execution, with the client's OK |
| Any | Not in this doc | Expand it, copy the error, ask the team before acting |

---

## 3. Spotting a target-system outage

**Signature:** several integrations fail within the **same 30–60 minute window**, all at the **Shared Azure Call Handler** step, with:

- `Code 404: Not Found`, `500: Internal Server Error`, `503: Service Unavailable`, `504: Gateway Timeout`
- followed by `Unable to create JSON files from data … Unexpected character ('<' (code 60))`. That means D365 returned an **HTML error page** instead of JSON.

**What to do:**
1. Build the list per integration (de-duplicated IDs, country, time in UTC).
2. For each one, expand 1–2 examples to confirm the same error.
3. For D365 → Astro flows, you may test **one** resend. If it fails the same way, stop (the record may be gone).
4. Send the client **one** message: the window in CET, the error codes, the counts and IDs per integration, and the question "how do you want these reprocessed?"
5. Log **one** tracker row for the outage (doc 07).

Real example: doc 12, case 1 (D365, 14 Dec 2026, 50 messages).

---

## 4. Error text decoder

| Error text | Plain meaning |
|---|---|
| `Unable to get Session … SocketTimeoutException: Read timed out` | Astro SFTP didn't answer. Self-heals |
| `Process exceeded maximum execution time` | A **symptom**. Open the Boomi log stack trace to see what was slow. On INT026/INT030 it's usually the Astro SFTP, not D365 |
| `Code 404: Not Found` from Shared Azure Call Handler | D365 couldn't find the record, or D365 is down |
| `Code 504: Gateway Timeout` | D365 / API Management took too long (hard ~15 s APIM backend timeout on some APIs) |
| `Unexpected character ('<' (code 60))` | D365 sent back an HTML error page instead of JSON |
| `Invalid UTF-8 start byte 0xba` | Large-message blob fetch failed (404) and the error body was decoded as data. Not a bad character in D365 (doc 10) |
| `CTRL-CHAR, code 158` (`0x9E`) | Same hole, reached via an APIM 504 |
| `No data produced from map …` | The D365 fetch returned nothing (record cancelled / return order / rental) |
| `Code 422` from Akeneo | Akeneo validation, usually a missing supplier |
| `[500] sbResourceMgrExceptions` | Azure Service Bus server error |
| `Code 429` | Throttling (too many calls). Usually transient |

---

## 5. Before you resend anything: duplicate check

1. Search the dashboard by business ID, **and again without leading zeros**. Is there a later Success? → don't resend.
2. Has the retry count been exhausted? If it's still retrying → wait.
3. Is it a direction we're allowed to resend (D365 → Astro only)?
4. There is **no automatic duplicate protection** (duplicate detection is off on the business-event queue). If you can't be sure it failed, ask before resending.
