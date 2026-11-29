# Architecture & Tech Stack

Omni-Ad Nexus uses a **modular monorepo architecture** designed for strict separation of concerns, horizontal worker scaling, and autonomous AI code generation.

## System Topology

```text
[Next.js 15 Web UI] ──(HTTPS / REST)──> [FastAPI Gateway]
                                              │
                    ┌─────────────────────────┼─────────────────────────┐
                    ▼                         ▼                         ▼
           [PostgreSQL + pgvector]     [Redis Broker]          [S3 / MinIO Storage]
           (Users, Products, Ads)      (Celery Queues)         (Videos, Audio, Banners)
                                              │
                                              ▼
                                  [AI & Media Celery Workers]
                                  (LLMs, TTS, FFmpeg, Ad APIs)
```

## Technology Stack

* **Frontend (`apps/web`):** Next.js 15 (App Router), TypeScript (Strict), Tailwind CSS, Shadcn/UI, and TanStack Query.
* **Backend API (`apps/api`):** Python 3.12, FastAPI, Pydantic v2, SQLAlchemy / Prisma Client.
* **Asynchronous Workers (`apps/api/workers`):** Celery + Redis for non-blocking video rendering, voiceover synthesis, bulk product syncing, and ad bid optimization.
* **Database (`packages/database`):** PostgreSQL 16 with `pgvector` for semantic product matching and trend clustering.
* **Object Storage:** MinIO (local development) and AWS S3 / Cloudflare R2 (production) for generated media and firmware manifests.
* **CI/CD & Security (`.github/workflows`):** Automated Gitleaks secret scanning, Semgrep SAST, and `pip-audit` / `npm audit` supply-chain checks.
