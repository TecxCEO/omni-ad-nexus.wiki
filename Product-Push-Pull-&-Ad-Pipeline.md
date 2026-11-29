# Product Push-Pull & Autonomous Ad Pipeline

## 1. Product Ingestion & Lifecycle Classification

Users can **pull** existing catalogs from external stores or **push** new launches directly via API or CSV:

* **New Launch (`NEW_LAUNCH`):** Prioritizes awareness hooks, product-demo short videos, and launch-day SEO blog indexing.
* **Legacy / Existing Stock (`LEGACY_STOCK`):** Focuses on social proof, bundle offers, clearance urgency, and retargeting ads.
* **AI Impact Score (`0–100`):** Calculated automatically from profit margin, lifecycle weight, and price elasticity. Products scoring `>= 75` automatically trigger autonomous campaign generation.

## 2. Autonomous Creative & SEO Outputs

For every qualifying product, `apps/api/workers/ad_generator.py` produces:

| Asset Type | Specification | Destination |
| :--- | :--- | :--- |
| **Static Banners** | `1:1` (Feed), `9:16` (Stories/Reels), `16:9` (Display/YouTube) | S3 / MinIO + Ad Networks |
| **Audio Voiceover** | HD neural voice synthesis (`MP3`) from 25-second hook script | S3 / MinIO + Video Pipeline |
| **Short-Form Video** | `1080x1920` vertical ad assembled via FFmpeg with captions | TikTok, Reels, YouTube Shorts |
| **SEO Blog & Schema** | 800–1,200 word Markdown/HTML post + `Product` JSON-LD snippet | Platform Blog & Storefront Sync |

## 3. Worldwide Ad Syndication Loop

Connected ad accounts push creatives to **Meta, Google Ads, TikTok, YouTube, LinkedIn, and X**. Every 6 hours, a background scheduler evaluates CTR and conversion data, pausing low-performing variants and shifting budget to winning ads.
