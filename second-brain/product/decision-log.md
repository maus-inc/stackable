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

## Open decisions

- The first repository type and workflow to optimize for.
- GitHub App-only, OAuth, GitHub Enterprise, and other SCM support boundaries.
- Whether the first report is check-run, PR comment, dashboard, CLI, or a deliberately small combination.
- Whether AI may propose, commit, open PRs, or only draft CI/CD changes.
- Tenancy, organization roles, retention, and security model.
- Real-time update model and operational limits.
