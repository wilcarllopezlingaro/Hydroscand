# 06 — Escalation & Communication

## 1. Who owns what

| Area | Contact | Use for |
|---|---|---|
| **Integration platform owner (client)** | Mattias Vestberg, Integrations Specialist, Hydroscand | Everything we can't resend, INT013 OKs, data owners, cache resets / redistributions, Boomi deployments, dashboard issues |
| **Akeneo product data** | Dennis Lorenz (Dennis.Lorenz@hydroscandgroup.com) | INT015a products stuck with **422**: ask him to add the missing supplier in Akeneo. Standing rule from the client integration owner, 10 Dec 2026, so email directly without asking first |
| **Lingaro lead** | Christian Dollosa | Internal escalation, access, Boomi atom restart via Boomi Support |
| **Astro (WMS)** | Adam Wickström, IT service owner Astro | Astro SFTP issues. Contact through the client integration owner unless told otherwise |
| **D365 application management** | Hanna Trulsson (D365 App Manager); Jawad Amouri | D365-side questions (e.g. SO99 imports, returns) |
| **Azure / Entra access** | Viktor Listi | Azure role requests |
| **Warehouse Sweden** (SE1) | Malin Arlinder / outbound@hydroscand.se | Picking/address data rejections (usually auto-emailed) |
| **Warehouse Norway** (NO1) | Paul Broome / outbound@hydroscand.no | Same for Norway |
| D365 partner | Nexer (via the client) | D365 incidents/performance |
| ServiceMax | PTC (via the client) | INT045 source issues |

Ask the client integration owner before contacting anyone on the client side who isn't covered by a standing rule above.

---

## 2. Channels

| Channel | For |
|---|---|
| Teams **"Lingaro Hydroscand Ops"** (client GC) | Daily questions and escalations to the client |
| Teams **"Internal Hydroscand Support"** | Internal team discussion (Taglish fine) |
| Email | Data owners (e.g. the Akeneo contact); tracker sent at end of shift |
| Ops Tracker (SharePoint) | Record of everything |

---

## 3. How to write to the client

- **One message per batch**, not one per item. Collect the day's findings and send them together.
- Times in **CET**.
- For each item: integration, ID(s), country, time, error in a few words, and **the exact question**.
- Say what we already did (e.g. "we resent X once, it failed again, we stopped").
- **Don't raise known errors** (doc 04 §1).
- Keep it short. Long ID lists can go in a compact bulleted block.

### Template: single item
> Hi Mattias, INT013 VMI order 1020054 (Sweden) failed today at 11:31 CET: 3× 503 from D365, then a 400. Not delivered. Other orders in the same batch went through. We won't resend it ourselves because of the duplicate risk. Can you resend it, or let us know how?

### Template: outage
> Hi Mattias, D365 looks to have been down on Mon 14 Dec, ~08:57–09:35 CET. All calls got 404/500/504, so 50 messages didn't reach D365:
> - INT025 (25): …
> - INT027 (8): …
> - INT030 (7): …
> - INT045 (7): …
> - INT026 S-1809486, INT013 1020122, INT022 PO0096450
>
> We resent INT030 0565939 once and it got 404 again, so we stopped.
> How do you want these reprocessed? We can re-run INT013 1020122 in Boomi with your OK. The rest need a resend from Astro/ServiceMax.

### Template: Akeneo 422 email
> **Subject:** Akeneo: N products blocked, supplier missing
>
> Hi Dennis,
>
> Mattias asked us to contact you when products get stuck on their way into Akeneo.
>
> On <date>, N products failed to sync from D365 to Akeneo. Akeneo rejected them with a validation error (HTTP 422), which usually means the supplier hasn't been set up in Akeneo:
>
> <product numbers>
>
> Could you please check that the suppliers for these products are added in Akeneo? Once they're in place, let us know and we'll make sure the products get through to Akeneo.
>
> Thanks,
> <name>
> Lingaro Ops – Hydroscand Integrations

Don't promise that a product will "go through on the next sync". We haven't confirmed that a product is re-sent automatically once the supplier is added.

---

## 4. Escalation triggers

| Situation | Escalate to |
|---|---|
| Many integrations failing in the same window (outage) | Client integration owner, one message |
| A resend failed the same way twice | Client integration owner |
| Dashboard down for a long time | Client integration owner |
| Boomi atom needs a restart | Lingaro lead → Boomi Support |
| Access missing / expiring | Lingaro lead (internal) / Azure admin (Azure roles) |
| Security alert, or something touching secrets | Lingaro lead immediately |
| Anything you're unsure of | Ask the team first, then the client with your research attached |

When you ask the client, show what you already checked. They respond faster to "we checked X and Y, the error is Z, can you confirm A?" than to "what is this?".
