# Stackable — Product Brief (captured)

## Product intent

Stackable is a CI maintainability platform and CLI for teams using GitHub Actions. It should help teams understand, improve, create, and keep CI/CD healthy rather than operate faster CI runners. The reference competitor is Blacksmith, but Stackable's proposed category is CI maintainability.

## Requested capabilities (unprioritized)

- Full-scale CI/CD monitoring and a digital-side dashboard for active pull requests and pull-request state.
- A self-updating pull-request comment/report that refreshes on each relevant commit and/or new comment.
- A polished current-state visualization, selected platform information, and GitHub comment integration.
- AI-assisted CI/CD setup: describe the desired workflow, review an iterative proposal, and produce CI/CD configuration.
- Team/organization-ready operations.
- Web application and CLI for people and agents to manage and run needed work.
- Design priorities: efficiency, speed, stability, maintainability, and a notably good interface.

## Explicit design constraints

- Palette: purple, onyx, silver, and black.
- Fonts: Geist and Satoshi.
- ~~Use a realistic keyboard image for dashboard/product visuals; no synthetic SVG keyboard approximation.~~ Withdrawn by the product owner on 2026-08-21; do not include a keyboard image.
- Do not use Lucide. Prefer Iconoir icons.
- Use plain, precise, non-generic user-facing language; review UI copy with an unslop-oriented pass.
- Treat Watermelon as the first source for UI components, layouts, interactions, and animations. The brief also names ReactBits, Aceternity UI, and Shoogle as sources to investigate. Do not hand-roll components before source suitability is verified.
- The request mentions a `Design.md` skill/reference, but no such file exists in the checkout yet.

## Generated PR-status visualization

Stackable must generate a functional, deterministic, code-rendered status visualization for use alongside GitHub comments. It should update from API-backed current state, selected CI platform, and related GitHub context. SVG is acceptable as an output format because it is generated from verified state, styled intentionally, and serves operational information; it must never be AI-generated decorative art.
