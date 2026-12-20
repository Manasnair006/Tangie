# WellMind System Architecture

**Document status:** Baseline v1.0 --- implementation architecture\
**Team size:** 3 developers\
**Architecture style:** Modular monolith with clear module boundaries\
**Backend:** Go + Gin\
**Frontend:** React + TypeScript\
**Database:** PostgreSQL\
**Last updated:** 20 December 2026

------------------------------------------------------------------------

## 1. Architecture goals

1.  Deliver an MVP without premature microservices.
2.  Keep Go/Gin as the central API and business-logic boundary.
3.  Make user-owned data access explicit and testable.
4.  Separate domain logic from infrastructure integrations.
5.  Keep AI, Google, maps and notification providers replaceable.
6.  Make local development reproducible with Docker Compose.
7.  Support automated tests, CI/CD and later AWS deployment.
8.  Keep the system understandable to three developers.

### 1.1 Chosen architecture

Use a **modular monolith**: - One deployable Go API initially. - Modules
organized by business capability. - Each module has handler, service and
repository boundaries. - Modules communicate through interfaces or
explicit service calls, not direct cross-module database shortcuts. -
PostgreSQL is the source of truth. - Redis is optional infrastructure,
never the only storage for important user data. - External integrations
are behind adapters. - Background jobs can run as a separate process
from the same codebase later.

Do not introduce microservices until a real scaling, isolation or
team-ownership requirement exists.

------------------------------------------------------------------------

## 2. Technology decisions

  -----------------------------------------------------------------------
  Concern                 Decision                Notes
  ----------------------- ----------------------- -----------------------
  Frontend                React + TypeScript +    Web application
                          Vite                    

  Styling                 Tailwind CSS            Design tokens and
                                                  responsive layout

  Components              shadcn/ui + Radix       Accessible component
                          primitives              foundation

  Routing                 React Router            Route-level protection

  Global state            Redux Toolkit           Only shared client
                                                  state

  API cache               RTK Query               Server state, caching,
                                                  invalidation

  Forms                   React Hook Form + Zod   Client validation;
                                                  server validates again

  Backend                 Go + Gin                REST API

  SQL driver              pgx                     PostgreSQL driver

  Query layer             sqlc recommended        Generated type-safe SQL

  Alternative ORM         GORM                    Use only if team
                                                  prefers ORM conventions

  Migrations              golang-migrate or Atlas One migration tool, not
                                                  both

  Database                PostgreSQL              Source of truth

  Cache/rate limit        Redis                   Add only where needed

  Charts                  Apache ECharts          Accessible chart
                                                  summaries required

  API contract            OpenAPI 3               Versioned API
                                                  specification

  API UI                  Swagger UI / Scalar     Generated from OpenAPI

  AI                      OpenAI API behind       Model and provider must
                          provider adapter        be configurable

  Authentication          OIDC provider           Cognito/Auth0/other

  Search                  PostgreSQL FTS          OpenSearch later if
                          initially               justified

  Files                   S3 in production; local Private objects
                          S3-compatible service   
                          optional                

  Containers              Docker + Compose        Reproducible
                                                  development

  CI                      GitHub Actions          Test, scan, build

  IaC                     Terraform               Introduce after local
                                                  stack is stable

  Hosting                 AWS ECS Fargate         Avoid Kubernetes
                                                  initially

  Static web hosting      S3 + CloudFront         Production frontend

  Database hosting        RDS PostgreSQL          Production

  Secrets                 AWS Secrets Manager     Never commit secrets

  Observability           Structured logs +       Redact sensitive data
                          metrics + error         
                          tracking                
  -----------------------------------------------------------------------

### 2.1 Prisma decision

Prisma is primarily a TypeScript/JavaScript ORM and does not fit
naturally inside the Go API. Do not add a separate Node service just to
use Prisma.

