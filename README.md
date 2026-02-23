# authlyRS

A production-ready authentication microservice written in Rust, designed for high-performance and security.

## What is this?

authlyRS is a standalone authentication service that you can deploy alongside your microservices architecture. It handles all the complex authentication logic so your services don't have to.

**Key features:**

- **JWT-based authentication** — Issues RS256-signed access tokens (15 min TTL) and refresh tokens (7 days, single-use rotation)
- **Multi-factor authentication** — TOTP support with QR code generation for authenticator apps (e.g. Google Authenticator)
- **Secure password storage** — Argon2id hashing with per-password salts
- **Pluggable storage** — Use PostgreSQL or DynamoDB for production, or a simple JSON file for local development and testing (no Docker needed)
- **Rate limiting** — Built-in protection against brute-force attacks on sensitive endpoints
- **JWKS endpoint** — Other services can verify tokens locally without calling authlyRS on every request

**Perfect for:**

- Microservices architectures needing centralized auth
- Projects requiring MFA without the complexity
- Teams wanting a lightweight alternative to Auth0/Cognito
