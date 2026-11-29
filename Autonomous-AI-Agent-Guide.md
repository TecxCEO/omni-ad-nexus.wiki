# Autonomous AI Agent Guide

This repository is engineered as an **Agent-First Codebase**. Instead of vague prompts, AI coding agents read structured Markdown contracts at the root and in `.ai/skills/` to build, test, and verify features autonomously.

## How the Agent Control Plane Works

1. **`AGENTS.md` (Master Entry Point):** Prohibits single-file HTML demos and enforces a strict *Implement → Test → Build → Commit* loop.
2. **`PRD.md` & `DESIGN.md`:** Define every functional requirement and UI/UX token (`#09090B` dark command-center theme, Indigo/Cyan accents) so generated screens stay visually consistent.
3. **`.ai/skills/*.md`:** Modular domain playbooks loaded by the agent depending on the task:
   * `frontend-design.md` — Next.js component architecture and data table standards.
   * `ai-media-pipeline.md` — Celery async media generation and SEO JSON-LD rules.
   * `social-ad-publisher.md` — Unified `BaseAdNetworkAdapter` pattern and ROAS optimization rules.
   * `defensive-security.md` — AppSec, SSRF defenses, and SHA-256 firmware checks.
4. **`TASKS.md` (Execution Checklist):** Ordered milestones from Phase 1 (Infrastructure) through Phase 7 (Playwright E2E tests).

## Recommended Master Prompt

When opening this repository in **Cursor**, **Claude Code**, or **GitHub Copilot Workspace**, run:

> *"Read `AGENTS.md`, `PRD.md`, `ARCHITECTURE.md`, `DESIGN.md`, and `SECURITY.md`. Start local services with `docker-compose up -d`, then execute `TASKS.md` sequentially from Phase 1 to Phase 7. Write unit and integration tests for every module, verify `npm run build` and `pytest` pass, and commit each completed phase."*