Recommended Go data access: - `pgx` for PostgreSQL connectivity. -
`sqlc` for generated typed query code. - SQL migration files for schema
changes.

This gives the team explicit SQL, predictable queries and compile-time
checking. If the team chooses GORM instead, record that as an ADR and do
not mix two persistence abstractions for the same tables.

### 2.2 Swagger and OpenAI are not alternatives

-   OpenAPI/Swagger documents the HTTP API.
-   OpenAI provides AI capabilities.
-   Maintain OpenAPI as a contract independent of the AI provider.

### 2.3 Easysearch decision

"Easysearch" must be clarified before adoption. If the intention is
Elasticsearch-compatible search, compare OpenSearch and Elasticsearch
based on hosting, licensing, operations and cost. For MVP, use
PostgreSQL full-text search for articles and journal search. Do not
index private journal content into a third-party search system without
explicit consent and a deletion strategy.

------------------------------------------------------------------------

## 3. High-level system context

``` text
Browser
  |
  | HTTPS
  v
CloudFront / ALB (production)
  |
  v
React + TypeScript SPA
  |
  | /api/v1/* REST + optional SSE
  v
Go + Gin API
  |
  +--> Authentication / OIDC validation
  |
  +--> Domain modules
  |      +--> Users
  |      +--> Mood
  |      +--> Journal
  |      +--> Dashboard
  |      +--> Chat / AI
  |      +--> Calendar
  |      +--> Learning
  |      +--> Cycle (opt-in)
  |      +--> Therapist discovery
  |      +--> Notifications
  |
  +--> PostgreSQL (system of record)
  +--> Redis (cache / rate limit / short-lived jobs)
  +--> Private object storage (attachments)
  +--> OpenAI provider adapter
  +--> Google Calendar adapter
  +--> Maps/geocoding adapter
```

The browser never connects directly to PostgreSQL, Redis, S3
credentials, OpenAI or Google refresh tokens.

------------------------------------------------------------------------

## 4. Runtime request flows

### 4.1 Standard API request

1.  Browser sends HTTPS request with authenticated session.
2.  Gin router applies request ID, recovery, CORS, security headers and
    rate limit middleware.
3.  Authentication middleware validates the session/token.
4.  Handler validates path, query and body.
5.  Handler invokes a service method.
6.  Service enforces business rules and calls repository interfaces.
7.  Repository runs parameterized SQL using authenticated user ID.
8.  Service returns a domain result.
9.  Handler maps result to a stable response DTO.
10. Structured logs record route, status, latency and request ID without
    sensitive content.

### 4.2 Mood save flow

``` text
React check-in
  -> POST /api/v1/moods
  -> Auth middleware
  -> Mood handler
  -> Mood service validates score, period, emotions and triggers
  -> Mood repository inserts mood entry and join rows in a transaction
  -> PostgreSQL
  -> Response with created entry
  -> RTK Query invalidates mood history and dashboard summary
```

### 4.3 AI chat flow

``` text
React chat
  -> POST /api/v1/chat/sessions/{id}/messages
  -> Auth + rate-limit middleware
  -> Chat service verifies session ownership
  -> Consent service checks enabled context sources
  -> Context builder retrieves minimum relevant records
  -> Safety pre-check / prompt policy
  -> AI provider adapter
  -> Output safety checks and structured response handling
  -> Persist message only according to retention settings
  -> Stream or return response
```

AI context builder must: - Fetch only data the user has consented to
share. - Apply a bounded date range and token budget. - Prefer summaries
over raw full-history data. - Attach internal source references for
traceability. - Avoid sending account identifiers and unnecessary
personal details. - Never interpret absent data as evidence. - Never
assume calendar event is the cause of a mood. - Never provide model
access to arbitrary SQL or unrestricted tools.

### 4.4 Google Calendar flow

