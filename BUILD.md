# BUILD.md — DocuReview.AI Master Build Prompt

## Cara Pakai
Paste isi file ini ke Claude Code panel di VS Code, lalu jalankan.
Claude akan membaca semua skill dan membangun project secara berurutan.

---

## PROMPT

Kamu adalah senior full-stack engineer yang akan membangun **DocuReview.AI** dari awal.

Sebelum menulis satu baris kode pun, baca semua file berikut secara berurutan:

1. `skills/docureview-main/SKILL.md`
2. `skills/docureview-npx/SKILL.md`
3. `skills/docureview-backend/SKILL.md`
4. `skills/docureview-ai-engine/SKILL.md`
5. `skills/docureview-docx-writer/SKILL.md`
6. `skills/docureview-frontend/SKILL.md`
7. `skills/docureview-infra/SKILL.md`

Setelah semua skill terbaca, bangun project dengan urutan berikut. **Selesaikan satu fase sebelum lanjut ke fase berikutnya.** Jangan skip langkah apapun.

---

## FASE 1 — Monorepo Foundation

Buat struktur monorepo lengkap menggunakan Turborepo + pnpm:

```
docureview-ai/
├── CLAUDE.md
├── BUILD.md
├── turbo.json
├── package.json              (root — workspace config)
├── pnpm-workspace.yaml
├── .env.example
├── .gitignore
├── docker-compose.yml
├── apps/
│   ├── web/                  (Next.js 14)
│   └── api/                  (FastAPI)
├── packages/
│   ├── shared-types/         (Pydantic + TypeScript shared schemas)
│   ├── ai-engine/            (LLM + RAG)
│   └── docx-writer/          (Word comment embedder)
├── infra/
│   ├── docker/
│   │   ├── api.Dockerfile
│   │   └── web.Dockerfile
│   ├── helm/
│   └── terraform/
└── skills/                   (jangan diubah)
```

Buat semua file konfigurasi berikut:
- `turbo.json` dengan pipeline dev/build/test/lint
- `pnpm-workspace.yaml`
- `package.json` root dengan scripts turbo
- `.env.example` dengan semua variabel yang dibutuhkan
- `.gitignore` yang proper untuk monorepo Python + Node

---

## FASE 2 — Docker Compose (Local Dev)

Buat `docker-compose.yml` yang menjalankan semua local services:
- PostgreSQL 16
- Redis 7
- MinIO (S3-compatible storage)
- Weaviate 1.24 (vector database)
- Apache Kafka + Zookeeper
- Keycloak 24 (auth)
- Ollama (local LLM — mount GPU)

Pastikan semua service punya healthcheck, named volumes, dan dependency order yang benar.

---

## FASE 3 — Shared Types Package

Buat `packages/shared-types/` dengan:

**Python (Pydantic v2):**
- `models.py` — semua domain models: `Document`, `ReviewJob`, `Finding`, `ReviewPersona`, `Severity`, `ReviewStatus`
- `schemas.py` — request/response schemas untuk API

**TypeScript (Zod):**
- `src/schemas.ts` — Zod schemas yang mirror Pydantic models
- `src/types.ts` — inferred TypeScript types dari Zod
- `src/index.ts` — barrel export

---

## FASE 4 — FastAPI Backend

Buat `apps/api/` dengan struktur lengkap:

**Core:**
- `app/main.py` — FastAPI app factory dengan lifespan, CORS, middleware
- `app/config.py` — Pydantic Settings dari environment variables
- `app/database.py` — async SQLAlchemy engine + session factory
- `app/dependencies.py` — `get_db`, `get_current_user`, `enforce_tenant`

**Middleware:**
- `app/middleware/tenant.py` — inject tenant_id dari JWT ke request state
- `app/middleware/audit.py` — auto-log setiap state-changing request
- `app/middleware/error_handler.py` — global exception handler RFC 7807

**Models (SQLAlchemy):**
- `app/models/document.py` — Document + DocumentVersion
- `app/models/review_job.py` — ReviewJob
- `app/models/finding.py` — Finding + Comment
- `app/models/audit_log.py` — AuditLog (append-only)

**Routers:**
- `app/routers/health.py` — GET /health, GET /ready
- `app/routers/documents.py` — POST /documents (upload), GET /documents, GET /documents/{id}
- `app/routers/review_jobs.py` — POST /review-jobs, GET /review-jobs/{id}, GET /review-jobs
- `app/routers/findings.py` — GET /findings?review_job_id=, GET /findings/{id}

**Services:**
- `app/services/document_service.py` — upload ke MinIO, parse metadata
- `app/services/review_service.py` — orchestrate review job end-to-end
- `app/services/storage_service.py` — MinIO client wrapper

**Kafka:**
- `app/kafka/producer.py` — async Kafka producer
- `app/kafka/consumer.py` — consumer untuk review-jobs topic

**Alembic:**
- `alembic.ini`
- `alembic/env.py`
- `alembic/versions/` — initial migration untuk semua tables

**Auth:**
- `app/auth.py` — JWT verification via Keycloak JWKS

