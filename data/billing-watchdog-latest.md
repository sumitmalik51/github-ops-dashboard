## Billing watchdog — 2026-12-18

**MTD net: $40008.64** (gross $66828.01) — yesterday: $4344.14 — GHEC seats: 936 — Copilot seats: 3422

```
ghec: $21260.13
copilot: $18698.45
codespaces: $33.93
code_quality: $16.13
actions: $0
sandbox: $0
```

### 💵 GitHub cost routing (MTD)

| Destination | MTD net |
|---|---|
| **Total GitHub enterprise** | **$40491.22** |
| → Our Azure sub (enterprise default) | $40008.64 |
| → Cost centers (prepaid credit pools) | $482.58 |

#### Credit-pool burn-down

| Cost center | Pool | Used (cum.) | % | Remaining | Expires in |
|---|---|---|---|---|---|
| PPCC2000 | $0 | $0.00 | 0% | $0 | — |
| PPCC2500 | $0 | $0.00 | 0% | $0 | — |
| PPCC3000 | $0 | $0.00 | 0% | $0 | — |
| PPCC7500 | $0 | $0.00 | 0% | $0 | — |
| SEOUL | $0 | $482.58 | 0% | $0 | — |

### ⚙️ Actions consumption by org (MTD)

| Org | Minutes | Gross |
|---|---|---|
| CL-Labs-04 | 9823.2 | $59.18 |
| Cloudlabs-Enterprises | 456 | $2.74 |
| Cloudlabs-GH-Copilot | 256 | $1.54 |
| ghas-bootcamp-20261202-2498099 | 4 | $0.02 |
| CL-odl-user-2459088 | 0 | $0 |

### 👤 Identity & licenses

SCIM-provisioned identities: **1599** — active licenses: **936** — inactive/suspended (est.): **663**

### 🚨 Alerts
- Yesterday (2026-12-17) net spend $4344.14 exceeds DAILY_LIMIT $2500
- Month-to-date net spend $40008.64 exceeds MTD_LIMIT $40000
- Copilot seats grew by 180 since last run (3242 -> 3422) (~$3420/mo run-rate)
- Unknown org detected (matches no known pattern): CL-odl-user-2459088
- Unknown org detected (matches no known pattern): devops-org-20261125-2485852
- Unknown org detected (matches no known pattern): PPCC-Workshop

