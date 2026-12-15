# 08 — Azure Monitoring Runbook

Everything here is **read-only**, except Service Bus **Send** for resends (doc 05). All resources are in the resource group **`integration-prod-rg`**.

> **Rules:** never restart, edit, re-authorise, purge or delete anything. Never open a Key Vault secret value. Never click **"Allowlist IP"** on the SQL server (it changes the PROD firewall). Always confirm you are in `-prod`.

## 1. Cadence

| How often | Resource | Section |
|---|---|---|
| Daily | Service Bus `sb-hydroscand-core-prod` | §2 |
| Daily | API Management `int-apim-prod` + App Insights `int-apim-ains-prod` | §3 |
| Daily | Logic App `error-mail-sender-prod` | §6 |
| Daily | Function Apps | §5 |
| Daily | Azure Monitor alerts | §10 |
| Daily | Elastic Job Agent `byod-product-cacher-prod` | §11 |
| Weekly | Storage `prodmessagestore`, `prodaxsftp` | §4 |
| Weekly | API Connections `office365-1/-2`, `servicebus`, `servicebus-1` | §7 |
| Weekly | SQL `prod-integration-pool / -dbserver / -db`, `prod-dashboard-db` | §9 |
| Monthly | Key Vault `integration-boomi-prod` (expiry dates only) | §8 |

The daily Azure pass takes about 15 minutes after the dashboard check.

---

## 2. Service Bus: `sb-hydroscand-core-prod`

1. **Overview**: Requests / Messages / Server errors charts, last 24 h.
2. **Entities → Queues**: check `d365-businessevent`, `boomi-message-tracking`, the `d365.intNN` queues.
3. **Metrics**: *Server Errors* (should be 0), *Throttled Requests* (0), *Count of dead-lettered messages*, split by **EntityName**.
4. To see what's in a DLQ: queue → Service Bus Explorer → **Peek from dead-letter queue**. Peek only, never receive or delete.

| Signal | Good | Bad |
|---|---|---|
| Active count | 0 or low, drains | Climbs / stays high 30+ min (Boomi not consuming) |
| Dead-letter count | Same as yesterday | Higher than yesterday |
| Server Errors | 0 | Any → check the dashboard for SB 500 failures |
| Status | Active | Disabled / SendDisabled / ReceiveDisabled |

**Settings worth knowing:**
- `d365-businessevent`: max delivery **200**, TTL **14 days**, dead-letter on expiry **off**. An unprocessed message is **silently deleted after 14 days**.
- `boomi-message-tracking`: max delivery **10**, TTL unbounded. Its DLQ is cumulative since go-live (a baseline of ~277 in Oct 2026), so judge it by trend. A DLQ entry here means a missing dashboard row, not lost business data (inferred).

---

## 3. API Management + Application Insights

Every call to D365 goes through `int-apim-prod`. Logs are in **`int-apim-ains-prod` → Logs**. App Insights time is **UTC**.

```kusto
// Failed calls by status code, last 24h
requests
| where timestamp > ago(24h) and success == false
| summarize count() by resultCode, name
| order by resultCode asc, count_ desc
```

```kusto
// Throttling / server errors / timeouts per hour
requests
| where timestamp > ago(24h) and resultCode in ("429","500","502","503","504")
| summarize count() by resultCode, bin(timestamp, 1h)
| render timechart
```

```kusto
// Slowest D365 calls
dependencies
| where timestamp > ago(24h) and target contains "dynamics.com"
| summarize avg_ms = avg(duration), p95_ms = percentile(duration, 95), calls = count() by name
| order by p95_ms desc
| take 20
```

```kusto
// Find all calls for one business ID
union dependencies, traces, exceptions
| where timestamp > ago(1d)
| where data contains "PO1034238" or message contains "PO1034238"
| project timestamp, itemType, name, target, resultCode, message, data
| order by timestamp asc
```

Tips:
- Use `contains`, not `has`. `has` misses single-token entity names.
- App Insights logs the call and result code, usually **not the response body**. You won't get the field-level reason for an Akeneo 422 here.

