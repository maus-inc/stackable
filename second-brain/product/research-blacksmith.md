# Research — Blacksmith baseline

_Date researched: 2026-08-21_

## What Blacksmith appears to provide

Blacksmith is a managed, drop-in GitHub Actions runner replacement: teams change runner labels while retaining GitHub Actions workflows. Its public docs emphasize runner hardware, cache acceleration, Docker cache, run/log history, monitors, metrics, test analytics, CI analytics, SSH debugging, CI tuning, and Autofix CI.

Sources:

- [Blacksmith documentation index](https://docs.blacksmith.sh/llms.txt)
- [Blacksmith runner overview](https://docs.blacksmith.sh/blacksmith-runners/overview)

## Product-space opportunity for Stackable

Do **not** compete first on runner infrastructure. A sharper starting premise is a GitHub-native CI maintenance control plane that:

1. Converts workflow and run data into an actionable pull-request health report.
2. Keeps one canonical PR comment current rather than creating noisy comment streams.
3. Helps teams create and repair workflows via an approval-first AI change process.
4. Serves the same intelligence through a CLI designed for humans and coding agents.

## Alternatives worth comparing later

- Native GitHub Actions insights, workflow runs, checks, and PR status UI.
- Blacksmith: observability, monitors, CI tuning, Autofix CI.
- CI maintenance tools that offer workflow linting, flaky-test analytics, and policy controls.
- AI configuration tools that generate GitHub Actions YAML but lack review, validation, or safe rollout.

## Research limits

This is a capability baseline, not a pricing or feature-parity claim. Validate API feasibility, GitHub App permissions, and GitHub comment/update behavior before committing an MVP architecture.
