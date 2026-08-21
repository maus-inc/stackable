# Stackable Product Wayfinder Map

## Destination

A validated, implementation-ready MVP specification for Stackable: a GitHub-native CI maintainability web platform and CLI, including its initial workflow, integration boundaries, data model direction, and interaction/design principles.

## Notes

- This is a planning map, not an implementation plan.
- Follow the one-question interview cadence while key ambiguities remain.
- Consult the preserved grill-me, wayfinder, find-skills, and interview-me instructions each session.
- Use the product brief's component, typography, palette, keyboard-image, and Iconoir constraints when prototypes begin.

## Decisions so far

- [[product/decision-log]]: Stackable is positioned around CI maintainability rather than managed runner infrastructure.
- [[product/decision-log]]: v1 covers the three connected pillars together—PR health, AI CI/CD authoring, and organization management—on GitHub.com.
- [[product/decision-log]]: v1 also includes CircleCI and Buildkite adapters, deterministic live PR-status SVGs, GitHub App/OAuth/CLI/MCP identity, scoped direct writes, and Inngest-driven asynchronous work.

## Frontier

- **Grilling — define operational data boundary and deployment target.** GitHub.com, the GitHub App, OAuth, and CLI device/token identity are selected; determine what CI/log data Stackable stores, for how long, and where.
- **Grilling — define the v1 cross-pillar contract.** PR health, AI CI/CD authoring, and organization views will all ship in v1; determine the smallest dependable depth for each.

## Not yet specified

- Source-control platform scope, GitHub App permission model, organization tenancy, reporting contract, PR-comment update semantics, AI safety/review workflow, CLI command design, architecture, data retention, pricing, and launch positioning.

## Out of scope

- Building a managed CI runner fleet in the initial Stackable product map.
