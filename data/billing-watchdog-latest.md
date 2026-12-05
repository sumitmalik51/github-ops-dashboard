## Billing watchdog — 2026-12-05

**MTD net: $4823.22** (gross $7107.73) — yesterday: $1747.04 — GHEC seats: 390 — Copilot seats: 1344

```
ghec: $2581.65
copilot: $2237.71
code_quality: $3.55
codespaces: $0.31
actions: $0
sandbox: $0
```

### 💵 GitHub cost routing (MTD)

| Destination | MTD net |
|---|---|
| **Total GitHub enterprise** | **$4823.22** |
| → Our Azure sub (enterprise default) | $4823.22 |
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
| CL-Labs-04 | 3912 | $23.47 |
| Cloudlabs-GH-Copilot | 61 | $0.37 |
| Cloudlabs-Enterprises | 49 | $0.29 |
| ghas-bootcamp-20261202-2498099 | 4 | $0.02 |
| CL-odl-user-2459088 | 0 | $0 |

### 👤 Identity & licenses

SCIM-provisioned identities: **1607** — active licenses: **390** — inactive/suspended (est.): **1217**

### 🚨 Alerts
- Anomaly: copilot spent $815.16 yesterday vs $183/day 7-day average (>2x)
- Anomaly: ghec spent $930.77 yesterday vs $212.71/day 7-day average (>2x)
- Copilot seats grew by 231 since last run (1113 -> 1344) (~$4389/mo run-rate)
- Unknown org detected (matches no known pattern): CL-odl-user-2459088
- Unknown org detected (matches no known pattern): devops-org-20261125-2485852
- Unknown org detected (matches no known pattern): PPCC-Workshop

