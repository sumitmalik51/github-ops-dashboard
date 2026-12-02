## Billing watchdog — 2026-12-02

**MTD net: $637.81** (gross $1766.11) — yesterday: $502.26 — GHEC seats: 257 — Copilot seats: 467

```
ghec: $344.81
copilot: $292.35
code_quality: $0.65
actions: $0
sandbox: $0
```

### 💵 GitHub cost routing (MTD)

| Destination | MTD net |
|---|---|
| **Total GitHub enterprise** | **$637.81** |
| → Our Azure sub (enterprise default) | $637.81 |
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
| CL-Labs-04 | 2437 | $14.62 |
| Cloudlabs-GH-Copilot | 21 | $0.13 |
| Cloudlabs-Enterprises | 3 | $0.02 |
| CL-odl-user-2459088 | 0 | $0 |

### 👤 Identity & licenses

SCIM-provisioned identities: **1418** — active licenses: **257** — inactive/suspended (est.): **1161**

### 🚨 Alerts
- Anomaly: copilot spent $228.61 yesterday vs $0/day 7-day average (>2x)
- Anomaly: ghec spent $273 yesterday vs $0/day 7-day average (>2x)
- GHEC license consumption grew by 212 since last run (45 -> 257) — a large lab may have onboarded (~$4452/mo run-rate)
- Copilot seats grew by 426 since last run (41 -> 467) (~$8094/mo run-rate)
- Unknown org detected (matches no known pattern): CL-odl-user-2459088
- Unknown org detected (matches no known pattern): devops-org-20261125-2485852
- Unknown org detected (matches no known pattern): PPCC-Workshop

