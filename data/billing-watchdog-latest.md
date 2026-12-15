## Billing watchdog — 2026-12-15

**MTD net: $27645.69** (gross $42943.21) — yesterday: $2631.41 — GHEC seats: 645 — Copilot seats: 2419

```
ghec: $14745.39
copilot: $12882
code_quality: $13.23
codespaces: $5.07
actions: $0
sandbox: $0
```

### 💵 GitHub cost routing (MTD)

| Destination | MTD net |
|---|---|
| **Total GitHub enterprise** | **$27888.27** |
| → Our Azure sub (enterprise default) | $27645.69 |
| → Cost centers (prepaid credit pools) | $242.58 |

#### Credit-pool burn-down

| Cost center | Pool | Used (cum.) | % | Remaining | Expires in |
|---|---|---|---|---|---|
| PPCC2000 | $0 | $0.00 | 0% | $0 | — |
| PPCC2500 | $0 | $0.00 | 0% | $0 | — |
| PPCC3000 | $0 | $0.00 | 0% | $0 | — |
| PPCC7500 | $0 | $0.00 | 0% | $0 | — |
| SEOUL | $0 | $242.58 | 0% | $0 | — |

### ⚙️ Actions consumption by org (MTD)

| Org | Minutes | Gross |
|---|---|---|
| CL-Labs-04 | 7711.1 | $46.45 |
| Cloudlabs-Enterprises | 442 | $2.65 |
| Cloudlabs-GH-Copilot | 207 | $1.24 |
| ghas-bootcamp-20261202-2498099 | 4 | $0.02 |
| CL-odl-user-2459088 | 0 | $0 |

### 👤 Identity & licenses

SCIM-provisioned identities: **1193** — active licenses: **645** — inactive/suspended (est.): **548**

### 🚨 Alerts
- Yesterday (2026-12-14) net spend $2631.41 exceeds DAILY_LIMIT $2500
- GHEC license consumption grew by 349 since last run (296 -> 645) — a large lab may have onboarded (~$7329/mo run-rate)
- Copilot seats grew by 363 since last run (2056 -> 2419) (~$6897/mo run-rate)
- Unknown org detected (matches no known pattern): CL-odl-user-2459088
- Unknown org detected (matches no known pattern): devops-org-20261125-2485852
- Unknown org detected (matches no known pattern): PPCC-Workshop