-   OAuth authorization is initiated by backend.
-   Use state and PKCE where supported/appropriate.
-   Request read-only minimum scopes initially.
-   OAuth callback validates state and exchanges code server-side.
-   Refresh token is encrypted and stored server-side.
-   User selects calendars and AI event-context preference separately.
-   Sync uses pagination and sync tokens where supported.
-   Disconnect revokes token when possible and deletes local
    credentials.
-   Handle token expiry, revoked access, quota and provider outage.

------------------------------------------------------------------------

## 5. Backend code architecture

Recommended repository:

``` text
wellmind/
├── apps/
│   └── web/
├── backend/
│   ├── cmd/
│   │   ├── api/
│   │   │   └── main.go
│   │   └── worker/
│   │       └── main.go
│   ├── internal/
│   │   ├── config/
│   │   ├── platform/
│   │   │   ├── database/
│   │   │   ├── redis/
│   │   │   ├── logger/
│   │   │   ├── httpx/
│   │   │   ├── errors/
│   │   │   └── clock/
│   │   ├── middleware/
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   ├── users/
│   │   │   ├── consent/
│   │   │   ├── mood/
│   │   │   ├── journal/
│   │   │   ├── dashboard/
│   │   │   ├── chat/
│   │   │   ├── ai/
│   │   │   ├── calendar/
│   │   │   ├── learning/
│   │   │   ├── cycle/
│   │   │   ├── providers/
│   │   │   └── notifications/
│   │   └── integrations/
│   │       ├── oidc/
│   │       ├── openai/
│   │       ├── googlecalendar/
│   │       ├── objectstorage/
│   │       └── maps/
│   ├── db/
│   │   ├── migrations/
│   │   ├── query/
│   │   └── sqlc/
│   ├── api/
│   │   └── openapi.yaml
│   ├── tests/
│   ├── Dockerfile
│   ├── sqlc.yaml
│   └── go.mod
├── infra/
│   └── terraform/
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE_SCHEMA.md
│   ├── ADR/
│   └── runbooks/
├── .github/
│   └── workflows/
├── docker-compose.yml
├── .env.example
├── Makefile
└── README.md
```

A module can use:

``` text
mood/
├── handler.go       # HTTP transport only
├── service.go       # business rules
├── repository.go    # repository interface
├── postgres.go      # PostgreSQL implementation
├── model.go         # domain types
├── dto.go           # request/response DTOs
├── routes.go        # route registration
└── service_test.go
```

Rules: - Handlers do not contain SQL. - Repositories do not write HTTP
responses. - Services do not depend on Gin context. - Cross-module
access goes through exported service interfaces or carefully defined
repository interfaces. - Avoid a generic "utils" package containing
business logic. - Use context cancellation and timeouts for all I/O. -
Use transactions for multi-table writes. - Use parameterized SQL only.

------------------------------------------------------------------------

## 6. Frontend architecture

``` text
apps/web/
├── public/
├── src/
│   ├── app/
│   │   ├── store.ts
│   │   ├── router.tsx
│   │   └── providers.tsx
│   ├── features/
│   │   ├── auth/
│   │   ├── onboarding/
│   │   ├── mood/
│   │   ├── dashboard/
│   │   ├── journal/
│   │   ├── companion/
│   │   ├── calendar/
│   │   ├── learning/
│   │   ├── cycle/
│   │   ├── providers/
│   │   └── settings/
│   ├── components/
│   │   ├── ui/
│   │   ├── layout/
│   │   ├── feedback/
│   │   └── charts/
│   ├── services/
│   │   ├── baseApi.ts
│   │   └── generated/
│   ├── hooks/
│   ├── lib/
│   ├── types/
│   ├── styles/
│   └── main.tsx
├── tests/
├── package.json
└── vite.config.ts
```

