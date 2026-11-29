# 04 — Account Verification (Qwist-style, open banking)

Worked reference design for the Qwist interviews. Read top to bottom; then practise it from a blank page.

| Phase | Adds | Status |
|---|---|---|
| [Phase 1](phase-1.md) | one-time account verification: widget + bank login + SCA + name match + receipt; optional readout (accounts/transactions); 1-hour data deletion; webhooks; bank connectivity | 📖 reference written 29 Nov — explain-back + timed run open |

**The one-liner:** a fintech asks "does this IBAN belong to Maria Müller?" — the user logs into their own bank inside our widget, we read the account-holder name over PSD2, fuzzy-match it, and return `VERY_HIGH / HIGH / MEDIUM / LOW` in seconds.

**What's real vs designed:** the public API (endpoints, callback params, token lifetimes, affinity levels, error groups, 3,381 banks / 33 countries, 1-hour data deletion) is from docs.qwist.com (checked 29 Nov 2026). Everything behind it (services, tables, queues, numbers) is **my design** — Qwist's real internals are unknown. Say it that way in the interview: "Here's how I'd build what your docs describe."

Related concepts: [webhooks](../concepts/webhooks.md) · [API gateway + auth](../concepts/api-gateway-and-auth.md) · [crypto families](../concepts/crypto-families.md) · [replication + PITR](../concepts/replication-and-pitr.md) · [delivery semantics](../concepts/delivery-semantics-and-back-pressure.md) · [CockroachDB](../concepts/cockroachdb.md)
