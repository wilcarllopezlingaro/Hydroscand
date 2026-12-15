# 03 — Daily Check Runbook

Plan about 30–60 minutes for a normal day, more after a weekend or an outage.

## Before you start

- **Time zones:**
  - The **dashboard shows Manila time (UTC+8)**.
  - The **tracker uses UTC**.
  - The **client talks in CET (UTC+1)**, or CEST (UTC+2) in summer.
  - Example: 4:07 PM on the dashboard = 08:07 UTC = 09:07 CET.
- **Open:**
  - Integration Dashboard (Summary + Dashboard tabs).
  - The latest Ops Tracker.
  - The Teams GC with the client.
  - The Azure portal, if you expect a resend.

---

## The routine

### 1. Summary → 24h (or a custom range)
- Note every integration with Failed > 0 that is **not** known noise (doc 04 §1).
- **The Summary "Failed" number counts attempts, not stuck records.** Thirty failed attempts can mean zero stuck orders.
- **After a weekend or a missed day:** set a custom date range (from your last check to now) and click **Apply**.
- If the Summary shows numbers that look old (e.g. yesterday's), hard-refresh (Ctrl+F5) or use a custom date range.

### 2. Dashboard tab → pick the integration → status **Failed**
- This list shows only business IDs whose **latest** status is still failed. **An empty list means everything healed.**
- Rows are often listed two or three times. That's a display quirk, so **de-duplicate the IDs** before counting.
- Watch the bottom line:
  - **"Finding FAILED transactions… (N found so far)"** means it's still loading. Wait.
  - **"Load more (… 1400 of 1782 loaded)"** means not everything is loaded. Click **Load more** until all is loaded, or you may miss failures.

### 3. Expand each remaining row and read the **last step**

| What you see | Meaning |
|---|---|
| Last step **Success**, no error line, and a **CorrelationKey** (for flows to Astro) | **Delivered** |
| Last step **Success** but an **Error:** line under it | **False success. Not delivered** |
| Row says FAILED, but the newest flow inside ends Success with no error | **Delivered.** The row keeps an older attempt's status ("sticky FAILED") |
| Only inbound steps so far | Still processing. Recheck later (pickup can take up to 40 min) |
| Text in the Astro Message column (e.g. "Data Validation Error") | Business validation. Usually known noise |

Special cases:
- **INT015a / INT015c** never get a CorrelationKey. Only "no error line" proves delivery.
- **INT022:** the CorrelationKey is not proof. Look for "Product receipt created", no error. **Search by item number.**
- **INT045:** one flow can carry several work orders. Check every WO inside the flow, not just the one in the row title.

### 4. Look at the **time pattern** across integrations
If several integrations failed in the **same time window** with D365 errors (404/500/503/504, or "Unexpected character '<'"), it's a **D365 outage**, not separate problems. Group them into one incident. See case 1 in doc 12.

### 5. Carry-over: check every open tracker item
- Search each open ticket's ID on the dashboard for a **later Success**. INT022 by item number.
- If it healed, close the ticket with the time and the evidence.

### 6. Act (doc 04 for the decision, doc 05 for resends)
- **Resend** what we're allowed to resend (D365 → Astro), once, with a buddy-check.
- Put **everything for the client into one message** (doc 06).
- Email data owners only where a standing rule says so (e.g. Akeneo 422 → email the Akeneo contact).

### 7. Update the Ops Tracker (doc 07) and send it.

---

## What a "clean" day looks like

| Integration | Typical noise (no action) |
|---|---|
| INT015b, INT020, INT026, INT030, INT031 | A few Astro SFTP "Read timed out" that later succeed |
| INT027 / INT027 line | A handful of "Data Validation Error" |
| INT028 / INT029 | Empty packing material, header-only orders (can come in large bursts) |
| INT041 / INT042 | "No file found from the SFTP" every ~10 minutes |
| INT045 | Occasional 400 missing legal entity |
| INT022 | Occasional overdelivery / "not in Open order status" that clears on the next run |

Anything else gets expanded and classified.

---

## Quick check order

Busiest and most business-critical first:

1. **INT013** (customer orders into D365, duplicate risk)
2. **INT020, INT031** (POs and transfer shipments to Astro; we can resend)
3. **INT026, INT030** (picking lists to Astro)
4. **INT022, INT025, INT027, INT032** (warehouse results back into D365)
5. **INT015a/b/c** (products)
6. **INT045** (service work orders)
7. **INT028/029, INT041/042** (known noise, quick look only)

---

## When the dashboard is down

The dashboard backend is an Azure Function that sometimes hangs (blank page, `ERR_CONNECTION_CLOSED`, empty lists). It usually recovers on its own. Meanwhile, use **Boomi Process Reporting** (doc 09). A restart is not ours; tell the client integration owner if it stays down.

---

## End of shift

- [ ] Every failure is classified: delivered / known noise / resent / waiting on someone.
- [ ] Resends are verified (new flow, outbound Success, CorrelationKey).
- [ ] One message has gone to the client (if needed).
- [ ] The tracker is updated with new rows, closures and dated notes, saved and sent.
