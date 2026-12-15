# 01 — Overview & Architecture

## The business in one paragraph

Hydroscand sells hydraulic hoses and fittings through warehouses and stores, mainly in **Sweden and Norway** (also Denmark, Czech Republic and others). **D365** (Dynamics 365 Finance & Operations) is the ERP: orders, products, finance. **Astro** is the warehouse system (WMS, by Consafe Logistics). **Boomi** sits in the middle and moves data between them and a few other systems. **Azure** provides the queues, API gateway, storage and monitoring around Boomi.

Example: a customer orders a hose. D365 creates the order and a picking list. Boomi sends the picking list to Astro so the warehouse can pick it. When the warehouse has picked it, Astro reports back and Boomi registers that in D365.

---

## The systems

| System | What it is | Talks to Boomi via |
|---|---|---|
| **D365 F&O** | ERP, master of orders, products, customers | Business events → Azure Service Bus; OData API through Azure API Management |
| **Astro** | Warehouse system (WMS). About 90% of traffic | SFTP (XML files), separate Sweden and Norway sites |
| **Akeneo** | Product information system (PIM): enriches products for catalogues / e-commerce | REST API |
| **AX 2012 / AX 2009** | Legacy ERP for some markets (UK/IE). Being decommissioned (planned early 2027) | SFTP / API |
| **FactoryTalk** | Mobile app where customers create their own orders (VMI) | API |
| **ServiceMax** | Field-service vans that build/replace hoses on site | Scheduled pull (hourly) |
| **SO99** | Forecasting tool that suggests purchase and transfer orders | SFTP (CSV files) |
| **Pipechain** | EDI partner for supplier purchase-order confirmations | Via D365 |

---

## How a message moves

```
 D365 ──(business event)──► Azure Service Bus ──► Boomi ──► Astro (SFTP)      INT020 / 026 / 030 / 031 / 015b
 Astro (SFTP file) ──────────────────────────────► Boomi ──► D365 (OData)     INT022 / 024 / 025 / 027 / 028 / 029 / 032
 D365 ──► Boomi ──► Akeneo / Astro / AX                                        INT015a / 015b / 015c
 FactoryTalk ──► Boomi ──► D365                                                INT013 (VMI orders)
 ServiceMax  ──► Boomi ──► D365                                                INT045 (work orders)
 SO99 (SFTP) ──► Boomi ──► D365                                                INT041 / INT042
```

**D365 → Astro (event-driven):**
1. Something happens in D365 (PO confirmed, picking list created, transfer shipped).
2. D365 puts a small **business event** JSON on the Service Bus queue `d365-businessevent`.
3. Boomi's **Shared Dynamics Event Listener** picks it up and routes it to the right integration.
4. Boomi calls D365's **OData API** (through Azure API Management) to fetch the full record.
5. Boomi transforms it and writes a file to Astro's SFTP.
6. Astro's acknowledgement gives the record a **CorrelationKey** on the dashboard = delivered.

That is why we can resend these: putting the same small event back on `d365-businessevent` makes Boomi fetch fresh data from D365 and send it again.

**Astro → D365 (file-driven):**
1. Astro writes an XML file to its outbound SFTP folder.
2. Boomi picks it up, splits it, validates it, and posts it to D365 through API Management.
3. D365 accepts or rejects it.

We **cannot** resend these ourselves. Recovery goes through the client (Astro re-posts, or the business fixes it manually in D365).

---

## The Boomi framework (what the step names on the dashboard mean)

Every integration is built on a shared framework (in Boomi's locked "Framework (Do not Change)" folder). The step names you see when you expand a dashboard row come from it:

| Step / process name | What it does |
|---|---|
| `MAIN INT0xx …` | The integration's entry process. "Continuation f_0 / f_0_0" are its sub-branches |
| `Shared Dynamics Event Listener` | Receives D365 business events from `d365-businessevent`. **This is where the resend JSON lives** ("Sent to queue" step) |
| `FWK: Common Inbound` | Shared first half: receive, validate, put on a queue |
| `FWK: Common Outbound` | Shared second half: pick up, send to the target |
| `FWK: Common FIFO1 / FIFO3 pickup`, `FIFO-Peek-Lock pickup` | Queue pickups that process one document at a time |
| `Shared Azure Call Handler` | Makes the HTTP call to D365 / APIM. Retries 3 times. **Its error line is usually the real error** |
| `Shared Error Email Sender` | Sends the business validation email (e.g. INT027 "Data Validation Error") |
| `SUB INT0xx: …` | Integration-specific sub-steps (validation, mapping) |

**Sync vs async:** most flows are asynchronous: the message is parked on a Service Bus queue between inbound and outbound and retried from there.

**Large messages:** anything over ~200 KB is stored in Azure Blob Storage (`prodmessagestore`, container `inbound-largefiles`) and only a link travels on the queue. This is where the "404 → Invalid UTF-8 start byte 0xba" bug lives (see doc 10).

**Retries:** queue messages are retried automatically (max delivery count 10 on most queues; the Astro SFTP write on INT031 tolerates 20). Don't resend while retries are still running.

---

## Where you look

| Tool | What it's for |
|---|---|
| **Integration Dashboard** (custom app, shows production data) | Daily triage. Built on the framework's tracking messages, because Boomi runs in low-latency mode and its own logs are thin |
| **Boomi Process Reporting** | Deeper investigation; fallback when the dashboard is down; INT013 re-run |
| **Azure portal** | Service Bus (resends, queue health), Application Insights (API calls to D365), storage, functions |
| **Teams GC with the client** | Questions and escalations |
| **Ops Tracker (SharePoint)** | Every incident, its status and history |

**The dashboard is not the whole picture.** Connector-level failures (e.g. SFTP connection failures before a document is created, process time-outs) can show only in Boomi. When something "should have arrived" and isn't on the dashboard, check Boomi Process Reporting.

---

## Environments

| Boomi | D365 | Notes |
|---|---|---|
| **Prod** (runtime "Hydroscand DEU Cloud") | D365 Prod | What we monitor |
| **Dev/Test** (runtime "Hydroscand DEU Test Cloud") | D365 UAT | To reproduce an issue, ask the business to send data into UAT |

Astro has Test and Prod only. Service Bus has separate dev and prod namespaces. **Always check you are in `-prod` before sending anything.**
