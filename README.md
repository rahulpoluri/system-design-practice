# System Design Practice

Interview-style high-level designs, practised one problem at a time.
Each design (split into phases) follows the same template ([TEMPLATE.md](TEMPLATE.md)) — which is also the order I present in an interview.
Method: design → explain back in my own words → timed re-run from a blank page (spaced: +1d, +3d, +7d).

| # | Design | Status | Last timed run |
|---|--------|--------|----------------|
| 01 | [URL shortener](01-url-shortener/README.md) | 🟡 all 3 phases designed (10 Nov) · timed run not done yet | — |
| 02 | [Jira-like multi-tenant B2B SaaS](02-jira-saas/README.md) | ✅ phase 1 done 16 Nov — API, data model, sizing, deep dives (version/CAS, tenant routing, cursor, backups/PITR), NFR walk-back · diagram redraw + explain-back open | — |
| 03 | Open-banking aggregator (Qwist-style) | 🟡 draft in `03-open-banking-aggregator/practice.txt` (requirements started 25 Nov) | — |
| 04 | [Account verification (Qwist-style)](04-account-verification/README.md) | 📖 full reference design written 29 Nov · explain-back + timed run open | — |
| 05 | Web crawler at scale | ⬜ | — |
| 06 | Notification / news feed | ⬜ | — |
| 07 | Rate limiter + distributed KV store | ⬜ | — |

Status: ✅ can explain + recreate in 45 min · 🟡 partial · 📖 reference written, not yet practised · ⬜ not started

## Reference notes
- Concept notes (replication, sharding, CockroachDB, isolation, caching, search, gateway, …) → [concepts/](concepts/README.md)
- AWS / Terraform / Kubernetes basics → moved to [cloud-practice](https://github.com/rahulpoluri/cloud-practice)
