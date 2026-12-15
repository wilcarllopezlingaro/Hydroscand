# 13 — Glossary

## Systems

| Term | Meaning |
|---|---|
| **D365 / D365 F&O** | Dynamics 365 Finance & Operations. The ERP: orders, products, customers, finance |
| **Astro** | Warehouse management system (WMS, Consafe Logistics). Separate Sweden and Norway sites. Talks SFTP/XML |
| **Akeneo** | Product information management (PIM). Enriches products for catalogues / e-commerce |
| **AX 2012 / 2009** | Legacy ERP for some markets. Being decommissioned |
| **FactoryTalk** | Mobile app for customer-created orders (VMI) → INT013 |
| **ServiceMax** | Field-service system for the service vans → INT045 |
| **SO99** | Forecasting tool that proposes purchase/transfer orders → INT041/042 |
| **Pipechain** | EDI partner for supplier PO confirmations |
| **Sana** | B2B e-commerce platform (consumes product data) |
| **Nexus Link** | The old integration platform Boomi replaced (still in some SharePoint names) |
| **Boomi** | The integration platform (low-code iPaaS) |

## Azure

| Term | Meaning |
|---|---|
| **Service Bus** | Message queues. Namespace `sb-hydroscand-core-prod` |
| **Queue / DLQ** | A queue holds messages waiting to be processed. The dead-letter queue (DLQ) holds ones that failed too often |
| **Max delivery count** | How many times a queue retries a message before dead-lettering it |
| **Service Bus Explorer** | Portal tool to peek at and send messages. We use **Send** for resends |
| **APIM** | Azure API Management (`int-apim-prod`), the gateway for all D365 calls |
| **App Insights** | Logs and metrics (`int-apim-ains-prod` for APIM). Queried with KQL. Time in UTC |
| **Blob storage** | File storage. Large messages (>200 KB) go to `prodmessagestore` |
| **Function App** | Small cloud code. Runs the dashboard backend and large-file handling |
| **Logic App** | Workflow. `error-mail-sender-prod` sends the validation emails |
| **Elastic Job Agent** | Scheduled SQL job (`CacheBYOD`, every 5 min) that caches product data |
| **BYOD** | D365 "Bring Your Own Database" export of tables |
| **DMF** | D365 Data Management Framework (bulk imports: INT013, INT041/042) |
| **Key Vault** | Secrets store. We only check expiry dates |

## Boomi and framework

| Term | Meaning |
|---|---|
| **Atom / runtime** | The engine that runs processes. PROD = "Hydroscand DEU Cloud" |
| **MAIN / SUB process** | Entry process of an integration / reusable sub-step |
| **FWK: Common Inbound / Outbound** | Shared framework halves: receive → queue → send |
| **FIFO pickup** | Framework process that picks one document at a time from a queue |
| **Shared Azure Call Handler** | Makes the HTTP call (to D365 etc.), retries 3× |
| **Shared Dynamics Event Listener** | Receives D365 business events. Holds the resend JSON |
| **Shared Error Email Sender** | Sends validation errors to the business |
| **Common Message (envelope)** | The framework's JSON wrapper around a message between inbound and outbound |
| **Envelope / De-envelope** | Wrap / unwrap that message (and park/fetch large ones in blob) |
| **DDP (`ddp_…`)** | Dynamic document property, e.g. `ddp_http_code`, `ddp_trackedfield1` |
| **Process Reporting** | Boomi's execution log |
| **Low-latency mode** | Fast mode that logs little, which is why the custom dashboard exists |
| **Re-run documents** | Boomi button to reprocess a document from an execution |
| **Scribe** | Boomi feature that auto-documents a process |

## Dashboard and ops

| Term | Meaning |
|---|---|
| **Integration Dashboard** | Custom app showing every message's flows and status (production data) |
| **Business ID** | The business key shown on the row (PO, TO, picking list, WO …) |
| **Flow** | One processing attempt chain under a business ID |
| **MessageId / ParentMessageId / RootMessageId** | Tracing IDs for one message and its chain |
| **CorrelationKey** | Business-level link. On flows to Astro, its presence on the final Success = **delivered** |
| **TrackedField1–4** | Searchable business values per integration (TF4 is usually the country) |
| **False success** | A green "Success" step that still carries an error line = not delivered |
| **Sticky FAILED** | A row keeping an old attempt's FAILED status after a later success |
| **Known noise / OK error** | An error confirmed by the client as no-action |
| **Business event** | Small JSON D365 publishes when something happens; the resend payload |
| **Resend** | Putting a business event back on `d365-businessevent` once |
| **VMI** | Vendor-managed inventory orders (INT013) |
| **Picking list** | Instruction for the warehouse to pick an order (INT026/030), registered back by INT027 |
| **Packing slip** | Goods-received document for a PO (INT022) |
| **Overdelivery** | Received quantity exceeds what the PO line allows (INT022 data rejection) |
| **Update conflict** | D365 rejected an update because the record was being edited at the same time |
| **SE1 / NO1, HSSE / HSNO** | Sweden / Norway warehouse sites |
| **CET / CEST** | Client time zone (UTC+1 winter / UTC+2 summer) |
| **Ops Tracker** | The incident log on SharePoint (`[HYD]-00XX` tickets) |
| **GC** | Group chat (Teams) |
| **Buddy-check** | A teammate verifies queue, ID and single send before a resend |
