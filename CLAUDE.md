# Claude Full-Stack Project Instructions

## Scope

These instructions apply to all Node.js backend and React Native code in this workspace.

- Build production-ready, maintainable, accessible, secure, and testable applications.
- Prefer small, focused implementations over speculative abstractions.
- Keep the mobile app, backend API, shared contracts, and configuration separate.
- Do not invent product requirements or expose placeholder behavior as complete functionality.
- Never commit secrets, credentials, private keys, or real personal data.

## Modular Rules

Read and apply the appropriate stack-specific rules:

- Backend rules: @./.claude/rules/backend.md
- Mobile rules: @./.claude/rules/mobile.md

The rule files are also scoped to their relevant paths under the recommended monorepo layout.

## Recommended Repository Structure

For a monorepo:

```text
/
├── apps/
│   ├── api/                 # Node.js backend
│   │   ├── src/
│   │   ├── prisma/
│   │   ├── test/
│   │   └── package.json
│   └── mobile/              # React Native app
│       ├── src/
│       ├── assets/
│       ├── test/
│       ├── android/
│       ├── ios/
│       ├── App.tsx
│       ├── index.js
│       └── package.json
├── packages/
│   ├── shared/
│   │   └── src/
│   └── config/
├── docs/
├── scripts/
├── .env.example
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
├── tsconfig.base.json
└── README.md
```

For separate repositories, preserve the equivalent separation and naming.

## Naming and File Conventions

- Use descriptive English names.
- Use `kebab-case` for files and directories.
- Use `PascalCase` for React components and TypeScript classes.
- Use `camelCase` for variables, functions, hooks, and object properties.
- Use `UPPER_SNAKE_CASE` for environment variables and constants that are truly constant.
- Avoid vague names such as `helper`, `data`, `manager`, `temp`, or `common`.
- Colocate feature-specific tests, schemas, and implementation unless framework conventions require otherwise.
- Prefer named exports for utilities and default exports for screen or route components only.
- Prefer a single responsibility per file.

## TypeScript Rules

- Enable strict mode for every TypeScript project.
- Do not use `any`; use `unknown`, a precise interface/type, or a type guard.
- Avoid unsafe assertions and double assertions.
- Exported APIs must have explicit input and output types.
- Model API responses with shared Zod schemas and inferred TypeScript types.
- Use discriminated unions for loading, success, and error states.
- Enable `noUncheckedIndexedAccess` where practical.
- Use `satisfies` for configuration and validated object literals.
- Use `type` for unions and `interface` for extensible object contracts.
- Keep generated code out of source control where possible.
- Prefer typed props interfaces and function declarations over `React.FC`.
- Use `readonly` for data that must not mutate.
- Prefer `const` and immutable updates.
- Avoid barrel exports with circular import risks.

## Shared Architecture

- Keep API contracts in `packages/shared` or an equivalent shared package.
- Keep server and mobile responsibilities separate.
- Domain modules must not depend on framework or presentation types.
- Centralize environment configuration and never import raw environment variables outside config modules.
- Do not duplicate server data into mobile global state.
- Validate all data crossing trust boundaries.

## API and Contract Consistency

- Prefix routes with a version: `/api/v1`.
- Use plural resource names and appropriate HTTP status codes.
- Standardize pagination and error responses.
- Document every public endpoint in OpenAPI.
- Model shared request and response contracts with Zod and inferred TypeScript types.
- Localize user-facing mobile text at the presentation boundary.
- Keep API error codes stable and machine-readable.

## Testing

- Add tests for introduced behavior and fixed regressions.
- Avoid tests that assert implementation details or constants.
- Make tests deterministic and independent.
- Use fake timers for time-dependent behavior.
- Do not test framework behavior.
- Mock external services only at the integration boundary.
- Keep unit tests fast and integration tests isolated.
- Add a smoke test for every release-critical path.

## Code Quality

