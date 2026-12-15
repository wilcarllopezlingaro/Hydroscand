# 02 — Integration Catalog

**Direction decides recovery.** D365 → Astro flows can be resent by us. Astro → D365 and the other inbound-to-D365 flows cannot. They go to the client.

## All integrations

| INT | Direction | What it carries | Dashboard IDs | How it is recovered |
|---|---|---|---|---|
| **INT010** | Enin → D365 | Customer credit limit / credit score (sync) | — | Client |
| **INT013** | FactoryTalk → D365 | **VMI sales orders** created by customers in the app | TF1 = order no., TF2 = customer, TF4 = country | **Only with the client integration owner's OK per order** → Boomi re-run (doc 05). Duplicate-order risk |
| **INT015a** | D365 → Akeneo | Product master data | Product no. | Not resendable by us. 422 = data, see doc 04. Client does mass redistributions |
| **INT015b** | D365 → Astro | Product master data | Product no. | Usually self-heals (SFTP waves). Delivered = CorrelationKey |
| **INT015c** | D365 → AX | Product master data (legacy) | Product no. | Not resendable by us. AX 400 = data |
| **INT020** | D365 → Astro | **Purchase order (confirmed)**, per PO line (e.g. `PO0097342-16`) | PO-line | **Resend via `d365-businessevent`** |
| **INT021** | D365 → Astro | Updated purchase order | PO | Resend via `d365-businessevent` |
| **INT022** | Astro → D365 | **Purchase order packing slip** (goods received) | TF1 = PO, **TF2 = item/packing slip** | Client. Has a business "handling" tab: **don't press its buttons** |
| **INT023** | Astro → D365 | Inventory counting (balance set) | — | Client |
| **INT024** | Astro → D365 | Inventory movements | — | Client |
| **INT025** | Astro → D365 | **Inventory transfer** (balance change) | Transfer no. | Client |
| **INT026** | D365 → Astro | **Picking list – sales order** | Sales order `S-…` / picking list | Resend via `d365-businessevent` (if the order still exists in D365) |
| **INT027** (+ line) | Astro → D365 | **Picking list registration** (sales and transfer orders). 30-min deliberate delay | TF1 = picking list, TF2 = …, TF3 = SO/TO | Client. Validation errors are emailed to the warehouse automatically |
| **INT028** | Astro → D365 | Packing materials – sales order | — | Known noise |
| **INT029** | Astro → D365 | Packing materials – transfer order | — | Known noise |
| **INT030** | D365 → Astro | **Picking list – transfer order** | TF1 = transfer order, TF2 = picking list | Resend via `d365-businessevent` (if it still exists in D365) |
| **INT031** | D365 → Astro | **Transfer order shipment** (not a picking list) | `TO…` | **Resend via `d365-businessevent`**. Large-message blob bug applies |
| **INT032** | Astro → D365 | Transfer order receive | TO | Client. Has a "handling" tab: **don't press its buttons** |
| **INT033** | Astro → D365 | Cancel of sales/transfer picking list (bundled with INT027) | — | Client |
| **INT041** | SO99 → D365 | Suggested purchase orders (planned PO) | — | See doc 11 |
| **INT042** | SO99 → D365 | Suggested transfer orders (planned TO) | — | See doc 11 |
| **INT045** | ServiceMax → D365 | **Work orders → sales orders**. Hourly pull. **Several WOs per flow** | TF1 = WO-…, TF2 = description, TF4 = country | Client. Boomi "Re-run documents" or "Manually Trigger INT045" (client side) |

TF = TrackedField on the dashboard.

---

## Business events (what you paste when resending)

| INT | Business event ID | Key fields in the JSON |
|---|---|---|
| INT020 | `HYDPurchaseOrderConfirmedBusinessEventForAstro` | PurchaseOrderNumber, VendorAccount |
| INT026 | `HYDSalesOrderPickingListBusinessEventForAstro` | PickingRouteId, SalesOrderId, SalesStatus |
| INT030 | `HYDTransferOrderPickingListBusinessEventForAstro` | PickingRouteId, TransferId |
| INT031 | `HYDTransferOrderShipmentBusinessEventForAstro` | ParmId, TransferId |

