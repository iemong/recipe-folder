## ADDED Requirements

### Requirement: Environment taxonomy and ownership
Each runtime environment SHALL be explicitly named (local, preview, production) with documented owners and deployment targets so contributors can align with `TECH_STACK.md`'s Cloudflare Worker architecture.

#### Scenario: Team member discovers the supported environments
- Given a developer reviews `IMPLEMENTATION_STEPS.md` and linked environment documentation
- When they look for deployment targets
- Then they see local, preview, and production environments with associated URLs, Cloudflare accounts, and responsible roles.

### Requirement: Centralized configuration contract
Environment-specific values MUST be declared in a single configuration contract shared by Hono (API) and TanStack Start (web) packages to prevent drift.

#### Scenario: Application loads environment-aware config
- Given the configuration module lists required keys (e.g., `DATABASE_URL`, `BETTER_AUTH_SECRET`, feature flags)
- And the developer selects a target environment
- When the application starts
- Then it resolves the environment values without duplicating definitions across packages.

### Requirement: Pre-deploy validation
Environment definitions MUST include validation rules so missing or malformed values block deployment before `wrangler deploy` is executed.

#### Scenario: CI pipeline checks environment configuration
- Given a CI job runs for the main branch
- When it executes the environment validation step
- Then the job fails with actionable errors if any required key is absent or invalid for the selected environment.