Frontend rules: - RTK Query owns remote/server state. - Redux slices own
genuinely global client state (theme, selected preferences, transient UI
state). - Do not duplicate every API response in normal slices. -
Generate TypeScript API types from OpenAPI where practical. - Keep
access/session credentials out of localStorage where possible; prefer
secure cookie-based session design. - Route guards improve UX but
backend authorization is authoritative. - Use a shared design token
system. - Keep feature components near their feature. - Use Zod for
client-side form feedback; repeat all validation server-side.

------------------------------------------------------------------------

## 7. API conventions

### 7.1 Base URL and versioning

-   Local: `http://localhost:8080/api/v1`
-   Production: `https://api.<approved-domain>/api/v1`
-   Version breaking changes through `/v2` or a documented compatibility
    strategy.
-   Use JSON for standard requests/responses.
-   Use SSE for streaming AI responses if selected.

### 7.2 Naming

-   Resource nouns, plural collections: `/moods`, `/journals`,
    `/chat/sessions`.
-   Use HTTP verbs consistently.
-   Use ISO 8601 timestamps with timezone offsets.
-   Pagination uses `limit` and `cursor` or a consistent page strategy.
-   Filters are documented and validated.
-   Never accept `user_id` as authority from a client request.

### 7.3 Response format

Success example:

``` json
{
  "data": {
    "id": "uuid",
    "mood_score": 4,
    "period": "current",
    "created_at": "2026-12-20T10:30:00Z"
  },
  "meta": {
    "request_id": "req_..."
  }
}
```

Error example:

``` json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Please check the submitted fields.",
    "fields": {
      "mood_score": "Must be between 1 and 10."
    },
    "request_id": "req_..."
  }
}
```

Do not return stack traces, SQL errors, provider secrets or internal
prompts.

### 7.4 Initial endpoints

  Method   Endpoint                         Purpose
  -------- -------------------------------- -------------------------------
  GET      `/health/live`                   Process liveness
  GET      `/health/ready`                  Dependency readiness
  GET      `/users/me`                      Current user profile
  PATCH    `/users/me`                      Update allowed profile fields
  GET      `/consents`                      View consent status
  PUT      `/consents/{purpose}`            Grant/update consent
  DELETE   `/consents/{purpose}`            Revoke consent
  POST     `/moods`                         Create check-in
  GET      `/moods`                         List current user's entries
  GET      `/moods/{id}`                    Get owned entry
  PATCH    `/moods/{id}`                    Update owned entry
  DELETE   `/moods/{id}`                    Delete owned entry
  GET      `/moods/history`                 Date-filtered history
  GET      `/dashboard/summary`             Aggregated dashboard
  POST     `/journals`                      Create entry
  GET      `/journals`                      List/search own entries
  GET      `/journals/{id}`                 Read own entry
  PATCH    `/journals/{id}`                 Update own entry
  DELETE   `/journals/{id}`                 Delete own entry
  POST     `/chat/sessions`                 Create session
  GET      `/chat/sessions`                 List own sessions
  POST     `/chat/sessions/{id}/messages`   Send message
  GET      `/chat/sessions/{id}/messages`   List messages
  DELETE   `/chat/sessions/{id}`            Delete session

Later endpoint groups: `/calendar`, `/learning`, `/cycle`, `/providers`,
`/notifications`, `/integrations/google`, `/files`, `/account/export`,
`/account/deletion`.

### 7.5 API documentation workflow

-   OpenAPI YAML is the API contract.
-   Agree request/response shapes before frontend implementation.
-   Validate OpenAPI in CI.
-   Serve Swagger UI or Scalar only in development/staging or protect it
    in production.
-   Every endpoint documents authentication, authorization, request
    schema, response schema, error codes and examples.
-   Keep generated client types in sync.

------------------------------------------------------------------------

## 8. Authentication and authorization architecture

### 8.1 Recommended model

Use an OIDC provider. Possible choices: - AWS Cognito if AWS integration
and managed identity are priorities. - Auth0 if its developer experience
and features fit the budget. - Another standards-compliant provider only
after team review.

Do not build OAuth authorization server functionality from scratch.

