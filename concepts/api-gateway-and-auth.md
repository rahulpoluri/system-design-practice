# API gateway, reverse proxy, auth / JWT

## Reverse proxy (Nginx) = front door
- TLS termination, load balancing, caching/gzip, hides servers.
- Nginx can also rate limit (`limit_req`), route (`location`/`proxy_pass`), auth (`auth_request`).

## API gateway (Kong, Envoy, AWS API Gateway, Apigee) = proxy that knows YOUR API
- Kong = Nginx + Lua, plus shared counters across instances (3 Nginx = 3× the limit), keys/limits in a DB, plugins.
- Request order: **TLS → authN (401) → rate limit per customer (429) → route → add `X-Customer-Id` + trace id → app.** Auth before rate limit because the limit is per customer.
- Path routing enables the **strangler** pattern (`/accounts` → Python, `/events` → new Go service).
- Cost: extra hop 1–5 ms + SPOF → several instances behind an LB. No business logic in it.

## Auth server vs verifier
- **Auth server** issues tokens (Keycloak, Auth0, Cognito; `POST /oauth/token`).
- Gateway/app **verifies** per request:
  - JWT → verified locally with the JWKS public key (no call per request); check `exp`, `iss`, `aud`.
  - Opaque token / API key → introspection, cached in Redis.
- Gateway = **authentication**; the app ALWAYS does **authorization** (does customer 42 own account 123?).

## JWT
- **HS256** = HMAC with shared secret → anyone who can verify can also forge.
- **RS256/ES256** = private key signs, public key verifies → default for auth servers.
- Signed, NOT encrypted (base64 readable) → no secrets inside; still needs TLS.

## Interview lines
- "Gateway: TLS, auth, per-customer rate limit, routing, trace id — no business logic, run several."
- "Gateway authenticates, the service authorizes."
