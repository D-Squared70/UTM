# Versioning Strategy

We follow semantic versioning (`MAJOR.MINOR.PATCH`) for all published packages and deployable services.

- `MAJOR` is incremented for breaking API or contract changes.
- `MINOR` is incremented for backwards-compatible feature additions.
- `PATCH` is incremented for bug fixes and internal-only maintenance.

## Services and Tags
Each deployable surface (`services/router-worker`, `services/webhook-worker`, `apps/admin`) is tagged in git when promoted to production. Tags follow the pattern `<service-name>@vMAJOR.MINOR.PATCH` (for example, `router-worker@v1.0.0`).

## Release Process
1. Land changes on `main` through reviewed pull requests with passing CI.
2. Prepare release notes summarizing user-visible changes.
3. Create and push the appropriate git tag.
4. Trigger the deployment workflow associated with the tag.

Documenting the version in the tag keeps service deployments in sync with the code base without requiring multiple package.json versions per service.