### 8.2 Browser/session approach

Prefer a backend-managed session or secure cookie pattern: -
`HttpOnly` - `Secure` in production - appropriate `SameSite` - CSRF
protection for cookie-authenticated state-changing requests -
short-lived access credentials and refresh rotation as supported by
provider - logout/session revocation

If bearer tokens are used, document token storage, expiry, refresh and
XSS risk. Avoid long-lived tokens in localStorage.

### 8.3 Authorization

-   Authenticate every private API route.
-   Derive internal user ID from validated identity mapping.
-   Every repository query for private data includes owner scope.
-   Check ownership before update/delete.
-   Never trust IDs supplied by client as proof of access.
-   Test IDOR/cross-user access for every resource.
-   Admin access is separate, least-privilege and audited.

------------------------------------------------------------------------

## 9. Data and infrastructure integrations

### 9.1 PostgreSQL

-   Source of truth for account metadata, mood, journal, consent, chat
    metadata and application records.
-   Use transactions for related inserts.
-   Add indexes based on query patterns, not guesswork.
-   Use connection pool limits and query timeouts.
-   Use migrations in version control.
-   Use separate local, test, staging and production databases.
-   Never run destructive migration automatically without
    review/backups.

### 9.2 Redis

Initial valid uses: - Rate-limit counters. - Short-lived OAuth state if
appropriate. - Cache dashboard aggregates only after profiling. -
Short-lived job coordination. - Temporary idempotency keys.

Do not use Redis as the only copy of journal entries, chat messages or
consent records. Define TTL and invalidation for every cache key.
Namespace keys by environment and user where applicable. Do not cache
raw sensitive content unless there is a strong reason and a reviewed
expiry/invalidation policy.

### 9.3 Search / Easysearch

MVP: - PostgreSQL full-text search for curated articles. - Journal
search scoped by owner and performed in PostgreSQL.

Later: - Evaluate OpenSearch/Elasticsearch-compatible service if query
scale, fuzzy search, faceting or indexing requirements justify it. -
Keep source of truth in PostgreSQL. - Index only allowed fields. -
Enforce per-user filtering. - Design deletion propagation and index
rebuilds. - Never assume search index authorization replaces database
authorization.

### 9.4 Object storage

-   Private S3 bucket in production.
-   Random object keys; do not expose user email/name in object path.
-   Server checks ownership before issuing signed URL.
-   Short expiry.
-   File size/type allowlist.
-   Malware scanning where appropriate.
-   Encryption and lifecycle rules.
-   Deletion workflow includes object versions/replicas where
    applicable.

### 9.5 OpenAI adapter

Create an interface such as:

``` go
type AIProvider interface {
    GenerateReply(ctx context.Context, input AIInput) (AIOutput, error)
    StreamReply(ctx context.Context, input AIInput) (<-chan AIStreamEvent, error)
}
```

Implementation considerations: - API key in secret manager/environment,
never browser. - Provider timeout and request budget. - Redact/minimize
input. - Do not log prompt or user text by default. - Store
model/provider/version metadata where needed for debugging without
storing sensitive content unnecessarily. - Evaluate model output against
safety test cases. - Treat model output as untrusted text. - Do not
allow model to make privileged changes without user confirmation. - Have
fallback behavior if provider is unavailable. - Review provider
retention and data controls.

### 9.6 Google Calendar adapter

-   Backend OAuth callback.
-   State verification and PKCE where supported.
-   Minimal read-only scopes.
-   Encrypted refresh token storage.
-   Token refresh and revoke handling.
-   Sync cursor and incremental updates.
-   Provider quotas and retry/backoff.
-   Disconnect removes local token and cached event context.
-   Event details are not automatically available to AI.

### 9.7 Maps and therapist data

-   Geocoding/map provider behind interface.
-   Ask for location only when needed.
-   Support manual area search.
-   Avoid storing precise user coordinates unless necessary.
-   Provider listings require source, last-verified date and status.
-   Do not label credentials verified without evidence.

