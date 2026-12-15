# 07 — Ops Tracker Guide

The Ops Tracker is an Excel workbook on SharePoint. Incidents go on the **Issue Tracker** sheet. It is the source of truth for open tickets.

## 1. Columns

| # | Column | How to fill it |
|---|---|---|
| A | **Ticket ID** | `[HYD]-00XX`, the next number after the last row |
| B | **Process IDs** | The business IDs, separated by `; `. For a multi-integration incident, prefix each group: `INT025: …` then `INT027: …` |
| C | **Ticket Type** | `Incident` or `Non-Incident` (known noise / informational / no impact) |
| D | **Status** | `Open` / `Closed` |
| E | **Priority** | `Low` / `Medium` / `High`. Outage with many records = High. Single stuck record = Low/Medium |
| F | **Description** | Integration, direction, what failed, error, time (UTC), whether it was delivered, and any link to a previous ticket ("Same cause as [HYD]-0081") |
| G | **Reported By** | Who found it |
| H | **Date / Time Reported (UTC)** | `M/D/YYYY HH:MM` in **UTC** (dashboard time minus 8 h) |
| I | **Date / Time Resolved (UTC)** | Same format, when closed |
| J | **Time to Resolve (hours)** | (Resolved − Reported) in hours, 2 decimals |
| K | **Owner** | Who must act next (team member / client owner / data owner) |
| L | **Latest Update / Next Steps** | Starts with the date: `[12/15] Emailed … Waiting for …` |
| M | **Blockers** | What it's waiting on, e.g. "Mattias decision on reprocessing." |
| N | **Historical Updates** | Older dated notes moved down from column L |

---

## 2. Rules

- **All times in UTC.**
- **Format ID and date cells as Text before pasting.** Otherwise Excel:
  - drops leading zeros (`0558086` → `558086`, `001624836` → `1624836`)
  - turns long numbers into `4.92E+18`
  - turns dates into `##########` or swaps day and month (we've seen `12/11` become `2/9`)
- When you update a ticket, put the newest note at the top of column L, prefixed with `[MM/DD]`. Move older notes to Historical Updates.
- **One ticket per incident.** An outage across 5 integrations is one ticket with all IDs. A recurrence of a closed issue on a new day is a new ticket that references the old one.
- If a new record has the **same error type** as an open ticket (e.g. another INT022 update conflict), you can add it to that ticket with a dated note instead of opening a new one.
- Mark known noise and informational items as **Non-Incident**.
- Send the tracker at the end of the shift.

---

## 3. Example rows

**Open, waiting on a data owner:**
```
[HYD]-0093 | 76652120; 76652616; …; 84002810 | Incident | Open | Low |
INT015a D365→Akeneo: 17 products rejected by Akeneo with HTTP 422 on 12/14 (11:41–11:51 UTC). Final Success step carries the error = not in Akeneo. Same cause as [HYD]-0081 (supplier missing in Akeneo). |
<reporter> | 12/14/2026 11:41 | | | Dennis Lorenz |
[12/15] Emailed the Akeneo contact (per the client integration owner) to add the missing suppliers. Waiting for reply, then recheck INT015a. |
Supplier setup in Akeneo. |
```

**Closed after a resend:**
```
[HYD]-0087 | TO5382886 | Incident | Closed | Medium |
INT031 transfer order TO5382886 (Sweden) failed to reach Astro: Astro SFTP "Read timed out" on all 10 attempts (12/09 09:19–09:29 UTC). Retries exhausted, not delivered. |
<reporter> | 12/9/2026 09:19 | 12/9/2026 15:58 | 6.65 | <resender> |
[12/09] RESOLVED. Resent via d365-businessevent; new flow 2615499239530416995 delivered to Astro with CorrelationKey 4454964 at 15:58 UTC. |
```

**Outage (multi-integration):**
```
[HYD]-0094 | INT025: …\nINT027: …\nINT030: …\nINT045: …\nINT026: S-1809486\nINT013: 1020122\nINT022: PO0096450 | Incident | Open | High |
D365 unavailable on 12/14 07:57–08:35 UTC. All calls to D365 returned 404/500/504 or an HTML error page. 50 messages not delivered: INT025 (25), INT027 (8), INT030 (7), INT045 (7), INT026 (1), INT013 (1), INT022 (1). |
… | Mattias |
[12/15] INT030 0565939 resent once via Service Bus; failed again with D365 404, stopped. Full list sent to the client asking how to reprocess. |
Client decision on reprocessing. |
```

---

## 4. Closing checklist

- [ ] Evidence in the last note (new flow ID, CorrelationKey, or "self-healed: later Success at HH:MM UTC").
- [ ] Status `Closed`.
- [ ] Resolved time in UTC, as text.
- [ ] Time to Resolve in hours.
- [ ] Blockers cleared.

---

## 5. Generating paste-ready rows with Python (optional)

When the SharePoint copy is downloaded as `.xlsx`, you can update it with `openpyxl` and paste the changed rows back:

```python
import openpyxl, copy
wb = openpyxl.load_workbook("Ops Tracker.xlsx"); ws = wb["Issue Tracker"]
last = ws.max_row + 1
for c in range(1, 16):                       # copy the previous row's formatting
    ws.cell(last, c)._style = copy.copy(ws.cell(last - 1, c)._style)
vals = ["[HYD]-0096", "PO1234567", "Incident", "Open", "Low", "…", "…", "12/15/2026 08:00"]
for c, v in enumerate(vals, 1):
    ws.cell(last, c).value = v
for c in (2, 8, 9):                          # IDs and dates as Text
    ws.cell(last, c).number_format = "@"
wb.save("Ops Tracker - updated.xlsx")
```

Keep the downloaded tracker out of git. It contains client data.
