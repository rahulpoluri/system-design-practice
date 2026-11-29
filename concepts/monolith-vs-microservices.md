# Monolith vs microservices

## Monolith
- ONE codebase / deployable (not one server — 10–20 copies behind an LB).
- Simple: function calls, real DB transactions. Costs: one deploy, scale everything together, one language.
- Trick: same image in separate pools per route. **Modular monolith** = clean internal boundaries.

## Microservices
- Each service owns its DB; independent deploy, scale, language.
- Costs: network failures, no cross-service transactions (saga), tracing needed; shared DB = "distributed monolith".
- Rule: **start monolith, split for a clear reason** (scale, team, language, reliability).

## Service discovery
- K8s Service DNS (`svc.cluster.local`) covers ~90%. Consul/Eureka. Service mesh (Istio/Linkerd) = retries, mTLS, metrics in sidecars.

## Carving out a service (e.g. a read-heavy endpoint into Go)
- First ask: **"Measured where the time goes — DB or app CPU?"** Go only helps if time is in the app (ORM hydration, JSON serialisation, sync workers + GIL, 100–300 MB per worker).
- **Strangler**: new service + gateway rule for one path.
- Safe rollout: contract tests (OpenAPI) → **shadow traffic** (customer gets the old answer, new one diffed async: decimals, timestamps, null vs missing, ordering, cursors) → **canary** 1 / 10 / 100 % → rollback = flip the gateway rule.
- New service reads a replica; the monolith keeps owning the schema.

## Interview lines
- "Start with a modular monolith; split behind the gateway with the strangler pattern once there's a measured reason."
- "Shadow, then canary, rollback by flipping the route."
