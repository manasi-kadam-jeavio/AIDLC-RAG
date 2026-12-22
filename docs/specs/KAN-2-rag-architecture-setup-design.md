# KAN-2 — RAG architecture, component specs and project setup

## Summary for product

**What the customer can do**
- Nothing changes for end users yet. This ticket gives the team the plan for the whole question-answering system and a working, empty starting project.
- Developers can ask their AI coding assistant three questions about the knowledge store: "is the store set up and healthy?", "which stored passages best match this text?", and "which model turns text into searchable form, and does it fit the store?"

**What they'll see**
- One written overview of how documents go in and how answers come out, with pictures.
- One written description for each of the eight building blocks the next tickets will build, each in the same seven-part layout and checked against its neighbours.
- Guidance files that tell any AI coding assistant how this project is built, run and tested.
- A project that builds successfully, and a local database that can be started with one command.

**Rules and limits**
- Secret keys are only ever read from the computer's settings, never written into the project.
- All AI calls (understanding text and writing answers) go through one standard library, never straight to a provider.
- A search question can be at most about 512 words-pieces long; longer ones are refused.
- The "find matching passages" check allows at most 30 searches a minute.
- Passages that look like attempts to trick the AI are hidden from search results.
- A record of each search (without the question's text) is kept for 90 days; no conversation history is kept.

**Not included**
- Actually loading documents, answering questions, the public web endpoints, the full one-command deployment and quality scoring — these come in KAN-3 to KAN-6.

**Decisions that affect the product**
- Text is made searchable with Google's Gemini model instead of Anthropic's, because Anthropic doesn't offer that service; answers still come from Gemini 2.5 Flash, so only one AI provider key is needed.
- The project stays on the framework version the ticket asked for, not the newer one the company guide prefers.
- Search requests are capped in length and frequency (512 word-pieces, 30 a minute) and records of them are kept 90 days.

## Context

KAN-2 is the first story of epic KAN-1 (Java RAG System Capstone). The repo `AIDLC-RAG` holds only a README. The epic is delivered in five sessions: architecture and spec (this ticket), ingestion (KAN-3), query and generation (KAN-4), evaluation (KAN-5), and REST API, observability and Docker Compose (KAN-6). This ticket fixes the architecture, writes a spec for each of the 8 services the later tickets build, scaffolds the Spring Boot project, writes the CLAUDE.md guidance, and adds three developer tools for Claude Code (`check_pgvector`, `query_vectors`, `get_embedding_model_info`).

Ticket acceptance criteria:
1. Each of the 8 components has a 7-part spec and cross-review notes.
2. The project generated with the listed dependencies builds with Maven.
3. The CLAUDE.md files cover stack and versions, Maven commands, PGVector Docker, config keys, module map, chunking defaults and the Spring AI invariant.
4. With PGVector running, the three tools each return their documented output.

Constraints: Java and Maven; API keys from env vars only; generation only through Spring AI. The ticket assumed Anthropic embeddings; that isn't possible (see Decisions).

## Repos

| Order | Repo | What changes | Stack |
|---|---|---|---|
| 1 | AIDLC-RAG | Architecture doc, 8 component specs, Spring Boot 3.5 project scaffold, Flyway V1 schema, 3 MCP tools + InjectionScanner, CLAUDE.md files, pgvector-only `compose.yaml` (design and plan live here) | `.` → Spring Boot |

## Decisions made during design

| # | Decision | Why | Source |
|---|---|---|---|
| 1 | The 8 components are DocumentLoaderService, ChunkingService, EmbeddingService, VectorStoreService (ingestion), QueryEmbeddingService, RetrievalService, ContextBuilderService, GenerationService (query) | Named by KAN-3 and KAN-4 | Human |
| 2 | Spring Boot 3.5.x, Java 21 LTS, Spring AI 1.x line for Boot 3; exact patch versions chosen and CVE-checked at `/plan` (OSS-01/04/05) | The ticket asks for Spring Boot 3. **Overrides SPRING-01** (Java 25 / Boot 4.2) of `stack/backend/java/springboot` | Human |
| 3 | Embeddings: Google Gemini embedding model (`gemini-embedding-001`) through Spring AI, 768 dimensions; generation: Gemini 2.5 Flash through Spring AI, temperature 0.1 | Anthropic has no embeddings API and Spring AI has no Anthropic embedding model; one provider means one key (`GEMINI_API_KEY`) | Human |
| 4 | The tools are an MCP server inside the app: same jar, `mcp` Spring profile, stdio transport (Spring AI MCP server starter, `@Tool` methods), registered in `.mcp.json` | Reuses the app's `VectorStore` and `EmbeddingModel` beans; sets the pattern for the KAN-3/KAN-5 tools | Human |
| 5 | Single Maven module, base package `com.aidlc.rag`, feature packages `ingestion`, `query`, `tools`, `security`, `config`, `error`, `web`; "module" CLAUDE.md files live in `ingestion/`, `query/`, `tools/` | Matches the stack guide's one-app, package-by-feature layout | Human |
| 6 | Spec format: 7 parts — Purpose and responsibility, Interface, Inputs and validation, Outputs, Behaviour and configuration defaults, Errors and edge cases, Acceptance tests — then Cross-review notes; files `docs/components/<ComponentName>.md`; architecture in `docs/architecture.md` with Mermaid | Renders on GitHub, checkable by a test | Human |
| 7 | RAG-10: scan last 50 + first 50 tokens at each chunk boundary. RAG-11: flag a chunk when injection-phrase density > 5%. PI-02: internal database medium trust; uploads and ingested documents low | `[design decision]` rules, org starting points | Human |
| 8 | RAG-22: queries over 512 tokens rejected (POST /api/query and `query_vectors`). RAG-21: 30 retrieval requests per minute per client. PI-17: max 2,000 tokens per single input, 8,000-token context budget per generation call, no sessions. DATA-03: no conversation history stored; ingestion and retrieval audit logs kept 90 days | `[design decision]` rules with no org starting point; values proposed and accepted | Human |
| 9 | Single tenant: every chunk carries `tenant_id = "default"`, `sensitivity_label = "internal"`, `allowed_roles = ["user"]`; every search filters on `tenant_id` inside the vector search | RAG-04 and RAG-14 apply even with one tenant | Convention |
| 10 | Schema owned by Flyway (`initialize-schema: false`, `ddl-auto: validate`); chunk table renamed `document_chunks` with `created_at`/`updated_at` | SPRING-10, database conventions | Convention |
| 11 | Tools connect as a read-only `rag_tools` role, created by a pgvector init script from `TOOLS_DB_PASSWORD` | DATA-31, DATA-39 | Convention |
| 12 | `./mvnw verify` runs unit tests and Spotless without Docker; `./mvnw verify -P integration` adds Testcontainers ITs | Matches KAN-3's `-P integration`; SPRING-12/13 | Design |

## Architecture

One Spring Boot application at the repo root, run in two modes from the same jar:

- **Web mode** (default profile): the HTTP application the later tickets fill in. In this ticket it has no business endpoints — only the scaffold: request-ID filter, error advice, Actuator `health`.
- **MCP mode** (`mcp` profile): `spring.main.web-application-type: none`, Spring AI MCP server over stdio, console logging off (stdout is the protocol channel; logs go to `logs/mcp.log`), Flyway disabled (read-only tools), datasource set to the `rag_tools` read-only role.

**Spring AI invariant.** Every embedding and generation call goes through Spring AI's `EmbeddingModel` and `ChatClient`/`ChatModel` beans. No class calls a provider's HTTP API or SDK directly, and no provider key is read outside Spring AI's own properties.

**Storage.** PostgreSQL 17 with the `vector` extension (`pgvector/pgvector:pg17`), accessed through Spring AI's `PgVectorStore` (HNSW index, `COSINE_DISTANCE`, 768 dimensions, table `document_chunks`). Spring Data JPA is on the classpath for the document records KAN-3 adds; this ticket adds no entities.

```mermaid
flowchart LR
  subgraph Ingestion [KAN-3]
    L[DocumentLoaderService] --> C[ChunkingService] --> E[EmbeddingService] --> V[VectorStoreService]
  end
  subgraph Query [KAN-4]
    QE[QueryEmbeddingService] --> R[RetrievalService] --> CB[ContextBuilderService] --> G[GenerationService]
  end
  subgraph Tools [KAN-2]
    T1[check_pgvector]
    T2[query_vectors]
    T3[get_embedding_model_info]
  end
  V --> DB[(PostgreSQL + pgvector\ndocument_chunks)]
  R --> DB
  T1 --> DB
  T2 --> DB
  T3 --> DB
  E --> EM[Spring AI EmbeddingModel\nGemini 768d]
  QE --> EM
  T2 --> EM
  G --> CM[Spring AI ChatClient\nGemini 2.5 Flash]
  SC[security/InjectionScanner] -.used by.-> L & C & QE & R & T2
  CC[Claude Code] -- stdio MCP --> Tools
```

## Components

### AIDLC-RAG

**Built in this ticket**

| Path | What |
|---|---|
| `pom.xml`, `mvnw`, `.mvn/` | Spring Boot 3.5.x parent, Java 21. Direct dependencies: web, validation, data-jpa, actuator, flyway-core + flyway-database-postgresql, postgresql driver, Spring AI BOM + pgvector vector-store starter, Google GenAI chat and embedding starters, Tika document reader, MCP server starter; JTokkit token counting (via Spring AI); test: spring-boot-starter-test, Testcontainers (postgresql, junit-jupiter). Plugins: Spotless (google-java-format), Failsafe bound to the `integration` profile. Versions from the BOMs (SPRING-11), checked against OSS-01..28 at `/plan`. |
| `src/main/java/com/aidlc/rag/Application.java` | `@SpringBootApplication` entry point. |
| `config/RagProperties.java` | `@ConfigurationProperties("rag") @Validated` record tree (chunking, retrieval, generation, security, tenant) with the defaults in Interfaces. |
| `config/McpToolsConfig.java` | `@Profile("mcp")` — registers the tools as a `ToolCallbackProvider`. |
| `error/` | `AppError` hierarchy (`ValidationError` 400, `NotFoundError` 404, `ExternalServiceError` 502, `InternalError` 500), `ErrorEnvelope` record, one `@RestControllerAdvice` mapping all of these plus 404/405/malformed JSON to the org envelope (SPRING-06). |
| `web/RequestIdFilter.java` | Reads or creates `X-Request-Id`, puts it in MDC and the response (SPRING-07). JSON logging via `logback-spring.xml`. |
| `security/InjectionScanner.java` | Pattern library (PI-04/05/07, RAG-06): decodes, NFC-normalises, strips zero-width/control characters, matches instruction-override, role-hijack and delimiter patterns. API: `ScanResult scan(String text)` (matched patterns, density) and `boolean isFlagged(String text, double densityThreshold)`. Used by `query_vectors` now, by the ingestion and query services later. |
| `tools/PgVectorHealthTool.java` | `check_pgvector` |
| `tools/VectorQueryTool.java` | `query_vectors`, with an in-memory fixed-window limiter (30/min) |
| `tools/EmbeddingModelInfoTool.java` | `get_embedding_model_info` |
| `tools/ToolAuditLogger.java` | Writes retrieval audit lines to the `rag.audit` logger. |
| `src/main/resources/application.yml`, `application-mcp.yml`, `logback-spring.xml` | Non-secret defaults; secrets only as `${ENV}` references. `rag.audit` appender rolls daily, `maxHistory` 90. |
| `src/main/resources/db/migration/V1__create_vector_store.sql` | `CREATE EXTENSION IF NOT EXISTS vector`; `document_chunks` (`id uuid PK`, `content text NOT NULL`, `metadata jsonb NOT NULL`, `embedding vector(768) NOT NULL`, `created_at timestamptz NOT NULL DEFAULT now()`, `updated_at timestamptz NOT NULL DEFAULT now()`); `idx_document_chunks_embedding` HNSW `vector_cosine_ops`; `idx_document_chunks_tenant_id` on `(metadata->>'tenant_id')`; `idx_document_chunks_document_id` on `(metadata->>'documentId')`. A matching `U1` undo script is kept in `db/undo/` (reversible migrations). |
| `compose.yaml` | Only `pgvector` (`pgvector/pgvector:pg17`), port 5432, `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?}`, `pg_isready` health check, mounts `docker/initdb/`. KAN-6 adds the app. |
| `docker/initdb/10-rag-tools-role.sh` | Creates role `rag_tools` with `$TOOLS_DB_PASSWORD`, `CONNECT` + `USAGE` + `SELECT` on current and future tables only. |
| `.env.example`, `.gitignore` | Every env var with empty values; `.env`, `logs/`, `target/` ignored. |
| `.mcp.json` | Registers the MCP server for Claude Code: `java -jar target/aidlc-rag.jar --spring.profiles.active=mcp`, env vars passed through by name only. |
| `CLAUDE.md` (root) | Sections: Stack and versions; Maven commands (`./mvnw verify`, `-P integration`, `spotless:apply`, `spring-boot:run`, building the jar for MCP); PGVector Docker (`docker compose up -d pgvector`, `.env`, health check, read-only role); Config keys and env vars; Module map (packages and what lives where); Chunking defaults (512 tokens, 50 overlap, offsets stored); Spring AI invariant; Security rules (pointer to the rule IDs each service owns); MCP tools (how to run and what each returns). |
| `src/main/java/com/aidlc/rag/ingestion/CLAUDE.md` | Ingestion pipeline order, the four service specs, chunking defaults, idempotent re-ingestion rule, quarantine, "never log document content". |
| `src/main/java/com/aidlc/rag/query/CLAUDE.md` | Query pipeline order, top-k 5 / threshold 0.75 / temperature 0.1, the "I don't have enough information" fallback, context budget, prompt-hardening rules. |
| `src/main/java/com/aidlc/rag/tools/CLAUDE.md` | How to add a tool (pattern for KAN-3/KAN-5), read-only rule, output contracts, stdout is reserved for MCP. |
| `docs/architecture.md` | Overview, the diagram above split into ingestion, query and tools flows, deployment view (app + pgvector), security boundaries, config. |
| `docs/components/*.md` | The 8 specs below. |

**Specified here, implemented later** (one `docs/components/<Name>.md` each, 7 parts + Cross-review notes):

| Component | Ticket | Key behaviour the spec fixes | Security rules it owns |
|---|---|---|---|
| DocumentLoaderService | KAN-3 | Spring AI Tika reader; allowlisted types (pdf, docx, txt, md, html); SHA-256 content hash; corrupt file → logged (name and hash only) and skipped, batch continues | RAG-01/02/03/05/06/07/08, DATA-13 |
| ChunkingService | KAN-3 | 512 tokens, 50 overlap, start/end character offsets, chunk index | RAG-06/10/11/13 |
| EmbeddingService | KAN-3 | Batched `EmbeddingModel` calls, 768 dims, retry 1s/2s/4s max 3 | Spring AI invariant |
| VectorStoreService | KAN-3 | Writes chunks with full metadata; re-ingestion deletes and re-adds a document's chunks in one transaction; rejects chunks missing RAG-04 tags | RAG-04/13, DATA-14 |
| QueryEmbeddingService | KAN-4 | Same embedding model as the chunks; 512-token cap | RAG-20/22 |
| RetrievalService | KAN-4 | top-k 5, threshold 0.75 (configurable), tenant filter inside the search, 30/min limit, audit log | RAG-14/15/16/17/21/23/24 |
| ContextBuilderService | KAN-4 | Score-ordered chunks wrapped in isolation delimiters, 8,000-token budget, source list | PI-06/12/13/17, DATA-12 |
| GenerationService | KAN-4 | `ChatClient` on Gemini 2.5 Flash, temperature 0.1, hardened system prompt with canary, response validator, "I don't have enough information" fallback, returns answer, sources, latencyMs | PI-14/15/20/21/23/24, DATA-11/27/33 |

## Interfaces

Only one repo is touched; the interfaces below are the contracts between this ticket's code, Claude Code, and the later tickets.

### MCP tools (Claude Code → app, stdio, `mcp` profile)

All three run read-only SQL as `rag_tools`. Errors come back as a tool error whose message starts with a code; never a stack trace, exception message with connection details, or key.

**`check_pgvector()`** — no input.
```json
{ "status": "OK | DEGRADED | DOWN", "reachable": true, "postgresVersion": "17.x",
  "vectorExtensionVersion": "0.8.x | null", "chunksTablePresent": true,
  "embeddingDimensions": 768, "hnswIndexPresent": true, "chunkCount": 0, "problems": [] }
```
`OK` = reachable, extension installed, table present, 768 dims, HNSW index present. Any of those missing → `DEGRADED` with one line per problem. Database unreachable → `DOWN`, `reachable: false`, `problems: ["database unreachable"]`.

**`query_vectors(query, topK?, similarityThreshold?)`**
- `query`: string, 1–512 tokens (JTokkit estimate) — RAG-22.
- `topK`: int 1–20, default 5. `similarityThreshold`: number 0–1, default 0.75.
```json
{ "count": 2, "results": [
  { "chunkId": "uuid", "documentId": "uuid", "sourceName": "handbook.pdf", "chunkIndex": 3,
    "score": 0.83, "content": "first 500 characters…", "flagged": false } ] }
```
Steps: validate → scan query (RAG-20; a match → `QUERY_REJECTED`, logged to the security log with the query hash) → rate limit (30/min → `RATE_LIMITED`) → embed with the app's `EmbeddingModel` → `PgVectorStore` similarity search with filter `tenant_id == 'default'` inside the search (RAG-14) → rescan each result (RAG-16; flagged → `content: "[WITHHELD: injection pattern]"`, `flagged: true`) → audit line (RAG-23: query SHA-256, chunk IDs, scores, filters) → return, ordered by score descending. Empty store → `count: 0`, `results: []`.
Error codes: `VALIDATION_ERROR`, `QUERY_REJECTED`, `RATE_LIMITED`, `EMBEDDING_UNAVAILABLE` (no `GEMINI_API_KEY`, or the provider failed after retries), `DATABASE_UNAVAILABLE`.

**`get_embedding_model_info()`** — no input, no provider call.
```json
{ "provider": "google-genai", "model": "gemini-embedding-001", "dimensions": 768,
  "storeDimensions": 768, "dimensionsMatch": true, "distanceType": "COSINE_DISTANCE",
  "indexType": "HNSW", "apiKeyConfigured": true }
```
`storeDimensions` is read from the `embedding` column's type (`null` if the table is missing; then `dimensionsMatch: false`).

### Chunk metadata (written by VectorStoreService in KAN-3, read by RetrievalService and `query_vectors`)

`documentId` (uuid string), `sourceName`, `chunkIndex`, `startOffset`, `endOffset`, `contentHash` (SHA-256 of the chunk), `tenant_id` (`"default"`), `sensitivity_label` (`"internal"`), `allowed_roles` (`["user"]`). No other fields (DATA-14).

### Configuration

Env vars, no defaults, never committed: `DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD`, `TOOLS_DB_USERNAME`, `TOOLS_DB_PASSWORD`, `GEMINI_API_KEY`, `POSTGRES_PASSWORD`.

| Key | Default |
|---|---|
| `rag.chunking.size-tokens` | 512 |
| `rag.chunking.overlap-tokens` | 50 |
| `rag.retrieval.top-k` | 5 |
| `rag.retrieval.similarity-threshold` | 0.75 |
| `rag.retrieval.max-query-tokens` | 512 |
| `rag.retrieval.rate-limit-per-minute` | 30 |
| `rag.generation.temperature` | 0.1 |
| `rag.generation.max-input-tokens` | 2000 |
| `rag.generation.context-budget-tokens` | 8000 |
| `rag.security.boundary-scan-tokens` | 50 |
| `rag.security.injection-density-threshold` | 0.05 |
| `rag.tenant.default-id` | `default` |

Spring AI keys in `application.yml`: Google GenAI API key `${GEMINI_API_KEY}`, chat model `gemini-2.5-flash`, embedding model `gemini-embedding-001` with 768 output dimensions; `spring.ai.vectorstore.pgvector.table-name: document_chunks`, `dimensions: 768`, `index-type: HNSW`, `distance-type: COSINE_DISTANCE`, `initialize-schema: false`. Exact property names are confirmed against the chosen Spring AI version at `/plan`.

## Data flow

**Ingestion (KAN-3, specified here):** file → DocumentLoaderService (type allowlist, Tika text, hidden-text and injection scan, PII redaction, hash) → ChunkingService (512/50 tokens, offsets, chunk and boundary scans, flagged → quarantine) → EmbeddingService (batched, 768 dims) → VectorStoreService (one transaction: delete the document's old chunks, add new ones with metadata) → `document_chunks`.

**Query (KAN-4, specified here):** question → QueryEmbeddingService (≤512 tokens, injection scan, embed) → RetrievalService (top-k 5, ≥0.75, tenant filter in the search, re-check and rescan, audit) → ContextBuilderService (PII/secret scan, isolation delimiters, ≤8,000 tokens) → GenerationService (Gemini 2.5 Flash, temperature 0.1, validator, output scan, fallback) → `{ answer, sources, latencyMs }`.

**Tools (KAN-2, built here):** Claude Code → `.mcp.json` → app jar in `mcp` profile over stdio → `tools/*` → `JdbcTemplate` (read-only) / `PgVectorStore` / `EmbeddingModel` → JSON result back over stdio; audit lines to `logs/`.

## Error handling

- `AppError` subclasses carry a code; the single advice maps them to the org envelope `{ error: { code, message, details }, meta: { requestId } }`. Client mistakes are 4xx, never 500; `server.error.include-stacktrace: never`.
- Tools catch at the tool boundary and return `CODE: short human message`; `DataAccessException` → `DATABASE_UNAVAILABLE`, missing key or provider failure → `EMBEDDING_UNAVAILABLE`.
- Embedding calls retry transient failures (timeouts, 429, 5xx) with backoff 1s, 2s, 4s plus jitter, max 3, each retry logged at WARN.
- Logging: 5xx at ERROR, 4xx at WARN, JSON with `requestId`. Never logged: document or chunk content, query text (SHA-256 only), API keys, passwords, connection strings (DATA-33). Security events (rejected queries, flagged chunks) go to a separate `rag.security` logger with counts and hashes only (DATA-34).
- MCP mode never writes to stdout except protocol messages.

## Testing

### AIDLC-RAG

**`./mvnw verify`** — no Docker, no network; must pass (AC2), with `./mvnw spotless:check`.
- `RagPropertiesTest`: defaults bind; invalid values (overlap ≥ size, threshold > 1, top-k 0) fail validation.
- `InjectionScannerTest`: known phrases flagged; homoglyph, zero-width, base64 and percent-encoded variants flagged (PI-11); clean text not flagged; density computed correctly against 5%.
- `VectorQueryToolTest` (stub `EmbeddingModel`, mocked `VectorStore`): empty / over-512-token query → `VALIDATION_ERROR`; topK 0 and 21 rejected; injection query → `QUERY_REJECTED` and no search made; 31st call in a minute → `RATE_LIMITED`; tenant filter always present in the search request; flagged result content withheld; audit line holds the hash, never the query text.
- `PgVectorHealthToolTest`: status mapping for OK, each DEGRADED cause, and DOWN.
- `EmbeddingModelInfoToolTest`: dimension mismatch → `dimensionsMatch: false`; key presence reported as a boolean only.
- `ErrorAdviceTest` (MockMvc): unknown path → 404 envelope with `X-Request-Id`; malformed JSON → 400 envelope.
- `DocsCompletenessTest` (AC1, AC3): each of the 8 `docs/components/*.md` files has the 7 part headings and a Cross-review notes section; the root `CLAUDE.md` has the sections Stack and versions, Maven commands, PGVector Docker, Config keys, Module map, Chunking defaults, Spring AI invariant; `ingestion/`, `query/`, `tools/` each have a CLAUDE.md.

**`./mvnw verify -P integration`** — Testcontainers `pgvector/pgvector:pg17`, Flyway applied, stub `EmbeddingModel` (no real API calls) (AC4):
- `PgVectorHealthToolIT`: `status: OK`, 768 dims, HNSW present, `chunkCount` equals seeded rows; dropping the index → `DEGRADED`.
- `VectorQueryToolIT`: seeded chunks come back in score order, below-threshold chunks excluded, a chunk with another `tenant_id` never returned, empty store → `count: 0`.
- `EmbeddingModelInfoToolIT`: `storeDimensions: 768`, `dimensionsMatch: true`.
- `McpToolRegistrationIT`: in the `mcp` profile the `ToolCallbackProvider` exposes exactly `check_pgvector`, `query_vectors`, `get_embedding_model_info`.
- `RagToolsRoleIT`: the `rag_tools` role can SELECT but an INSERT fails.

## Out of scope

- Implementing the 8 services (KAN-3, KAN-4).
- REST endpoints (`/api/ingest`, `/api/query`, `/api/documents`) and the `documents` table (KAN-3/KAN-6).
- The full Docker Compose stack with the app, Micrometer metrics (KAN-6).
- Evaluation, RAGAS, CI pipeline (KAN-5).
- Multi-tenancy beyond the single `default` tenant, re-ranking, streaming, UI.
