# CI guidelines

TRND projects are small to medium. CI should catch real breakage fast, not run every possible check on every push. Target: a pull request gets a result in **under 5 minutes**.

## Time budgets

| Tier | Trigger | Target | Hard cap |
|------|---------|--------|----------|
| Pull request | `pull_request` | 5 min | 10 min |
| Main | `push` to the default branch | 10 min | 15 min |
| Deep | `schedule` (weekly or nightly) and `workflow_dispatch` | — | 30 min |

If a tier goes over its hard cap, remove checks or move them to a lower tier. A new check joins the pull request tier only if you can name the breakage it catches that the other checks miss.

## What runs where

- **Pull request:** lint, typecheck, unit tests, build. Nothing else by default.
- **Main:** the pull request checks, plus an end-to-end **smoke** test (a few critical paths, one browser), plus a deploy to a dev or staging environment if the project has one.
- **Deep:** full end-to-end suite, cross-browser runs, dependency and security audits, coverage reports, performance checks.
- **Manual only:** production deploys. Use `workflow_dispatch` with a protected environment.

## Rules

1. **Cancel stale runs.** Every workflow has a `concurrency` group with `cancel-in-progress: true`.
2. **Set `timeout-minutes` on every job.** The GitHub default is 360 minutes; a hung job burns six hours.
3. **Skip docs-only changes** with `paths-ignore` (`**/*.md`, `docs/**`). In a monorepo, filter by app path.
4. **Do not double-trigger.** Use `push` only for the default branch and `pull_request` for everything else.
5. **Cache dependencies** with the setup action's built-in cache (for example `actions/setup-node` with `cache: npm`). Install with `npm ci`, not `npm install`.
6. **Use one job by default.** Each extra job adds 20–40 seconds of setup and install. Split into parallel jobs only when it saves more than one minute of wall time.
7. **Run the cheapest checks first:** lint, then typecheck, then unit tests, then build.
8. **No version matrix for apps.** Pin one runtime version. Use a matrix only for libraries that ship to several runtimes.
9. **Playwright:** Chromium only in CI. Tag critical tests `@smoke`; run only those on main and the full suite in the deep tier.
10. **Group dependency updates** (Dependabot or Renovate) weekly, so one pull request triggers one CI run.
11. **Upload artifacts only on failure** (`if: failure()`) and keep them 3–7 days.

## Red flags

- Pull request CI takes more than 10 minutes.
- Full end-to-end or cross-browser tests run on every pull request.
- The same tests run in two workflows for the same event.
- A workflow has no `concurrency` block, so force-pushes queue duplicate runs.
- Coverage thresholds or Lighthouse scores block pull requests on a small project.

## Starter workflow

This repository provides an organization starter workflow, **Lean CI (Node)**, in [`workflow-templates/`](workflow-templates/). In any TRND repository, open **Actions → New workflow** and pick it from the "By TRND" section. Adjust the `npm run` script names to match the project.

## Auditing a slow pipeline

1. List recent runs and their duration: `gh run list --limit 30 --json name,event,createdAt,updatedAt`.
2. Find the slow steps: `gh run view <run-id> --json jobs`.
3. Put each step in a tier: pull request, main, deep, or delete.
4. Apply the rules above and record the duration before and after for each tier in the pull request description.
