---
paths:
  - "apps/api/**"
  - "packages/shared/**"
  - "server/**"
  - "backend/**"
---

# Node.js Backend Rules

## Technology Stack

- Runtime: Node.js LTS
- Language: TypeScript with strict mode
- Framework: Express or Fastify
- ORM: Prisma or a repository-specific equivalent
- Database: PostgreSQL
- Authentication: short-lived JWT access tokens plus refresh-token rotation, or an approved provider
- Validation: Zod
- API logging: structured JSON logging
- API documentation: OpenAPI/Swagger
- Background jobs: BullMQ and Redis when required
- Real-time communication: Socket.IO only when an HTTP API is insufficient
- Testing: Vitest or Jest and Supertest

## Module Structure

Use feature modules with clear responsibilities:

```text
src/modules/users/
├── dto/
├── users.controller.ts
├── users.service.ts
├── users.repository.ts
├── users.routes.ts
├── users.schema.ts
└── users.types.ts
```

- Routes bind HTTP paths, verbs, middleware, and controllers.
- Controllers read validated input, invoke services, and map failures to HTTP responses.
- Services implement business rules and orchestration.
- Repositories contain persistence and database queries.
- Schemas define runtime validation and DTO contracts.
- Middleware handles authentication, authorization, rate limiting, logging, and request setup.
- Jobs contain repeatable or asynchronous work only.
- The service layer must not depend on Express or HTTP objects.

## API Design

- Prefix routes with `/api/v1`.
- Use plural resource names.
- Use nouns for resources and HTTP verbs for actions.
- Use query parameters for filtering, sorting, search, and pagination.
- Use JSON request and response bodies.
- Standardize paginated data:

```json
{
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 0,
    "totalPages": 0
  }
}
```

- Standardize errors:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request",
    "details": [],
    "requestId": "uuid"
  }
}
```

- Use `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`, and `503` where appropriate.
- Return `201` after creation and `204` after successful operations with no body.
- Never return raw database errors or stack traces.
- Use idempotency keys for retriable writes.
- Add `Cache-Control`, `ETag`, or `Vary` only after determining cache semantics.

## Validation

- Validate body, params, query, and used headers.
- Strip or reject unknown fields according to schema policy.
- Validate file type and size independently of filenames.
- Trim and normalize strings deliberately.
- Return field-specific validation details without exposing sensitive values.
- Use Zod at module boundaries and in middleware.

## Authentication and Authorization

- Hash passwords with Argon2id or bcrypt using an approved cost.
- Never store or log plaintext passwords or refresh tokens.
- Store refresh tokens securely and rotate them on use.
- Revoke refresh tokens and sessions on password reset or account compromise.
- Verify every protected route independently.
- Use resource-level authorization, not only role checks.
- Implement scopes or permissions for privileged operations.
- Enforce account, tenant, and organization boundaries in every query.
- Expire access tokens and implement reliable refresh behavior.
- Add CSRF protection when browser-cookie authentication is used.
- Use CORS allowlists in production.

## Database

- Use migrations for every schema change.
- Define primary keys, foreign keys, indexes, uniqueness constraints, and cascades explicitly.
- Use transactions for multi-write operations.
- Use optimistic locking or version checks for conflicting updates.
- Prevent N+1 queries and verify plans for expensive operations.
- Add indexes for real filters, sorts, joins, and foreign keys.
- Never expose ORM entities directly if the DTO differs.
- Use soft deletion or archive tables only when a requirement needs it.
- Use tenant checks or tenant schemas for multi-tenancy.
- Do not run destructive migrations without backups and a tested rollback.

## Server Configuration

- Load environment variables through a validated configuration module.
- Fail startup when required environment variables are missing.
- Use `.env.example`; never commit `.env`.
- Support `development`, `test`, `staging`, and `production`.
- Bind explicitly to `HOST` and `PORT`.
- Implement graceful shutdown.
- Close database pools, queues, timers, and connections during shutdown.
- Set request timeout, body size, and rate-limit defaults.
- Add `/health/live` and `/health/ready`.
- Use UTC internally and ISO 8601 strings at API boundaries.

## Logging and Observability

- Log timestamp, level, service, environment, requestId, method, path, status, duration, and authorized user context.
- Never log passwords, tokens, cookies, authorization headers, credit cards, or secrets.
- Redact sensitive fields before logging.
- Use one request ID for the complete request lifecycle.
- Emit metrics for latency, errors, queue depth, and external calls.
- Use distributed tracing when requests cross processes.
- Centralize and alert on failures; do not silently swallow exceptions.

## Error Handling

- Use custom application errors mapped by centralized error middleware.
- Do not expose implementation details or sensitive values.
- Include `requestId` for support and log correlation.
- Every async operation must define loading or in-progress, success, failure, cancellation, and timeout behavior.

## Security

- Configure HTTPS-only communication in production.
- Restrict API endpoints with authentication and authorization.
- Rate-limit authentication, password reset, and expensive endpoints.
- Prevent brute-force attacks and account enumeration.
- Add CSP, HSTS, frame protections, and strict referrer policy headers.
- Configure CORS narrowly.
- Limit request and file-upload sizes.
- Scan dependencies and audit regularly.
- Never use `eval`, dynamic imports of untrusted input, or shell interpolation with user data.
- Run untrusted commands with allowlisted arguments and no shell.
- Prevent SQL injection with parameterized queries or ORM APIs.
- Use secrets managers or environment injection in deployments.
- Capture and remove personal data according to policy.

## Performance

- Paginate list endpoints.
- Index frequently queried fields.
- Avoid loading unused relations.
- Add caching for expensive, stable reads.
- Use queues for slow or retryable work.
- Compress large HTTP responses when appropriate.
- Enforce timeout budgets for external services.
- Close and reuse database and HTTP connections.
- Measure before adding caches or workers.

## Testing

- Test pure functions and services.
- Test API validation, authentication, authorization, not-found paths, and status codes.
- Test database constraints and migrations.
- Use test transactions or isolated test databases.
- Use factories or builders for fixtures.
- Mock external services only at integration boundaries.
- Test retry and timeout behavior for jobs and external calls.
- Run tests serially when they share state.

## Scripts

Expose standard scripts where applicable:

```json
{
  "dev": "Start development",
  "build": "Create production build",
  "start": "Start the built app",
  "lint": "Run linters",
  "format": "Format source",
  "typecheck": "Run TypeScript checking",
  "test": "Run tests"
}
```

Also expose migration and seed scripts when applicable.