- Run formatters, linters, type checking, tests, and builds before completion.
- Use ESLint, Prettier, and TypeScript project configuration consistently.
- Remove unused imports, variables, dependencies, and feature flags.
- Avoid commented-out code.
- Keep functions short and single-purpose.
- Keep cyclomatic complexity low.
- Prefer explicit behavior over clever abstractions.
- Preserve existing public behavior unless the requirement changes it.
- Do not make unrelated cleanup in a bug-fix or feature patch.
- Add comments only for non-obvious constraints or tradeoffs.
- Use TODO comments only with an owner and issue reference.

## Git and Change Workflow

- Start from the latest branch.
- Create focused branches.
- Keep commits small and coherent.
- Write imperative commit summaries.
- Include the required Copilot co-author trailer on commits created by the assistant.
- Never commit generated secrets or local build output.
- Review the final diff before completion.
- Do not amend or rewrite commits unless explicitly requested.
- Do not use destructive commands such as `reset --hard` or `checkout --`.

## Documentation

Update documentation directly affected by a change:

- README setup and commands
- Environment variable references
- API documentation
- Database migration notes
- Deep-link or route changes
- Feature flag behavior
- Deployment and rollback instructions
- Architecture decisions that are difficult to infer

Documentation must include exact commands and platform-specific prerequisites.

## Environment Variables

- Add every variable to `.env.example`.
- Use a schema to validate environment variables at startup.
- Separate public mobile variables from server-only variables.
- React Native CLI mobile values must be public-safe or injected at build time.
- Use `react-native-config` or an approved equivalent for mobile environment configuration.
- Never place secrets in JavaScript bundles or mobile environment files.
- Use environment-specific database names and API URLs.
- Avoid importing `.env` outside configuration modules.

## Release and Deployment

- Pin Node, pnpm, React Native, Metro, Gradle, Android SDK, Xcode, and CocoaPods versions.
- Produce lockfiles and commit them.
- Use CI for lint, typecheck, test, build, migrations, and security checks.
- Use environment-specific configuration for staging and production.
- Back up databases before migrations.
- Version API changes when consumers would break.
- Use feature flags for risky behavior.
- Run database migrations before or separately from incompatible deployments.
- Provide rollback instructions for each migration and app release.
- Build Android APK/AAB artifacts through Gradle or CI and iOS archives through Xcode or CI.
- Store Android keystores and iOS signing credentials in secure CI secret storage.
- Verify deep links and push notifications in release-like builds.

## AI and Agent Workflow

When Claude or another coding agent modifies this repository:

1. Inspect relevant existing code and repository instructions before editing.
2. Read the applicable `.claude/rules/*.md` file for the target stack.
3. Identify the smallest complete implementation.
4. Make coherent changes across directly related files.
5. Update tests and documentation affected by the change.
6. Run the smallest relevant validation first.
7. Escalate to the broader suite only if needed.
8. Report changed files and validation results clearly.
9. Do not report success unless commands and behavior have been verified.
10. Do not hide warnings, failures, or partial implementation.
11. Ask a focused question only when a requirement materially affects the implementation.

## Completion Checklist

Before finishing a code change, verify:

- [ ] The requirement is implemented completely.
- [ ] Existing behavior was preserved where required.
- [ ] Types are strict and no unsafe `any` or assertions were introduced.
- [ ] Inputs are validated at trust boundaries.
- [ ] Authentication and authorization are handled by both UI/API where applicable.
- [ ] Secrets are absent from source and logs.
- [ ] Loading, empty, error, success, offline, and disabled states are handled.
- [ ] Mobile layouts support accessibility, safe areas, and keyboard behavior.
- [ ] Backend responses are consistent and documented.
- [ ] Tests cover the new behavior and key edge cases.
- [ ] Migrations are reversible or include explicit deployment instructions.
- [ ] Lint, typecheck, tests, and build pass.
- [ ] Documentation and environment examples are updated.
- [ ] The final diff contains no unrelated changes.
