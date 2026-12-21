# Wreckr

> **Status: v1.0 — Completed reference implementation & portfolio project.** Active feature development is wrapped up.

**Break your backend before production does.**

Wreckr is a production scenario testing tool for backend systems. It simulates real-world failure scenarios like load spikes, race conditions, duplicate transactions, broken idempotency, retry storms, and weak rate limiting from the outside.

Unlike unit tests, Wreckr tests a system over HTTP under production-like pressure. The tested backend can be written in Go, C#, Java, Node.js, Python, or any other stack.

## v1.0 Feature Highlights

This repository contains a complete v1.0 control plane, runner engine, CLI, and operational dashboard:

- Go scenario engine and black-box HTTP runner
- Traffic modes:
  - `race` — barrier-synchronized goroutines for detecting race conditions and broken idempotency
  - `retry_storm` — repeated attempt loops with configurable backoff
  - `load`, `burst`, and `spike` — concurrent iteration execution (currently share the same parallel executor)
- Optional request-rate pacing with `traffic.rate_per_second`
- Response and probe-based business invariants (`response_count`, `http_probe` with JSON path assertions)
- Latency/error/status reports and threshold checks (`max_error_rate`, `p95_ms`)
- HTTP API for scenarios, immutable scenario versions, targets, runs, reports, event timelines, live SSE event streams, run cancellation, and DB-aggregated Prometheus `/metrics`
- Target management for defining reusable backend environments
- Pluggable storage behind one interface (in-memory and PostgreSQL with SQL migrations)
- S3-compatible object storage (MinIO in Docker Compose) for offloading run report JSON artifacts
- Redis + Asynq background worker orchestration with durable cancellation and retry/dead-letter timeline events
- Run guardrails for concurrency, request rate, duration, request body size, and target allowlists
- k6 script compiler **and** optional `K6Runner` execution engine (`WRECKR_RUNNER_ENGINE=k6`)
- CLI runner for standalone local scenario execution (supports env var expansion in local files only)
- Intentionally vulnerable demo API for reproducing checkout idempotency races and login bursts
- Next.js 15 dashboard with visual scenario builder (alongside JSON/YAML editors), target management, run console, live SSE event timeline, failure/report metrics, and raw JSON view
- GitHub Actions CI for backend tests/vet, frontend build, and Docker Compose config validation
- Full local Docker Compose stack (API, worker, demo target, Postgres, migrations, Redis, MinIO, Prometheus, web)
- 13 Architecture Decision Records (ADRs) documenting key design choices

### Scope & Security Note

Wreckr v1.0 is designed for **local and controlled test environments**. Multi-tenant authentication, KMS-backed secrets management, audit logs, production-grade SSRF hardening (beyond URL/host allowlists and literal metadata blocking), and non-HTTP protocol adapters (gRPC, Kafka, NATS, etc.) are intentionally out of scope for v1.0.

## Quick Start

Run the intentionally vulnerable demo API:

```bash
go run ./examples/demo-api/cmd
```

In another terminal, run a production-style idempotency race scenario:

```bash
go run ./apps/api/cmd/wreckr run ./examples/scenarios/checkout-idempotency-race.json
```

Expected result: the scenario fails because the demo API creates duplicate orders for simultaneous checkout requests.

Compile a scenario into an inspectable k6 script:

```bash
go run ./apps/api/cmd/wreckr compile-k6 -o checkout-race.js ./examples/scenarios/checkout-idempotency-race.json
```

Run the generated script with k6 if it is installed locally:

```bash
k6 run checkout-race.js
```

Run the Wreckr API:

```bash
go run ./apps/api/cmd/api
```

Health check:

```bash
curl http://localhost:8080/healthz
```

The API process creates runs by enqueueing Redis/Asynq jobs. For API-created run execution, run Redis and the worker as well:

```bash
docker compose up --build api worker redis postgres migrate demo-api web
```

Then open the dashboard at:

```text
http://localhost:3000
```

Use PostgreSQL storage instead of memory:

```bash
docker compose up -d postgres
docker compose run --rm migrate
WRECKR_STORE=postgres go run ./apps/api/cmd/api
```

Run the full Docker Compose stack locally:

```bash
docker compose up --build
```

## Run Guardrails

The API validates every scenario before it is stored or executed. Configure safety limits with environment variables:

```bash
WRECKR_MAX_CONCURRENCY=1000
WRECKR_MAX_REQUEST_RATE_PER_SECOND=5000
WRECKR_MAX_RUN_DURATION_SECONDS=300
WRECKR_MAX_REQUEST_BODY_BYTES=1048576
WRECKR_TARGET_ALLOWLIST=api.example.com,*.internal.example.com
WRECKR_ALLOW_METADATA_TARGETS=false
```

The configured request-rate limit caps outgoing traffic even when a scenario omits `traffic.rate_per_second`; set `traffic.rate_per_second` when a scenario should run below that cap. Absolute request URLs are rejected unless they match the target or the configured allowlist.

## Example Scenario

```json
{
  "version": 1,
  "name": "checkout-idempotency-race",
  "target": {
    "base_url": "http://localhost:9090"
  },
  "traffic": {
    "type": "race",
    "concurrency": 2,
    "iterations": 1
  },
  "setup": [
    {
      "name": "reset-demo-state",
      "method": "POST",
      "path": "/reset",
      "expect": {
        "status": [200]
      }
    }
  ],
  "requests": [
    {
      "name": "checkout",
      "method": "POST",
      "path": "/checkout",
      "headers": {
        "Idempotency-Key": "same-key-123"
      },
      "json": {
        "userId": "user-123",
        "sku": "item-abc",
        "quantity": 1
      },
      "expect": {
        "status": [201, 409]
      }
    }
  ],
  "invariants": [
    {
      "name": "only-one-order-created",
      "type": "http_probe",
      "method": "GET",
      "path": "/orders?userId=user-123&sku=item-abc",
      "expect": {
        "json_path": "$.count",
        "equals": 1
      }
    }
  ]
}
```

## Architecture Direction

```text
Next.js dashboard
        |
Go API -------------- PostgreSQL
        |
Redis + Asynq
        |
Runner worker ------- Object storage
        |
k6 runner/compiler (local/Docker today; Kubernetes Jobs out of scope for v1.0)
        |
Target backend
```

See [docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md) for the staged implementation plan.

See [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) for the current implementation state, known gaps, and recommended next milestones.

## Documentation Reference

- **[Architectural Decisions (ADRs)](docs/DECISIONS.md):** An index of important architectural and product decisions (each migrated to individual detailed ADRs in `docs/ADR/`).
- **[Database Schema & Persistence](docs/DATABASE.md):** Detailed guide on the PostgreSQL store, tables, indexes, and migrations.
- **[Run Guardrails & Security](docs/GUARDRAILS.md):** Technical details on the security and traffic rate-limiting validation layers.
- **[Object Storage & DB Offloading](docs/OBJECT_STORAGE.md):** Architectural guide on using S3-compatible Blob Stores to archive large test report artifacts.
- **[k6 Execution & Compiler](docs/K6_INTEGRATION.md):** Detailed overview of compiling Wreckr JSON scenarios to JavaScript-based k6 scripts and execution.

