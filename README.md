# rag-api

[![ci-develop](https://github.com/jesusjbriceno/rag-api/actions/workflows/ci-develop.yml/badge.svg?branch=develop)](https://github.com/jesusjbriceno/rag-api/actions/workflows/ci-develop.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A standalone, multi-client RAG service behind a stable, authenticated HTTP contract.

`rag-api` ingests text documents, splits them into chunks, generates embeddings and serves semantic retrieval — all self-hosted, with no content sent to an external model provider. It runs as a small container stack: a .NET 10 API, PostgreSQL with pgvector, a CPU-only `llama.cpp` embedding runtime with a pinned Qwen3 model, and a React admin UI. Multiple service clients share the deployment with credentials issued, rotated and revoked per client.

Status: **early development (`0.x`)**. The API is versioned under `/api/v1` and published as an OpenAPI 3.1 document in [`docs/api/Rag.Api.json`](docs/api/Rag.Api.json).

## Features

- **Self-hosted embeddings** — `llama.cpp` served locally from a pinned, SHA-256-verified Qwen3-Embedding-0.6B GGUF (1024 dimensions); no external embedding API.
- **Multi-client by design** — every collection belongs to a service client; clients authenticate with short-lived JWTs exchanged from a key id and secret, and can only read or query their own collections.
- **Simple ingestion and retrieval API** — create collections, submit text documents, poll operation status and run semantic search across one or more collections.
- **Resumable historical ingestion** — a separate upload plane (reserve, upload, commit) with checksum verification and progress telemetry for bulk backfills.
- **Windows import companion** — a standalone CLI that extracts text locally from `docx`, `md`, `pdf` and `txt` files in a folder snapshot, submits it through the API and keeps source paths on the machine.
- **Administration plane and UI** — client, credential and audit management behind a configuration-gated `/api/v1/admin` group that requires signed assertions and request proofs, plus a React admin UI intended to sit behind an access proxy.
- **Operations included** — liveness and readiness probes, idempotent migrations, an operator CLI, a backup script, and signed multi-arch images with SPDX SBOMs and SLSA provenance.

## Architecture

| Component | Project | Role |
| --- | --- | --- |
| API | `src/Rag.Api` | HTTP endpoints, JWT issuance and authorization, OpenAPI contract |
| Application / Domain | `src/Rag.Application`, `src/Rag.Domain` | Use cases, validation, chunking, ownership rules |
| Infrastructure | `src/Rag.Infrastructure` | PostgreSQL/pgvector persistence, migrations, embedding client, content store |
| Operator CLI | `src/Rag.Operator` | Migrations, credential issue/rotate/revoke, collection ownership repair |
| Historical loader | `src/Rag.HistoricalLoader.*` | Resumable bulk upload plane |
| Import companion | `src/Rag.Companion` | Windows CLI for one-time local snapshot imports |
| Admin UI | `apps/admin-ui`, `src/Rag.AdminApp*` | Administrative surface (served by the AdminApp host) |

Runtime topology in the Compose adapter: `rag-postgres` (pgvector/pg16), `rag-model-download` (one-shot verified GGUF fetch), `rag-llama-cpp` (CPU-only embedding server), `rag-migrate` (one-shot EF Core migrations), `rag-api`, and `rag-adminapp`. The pinned model, artifact hash and embedding parameters are documented below and in the deployment guide.

## Quick start (local, loopback only)

Requirements: Docker Compose. For development outside containers you also need the .NET SDK pinned in `global.json` (10.0.111, `rollForward: latestFeature`) and Node 22 for the admin UI.

1. Copy the example environment and replace the two JWT placeholder values with a matching RSA key pair. The API refuses to start with the placeholders or with a private key that does not match a listed public key.

   ```bash
   cp .env.example .env
   openssl genrsa -out jwt-private.pem 2048
   openssl rsa -in jwt-private.pem -pubout -out jwt-public.pem
   ```

   Put the private PEM in `JWT__CURRENT_SIGNING_KEY__PRIVATE_KEY_PEM` and the public PEM in `JWT__VALIDATION_KEYS__0__PUBLIC_KEY_PEM` (same key id in both `KEY_ID` values; use a quoted multi-line value in `.env`), then remove the temporary key files.

2. Start the stack. The first run downloads and verifies the embedding model, then runs migrations and starts the API.

   ```bash
   docker compose --env-file .env -f compose.coolify.yaml -f compose.dev.yaml up --build -d
   ```

   In this overlay the API is published only on `127.0.0.1:8080`. Confirm readiness:

   ```bash
   curl -s http://127.0.0.1:8080/api/v1/health/ready
   ```

3. Issue a credential for a service client. The operator prints a `KeyId`, a `ServiceClientId` and a `Secret`; the secret is shown once.

   ```bash
   docker compose --env-file .env -f compose.coolify.yaml -f compose.dev.yaml \
     run --rm rag-migrate issue demo-client
   ```

4. Exchange the credential for an access token, create a collection, ingest a document and wait for the operation to complete.

   ```bash
   API=http://127.0.0.1:8080

   TOKEN=$(curl -s -X POST "$API/api/v1/auth/token" \
     -H 'Content-Type: application/json' \
     -d '{"keyId":"<KEY_ID>","secret":"<SECRET>"}' | jq -r .access_token)

   COLLECTION=$(curl -s -X POST "$API/api/v1/collections" \
     -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
     -d '{"name":"demo"}' | jq -r .id)

   curl -s -X POST "$API/api/v1/collections/$COLLECTION/ingestions:txt" \
     -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
     -d '{"file_name":"notes.txt","content":"Troya was an ancient city...","external_reference":"demo-1"}'
   ```

   The ingestion responses and operation status are in the OpenAPI contract; poll `GET /api/v1/collections/{collectionId}/operations/{operationId}` until the operation completes.

5. Run a semantic search over the collection.

   ```bash
   curl -s -X POST "$API/api/v1/retrieval:search" \
     -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
     -d "{\"collection_ids\":[\"$COLLECTION\"],\"query\":\"ancient city\",\"top_k\":5}"
   ```

## API overview

The committed contract is [`docs/api/Rag.Api.json`](docs/api/Rag.Api.json) (OpenAPI 3.1; no `servers` entry, the base URL is environment-supplied). Health routes are anonymous; all data routes require a bearer JWT and tokens carrying a scope claim are rejected on the public plane.

| Area | Routes |
| --- | --- |
| Health | `GET /api/v1/health/live`, `GET /api/v1/health/ready` |
| Authentication | `POST /api/v1/auth/token` (key id + secret → short-lived JWT) |
| Collections | `POST /api/v1/collections`, `GET /api/v1/collections` |
| Ingestion | `POST /api/v1/collections/{collectionId}/ingestions:txt` |
| Operations | `GET /api/v1/collections/{collectionId}/operations/{operationId}` |
| Retrieval | `POST /api/v1/retrieval:search` |
| Historical uploads | `POST /api/v1/historical/collections/{collectionId}/uploads`, `PUT /api/v1/historical/uploads/{uploadId}/content`, `POST /api/v1/historical/uploads/{uploadId}:commit`, `GET /api/v1/historical/uploads/{uploadId}`, `GET /api/v1/historical/collections/{collectionId}/operations/{operationId}` |
| Admin (gated) | `/api/v1/admin/clients`, `/clients/{clientId}`, `/clients/{clientId}/credentials`, `/credentials/{credentialId}`, `/credentials/{credentialId}/rotate`, `/credentials/{credentialId}/revoke`, `/audit` |

The admin route group is mapped only when `AdminPlane:Enabled=true`, and every route requires the `AdminPlane` policy (signed assertion plus request proof; see [client administration](docs/deployment/client-administration.md)). The historical upload routes are used by the Windows companion.

## Configuration

All configuration is supplied through environment variables; no hostname, provider or ingress product is baked into the code. The deployment contract is [docs/deployment/environment-contract.md](docs/deployment/environment-contract.md), and [`.env.example`](.env.example) lists the values needed for a local stack:

- PostgreSQL: `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` (mapped to `ConnectionStrings__Rag` in Compose).
- JWT identity: `JWT__ISSUER`, `JWT__AUDIENCE`, the current signing key (`JWT__CURRENT_SIGNING_KEY__KEY_ID`, `JWT__CURRENT_SIGNING_KEY__PRIVATE_KEY_PEM`) and one or more validation keys (`JWT__VALIDATION_KEYS__<n>__KEY_ID`, `JWT__VALIDATION_KEYS__<n>__PUBLIC_KEY_PEM`).
- Admin plane (optional): `AdminPlane:Enabled`, `AdminAssertion`, `AdminAppAuth`, `AdminAudit`, `AdminOperations`.
- Embedding runtime: `LlamaCpp__BaseUrl`; the model is fixed for this build.

JWT signing keys are rotated by overlapping validation keys before switching the signer; the sequence is in the [Coolify deployment guide](docs/deployment/coolify.md#jwt-key-rotation). PEM values and machine-proof secrets are deployment secrets and never belong in the repository.

## Embedding runtime

| Property | Value |
| --- | --- |
| Provider | `llama.cpp` (CPU-only, started offline with a local model file) |
| Model | `hf://Qwen/Qwen3-Embedding-0.6B-GGUF@370f27d7550e0def9b39c1f16d3fbaa13aa67728/Qwen3-Embedding-0.6B-Q8_0.gguf` |
| Artifact SHA-256 | `06507c7b42688469c4e7298b0a1e16deff06caf291cf0a5b278c308249c3e439` |
| Dimensions | `1024` |

The one-shot downloader fetches the pinned artifact over HTTPS, verifies its size and SHA-256, publishes the GGUF atomically and writes a provenance manifest. `llama.cpp` mounts the model read-only and runs with `--embedding --pooling last --embd-normalize 2 --device none`. There is no fallback to another runtime or model for this build; the migration that introduced the profile is a forward-only empty-data cutover.

## Development

```bash
dotnet build Rag.sln
dotnet test Rag.sln

# Admin UI
npm --prefix apps/admin-ui ci
npm --prefix apps/admin-ui test -- --run
npm --prefix apps/admin-ui run build
```

Integration tests start a disposable `pgvector/pgvector:pg16` container, so Docker must be available; build the admin UI before running the .NET tests, because the AdminApp static-file tests read `apps/admin-ui/dist`. The API JSON contract can be regenerated with:

```bash
ASPNETCORE_ENVIRONMENT=OpenApiGeneration dotnet build src/Rag.Api/Rag.Api.csproj
```

The Compose definitions and CI scripts have their own Python and shell checks in `.github/workflows/ci-pr.yml` and `scripts/`.

## Deployment

`compose.coolify.yaml` plus `compose.dev.yaml` are the included deployment adapter. In summary: deploy the Compose stack without public ports, set the secrets listed above, pin immutable image tags or digests, and route only the admin surface through an access-protected proxy while client workloads reach the API over a private network. Full runbooks:

- [Environment contract](docs/deployment/environment-contract.md) — what any deployment must provide versus what this repository owns.
- [Coolify deployment guide](docs/deployment/coolify.md) — secrets, image pinning/rollback, JWT key rotation, backup and recovery.
- [AdminApp runbook](docs/deployment/adminapp-mvp.md) — public admin hostname, access proxy and AdminApp configuration.
- [Historical import companion](docs/historical-import-companion.md) — build, config and operation of the Windows CLI.
- [Backup contract](scripts/backup-rag.sh) — `scripts/backup-rag.sh <backup-id> <output-directory> <content-directory>`.

### Image publication

Three least-privilege GitHub Actions workflows publish verified images to GHCR:

| Workflow | Trigger | Result |
| --- | --- | --- |
| `ci-pr.yml` | Pull request | Build + test gate only; no publish, no SonarQube |
| `ci-develop.yml` | Push to `develop` | Build/test, optional SonarQube, then `develop-<sha>` pre-release images |
| `ci-release.yml` | Semver tag `v*` | Build/test, then immutable `vX.Y.Z` images and a GitHub Release (`-rc.N` are pre-releases) |

Every `linux/amd64` and native `linux/arm64` image is Trivy-scanned (HIGH/CRITICAL blocks publication), keyless-signed with cosign, and carries an SPDX SBOM plus SLSA provenance; the ordinary immutable tag is a signed multi-platform OCI index. Verify a release image before deploying it:

```bash
IDENTITY="https://github.com/jesusjbriceno/rag-api/.github/workflows/ci-release.yml@refs/tags/v0.2.1"
IMAGE="ghcr.io/jesusjbriceno/rag-api:v0.2.1"

cosign verify \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity "$IDENTITY" "$IMAGE"

cosign verify-attestation --type spdxjson \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity "$IDENTITY" "$IMAGE"
```

For `develop-<sha>` images, use `--certificate-identity "https://github.com/jesusjbriceno/rag-api/.github/workflows/ci-develop.yml@refs/heads/develop"` against the matching tag. Rollback sets `RAG_API_IMAGE_REFERENCE` and `RAG_OPERATOR_IMAGE_REFERENCE` back to the previous verified tag or index digest and redeploys; `pull_policy: always` means a failed pull never falls back to a local build.

## Project layout

```
src/                  .NET projects (API, domain/application, infrastructure, operator, companion, admin app)
apps/admin-ui/        React 18 + Vite admin interface
tests/                unit, integration, companion and historical-loader test projects
docs/                 API contract, deployment guides, companion docs, historical ingestion notes
openspec/             change specifications and decision records
scripts/              backup and Compose/publication validation scripts
compose.coolify.yaml  deployment adapter (base)
compose.dev.yaml      local-only overlay (loopback API port, build targets)
Dockerfile            multi-target build (api, operator, admin)
```

## License

[MIT](LICENSE). The pinned embedding model is downloaded at deploy time and distributed under its own model card terms.
