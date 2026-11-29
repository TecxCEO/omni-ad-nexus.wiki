# Local Setup, Deployment & Billing

## 1. Quick Start (Local Development)

1. **Clone & Configure Environment:**
   ```bash
   git clone https://github.com<your-org>/omni-ad-nexus.git
   cd omni-ad-nexus
   cp .env.example .env
   ```
2. **Start Core Infrastructure (PostgreSQL + `pgvector`, Redis, MinIO):**
   ```bash
   docker-compose up -d
   ```
3. **Initialize Database & Run Services:**
   ```bash
   npx prisma db push --schema=packages/database/schema.prisma
   uvicorn apps.api.main:app --reload --port 8000
   celery -A apps.api.workers.ad_generator worker --loglevel=info
   npm run dev --prefix apps/web
   ```

## 2. Customer Monetization & Stripe Metering

Omni-Ad Nexus supports three built-in revenue streams out of the box:

* **SaaS Subscription Tiers:** `STARTER`, `PRO`, and `AGENCY` plans managed via Stripe Checkout and Customer Portal webhooks.
* **AI Generation Credit Packs:** Pre-paid credit top-ups deducted whenever users generate HD video ads, voiceovers, or bulk SEO articles.
* **Autonomous Ad-Spend Fee:** Optional percentage-of-spend metering reported automatically to Stripe Billing Meters.