------------------------------------------------------------------------

## 10. Background jobs

Do not introduce a complex queue for MVP. Start with synchronous flows
where appropriate and a simple worker process for tasks that genuinely
need asynchronous execution.

Potential jobs: - Google Calendar incremental sync. - Email
notifications. - Weekly user-requested summary. - Attachment scanning. -
Data export. - Account deletion. - Search index update. - Cleanup of
expired OAuth state and temporary objects.

Each job needs: - Unique job ID. - Idempotent behavior. - Retry policy
with bounded attempts. - Dead-letter/error visibility. - Timeout. - User
ownership and consent validation at execution time. - No sensitive
payloads in logs.

------------------------------------------------------------------------

## 11. Observability and operations

### Logs

-   Structured JSON.
-   Request ID and trace/correlation ID.
-   Route, status, duration, deployment version.
-   No raw journal, chat, mood description, OAuth token or cycle data.

### Metrics

-   Request rate, error rate, latency.
-   Database pool usage and slow queries.
-   Redis availability and latency.
-   AI provider latency, error and token/cost usage without logging
    content.
-   Job success/failure.
-   Authentication failures and rate-limit events.

### Alerts

-   API error spike.
-   Readiness failure.
-   Database unavailable.
-   High p95 latency.
-   AI spend/budget threshold.
-   Failed backups.
-   Repeated job failures.

### Health endpoints

-   Liveness checks process health only.
-   Readiness checks critical dependencies with bounded timeouts.
-   Do not reveal secrets or internal topology.

------------------------------------------------------------------------

## 12. Testing strategy

### Backend

-   Unit tests for service/domain logic.
-   Repository integration tests against disposable PostgreSQL.
-   API tests for status codes and response contracts.
-   Authorization tests using two different users.
-   Migration test from an empty database.
-   Provider adapter tests using mocks/fakes.
-   Timeout, retry and provider-failure tests.

### Frontend

-   Component tests for controls and forms.
-   Feature tests for mood/journal flows.
-   API mocking for error/loading states.
-   End-to-end tests for sign-in, mood save, journal CRUD and ownership.
-   Accessibility checks.

### AI

-   Versioned evaluation cases for empathy, uncertainty, diagnosis
    avoidance, crisis handling, prompt injection and privacy boundaries.
-   Verify context is absent when consent is off.
-   Verify AI cannot retrieve another user's data.
-   Verify output does not reveal system prompts or secrets.
-   Human review before release.

### Security

-   IDOR tests.
-   CSRF/XSS checks as relevant to session architecture.
-   SQL injection prevention through parameterized queries.
-   CORS allowlist.
-   Rate limits.
-   Secret scanning and dependency scanning.
-   File upload validation.
-   OAuth state/redirect validation.

------------------------------------------------------------------------

## 13. Environments and configuration

Environments: - `local` - `test` - `staging` - `production`

Configuration via environment variables or secret manager, not hardcoded
values.

Example `.env.example` (placeholders only):

``` dotenv
APP_ENV=local
HTTP_ADDR=:8080
WEB_ORIGIN=http://localhost:5173

DATABASE_URL=postgres://wellmind:wellmind_dev@localhost:5432/wellmind?sslmode=disable
REDIS_URL=redis://localhost:6379/0

OIDC_ISSUER_URL=
OIDC_CLIENT_ID=
OIDC_CLIENT_SECRET=
OIDC_REDIRECT_URL=http://localhost:8080/api/v1/auth/callback

OPENAI_API_KEY=
OPENAI_MODEL=

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URL=

S3_BUCKET=
AWS_REGION=
```

Never commit `.env`. Commit `.env.example` with empty placeholders.
Validate required configuration at startup. Fail fast if production
configuration is missing.

------------------------------------------------------------------------

## 14. Docker and local development

