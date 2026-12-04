## Billing watchdog — 2026-12-04

**MTD net: $3077.33** (gross $5192.96) — yesterday: $1368.14 — GHEC seats: 428 — Copilot seats: 1113

```
ghec: $1650.87
copilot: $1423.77
code_quality: $2.58
codespaces: $0.11
actions: $0
sandbox: $0
```

### 💵 GitHub cost routing (MTD)

| Destination | MTD net |
|---|---|
| **Total GitHub enterprise** | **$3077.33** |
| → Our Azure sub (enterprise default) | $3077.33 |
| → Cost centers (prepaid credit pools) | $0.00 |

#### Credit-pool burn-down

| Cost center | Pool | Used (cum.) | % | Remaining | Expires in |
|---|---|---|---|---|---|
| PPCC2000 | $0 | $0.00 | 0% | $0 | — |
| PPCC2500 | $0 | $0.00 | 0% | $0 | — |
| PPCC3000 | $0 | $0.00 | 0% | $0 | — |
| PPCC7500 | $0 | $0.00 | 0% | $0 | — |

### ⚙️ Actions consumption by org (MTD)

| Org | Minutes | Gross |
|---|---|---|
| CL-Labs-04 | 3757 | $22.54 |
| Cloudlabs-Enterprises | 48 | $0.29 |
| Cloudlabs-GH-Copilot | 46 | $0.28 |
| ghas-bootcamp-20261202-2498099 | 4 | $0.02 |
| CL-odl-user-2459088 | 0 | $0 |

### 👤 Identity & licenses

SCIM-provisioned identities: **1575** — active licenses: **428** — inactive/suspended (est.): **1147**

### 🚨 Alerts
- Anomaly: copilot spent $636.81 yesterday vs $92.02/day 7-day average (>2x)
- Anomaly: ghec spent $730.26 yesterday vs $108.39/day 7-day average (>2x)
- GHEC license consumption grew by 213 since last run (215 -> 428) — a large lab may have onboarded (~$4473/mo run-rate)
- Copilot seats grew by 358 since last run (755 -> 1113) (~$6802/mo run-rate)
- Unknown org detected (matches no known pattern): CL-odl-user-2459088
- Unknown org detected (matches no known pattern): devops-org-20261125-2485852
- Unknown org detected (matches no known pattern): PPCC-Workshop

