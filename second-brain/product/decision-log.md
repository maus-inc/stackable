# Decision Log

## Confirmed preferences

- **2026-08-21 — Product category:** CI maintainability, not CI runner infrastructure.
- **2026-08-21 — Surfaces:** web application plus agent-friendly CLI.
- **2026-08-21 — GitHub integration:** PR state and auto-updating reports are central.
- **2026-08-21 — Visual direction:** purple / onyx / silver / black; Geist + Satoshi; Iconoir rather than Lucide.
- **2026-08-21 — Knowledge management:** keep a repository-local Obsidian-compatible second brain.
- **2026-08-21 — Initial audience:** serve both small GitHub Actions engineering teams and individual developers/coding agents, with shared CI intelligence rather than separate products.
- **2026-08-21 — v1 scope:** the first public version must include PR CI health, AI CI/CD authoring, and organization CI management together; sequence delivery internally as needed, but do not present the first release as a single-pillar tool.
- **2026-08-21 — GitHub boundary:** support GitHub.com in v1; defer GitHub Enterprise Server compatibility.
- **2026-08-21 — AI change authority:** authorized users and agents may directly apply CI/CD changes in v1.
- **2026-08-21 — Direct-write policy:** organization administrators select the branches Stackable may modify directly. The policy must be visible, auditable, and enforceable in both web and CLI flows.
- **2026-08-21 — Identity:** use a GitHub App for organization/repository access, GitHub OAuth for people, and device-flow/scoped API tokens for CLI users and agents.
- **2026-08-21 — CI data boundary:** retain structured CI metadata and bounded failure excerpts by default; link to GitHub for complete logs. Do not ingest full logs by default.
- **2026-08-21 — CI provider scope:** Stackable supports GitHub Actions, CircleCI, and Buildkite from day one, while GitHub.com remains the source-control boundary.
- **2026-08-21 — Dashboard direction:** expose PR command-center work, organization health, and AI workflow creation as three equal top-level workspaces.
- **2026-08-21 — Keyboard visual:** withdrawn; do not include a keyboard image in the product UI.
- **2026-08-21 — Organization authorization:** use four roles—Owner, Admin, Member, and scoped Agent—with policies enforced consistently across web and CLI.
- **2026-08-21 — Agent interface:** ship a CLI/API and a first-class MCP server in v1.
- **2026-08-21 — AI authoring flow:** use a staged Review Canvas—intent, repository-aware interview, plan/assumptions, diff, validation, explicit apply, and audit record. The interview must probe deeply in the same one-question-at-a-time style used for product discovery.
- **2026-08-21 — AI workflow validation:** use provider-aware static validation plus a second, adversarial AI review that checks the proposed change against the user's directive and deliberately hunts for omissions, unsafe assumptions, and likely issues. Do not require a preview run in v1.
- **2026-08-21 — Direct-write rollback:** detect regressions and propose an authorized revert; do not automatically revert or merely observe.
- **2026-08-21 — PR report hierarchy:** show one clear next action first, then the pipeline/state map, then health or risk context.
- **2026-08-21 — PR risk signal:** compute risk from transparent, deterministic, inspectable factors; do not make an AI judgment the primary score.
- **2026-08-21 — Onboarding:** a guided organization setup installs the GitHub App, connects CI providers, selects repositories and writable branches, then supplies CLI/MCP setup.
- **2026-08-21 — CD boundary:** Stackable creates and maintains deployment configuration and monitors deployment state, but does not initiate deployments in v1.
- **2026-08-21 — PR-state visualization:** generate an API-backed, deterministic, code-rendered multi-provider status strip for use beside GitHub comments. SVG is permitted as a functional output format—not as AI-generated decoration. It is a live current-state render because Stackable deletes and replaces its prior canonical comment.
- **2026-08-21 — State ingestion:** use provider webhooks for immediate updates, backed by adaptive polling that reconciles missed or unsupported events.
- **2026-08-21 — PR comment cadence:** debounce bursts of provider events; refresh immediately for terminal failure/recovery or manual refresh, otherwise coalesce updates for roughly 30–60 seconds.
- **2026-08-21 — Dashboard density:** use a balanced product workspace with comfortable spacing and operational detail available through filters and drill-ins.
- **2026-08-21 — Status color:** purple owns brand, selection, and focus. Use muted semantic green, amber, and red for CI status, always paired with an Iconoir mark and text.
- **2026-08-21 — Application stack:** use a TypeScript monorepo with Next.js, Tailwind, managed Postgres, background job workers, and a Node CLI/MCP package. Deploy the web application on Vercel.
- **2026-08-21 — Background jobs:** use Inngest for webhook processing, provider reconciliation, SVG rendering, and GitHub comment refreshes.

## Open decisions

- The first repository type and workflow to optimize for.
- GitHub App-only versus additional OAuth needs and other SCM support boundaries.
- The PR report's exact update/reposition algorithm. Direction: a Check Run plus a canonical report that is kept as the latest PR comment. Repost on material CI lifecycle changes or an explicit refresh; edit in place for smaller changes.
- Tenancy, organization roles, retention, and security model.
- Real-time update model and operational limits.
