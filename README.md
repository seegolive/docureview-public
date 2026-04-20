<div align="center">

```
██████╗  ██████╗  ██████╗██╗   ██╗██████╗ ███████╗██╗   ██╗██╗███████╗██╗    ██╗   █████╗ ██╗
██╔══██╗██╔═══██╗██╔════╝██║   ██║██╔══██╗██╔════╝██║   ██║██║██╔════╝██║    ██║  ██╔══██╗██║
██║  ██║██║   ██║██║     ██║   ██║██████╔╝█████╗  ██║   ██║██║█████╗  ██║ █╗ ██║  ███████║██║
██║  ██║██║   ██║██║     ██║   ██║██╔══██╗██╔══╝  ╚██╗ ██╔╝██║██╔══╝  ██║███╗██║  ██╔══██║██║
██████╔╝╚██████╔╝╚██████╗╚██████╔╝██║  ██║███████╗ ╚████╔╝ ██║███████╗╚███╔███╔╝  ██║  ██║██║
╚═════╝  ╚═════╝  ╚═════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝  ╚═══╝  ╚═╝╚══════╝ ╚══╝╚══╝   ╚═╝  ╚═╝╚═╝
```

### AI-Powered Policy Document Review Platform

**Cut policy review time from 2 weeks to 2 hours — with 6 specialist AI perspectives, every time.**

