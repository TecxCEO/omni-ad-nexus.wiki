Welcome to the omni-ad-nexus wiki!

# Welcome to the Omni-Ad Nexus Wiki

**Omni-Ad Nexus** is an autonomous, full-stack AI advertising and product-syndication SaaS platform. It allows merchants, brands, and agencies to create accounts, pull or push new and legacy products, automatically generate multi-format ad creatives (video, audio, banners, and SEO blogs), and launch campaigns across global ad networks.

---

## Core Platform Capabilities

| Module | What It Does |
| :--- | :--- |
| **Multi-Tenant Auth & Vault** | Self-service account creation, Role-Based Access Control (RBAC), 2FA, and an AES-256-GCM encrypted vault for social/search ad network tokens. |
| **Product Push & Pull Engine** | Ingests products via REST/GraphQL APIs, CSV feeds, or store connectors. Classifies items as **New Launch** or **Legacy Stock** and assigns an AI Impact Score (`0–100`). |
| **Autonomous Creative Studio** | Background Celery workers generate multi-ratio banners (`1:1`, `9:16`, `16:9`), AI voiceovers, short-form vertical video ads, and 1,200-word SEO blog posts with JSON-LD schema. |
| **Worldwide Ad Publisher** | Deploys and A/B-tests campaigns across Meta, Google Ads, TikTok, YouTube, LinkedIn, and X while auto-reallocating budgets to top performers. |
| **Hardware & Firmware Trust** | Validates SHA-256 checksums and SBOM vulnerability records for electronics and IoT products prior to global ad syndication. |
| **Monetization & Billing** | Built-in Stripe subscriptions, AI credit wallets, and usage-based billing for customer monetization. |

---

## Wiki Navigation

* **[[Architecture & Tech Stack]]** — Monorepo layout, database schema, and asynchronous worker data flows.
* **[[Autonomous AI Agent Guide]]** — How to instruct AI coders (Claude Code, Cursor, Copilot) using `AGENTS.md` and `TASKS.md`.
* **[[Product Push-Pull & Ad Pipeline]]** — Lifecycle scoring, creative generation specs, and ad-network adapters.
* **[[Security & Firmware Verification]]** — OWASP hardening, SSRF protection, AES-256 token encryption, and firmware validation.
* **[[Deployment & Billing]]** — Local Docker setup, environment variables, and Stripe credit metering.
