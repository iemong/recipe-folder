# Proposal: add-environment-support

## Summary
- Introduce explicit environment definitions (local, preview, production) for the Cloudflare-based recipe application.
- Provide a centralized configuration contract so both Hono (API) and TanStack Start (web) packages can read per-environment settings consistently.
- Document deployment and runtime expectations ahead of the Phase 5 deliverables in `IMPLEMENTATION_STEPS.md`.

## Motivation
- `TECH_STACK.md` commits to a monolithic Cloudflare Worker that serves API and SSR; to deploy safely we need agreed environments.
- `IMPLEMENTATION_STEPS.md` Phase 5 references production deployment but lacks guidance on staging/preview, blocking automated releases.
- Coordinated environment metadata is required to unblock CI/CD, secrets management, and future performance testing.

## Goals
- Define environment taxonomy, baseline configuration keys, and ownership responsibilities.
- Specify how environment-specific values are surfaced to application code and infrastructure tooling.
- Describe validation requirements so mismatched or missing environment variables are caught before deploy.

## Non-Goals
- Implementing the runtime configuration loader or secrets storage; this proposal only defines the expectations.
- Changing existing MVP functional requirements in `REQUIREMENTS.md`.
- Introducing new deployment tooling outside of the current Cloudflare Worker model.

## Deliverables
- Spec delta describing environment requirements and scenarios.
- Tasks checklist covering documentation updates and developer tooling follow-up.
- Explicit mapping between environments and deployment workflows.

## References
- `TECH_STACK.md`
- `IMPLEMENTATION_STEPS.md`
- `REQUIREMENTS.md`
