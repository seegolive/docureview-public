# CHANGELOG

All notable changes to DocuReview.AI are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased] — 18 April 2026

### Added
- **Hybrid Semantic + BM25 Search** di RAG pipeline (`alpha=0.75` = 75% semantic + 25% BM25)
- Service `t2v-transformers` dengan GPU support untuk local embedding —
  model `sentence-transformers/paraphrase-multilingual-mpnet-base-v2`
  (multilingual, optimal untuk dokumen regulasi Indonesia + Inggris)
- Config `LLM_LONG_CONTEXT_PROVIDER` — routing otomatis untuk dokumen > 12k chars
- Config `LLM_FALLBACK_PROVIDER` — automatic failover jika primary LLM gagal
- Config `WEAVIATE_VECTORIZER` dan `WEAVIATE_TRANSFORMERS_URL` di `.env.example`
- Expanded knowledge base: 8 → **81 regulatory chunks** dari:
  - OJK PADK No.1/2026 (Penyelenggaraan TI Bank Umum)
  - POJK No.11/POJK.03/2022 (Manajemen Risiko TIK)
  - SEOJK No.29/SEOJK.03/2022 (Penilaian Kualitas Manajemen Risiko TIK)
  - BI PBI Keamanan Siber
  - UU No.27 Tahun 2022 (Perlindungan Data Pribadi)
  - NIST AI RMF 1.0 (AI Risk Management Framework)
  - ISO/IEC 42001:2023 (AI Management System)
  - Basel Committee — SR 11-7 (Model Risk Management)
- Script `scripts/seed_regulations.py` diperluas dari 8 ke 81 chunks

### Changed
- **Weaviate**: `1.24.8` → `1.28.4` (dengan gRPC support pada port 50051)
- **Vectorizer**: `none` / `text2vec-openai` → `text2vec-transformers`
  (lokal GPU-backed, zero cloud dependency, sesuai regulasi data residency Indonesia)
- **Field schema**: `article` → `article_reference` di `RegulationChunk`
  (di schemas.py, loader.py, dan rag_retriever.py)
- **Applicable personas filter**: dari Weaviate filter → Python post-filter
  (lebih kompatibel, menghindari gRPC serialization edge cases)
- **RAG alpha**: dikonfirmasi `0.75` sebagai default production value
- Knowledge base label: "RAG" → "Hybrid KB" di README dan dokumentasi
- `setup.sh` v2.0: tambah GPU detection, smart routing section, t2v image pull, seed step
- `setup.py` v2.0 (Windows): sinkronisasi penuh dengan `setup.sh` termasuk:
  - `detect_gpu()` dengan nvidia-smi detection
  - `LLM_LONG_CONTEXT_PROVIDER` + `LLM_FALLBACK_PROVIDER` di wizard
  - `WEAVIATE_VECTORIZER` di kedua `.env` files
  - `weaviate-client>=4.6` + `langchain>=0.2` + `langchain-anthropic` di API deps
  - `start_docker_services()` untuk semua 5 services + t2v image pull
  - `seed_knowledge_base()` step setelah Docker + migrations
- `start.sh` v2.0: tambah perintah `status`, `health`, `logs`, deep health check per service
  - t2v section: model name dari Docker image tag, CUDA availability check
  - Final summary dengan 6 URLs

### Fixed
- **Background asyncio task GC** di `review_service.py`:
  global `_background_tasks: set` mencegah asyncio garbage-collecting running tasks
- **Event loop race condition**: `await asyncio.sleep(0.1)` sebelum DB re-read
  mencegah stale state setelah status update
- **Healthcheck t2v-transformers**: `wget` → `python3 urllib.request`
  (image tidak memiliki `wget`, menyebabkan container perpetually `unhealthy`)
- **Field name mismatch**: `article` → `article_reference` di rag_retriever.py
- **`setup.sh` crash** dengan LM Studio/Ollama: `local` keyword di luar function body
  tidak valid dengan `set -euo pipefail` — removed

### Performance
- Semantic search certainty: **0.923** untuk query regulasi Indonesia (nearText)
- Hybrid search scores (production test, 18 April 2026):
  - "tata kelola AI dan manajemen risiko model" → NIST AI RMF `0.871`
  - "SDLC pengembangan AI deployment monitoring" → Panduan OJK AI `1.000`
  - "perlindungan data pribadi pemrosesan otomatis" → UU PDP No.27/2022 `0.971`
  - "ketahanan siber adversarial attack model AI" → ISO/IEC 42001:2023 `0.905`
- GPU local embedding: **zero network latency**, zero cloud cost, data tidak keluar infrastruktur

### Infrastructure
- `docker-compose.yml`: 4 services → **5 services** (tambah `t2v-transformers`)
- Weaviate kini expose port `50051` (gRPC) untuk async Weaviate client v4
- t2v-transformers service: internal network only, GPU reservation via NVIDIA device plugin
- SKILL files updated: `docureview-ai-engine`, `docureview-infra`, `docureview-main`

---

## [0.1.0] — March 2026 (Initial Release)

### Added
- FastAPI backend dengan async SQLAlchemy (PostgreSQL 16)
- Next.js 14 frontend dengan shadcn/ui + TanStack Query
- 6 reviewer personas: GRC, IT Digital Risk, Cybersecurity, Internal Audit,
  Model Risk, Responsible AI
- Multi-tenant architecture dengan `tenant_id` filter di setiap query
- Weaviate BM25-only knowledge base (8 regulation chunks)
- DOCX comment embedder via `python-docx`
- Kafka event streaming untuk async review jobs
- MinIO object storage untuk dokumen
- Keycloak OAuth2/OIDC authentication
- Docker Compose local dev stack
- Alembic database migrations
- Prometheus + Grafana monitoring setup