| Signal | Good | Bad |
|---|---|---|
| Failures by code | 400 (SO99 empty polls, dozens/day), low 500s (INT025 qty-0, INT028 packing, picking list), a few 401/404 probes | Any **429**, any **502/503/504**, 500s at dozens per hour |
| Same API 401 every day | — | Likely an expiring credential → client |
| p95 duration | Under ~10 s; PickingList under ~1 s | Creeping to 20–30 s → expect 504s and INT020 `CTRL-CHAR 158` |

**Baseline (Oct 2026, 24 h):** 400 ≈ 48 (GetExecutionStatus), 500 ≈ 21, 401 ≈ 9, 404 ≈ 5. No 429/502/503/504. Slowest p95 ~9 s.

---

## 4. Storage

- **`prodmessagestore`**: large messages (>200 KB), container `inbound-largefiles`. Home of the blob 404 → `0xba` bug (doc 10).
- **`prodaxsftp`**: SFTP drop area for AX (inferred).

Check: Metrics → **Transactions**, split by **Response type**. Then filter `ClientOtherError` and split by **API name**.

| Signal | Good | Bad |
|---|---|---|
| Availability | ~100% (doesn't drop for 404s) | Below 100% |
| ClientOtherError by API | `CreateContainer` (409 "already exists", noise), property checks | **`GetBlob`** errors → large message not found → match to INT020/INT031 failures |
| Server*Error | None | Any |

Never open containers or download blobs. They contain business data.

---

## 5. Function Apps

| App | Purpose |
|---|---|
| `ImportLargeFiles-prod-func` | Downloads large blobs (source of blob 404s) |
| `fileimport-prod-func` | File uploads to D365 (SO99 / DMF) |
| `FetchServiceBus-prod-func` | Reads Service Bus (inferred) |
| `prod-function-apps` | Dashboard backend (inferred). When it fails, the dashboard is blank |
| `int-product-app-func-prod` | Product data / INT015 side (inferred) |

Check: Overview **Status = Running**, the Http Server Errors metric, and the App Insights **Failures** blade. Stopped or failing → client integration owner. Not ours to restart.

---

## 6. Logic App: `error-mail-sender-prod`

Sends the business validation emails (the "Shared Error Email Sender" step). **Runs history → Status = Failed**, last 24 h. If it fails, error emails stop silently. Also escalate on **zero runs** on a day when the dashboard shows INT026/INT027 validation errors.

## 7. API Connections

`office365-1`, `office365-2`, `servicebus`, `servicebus-1` must show **Connected**. If not, **don't** click Authorize (it would sign in with your account). Report it.

## 8. Key Vault: `integration-boomi-prod`

Monthly: Secrets and Certificates lists → **Expiration date** within 30 days → report the name and date. **Never** open a secret value. Listing may need extra rights. If it's blocked, raise the access gap.

## 9. SQL

| Resource | Good | Bad |
|---|---|---|
| Pool `prod-integration-pool` | Ready; DTU sawtooth ~20–25% every 5 min (the BYOD cacher) | Sustained 80–100% |
| Pool storage | Well under max (baseline 67 / 100 GB) | Above ~85% or a sharp jump |
| `prod-integration-db` | Online, ~35% storage | Not online, high DTU |
| `prod-dashboard-db` | Online, DTU ~0–1% | High DTU → dashboard slow/blank |

"Create index" recommendations are tips, not errors. **Don't apply them.** Query Editor access is blocked by the server firewall. That is expected, and you **must not** add your IP.

## 10. Azure Monitor alerts

Monitor → **Alerts** → resource group `integration-prod-rg` → last 24 h. Any fired alert you can't explain from the dashboard → investigate → report.

## 11. Elastic Job Agent: `byod-product-cacher-prod`

Job **`CacheBYOD`** should run **every 5 minutes**, ~11–15 s, Succeeded. Use **View all job executions** (the overview only shows the last 15). Failed runs or a 15+ minute gap → product cache goes stale → report.

---

## 12. Monthly reporting inputs

- Volume and success/failure per INT: Dashboard Summary → 30d (note that Failed is inflated by retries and known noise).
- Incidents opened/closed per month from the tracker, with response/resolution times.
- APIM performance trend: the §3 queries with `ago(30d)`.
- Platform health: function downtime, Logic App failures, Key Vault renewals.
