## Billing watchdog — 2026-12-03

**MTD net: $1626.55** (gross $3173.95) — yesterday: $901.9 — GHEC seats: 215 — Copilot seats: 755

```
ghec: $876.58
copilot: $748.35
code_quality: $1.61
actions: $0
sandbox: $0
```

### 💵 GitHub cost routing (MTD)

| Destination | MTD net |
|---|---|
| **Total GitHub enterprise** | **$1626.55** |
| → Our Azure sub (enterprise default) | $1626.55 |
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
| CL-Labs-04 | 3680 | $22.08 |
| Cloudlabs-Enterprises | 47 | $0.28 |
| Cloudlabs-GH-Copilot | 31 | $0.19 |
| ghas-bootcamp-20261202-2498099 | 4 | $0.02 |
| CL-odl-user-2459088 | 0 | $0 |

### 👤 Identity & licenses

SCIM-provisioned identities: **1506** — active licenses: **215** — inactive/suspended (est.): **1291**

### 🚨 Alerts
- Anomaly: copilot spent $415.55 yesterday vs $32.66/day 7-day average (>2x)
- Anomaly: ghec spent $485.71 yesterday vs $39/day 7-day average (>2x)
- Copilot seats grew by 288 since last run (467 -> 755) (~$5472/mo run-rate)
- Unknown org detected (matches no known pattern): CL-odl-user-2459088
- Unknown org detected (matches no known pattern): devops-org-20261125-2485852
- Unknown org detected (matches no known pattern): PPCC-Workshop

