## Billing watchdog — 2026-12-16

**MTD net: $31540.21** (gross $50362.04) — yesterday: $3828.87 — GHEC seats: 1028 — Copilot seats: 3030

```
ghec: $16786.45
copilot: $14731.13
code_quality: $14.19
codespaces: $8.44
actions: $0
sandbox: $0
```

### 💵 GitHub cost routing (MTD)

| Destination | MTD net |
|---|---|
| **Total GitHub enterprise** | **$31862.79** |
| → Our Azure sub (enterprise default) | $31540.21 |
| → Cost centers (prepaid credit pools) | $322.58 |

#### Credit-pool burn-down

| Cost center | Pool | Used (cum.) | % | Remaining | Expires in |
|---|---|---|---|---|---|
| PPCC2000 | $0 | $0.00 | 0% | $0 | — |
| PPCC2500 | $0 | $0.00 | 0% | $0 | — |
| PPCC3000 | $0 | $0.00 | 0% | $0 | — |
| PPCC7500 | $0 | $0.00 | 0% | $0 | — |
| SEOUL | $0 | $322.58 | 0% | $0 | — |

### ⚙️ Actions consumption by org (MTD)

| Org | Minutes | Gross |
|---|---|---|
| CL-Labs-04 | 9051.1 | $54.55 |
| Cloudlabs-Enterprises | 447 | $2.68 |
| Cloudlabs-GH-Copilot | 229 | $1.37 |
| ghas-bootcamp-20261202-2498099 | 4 | $0.02 |
| CL-odl-user-2459088 | 0 | $0 |

### 👤 Identity & licenses

SCIM-provisioned identities: **1604** — active licenses: **1028** — inactive/suspended (est.): **576**

### 🚨 Alerts
- Yesterday (2026-12-15) net spend $3828.87 exceeds DAILY_LIMIT $2500
- GHEC license consumption grew by 383 since last run (645 -> 1028) — a large lab may have onboarded (~$8043/mo run-rate)
- Copilot seats grew by 611 since last run (2419 -> 3030) (~$11609/mo run-rate)
- Unknown org detected (matches no known pattern): CL-odl-user-2459088
- Unknown org detected (matches no known pattern): devops-org-20261125-2485852
- Unknown org detected (matches no known pattern): PPCC-Workshop

