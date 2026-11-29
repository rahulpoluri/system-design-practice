# Crypto families — which one?

Test question: **do I need the original back?**

| Need | Use | Examples |
|---|---|---|
| No — just compare | **Hash** (SHA-256) | integrity, dedupe |
| No — passwords | **Slow hash + salt** (bcrypt, Argon2) | never MD5 / plain SHA |
| No — prove the sender between 2 parties | **HMAC** = hash + shared secret | webhooks, JWT HS256 |
| Yes — I need it back | **Symmetric** (AES) | tokens in DB (key in KMS), TLS bulk data |
| Key pair, ONE owner | **Asymmetric** | **sign**: private signs / public verifies (certs, TLS handshake, RS256) · **encrypt**: public locks / private unlocks |

- **Base64 = encoding, not crypto.**
- HMAC ≠ encryption: nothing is decrypted; the receiver recomputes and compares.

## Interview lines
- "Passwords: bcrypt/Argon2. Webhooks: HMAC. Stored tokens: AES with the key in KMS. JWTs from an auth server: RS256."
