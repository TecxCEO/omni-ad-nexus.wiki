# Security & Firmware Verification

Omni-Ad Nexus implements defense-in-depth across web endpoints, third-party API credentials, and hardware product listings.

## 1. Internet & Application Security (AppSec)

* **Authentication:** Argon2id password hashing, OAuth2 social login, TOTP 2FA, and short-lived JWTs paired with `HttpOnly` `SameSite=Strict` refresh cookies.
* **SSRF Prevention:** When pulling product metadata from external URLs, the ingestion service resolves DNS first and blocks loopback, link-local (`169.254.169.254`), and private RFC-1918 IP ranges.
* **Rate Limiting:** Redis-backed token buckets protect authentication (`60 req/min`) and AI generation (`30 req/min`) endpoints from abuse.

## 2. AES-256-GCM Credential Vault

External ad-network OAuth tokens are never stored in plaintext or written to logs. Tokens are encrypted at rest using **AES-256-GCM** with unique per-row initialization vectors (`iv`) and decrypted only inside isolated worker memory during API calls.

## 3. Hardware & Firmware Product Integrity

When merchants push electronics, routers, or IoT devices (`isHardwareProduct = true`):

1. **SHA-256 Checksum Verification:** Uploaded firmware binaries or technical packages are hashed and matched against the vendor's declared SHA-256 digest.
2. **SBOM Vulnerability Gate:** CycloneDX/SPDX Software Bill of Materials files are inspected before ad spend is unlocked.
3. **Immutable Audit Logs:** Every key rotation, login, and firmware check is recorded in `SecurityAuditLog`.
