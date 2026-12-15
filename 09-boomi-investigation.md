# 09 — Boomi Investigation Guide

We have **Reader** access in Boomi AtomSphere: we can view Build (process canvases) and Process Reporting, but we **cannot deploy** to PROD. Deployments go through the client integration owner. Restarting the atom goes through the Lingaro lead → Boomi Support.

**Runtimes:** "Hydroscand DEU Cloud" = PROD. "Hydroscand DEU Test Cloud" = DEV/TEST.

---

## 1. When to use Boomi instead of the dashboard

- The dashboard is down (fallback).
- Something "should have arrived" but isn't on the dashboard at all.
- You need the raw HTTP response, the OData URL, or the document that failed.
- INT013 re-run (doc 05 §3).
- A "Process exceeded maximum execution time" error: open **Show Log → stack trace** to see what was actually slow (often the Astro SFTP write, not D365).

---

## 2. Finding a document

1. **Manage → Process Reporting**, pick the PROD runtime and the time window. Mind the time zone shown in Boomi.
2. Work runs under the **framework** processes, not under `MAIN INT0xx`:
   - `FWK: Common FIFO1 / FIFO3 pickup`, `FWK: Common FIFO-Peek-Lock pickup`, `FWK: Common Outbound`, `Shared Azure Call Handler`.
   - **INT0xx is only a tracked field on the document**, so filtering by `MAIN INT0xx` often shows nothing.
3. Open an execution → click a **connector tile** → the **document table** shows `integration`, `ddp_trackedfield1` (business ID), `ddp_trackedfield4` (country), `ddp_documentid`, the full connector **Url** and an **Error Message** column.
4. Match to the dashboard by **MessageId / Correlation Id**.
5. **View Document** on an HTTP Client step shows the raw request/response. Read it before blaming a map (e.g. D365 returning `{"value":[]}`).

---

## 3. Framework-caught failures are invisible in the usual places

The framework catches most errors and the **execution still ends green**. So:
- the **Errors** tab and the **CSV export** don't show them;
- the only trace is a non-zero `Errors:` count on a connector tile inside a green execution, and the **Error Message** column in its document table.

The same applies to INT013: the HTTP connector returns the D365 error as a document, the execution stays green, and the failure only shows on the dashboard.

Connector-level failures (e.g. "Astro NO Inbound SFTP Connection, Failed processing original documents") happen **before** per-document tracking, so they show in Boomi logs but **not** on the dashboard.

---

## 4. Re-running a document

- In a FWK pickup execution, **Re-run documents** reprocesses that document from the start of the pickup.
- Use it only with the client's OK. It's the documented method for INT013 (doc 05 §3) and for Service Bus 500 inbound failures.
- Never use Test Mode against PROD connectors.
- INT045 can also be reprocessed by the client with the **"Manually Trigger INT045"** process (WorkOrderNumber property).

---

## 5. Reading a process (Build)

- The framework lives in **"Framework (Do not Change)"**. Never edit it.
- **Scribe** (Boomi's AI documentation button) can generate a description of a process you don't know.
- The **Shared Azure Call Handler** checks `ddp_http_code` (`2*` = success) and retries 3 times, 10 s apart, through a Retry subprocess.
- On the exhausted-error path, the **FWK: Common Error Handler** returns the failed document to synchronous callers **by design**. The caller is expected to check `ddp_http_code` / `ddp_flowstatus` before parsing. Callers that don't (INT027's "Validate Dynamics Response" before the fix) crash with `'<' code 60` when D365 sends HTML.

---

## 6. Boomi gotchas (learned the hard way)

- **Property names are free text.** A leading space (`" ddp_x"`) silently breaks lookups. The tell is a double space in the value chip.
- **`Equal To` does not wildcard.** Use **`Matches Wildcards`** for `2*`.
- **Message shapes treat `{ }` as format syntax.** Put JSON payloads in a `{1}` static variable; the box contains only `{1}`.
- **Set Properties dialog:** the right panel only edits the selected property. It's easy to attach a value to the wrong one.
- **Choose Property dialog:** the name goes in **Property Name**, not Default Value.
- **Exception shapes** accept `{1}` variables. The Title becomes a grep-able prefix.
- **Test runs use the saved revision.** Save before testing.
- **`ddp_http_code` does not survive a queue hop** unless it's in the framework's "SET Execution data" list. Guards must sit in the same process where the code is set.
- Branching works: a branch lets you Lock & Edit real components without touching main. SUBs are packaged and deployed individually. Packaging uses the current working branch.

---

## 7. Sandbox for experiments

If you need to prototype a fix (only when agreed with the client):
1. Copy the component into your **Personal (for testing)** folder as `Test - <name>`.
2. **Delete every live connector** (Service Bus senders, SFTP, HTTP) in the copy. Replace them with Message shapes.
3. Name helper shapes `TEST HARNESS - … - DELETE BEFORE HANDOVER`.
4. Run on the **Test Cloud** runtime only.
5. Build a test matrix (e.g. 200 / 404 / 500 / 504 cases) and keep screenshots for the client.