Docker Compose should provide: - PostgreSQL. - Redis (optional
initially). - Go API. - React dev server can run on host or as a Compose
service. - Optional local object-storage emulator only if file features
are in scope.

Requirements: - Health checks. - Named volumes for local persistence. -
Non-production credentials only. - Migrations run explicitly or through
a controlled startup command. - One documented command to start and one
to stop. - Seed script uses synthetic demo data only.

Do not run Terraform against production as part of a normal developer
startup.

------------------------------------------------------------------------

## 15. CI/CD and AWS target architecture

### CI pipeline

1.  Checkout.
2.  Setup Go and Node versions pinned by repository.
3.  Format and lint.
4.  Run backend unit tests.
5.  Run frontend tests/typecheck.
6.  Validate OpenAPI.
7.  Run migration tests.
8.  Dependency and secret scanning.
9.  Build Docker image.
10. Container vulnerability scan.
11. Publish build artifact/image on approved branch.

### CD pipeline

1.  Deploy to staging.
2.  Apply reviewed infrastructure changes separately.
3.  Run migration job with backup/rollback plan.
4.  Deploy ECS service.
5.  Run health/smoke tests.
6.  Promote to production with approval.
7.  Monitor and rollback on failed health checks.

### AWS target

-   Route 53: DNS if domain is hosted there.
-   CloudFront: frontend delivery.
-   S3: static frontend and private attachments (separate
    buckets/policies).
-   ALB: backend ingress.
-   ECS Fargate: Go API and optional worker.
-   ECR: container registry.
-   RDS PostgreSQL: database.
-   ElastiCache Redis: cache if required.
-   Secrets Manager: credentials.
-   CloudWatch: logs/metrics/alarms.
-   Terraform: infrastructure definitions.
-   WAF: evaluate for public-facing production deployment.

Start with a low-cost development/staging plan. Set AWS budgets and
alerts before provisioning. Do not provision every target service on day
one.

------------------------------------------------------------------------

## 16. Deployment and recovery

-   Database backups enabled and restore tested.
-   Define RPO/RTO before production.
-   Keep migrations backward-compatible where possible.
-   Use expand-migrate-contract for risky schema changes.
-   Deploy app version compatible with current schema.
-   Keep previous container image available for rollback.
-   Do not assume rollback reverses a destructive database migration.
-   Document provider outage behavior.
-   Document incident owner and communication channel.

------------------------------------------------------------------------

## 17. Architecture Decision Records (ADR)

Create one ADR per consequential decision:

-   ADR-001: Modular monolith.
-   ADR-002: Go data layer: sqlc/pgx vs GORM.
-   ADR-003: OIDC provider and browser session model.
-   ADR-004: OpenAI provider and context/retention policy.
-   ADR-005: Google Calendar scopes and sync design.
-   ADR-006: Search strategy: PostgreSQL FTS first, OpenSearch later.
-   ADR-007: File storage and upload scanning.
-   ADR-008: Redis use and cache invalidation.
-   ADR-009: AWS hosting and deployment model.
-   ADR-010: Data retention, export and deletion.

ADR template:

``` markdown
# ADR-NNN: Decision title

- Status: Proposed / Accepted / Superseded
- Date:
- Owners:

## Context
What problem are we solving?

## Options
What alternatives were considered?

## Decision
What did we choose?

## Consequences
Benefits, trade-offs, risks and migration impact.

## Review trigger
What new evidence would cause us to revisit this?
```

------------------------------------------------------------------------

## 18. Definition of done

A feature is done only when: - Acceptance criteria are met. - API
contract is updated. - Authorization is tested. - Validation and error
states exist. - Loading/empty states exist. - Unit/integration tests
pass. - Accessibility basics are checked. - Logs do not expose sensitive
content. - Documentation is updated. - Another team member has reviewed
the PR. - Feature is merged to the integration branch and deployed to
the agreed environment.