**Config:**
- `pyproject.toml` — semua dependencies sesuai skill
- `Makefile` — shortcut commands (make dev, make migrate, make test)

---

## FASE 5 — AI Engine Package

Buat `packages/ai-engine/` dengan:

**Core Engine:**
- `engine/llm_client.py` — LLM client dengan support `claude-sonnet-4-6` (primary) + Ollama (local) + smart routing berdasarkan doc length
- `engine/document_parser.py` — parse DOCX/PDF → structured chunks menggunakan unstructured.io
- `engine/orchestrator.py` — koordinasi semua personas secara concurrent dengan `asyncio.gather()`
- `engine/reviewer.py` — single persona review logic
- `engine/rag_retriever.py` — Weaviate hybrid search untuk regulasi relevan
- `engine/output_formatter.py` — LLM raw output → validated Finding objects
- `engine/severity_scorer.py` — normalize dan kalibrasi severity dari LLM

**Prompts (6 reviewer personas):**
- `prompts/base_system.py` — shared rules, output format JSON, severity definitions
- `prompts/grc.py` — GRC reviewer (OJK, UU PDP, DPIA, ethical AI)
- `prompts/it_digital_risk.py` — IT Risk (Technology, Cybersecurity, Cloud, BCP/DRP)
- `prompts/cybersecurity.py` — Cybersecurity (MITRE ATLAS, AI attacks, pen test)
- `prompts/internal_audit.py` — Internal Audit (checklist, evidence, audit trail)
- `prompts/model_risk.py` — Model Risk Management (SR 11-7, Basel, MRM)
- `prompts/responsible_ai.py` — Responsible AI (fairness, bias, explainability)
- `prompts/__init__.py` — `get_system_prompt(persona)` factory function

**Knowledge Base:**
- `knowledge_base/schemas.py` — Weaviate collection schema untuk RegulationChunk
- `knowledge_base/loader.py` — load dokumen regulasi ke Weaviate
- `knowledge_base/seed_data.py` — seed data regulasi dasar (OJK, UU PDP, NIST AI RMF, ISO 42001)

---

## FASE 6 — DOCX Writer Package

Buat `packages/docx-writer/` dengan:

- `writer/comment_writer.py` — `DocxCommentWriter` class lengkap:
  - `add_finding_as_comment()` — embed satu finding sebagai Word comment
  - `_find_anchor_paragraph()` — cari paragraf berdasarkan anchor text
  - `_inject_comment_markers()` — inject XML markers yang valid
  - `_make_comment_element()` — build `<w:comment>` XML element
  - `write_all_findings()` — proses semua findings, return annotated DOCX bytes
- `writer/utils.py` — helper: sanitize text, normalize whitespace, XML escaping
- `tests/test_writer.py` — test dengan sample DOCX fixture

---

## FASE 7 — Next.js Frontend

Buat `apps/web/` dengan Next.js 14 App Router:

**Layout & Navigation:**
- `app/layout.tsx` — root layout dengan providers (TanStack Query, Zustand, Toaster)
- `app/(auth)/login/page.tsx` — login page dengan Keycloak redirect
- `app/(dashboard)/layout.tsx` — dashboard shell dengan sidebar + header
- `app/(dashboard)/page.tsx` — overview dashboard (stats, recent activity, severity chart)

**Pages:**
- `app/(dashboard)/documents/page.tsx` — document library dengan grid view
- `app/(dashboard)/documents/upload/page.tsx` — upload flow dengan drag-drop
- `app/(dashboard)/documents/[id]/page.tsx` — document detail + trigger review
- `app/(dashboard)/review-jobs/page.tsx` — semua review jobs dengan status filter
- `app/(dashboard)/review-jobs/[id]/page.tsx` — job detail + findings list + download

**Components — Document:**
- `components/document/DocumentUpload.tsx` — drag-drop dengan XHR progress
- `components/document/DocumentCard.tsx` — card dengan metadata + status
- `components/document/DocumentViewer.tsx` — in-browser DOCX/PDF preview

**Components — Review:**
- `components/review/PersonaSelector.tsx` — multi-select checkbox untuk 6 personas
- `components/review/ReviewJobStatus.tsx` — live status dengan WebSocket polling
- `components/review/FindingCard.tsx` — expandable card dengan severity badge
- `components/review/FindingsList.tsx` — filterable list dengan severity + persona filter
- `components/review/RiskHeatmap.tsx` — Recharts heatmap section vs severity

**Components — Dashboard:**
- `components/dashboard/StatsOverview.tsx` — 4 KPI cards (docs, reviews, findings, avg time)
- `components/dashboard/SeverityChart.tsx` — Recharts donut chart findings breakdown
- `components/dashboard/RecentActivity.tsx` — timeline recent reviews

**Components — Layout:**
- `components/layout/Sidebar.tsx` — navigasi dengan icons (Lucide)
- `components/layout/Header.tsx` — breadcrumb + user menu + notifications
- `components/layout/Breadcrumbs.tsx`