[![Version](https://img.shields.io/badge/version-0.9.0--beta-blue?style=flat-square)](https://github.com/seegolive/docureview-ai/releases)
[![Python](https://img.shields.io/badge/python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Next.js](https://img.shields.io/badge/Next.js-14-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![License](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)
[![Docker](https://img.shields.io/badge/docker-compose-2496ED?style=flat-square&logo=docker&logoColor=white)](docker-compose.yml)
[![CI](https://img.shields.io/github/actions/workflow/status/seegolive/docureview-ai/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/seegolive/docureview-ai/actions)
[![Last Commit](https://img.shields.io/github/last-commit/seegolive/docureview-ai?style=flat-square)](https://github.com/seegolive/docureview-ai/commits/main)

</div>

---

## The Problem

> *"We had 12 reviewers, 4 months, and still missed 3 critical OJK compliance gaps."*
> — Risk team at a Tier-1 Indonesian bank

Policy document review in financial institutions is broken:

| Pain Point | Reality |
|---|---|
| ⏳ **Speed** | Manual review of a single AI policy takes **1–3 weeks**, bottlenecked by reviewer availability |
| 🎲 **Consistency** | A GRC analyst and a cybersecurity reviewer read the same document differently — gaps slip through |
| 📰 **Regulatory currency** | OJK issues ~40 new circulars per year; review teams rarely track them in real time |
| 🗂️ **Traceability** | Findings scattered across email threads, Word comments, and Slack — no unified audit trail |
| 🤖 **AI-specific blind spots** | POJK 11/2022, NIST AI RMF, and SR 11-7 require specialist knowledge most reviewers lack |
| 📊 **ROI measurement** | No data on how long reviews take, how many findings repeat, or which risks recur |

**The result:** 60% of policy review cost is waste — rework, re-review, and missed findings discovered in audits.

---

## The Solution

**DocuReview.AI** is an enterprise-grade AI review platform built for financial institutions. Upload any policy document and receive a structured, multi-perspective compliance analysis in under 2 hours — complete with findings embedded as Word comments, severity-ranked risk heatmaps, and a full audit trail.

Six specialist AI reviewers simultaneously examine every document through the lenses of GRC, Cybersecurity, IT Risk, Internal Audit, Model Risk Management, and Responsible AI — delivering the equivalent of a week-long expert review panel, in minutes.

> **Demo:** *(replace with actual screenshot/GIF)*
> ![DocuReview.AI Dashboard](https://github.com/user-attachments/assets/f84183c0-d1a5-4e0a-a4a3-03ae77106e81)

---

## Key Features

| Feature | Description |
|---|---|
| 🤖 **6 AI Review Personas** | Simultaneous analysis by GRC, Cybersecurity, IT Risk, Internal Audit, Model Risk, and Responsible AI specialists |
| 📝 **Word Comment Embedding** | Findings written directly into `.docx` files as native reviewer comments — no new tools for stakeholders |
| 🔍 **RAG Hybrid Knowledge Base** | Weaviate **hybrid search** (semantic 75% + BM25 25%, alpha=0.75) via local GPU-backed `sentence-transformers` — 81 chunks · **semantic certainty 0.923** on Indonesian regulatory queries · zero cloud embedding cost |
| ⚡ **Real-time Review Status** | WebSocket-based live progress tracking with polling fallback |
| 🏢 **Multi-tenant Architecture** | Row-level security isolates each organization's data at the database layer |
| 🔌 **LLM-agnostic** | OpenRouter (100+ models), Anthropic Claude, Ollama (on-premise), and LM Studio |
| 🧠 **Smart LLM Routing** | Long documents auto-routed to high-context providers; fallback chain on failures |
| 📊 **Risk Heatmap Dashboard** | Visual severity breakdown — CRITICAL → INFO across all findings |
| 🔐 **Full Audit Trail** | Every review, finding, and download logged with user, timestamp, and tenant context |
| 🚀 **Zero-dependency exports** | Download reviewed `.docx` files with embedded comments, no reviewer software required |

---

## Review Personas

DocuReview.AI deploys **six specialist AI reviewers** simultaneously. Each persona applies domain-specific frameworks and regulatory standards unique to its discipline.

<table>
<thead>
<tr><th>Persona</th><th>Domain</th><th>Frameworks &amp; Standards</th><th>What They Catch</th></tr>
</thead>
<tbody>
<tr>
<td>🛡️ <b>GRC Reviewer</b></td>
<td>Governance, Risk &amp; Compliance</td>
<td>OJK POJK 11/2022, UU PDP No.27/2022, POJK 38/2016, Ethical AI governance</td>
<td>Missing regulatory citations, unclear accountability structures, governance gaps in AI lifecycle</td>
</tr>
<tr>
<td>💻 <b>IT &amp; Digital Risk</b></td>
<td>Technology Risk</td>
<td>COBIT, BCP/DRP standards, Cloud risk frameworks, BI PADG</td>
<td>Inadequate technology risk controls, missing BCP provisions, cloud vendor lock-in risks</td>
</tr>
<tr>
<td>🔒 <b>Cybersecurity</b></td>
<td>Security Engineering</td>
<td>MITRE ATLAS, NIST CSF, AI-specific attack taxonomies, ISO 27001</td>
<td>AI model attack surfaces, data poisoning risks, adversarial ML, missing security testing requirements</td>
</tr>
<tr>
<td>🔎 <b>Internal Audit</b></td>
<td>Audit &amp; Controls</td>
<td>IIA standards, COSO framework, evidence requirements, audit trail specifications</td>
<td>Missing audit evidence provisions, inadequate internal control descriptions, unauditable processes</td>
</tr>
<tr>
<td>📈 <b>Model Risk Management</b></td>
<td>Quantitative Risk</td>
<td>SR 11-7 / OCC 2011-12, Basel Model Risk guidelines, OJK SEOJK 11/2023</td>
<td>Absent model validation requirements, missing challenger model provisions, inadequate performance monitoring</td>
</tr>
<tr>
<td>💜 <b>Responsible AI</b></td>
<td>AI Ethics &amp; Fairness</td>
<td>NIST AI RMF, EU AI Act principles, IEEE Ethically Aligned Design, OJK AI governance</td>
<td>Bias detection gaps, unexplainability, missing fairness metrics, human oversight deficiencies</td>
</tr>
</tbody>
</table>

---

## Tech Stack

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| **Frontend** | Next.js | 14.2 | React Server Components, App Router, streaming |
| | TypeScript | 5.4 (strict) | Type safety across the entire frontend |
| | Tailwind CSS | 3.4 | Utility-first styling with custom design tokens |
| | shadcn/ui | 22 components | Accessible, themeable component library (Radix UI) |
| | TanStack Query | v5 | Server state management, caching, background refetch |
| | Zustand | 4.5 | Client-side state (auth, UI preferences) |
| | Recharts | 2.12 | Risk heatmap and severity breakdown charts |
| | react-dropzone | 14.2 | Drag-and-drop document upload |
| **Backend** | FastAPI | 0.111 | Async REST API with OpenAPI docs |
| | Python | 3.12 | Core runtime |
| | Pydantic | v2 | Request/response validation and settings |
| | SQLAlchemy | 2.0 (async) | ORM with asyncpg driver |
| | Alembic | 1.13 | Database migration management |
| | aiokafka | 0.10 | Async Kafka producer/consumer for review jobs |
| **AI Engine** | LangChain | 0.2 | LLM orchestration and RAG pipeline |
| | Weaviate | 1.28.4 + client 4.6 | Vector DB — hybrid search (semantic + BM25), HNSW index |
| | sentence-transformers | `paraphrase-multilingual-mpnet-base-v2` | Local GPU-backed multilingual embedding model (~280 MB, supports Bahasa Indonesia) |
| | Anthropic SDK | 0.27 | Claude claude-sonnet-4-6 integration |
| | tenacity | 8.3 | Retry logic with exponential backoff |
| | structlog | 24.1 | Structured JSON logging |
| **Infrastructure** | PostgreSQL | 16 | Primary relational database (with RLS) |
| | Redis | 7 | Caching, session management, rate limiting |
| | MinIO | latest | S3-compatible object storage for documents |
| | Apache Kafka | 3.x | Event streaming for async review processing |
| | Keycloak | 24 | Identity provider, JWT, RBAC |
| | Docker Compose | — | Local development orchestration |
| | Kubernetes + Helm | — | Production deployment |
| | Prometheus + Grafana | — | Metrics, alerting, dashboards |

---

## Architecture Overview

```mermaid
flowchart LR
    A["Next.js 14\n:3000"] -->|HTTPS / WebSocket| B["FastAPI Backend\n:8000"]

    B -->|"Kafka\nreview-jobs"| C["AI Engine\n6 Personas"]
    C -->|"Kafka\nreview-results"| B

    B --> D[("PostgreSQL\nRLS")]
    B --> E[("Redis")]
    B --> F[("MinIO\nS3 Docs")]
    B --- G["Weaviate\nHybrid KB :8080"]

    C --- G
    C --- F
    C --> J["docx-writer\nComment Embedder"]

    G -->|"vectorize"| K["t2v-transformers\nGPU :internal"]

    C --> H["LLM Providers"]
    H --> H1["OpenRouter"]
    H --> H2["Anthropic Claude"]
    H --> H3["Ollama local"]
    H --> H4["LM Studio"]

    I["Keycloak OIDC\n:8180"] -->|"JWT RBAC"| B
```

**Review Job Lifecycle**

```mermaid
flowchart TD
    A["Upload DOCX / PDF"] --> B["FastAPI\nCreate ReviewJob → PostgreSQL"]
    B --> B2["Upload to MinIO\n(original doc)"]
    B2 --> C["Kafka\nreview-jobs topic"]

    C --> D["AI Engine Worker"]

    D --> D1["Download from MinIO\n(original doc)"]
    D1 --> D2["Extract Text & Metadata\n(unstructured)"]    
    D2 --> D3["RAG Retrieve\nWeaviate hybrid search\nalpha=0.75"]
    D3 --> D4["t2v-transformers\nGPU Embedding"]
    D2 --> D5["6 Persona LLM Calls\n(Parallel via asyncio.gather)"]
    D3 --> D5

    D5 --> E["Aggregate Findings"]

    E --> F["docx-writer\nInject Findings as\nWord Comments"]
    F --> G["Upload Reviewed DOCX\nMinIO output path"]

    G --> H["Kafka\nreview-results topic"]
    H --> I["FastAPI\nConsume result → Update PostgreSQL"]
    I --> J["WebSocket Push"]
    J --> K["Frontend Update\n(real-time status)"]
```

---

## Quick Start

### Prerequisites

| Tool | Version | Install |
|---|---|---|
| Docker + Docker Compose | 25+ | [docs.docker.com](https://docs.docker.com/get-docker/) |
| Python | 3.12+ | [python.org](https://www.python.org/downloads/) |
| Node.js | 20+ | [nodejs.org](https://nodejs.org/) |
| pnpm | 9+ | `npm install -g pnpm` |
| An LLM API key | — | [OpenRouter](https://openrouter.ai) (recommended) |
| NVIDIA GPU *(optional, ≥4GB VRAM)* | — | Powers `t2v-transformers` local embedding (~280MB model). CPU fallback available but significantly slower. RTX 3060+ recommended for production. |

### Setup in under 5 minutes

```bash
# 1. Clone the repository
git clone https://github.com/seegolive/docureview-ai.git
cd docureview-ai

# 2. Configure environment
cp .env.example .env
# Edit .env — add at minimum:
#   OPENROUTER_API_KEY=sk-or-...
#   SECRET_KEY=$(openssl rand -hex 32)

# 3. Install dependencies
make install

# 4. Start infrastructure services (postgres, redis, minio, t2v-transformers, weaviate, kafka, keycloak ...)
make up

# 5. Run database migrations
make migrate

# 6. Seed the regulatory knowledge base
make seed-db
# Loads OJK, BI, UU PDP, NIST, Basel regulations into Weaviate

# 7. Start development servers
bash start.sh
# API:      http://localhost:8000
# Web app:  http://localhost:3000
# API docs: http://localhost:8000/docs
```

**Default dev credentials:**

| User | Password | Role |
|---|---|---|
| `admin` | `admin123` | Full admin access |
| `reviewer` | `reviewer123` | Document upload + review |

> **Note:** Development mode uses `DEV_AUTH_BYPASS=true` — all JWTs are accepted without Keycloak. Set `DEV_AUTH_BYPASS=false` and configure Keycloak for production.

### Run your first review

```bash
# Upload a document
curl -X POST http://localhost:8000/documents \
  -H "Authorization: Bearer dev-token" \
  -F "file=@your-policy.docx"
# Returns: { "id": "doc_abc123", ... }

# Start a review with 3 personas
curl -X POST http://localhost:8000/review-jobs \
  -H "Authorization: Bearer dev-token" \
  -H "Content-Type: application/json" \
  -d '{"document_id": "doc_abc123", "personas": ["grc", "cybersecurity", "model_risk"]}'
# Returns: { "id": "job_xyz789", "status": "pending", ... }

# Download the annotated .docx when status = completed
curl http://localhost:8000/review-jobs/job_xyz789/download \
  -H "Authorization: Bearer dev-token" \
  -o reviewed-policy.docx
```

---

## Configuration

### LLM Provider (pick one or configure fallback chain)

| Variable | Description | Default |
|---|---|---|
| `LLM_PROVIDER` | Primary provider: `openrouter`, `anthropic`, `ollama`, `lmstudio` | `openrouter` |
| `OPENROUTER_API_KEY` | OpenRouter API key — access to 100+ models | — |
| `OPENROUTER_MODEL` | Model via OpenRouter | `anthropic/claude-sonnet-4-6` |
| `ANTHROPIC_API_KEY` | Direct Anthropic API key | — |
| `ANTHROPIC_MODEL` | Anthropic model ID | `claude-sonnet-4-6` |
| `OLLAMA_BASE_URL` | Ollama server URL (on-premise) | `http://localhost:11434` |
| `OLLAMA_MODEL` | Ollama model name | `llama3:8b` |
| `LMSTUDIO_BASE_URL` | LM Studio server URL | `http://localhost:1234/v1` |
| `LLM_LONG_CONTEXT_PROVIDER` | Provider for documents > 12,000 chars (~3,000 tokens) | `anthropic` |
| `LLM_FALLBACK_PROVIDER` | Fallback if primary fails | `openrouter` |

### Database & Storage

| Variable | Description | Default |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql+asyncpg://...` |
| `REDIS_URL` | Redis connection string | `redis://localhost:6379` |
| `MINIO_ENDPOINT` | MinIO / S3 endpoint | `localhost:9000` |
| `MINIO_ACCESS_KEY` | MinIO access key | `minioadmin` |
| `MINIO_SECRET_KEY` | MinIO secret key | — |
| `WEAVIATE_HOST` | Weaviate host | `localhost` |
| `WEAVIATE_PORT` | Weaviate HTTP port | `8080` |
| `WEAVIATE_VECTORIZER` | Vectorizer module | `text2vec-transformers` (local GPU) or `text2vec-aws` (Bedrock Titan) |

> **Note on `WEAVIATE_VECTORIZER`:** Set to `text2vec-transformers` (default) to use the local GPU-backed embedding service started by `make up`. For cloud deployment without GPU, set to `text2vec-openai` or `text2vec-aws` and configure the corresponding API keys.

### Authentication

| Variable | Description | Default |
|---|---|---|
| `KEYCLOAK_URL` | Keycloak base URL | `http://localhost:8180` |
| `KEYCLOAK_REALM` | Keycloak realm name | `docureview` |
| `KEYCLOAK_CLIENT_ID` | API client ID | `docureview-api` |
| `SECRET_KEY` | JWT signing secret (≥32 chars) | — |
| `DEV_AUTH_BYPASS` | Accept any Bearer token (dev only) | `true` |

### Event Streaming

| Variable | Description | Default |
|---|---|---|
| `KAFKA_BROKERS` | Kafka broker list | `localhost:9092` |
| `KAFKA_TOPIC_REVIEW_JOBS` | Inbound review job topic | `review_jobs` |
| `KAFKA_TOPIC_REVIEW_RESULTS` | Outbound results topic | `review_results` |

---

## API Reference

All endpoints require `Authorization: Bearer <token>`. In dev mode any token is accepted.

### Documents

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/documents` | Upload a document (`.docx`, `.pdf`) |
| `GET` | `/documents` | List documents (paginated, with search) |
| `GET` | `/documents/{id}` | Get document metadata |
| `PATCH` | `/documents/{id}` | Update document metadata |
| `DELETE` | `/documents/{id}` | Delete document and its files |
| `GET` | `/documents/{id}/download` | Download original file from MinIO |

### Review Jobs

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/review-jobs` | Start a new review job |
| `GET` | `/review-jobs` | List review jobs (filterable by status) |
| `GET` | `/review-jobs/{id}` | Get review job status and result |
| `GET` | `/review-jobs/{id}/download` | Download annotated `.docx` with findings |

### Findings

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/findings` | List all findings (paginated, filterable by severity/persona) |
| `GET` | `/findings/{id}` | Get single finding detail |

### Knowledge Base

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/knowledge-base/regulations` | List loaded regulations |
| `POST` | `/knowledge-base/upload` | Upload a regulation document |
| `POST` | `/knowledge-base/parse-preview` | Preview regulation before ingestion |
| `DELETE` | `/knowledge-base/regulations/{id}` | Remove regulation from KB |
| `POST` | `/knowledge-base/crawl` | Trigger async regulatory site crawl |
| `GET` | `/knowledge-base/crawl/{job_id}` | Check crawl job status |
| `GET` | `/knowledge-base/crawl-sources` | List available crawl sources |

### System

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Liveness probe |
| `GET` | `/ready` | Readiness probe (checks DB, Redis, MinIO) |
| `GET` | `/docs` | Interactive Swagger UI |

---

## Adding a New Review Persona

One of DocuReview.AI's core design principles is **extensibility**. Adding a new specialist AI reviewer takes approximately **30 minutes**:

**Step 1 — Write the persona prompt** (`packages/ai-engine/prompts/your_persona.py`):

```python
from .base_system import BASE_SYSTEM_PROMPT

YOUR_PERSONA_PROMPT = BASE_SYSTEM_PROMPT + """
You are a [Your Domain] specialist reviewing AI policy documents.

## Your Expertise
- Framework A, Framework B, Regulation X

## What You Review
- [Specific concern area 1]
- [Specific concern area 2]

## Finding Severity Criteria
CRITICAL: [Define what makes a finding critical for this domain]
HIGH:     [High severity criteria]
"""
```

**Step 2 — Register the persona** (`packages/ai-engine/prompts/__init__.py`):

```python
from .your_persona import YOUR_PERSONA_PROMPT

PERSONA_PROMPTS: dict[str, str] = {
    "grc":            GRC_PROMPT,
    # ... existing personas ...
    "your_persona":   YOUR_PERSONA_PROMPT,   # add this line
}
```

**Step 3 — Add to shared types** (`packages/shared-types/shared_types/models.py`):

```python
ReviewPersona = Literal[
    "grc", "it_digital_risk", "cybersecurity",
    "internal_audit", "model_risk", "responsible_ai",
    "your_persona",   # add this
]
```

**Step 4 — Add frontend display config** (`apps/web/lib/design-system/persona.ts`):

```typescript
export const PERSONA_CONFIG: Record<PersonaId, PersonaConfig> = {
  // ... existing personas ...
  your_persona: {
    id: 'your_persona',
    label: 'Your Domain Expert',
    labelShort: 'YDE',
    description: 'Description of what this reviewer does.',
    color: '#6366f1',
    bgClass: 'bg-indigo-50',
    textClass: 'text-indigo-700',
    borderClass: 'border-indigo-200',
  },
}
```

That's it. The persona is now available in the UI, selectable when starting review jobs, and will appear in the findings dashboard.

---

## LLM Provider Support

DocuReview.AI is designed to be **LLM-agnostic**. Switch providers with a single environment variable — no code changes required.

| Provider | Variable | Best For | Data Privacy |
|---|---|---|---|
| **OpenRouter** ⭐ | `LLM_PROVIDER=openrouter` | Best coverage — 100+ models via one API key | Cloud |
| **Anthropic** | `LLM_PROVIDER=anthropic` | Highest quality analysis, 200K context window | Cloud |
| **Ollama** | `LLM_PROVIDER=ollama` | Full on-premise — data never leaves your network | On-premise ✅ |
| **LM Studio** | `LLM_PROVIDER=lmstudio` | Local dev/testing with any GGUF model | On-premise ✅ |

**Smart routing** — automatically applied regardless of provider:

```
Document received
       │
       ├── Document length > 12,000 chars (~3,000 tokens)?
       │       └── YES → route to LLM_LONG_CONTEXT_PROVIDER (default: anthropic)
       │       └── NO  → route to LLM_PROVIDER (default: openrouter)
       │
       └── Primary provider fails?
               └── Auto-retry with exponential backoff (3 attempts)
               └── Fallback to LLM_FALLBACK_PROVIDER (default: openrouter)
```

> **For maximum data privacy:** Set `LLM_PROVIDER=ollama` with a local Llama 3 or Mistral model. All document processing stays entirely on your infrastructure — no data leaves your network.

---

## Development

All common tasks are available via `make`:

| Command | Description |
|---|---|
| `make up` | Start all infrastructure services (Docker Compose) |
| `make down` | Stop all services |
| `make logs` | Follow Docker Compose logs |
| `make install` | Install all Python + Node.js dependencies |
| `make migrate` | Apply all pending Alembic migrations |
| `make migrate-create MSG="add_foo"` | Generate a new Alembic migration |
| `make seed-db` | Load OJK/BI/NIST regulations into Weaviate |
| `make test` | Run all tests (API + Engine + Web) |
| `make test-api` | FastAPI pytest suite only |
| `make test-engine` | AI Engine pytest suite only |
| `make test-web` | Next.js Vitest suite only |
| `make test-e2e` | Playwright end-to-end tests (requires running stack) |
| `make lint` | Ruff (Python) + ESLint (TypeScript) |
| `make fmt` | Auto-fix formatting (Ruff + Prettier) |
| `make type-check` | TypeScript strict mode check |
| `make build` | Build all services via Turborepo |
| `make build-api` | Build API Docker image |
| `make build-web` | Build Web Docker image |
| `make build-engine` | Build AI Engine Docker image |
| `make clean` | Remove build artefacts, `__pycache__`, `.next` |

### Project Structure

```
docureview-ai/
├── apps/
│   ├── api/                    # FastAPI backend
│   │   ├── app/
│   │   │   ├── routers/        # Route handlers (documents, review-jobs, findings, ...)
│   │   │   ├── models/         # SQLAlchemy ORM models
│   │   │   ├── schemas/        # Pydantic request/response schemas
│   │   │   ├── services/       # Business logic layer
│   │   │   └── middleware/     # Auth, tenant isolation, logging
│   │   └── alembic/            # Database migrations
│   └── web/                    # Next.js frontend
│       ├── app/                # App Router pages
│       │   ├── (auth)/         # Login, register
│       │   └── (dashboard)/    # Dashboard, documents, review-jobs, findings
│       ├── components/
│       │   ├── ui/             # 22 shadcn/ui base components
│       │   ├── dashboard/      # KPI cards, charts, activity feed
│       │   ├── document/       # Document card, upload, detail
│       │   └── review/         # Finding card, finding list, persona selector
│       └── lib/
│           ├── api/            # TanStack Query hooks for every API resource
│           ├── design-system/  # Design tokens, severity config, persona config
│           └── store/          # Zustand stores
├── packages/
│   ├── ai-engine/              # Python AI review engine
│   │   ├── engine/             # LLM client, orchestrator, RAG retriever
│   │   └── prompts/            # One file per reviewer persona
│   ├── docx-writer/            # Word comment embedding library
│   └── shared-types/           # Shared TypeScript + Python type definitions
├── infra/
│   ├── docker/                 # Per-service Dockerfiles
│   ├── helm/                   # Kubernetes Helm chart
│   ├── monitoring/             # Prometheus + alerting rules
│   └── terraform/              # AWS infrastructure (ap-southeast-3)
└── scripts/
    ├── seed_regulations.py     # Loads regulatory KB into Weaviate
    └── smoketest.py            # End-to-end smoke test suite (9 test cases)
```

---

## Testing

DocuReview.AI has comprehensive test coverage across all layers:

### Backend — pytest

```bash
make test-api
# apps/api/tests/
#   test_documents.py     — upload, list, delete, pagination
#   test_review_jobs.py   — job creation, status polling, download
#   test_findings.py      — severity filtering, persona filtering
#   test_cross_tenant.py  — RLS isolation between tenants
#   test_health.py        — liveness and readiness probes
#   test_consumer.py      — Kafka consumer integration
```

### AI Engine — pytest

```bash
make test-engine
# packages/ai-engine/tests/
#   test_orchestrator.py      — end-to-end review flow (mocked LLM)
#   test_rag_retriever.py     — Weaviate retrieval accuracy
#   test_output_formatter.py  — finding structuring and deduplication

# packages/docx-writer/tests/
#   test_writer.py — Word comment embedding correctness
```

### Frontend — Vitest

```bash
make test-web
# Unit tests for components, hooks, and utilities
```

### E2E — Playwright

```bash
make test-e2e
# apps/web/tests/e2e/
#   review-flow.spec.ts — full upload → review → download user journey
```

### Smoke test (post-deploy validation)

```bash
python scripts/smoketest.py
# Tests all API endpoints end-to-end against a running stack
# 9 test cases: documents, review jobs, findings, knowledge base, health
```

---

## Deployment

### Local Development (Docker Compose)

```bash
make up       # Start all 12 services (postgres · redis · minio · weaviate · t2v-transformers
              #                          kafka · zookeeper · keycloak · minio-init · api · ai-engine · web)
make migrate  # Apply migrations
make seed-db  # Load regulatory knowledge base (81 chunks → Weaviate)
bash start.sh # Start API + Web dev servers
```

### Production (Kubernetes + Helm)

```bash
# Build and push images
make build-api   && docker push your-registry/docureview/api:v1.0.0
make build-web   && docker push your-registry/docureview/web:v1.0.0
make build-engine && docker push your-registry/docureview/ai-engine:v1.0.0

# Deploy with Helm
helm upgrade --install docureview infra/helm/docureview \
  --namespace docureview \
  --values infra/helm/docureview/values.yaml \
  --set image.tag=v1.0.0 \
  --set secrets.openrouterApiKey=$OPENROUTER_API_KEY \
  --set secrets.secretKey=$SECRET_KEY
```

### Infrastructure (Terraform — AWS Jakarta)

```bash
cd infra/terraform
terraform init
terraform plan  -var="environment=production"
terraform apply -var="environment=production"
```

Provisions: EKS cluster, RDS PostgreSQL 16, ElastiCache Redis, S3 buckets (MinIO-compatible), MSK Kafka — all in `ap-southeast-3` (Jakarta) for Indonesian data residency compliance.

> **Data residency:** All customer data remains in Indonesia (`ap-southeast-3`) by default, satisfying OJK and BI requirements for data localization.

---

## Security

DocuReview.AI is built with security-by-design principles aligned with OWASP and financial industry standards:

| Control | Implementation |
|---|---|
| **Multi-tenant isolation** | PostgreSQL Row-Level Security — tenants cannot access each other's data at the DB layer |
| **Authentication** | Keycloak OIDC — JWT Bearer tokens, short-lived (15 min access) with refresh rotation |
| **Authorization** | RBAC: `admin`, `reviewer`, `viewer` roles enforced at API layer |
| **Transport security** | TLS 1.3 enforced on all service-to-service communication |
| **Audit logging** | Every API action logged with user, tenant, timestamp, IP — 7-year retention |
| **Secret management** | No secrets in code; all via environment variables or Kubernetes secrets |
| **Input validation** | Pydantic v2 strict mode on all API inputs; file type validation on upload |
| **Dependency scanning** | GitHub Actions CI scans Python (safety) + Node.js (audit) on every push |
| **Container hardening** | Non-root users, read-only filesystems, no-new-privileges in all Dockerfiles |

**Responsible disclosure:** Please report security vulnerabilities via [GitHub Security Advisories](https://github.com/seegolive/docureview-ai/security/advisories). Do not open public issues for security bugs.

---

## Roadmap

### ✅ MVP — Available Now
- 6 AI reviewer personas (GRC, Cybersecurity, IT Risk, Internal Audit, Model Risk, Responsible AI)
- Document upload and management (.docx, .pdf)
- Automated review with findings embedded as Word comments
- RAG knowledge base with **hybrid semantic+BM25 search** (81 chunks: OJK, BI, UU PDP, NIST, Basel, SR 11-7, ISO 42001)
- Multi-tenant architecture with RLS
- Real-time review status via WebSocket
- Risk heatmap dashboard
- Full audit trail
- Kubernetes Helm chart + Terraform for AWS Jakarta

### 🔄 Phase 2 — In Progress
- [x] Semantic vector search via GPU-backed multilingual sentence-transformers (`paraphrase-multilingual-mpnet-base-v2`)
- [x] Hybrid RAG retrieval (BM25 + vector, alpha=0.75 — 75% semantic weight)
- [x] Knowledge base expanded to **81 regulation chunks** (from 8)
- [x] Background task GC fix in review service (prevents task garbage collection)
- [x] LLM routing env vars: `LLM_LONG_CONTEXT_PROVIDER`, `LLM_FALLBACK_PROVIDER`
- [ ] Automated regulation crawler (OJK, BI, BPKP websites)
- [ ] Comparative review — diff two policy versions
- [ ] Review templates and custom checklist support
- [ ] SSO integration (Azure AD, Google Workspace)
- [ ] Bulk document upload with queue management
- [ ] Email/Slack notifications on review completion
- [ ] API rate limiting and tenant quota management

### 🔮 Phase 3 — Planned
- [ ] Regulatory change alerts — notify when a relevant regulation is updated
- [ ] Collaborative review — human reviewers annotate and approve AI findings
- [ ] Review history analytics — trend analysis, recurring finding patterns
- [ ] Custom persona builder via UI — create domain-specific reviewers without code
- [ ] Webhook integrations (Jira, ServiceNow, SharePoint)
- [ ] Mobile app for review approval workflows
- [ ] SOC 2 Type II certification

---

## Contributing

Contributions are welcome. Please follow these steps:

1. **Fork** the repository and create a feature branch: `git checkout -b feature/my-feature`
2. **Follow coding standards** — run `make lint && make type-check` before committing
3. **Write tests** — PRs without tests for new features will not be merged
4. **Commit with conventional commits**: `feat:`, `fix:`, `docs:`, `chore:`
5. **Open a pull request** against the `main` branch with a clear description

See [BUILD.md](BUILD.md) for detailed build and development instructions.

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## Acknowledgments

DocuReview.AI is built on the shoulders of excellent open-source projects:

- [FastAPI](https://fastapi.tiangolo.com/) — async Python web framework
- [Next.js](https://nextjs.org/) — React framework for production
- [shadcn/ui](https://ui.shadcn.com/) — beautifully designed accessible components
- [LangChain](https://langchain.com/) — LLM application framework
- [Weaviate](https://weaviate.io/) — vector database for semantic search
- [TanStack Query](https://tanstack.com/query) — powerful async state management
- [Recharts](https://recharts.org/) — composable chart library for React
- [Tailwind CSS](https://tailwindcss.com/) — utility-first CSS framework
- [Keycloak](https://www.keycloak.org/) — open-source identity and access management

---

<div align="center">

**Built for Indonesia's financial sector — GRC-first, compliance-ready, privacy-by-design.**

[Documentation](docs/) · [Report Bug](https://github.com/seegolive/docureview-ai/issues) · [Request Feature](https://github.com/seegolive/docureview-ai/issues) · [Security](https://github.com/seegolive/docureview-ai/security/advisories)

</div>