Every event JSON starts with `{` and `"BusinessEventId"`.

---

## Integration-specific quirks

**INT013 (VMI):**
- Has **no own queue or DLQ**. Failures don't surface as Boomi errors (the HTTP connector returns the error as a document, so the execution stays green).
- "No VMISalesOrders to update" on its own = empty poll, fine.
- A real failure looks like 3× D365 500/503, then a final step that says Success but carries a 400/404 error line = **not delivered**.

**INT015a/b/c (products):**
- **INT015a and INT015c never show a CorrelationKey**, even when delivered. Only the absence of an error line proves delivery.
- A spike of thousands of product records in one day = the client doing a mass redistribution. Spot-check a few and close tracker items it fixed.
- INT015b failures are mostly Astro SFTP waves that heal. Spot-check two rows for a CorrelationKey.

**INT020:**
- Pipechain (EDI) can send floods of duplicate PO confirmations (up to ~60 per order). Queued safely, no data loss. **Don't mass-resend.**
- Return orders (negative amount) show FAILED with "No data produced from map". By design: returns are handled manually, not in Astro.
- "Cannot set quantity to 0. Use cancel transaction instead" = OK error.

**INT022:**
- The CorrelationKey comes from Astro at the start, so it is **not** proof of delivery. Look for "Product receipt created" and no error line.
- **Search by item (TrackedField2), not PO.** A PO search can hide the one failed slip among many successful ones.

**INT026 / INT030 (picking lists):**
- Boomi validates first (address complete? line reserved?). A validation failure emails the warehouse; they cancel and create a new picking list (new row). The old one stays PROCESSING forever. Don't resend.
- Rental orders produce "No data produced from map SalesOrderHeaders" (nothing to pick). Not our bug.
- Order line numbers longer than 7 characters get stuck (Astro limit). Business aware, no action.

**INT027:**
- "Data Validation Error" (via Shared Error Email Sender) = business rule, warehouse emailed. Ignore.
- No Astro message + D365 504/HTML "'<' code 60" = D365 was down (see doc 04).

**INT045:**
- **One flow carries several work orders.** The dashboard row shows one WO as the Business ID, but when you expand it, check **every** WO in the flow. During the 12/14 D365 outage one row hid 7 undelivered WOs.
- HTTP 400 "missing country / legal entity" = OK error.
- A single WO failing with 500 while the rest of its batch succeeds = data issue on that WO → report.

**INT041 / INT042:** "No file found from the SFTP" every ~10 min = empty polls, known noise. See doc 11.

---

## Leading-zero trap

Service Bus reads numeric-looking tracked fields as integers, so `0003031` can be stored as `3031`. **Search with and without leading zeros** before concluding something wasn't delivered. In Excel, format ID columns as Text first.

---

## Queues (Azure Service Bus, `sb-hydroscand-core-prod`)

| Queue | Role |
|---|---|
| `d365-businessevent` | All D365 business events. **Resends go here** |
| `d365.int020`, `d365.int026`, `d365.int030`, `d365.int031`, `d365.int015a.akeneo / b.astro / c.ax` | Per-integration queues from D365 (hold retries) |
| `astro.int022`, `astro.int025`, `astro.int027(.line)` … | Per-integration queues from Astro |
| `boomi-fifo1/2/3`, `boomi-fifo-peek-lock`, `boomi-parallel1` | Framework processing queues |
| `boomi-message-tracking` | Tracking messages → dashboard database |
| `boomi-reprocess` | Framework reprocess listener |
| `int045.dlq`, `int999.dlq` | Integration-specific fallback DLQs |

Business events have their own namespaces per environment too. **Never send to a `-dev` namespace by mistake.**