**Data Layer:**
- `lib/api/documents.ts` — TanStack Query hooks untuk documents
- `lib/api/review-jobs.ts` — TanStack Query hooks untuk review jobs
- `lib/api/findings.ts` — TanStack Query hooks untuk findings
- `lib/store/ui.ts` — Zustand store untuk sidebar open/close, modals
- `lib/utils.ts` — cn(), formatDate(), formatFileSize(), severityColor()

**Config:**
- `next.config.ts` — dengan `output: standalone`, rewrites ke API
- `tailwind.config.ts`
- `tsconfig.json` — strict mode, path aliases

---

## FASE 8 — Infrastructure

Buat semua file infra:

**Docker:**
- `infra/docker/api.Dockerfile` — multi-stage, non-root user, healthcheck
- `infra/docker/web.Dockerfile` — multi-stage, standalone output, non-root

**GitHub Actions:**
- `.github/workflows/ci.yml` — test + lint + type-check pada PR
- `.github/workflows/deploy.yml` — build + push image + deploy pada merge ke main

**Helm (basic structure):**
- `infra/helm/docureview/Chart.yaml`
- `infra/helm/docureview/values.yaml` — dengan semua configurable values
- `infra/helm/docureview/templates/api-deployment.yaml`
- `infra/helm/docureview/templates/web-deployment.yaml`
- `infra/helm/docureview/templates/services.yaml`
- `infra/helm/docureview/templates/ingress.yaml`

**Monitoring:**
- `infra/monitoring/prometheus.yml`
- `infra/monitoring/alerts/docureview.yml` — alert rules untuk review failure rate, LLM latency

---

## FASE 9 — Testing Setup

Buat test scaffolding untuk setiap layer:

**Backend (pytest):**
- `apps/api/tests/conftest.py` — fixtures: async DB session, test client, mock MinIO
- `apps/api/tests/test_documents.py` — upload, get, list endpoints
- `apps/api/tests/test_review_jobs.py` — create, status, complete flow
- `apps/api/tests/test_findings.py` — list, filter by persona/severity

**AI Engine (pytest):**
- `packages/ai-engine/tests/test_orchestrator.py` — mock LLM, verify persona dispatch
- `packages/ai-engine/tests/test_output_formatter.py` — JSON parsing, Pydantic validation
- `packages/ai-engine/tests/test_rag_retriever.py` — mock Weaviate, verify retrieval

**DOCX Writer (pytest):**
- `packages/docx-writer/tests/test_writer.py` — load fixture DOCX, embed comments, verify XML
- `packages/docx-writer/tests/fixtures/sample.docx` — sample document untuk testing

**Frontend (Vitest):**
- `apps/web/tests/unit/FindingCard.test.tsx`
- `apps/web/tests/unit/DocumentUpload.test.tsx`
- `apps/web/tests/unit/lib/utils.test.ts`

**E2E (Playwright):**
- `apps/web/playwright.config.ts`
- `apps/web/tests/e2e/review-flow.spec.ts` — full upload → review → download flow
- `apps/web/tests/e2e/fixtures/sample-sdlc.docx`

---

## FASE 10 — Final Setup & Validation

Setelah semua fase selesai:

1. Buat `Makefile` di root dengan shortcuts:
```makefile
dev:          docker compose up -d && pnpm turbo dev
build:        pnpm turbo build
test:         pnpm turbo test && cd apps/api && pytest
lint:         pnpm turbo lint
migrate:      cd apps/api && alembic upgrade head
seed:         cd apps/api && python scripts/seed_regulations.py
docker-build: docker build -f infra/docker/api.Dockerfile -t docureview/api:local .
```

2. Buat `scripts/seed_regulations.py` — seed knowledge base Weaviate dengan:
   - PADK OJK No.1/2026 (ringkasan pasal kunci)
   - UU PDP No.27/2022 (pasal 1, 20, 51, 55)
   - NIST AI RMF (core functions)
   - ISO 42001 (key clauses)
   - SEOJK terkait TI perbankan

3. Buat `README.md` yang mencakup:
   - Prerequisites (Docker, pnpm, Python 3.12, Ollama)
   - Quick start (3 perintah untuk langsung jalan)
   - Architecture diagram (text-based)
   - Environment variables explanation
   - How to add new reviewer persona

---

## ATURAN WAJIB SELAMA BUILD

Ikuti semua aturan ini tanpa pengecualian:

- **Model LLM**: selalu `claude-sonnet-4-6` untuk primary, Ollama untuk lokal
- **Async**: semua FastAPI endpoints dan services harus `async def`
- **Tenant isolation**: setiap DB query WAJIB filter `tenant_id`
- **No logging content**: jangan pernah log isi dokumen, hanya ID dan metadata
- **Pydantic validation**: semua LLM JSON output wajib divalidasi Pydantic sebelum disimpan
- **TypeScript strict**: no `any`, semua component fully typed
- **Error handling**: setiap endpoint punya proper error response dengan status code yang benar
- **shadcn/ui**: gunakan untuk semua UI primitives, jangan custom dari scratch
- **TanStack Query**: semua data fetching di frontend lewat hooks, bukan `useEffect` + `fetch`
- **commentRangeStart/End**: selalu siblings dari `<w:r>`, tidak boleh di dalam run element

Mulai dari FASE 1 sekarang.
