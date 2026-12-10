# CI guidelines

TRND projects are small to medium. CI exists to catch real breakage before it reaches a deployed environment, not to prove every possible thing on every push. CI minutes are a shared, capped budget: one repository that over-runs CI stops CI for every other repository for the rest of the month.

## 0. Before you build CI

Answer these before you write any workflow. An agent that cannot answer them does not add CI; it asks the owner.

1. **Is the repository deployed?** No: stop. Level 0 means no automatic CI (section 1).
2. **What breakage will this check catch** that lint, typecheck and the build miss? Name a real bug it would have caught. "Good practice" is not a reason.
3. **Does it fit the quick check?** If it needs Docker, a browser, a database or more than 5 minutes, it is a heavy job: manual or after-merge only.
4. **Can it run locally?** Every check must run with one local command (for example `npm run check`). CI only repeats what developers already run.
5. **Where does it go?** Into the existing `ci.yml`. Not a new workflow file.
6. **Who approved it?** New workflows and stricter checks need owner approval in the pull request description.

### Tests that earn their place

Agents write too many tests by default. A test stays only if it names a realistic production bug we would fix. Keep tests for: core business logic, data persistence and migrations, auth and permission boundaries, integrations with outside services (CRM, Catalyst, payments), and sync or connection flows.

Do not add:

- tests that re-check what the type system already proves;
- tests of trivial wrappers, copy text or styling;
- tests where a mock only mirrors the code under test;
- duplicate tests or extra `.each` rows that test the same path;
- browser tests for logic that does not need a browser. Test that logic with a unit test instead.

A pull request that adds more than 20 test cases, or any new browser test file, must say why in its description.

## 1. CI level follows deploy state

A repository gets only the CI its deploy state needs. Breakage in a repository that nothing depends on yet is cheap; fix it when you find it.

| Level | Repository state | What runs automatically | Manual (`workflow_dispatch`) |
|-------|------------------|-------------------------|------------------------------|
| 0 | Not deployed anywhere | **Nothing.** | One quick check: lint, typecheck, build. |
| 1 | Deployed to dev or staging only | Quick check on pull requests that are ready for review. | Tests and end-to-end checks when you test a deploy. |
| 2 | Deployed to production | Quick check on ready pull requests, plus an end-to-end smoke test after merge to the default branch. | Full suites before a release. |

Raise the level when the repository's deploy state changes, not before. A level 0 repository does not get "just a little" automatic CI.

## 2. Agents and pull request batches

Agents can open many pull requests in a short time. CI runs **once per finished batch**, not once per push.

1. Open every pull request as a **draft**. Draft pull requests run no CI.
2. Push as many times as needed while the pull request is a draft.
3. Mark the pull request **ready for review** only when the work is finished. That starts CI once.
4. For a batch of related pull requests, mark only the last one ready, or combine the batch into one integration branch and run CI there.
5. Do not re-run failed jobs in a loop. Fix the cause locally, then push once.
6. Run checks locally (lint, typecheck, unit tests) before marking a pull request ready.

## 3. Runners: local for light work, GitHub-hosted for heavy work

TRND has a local CI runner and a monthly allowance of GitHub-hosted minutes. The local runner is low-powered: it crashes under heavy or parallel load. GitHub-hosted minutes are capped per month.

| Job type | Examples | Runner |
|----------|----------|--------|
| Light | lint, typecheck, unit tests, small builds (under 5 minutes) | Local: `[self-hosted, light]` |
| Heavy | Docker or service containers, `sudo`, browser end-to-end tests, large compiles | GitHub-hosted, and only when manually dispatched or after merge (level 2) |

Every workflow picks its runner through an organization variable, so the whole organization can switch in one place:

```yaml
runs-on: ${{ fromJSON(vars.CI_LIGHT_RUNS_ON || '["self-hosted","light"]') }}   # light jobs
runs-on: ${{ fromJSON(vars.CI_HEAVY_RUNS_ON || '"ubuntu-latest"') }}           # heavy jobs
```

When the hosted allowance runs out, set `CI_HEAVY_RUNS_ON` to `["self-hosted","heavy"]` and keep heavy jobs manual-only until the next month.

### Monthly hosted budget

- The organization allowance is 50,000 hosted minutes per month. Plan for about **1,600 minutes per day**, organization-wide.
- Billing budget alerts fire at 50%, 75% and 90%. At **75%**, switch heavy jobs to the local runner and stop automatic heavy jobs.
- A single repository using more than 25% of the allowance in a week is an incident. Pause its automatic workflows first, then investigate.
- Check usage: `gh api "/organizations/TRND/settings/billing/usage?year=YYYY&month=M"`.

## 4. Time budgets

| Check | Target | Hard cap (`timeout-minutes`) |
|-------|--------|------------------------------|
| Quick check (ready pull request) | 5 min | 10 min |
| Smoke after merge (level 2) | 10 min | 15 min |
| Manual full suite | — | 30 min |

A check that goes over its cap is cut or moved to manual. A new automatic check needs a reason: name the breakage it catches that the quick check misses.

## 5. Workflow rules

1. **Few workflows.** One `ci.yml` per repository is the default. A repository with more than 5 workflow files needs a written reason.
2. **Skip drafts.** Every pull request job has `if: github.event.pull_request.draft == false`, and the trigger includes `ready_for_review`.
3. **Cancel stale runs.** Every workflow has a `concurrency` group with `cancel-in-progress: true`.
4. **Set `timeout-minutes` on every job.** The GitHub default is 360 minutes.
5. **Skip docs-only changes** with `paths-ignore` (`**/*.md`, `docs/**`). In a monorepo, filter by app path.
6. **Skip unchanged runs.** A `ci-gate` job hashes the files the workflow watches (its `paths` filter, `.github/actions/**` and the workflow file). If the same hash already passed for the same event, every job skips. A `ci-pass` job records the hash after all jobs pass. Rebases, re-readies and pushes that touch only other files then cost nothing. Pass records from a pull request are visible only to that pull request.
7. **Do not double-trigger.** Use `push` only for the default branch, and only at level 2.
8. **No automatic heavy jobs on pull requests.** Heavy jobs run on `workflow_dispatch`, a schedule of at most once a week, or after merge at level 2.
9. **Cache dependencies** with the setup action's built-in cache. Install with `npm ci`, not `npm install`.
10. **One job by default.** Each extra job adds setup and install time. Split jobs only when it saves more than one minute of wall time.
11. **No version matrix for apps.** Pin one runtime version.
12. **Playwright:** Chromium only. Tag critical tests `@smoke`; automatic runs use only `@smoke`.
13. **Group dependency updates** weekly so one pull request triggers one CI run.
14. **Upload artifacts only on failure**, and keep them 3–7 days.
15. **Agents do not add workflows** or make CI stricter without owner approval.

## 6. Fast tools

Use the fast tool for each job. Most of these are written in Rust or Go and run 10–100 times faster than the older tool. Make the switch in one pull request per repository, and keep the same rules so the results do not change.

| Job | Use | Instead of |
|-----|-----|------------|
| Python lint + format | **Ruff** (`ruff check`, `ruff format`) | flake8, pylint, Black, isort |
| Python installs | **uv** (`astral-sh/setup-uv` with `enable-cache: true`) | pip, pip-tools, Poetry installs |
| JS/TS lint + format | **Biome**, or **oxlint** where ESLint plugins are still needed | ESLint + Prettier |
| JS/TS unit tests | **Vitest** | Jest |
| JS/TS installs | `npm ci` or `pnpm install --frozen-lockfile`, with the setup action's cache | `npm install` |
| Monorepo tasks | **Turborepo** or Nx with caching, filtered to changed packages | running every package on every change |
| Rust builds | `Swatinem/rust-cache` or `sccache`; `cargo nextest` for tests; `clippy` without a second `cargo check` | cold builds, `cargo test` followed by `cargo check` |
| Docker builds | `docker/build-push-action` with `cache-from`/`cache-to: type=gha`, a `.dockerignore`, small base images | uncached builds that send the whole repository |

Preview tools, not for required checks yet: `ty` (Python type checker, replaces mypy/Pyright) and `tsgo` (TypeScript native compiler). Try them locally first.

### Local runner setup

- **Preinstall what jobs need** on the local runner: language toolchains, database client packages and drivers (for example every PostgreSQL version in use), and common Docker base images. A job must not download and install the same packages on every run.
- **Cache Docker layers and build outputs on the runner disk**, so the same image is not rebuilt from nothing many times in a row.
- **Clean caches automatically** with a size limit and a free-space floor. A cache that grows until the disk is full breaks CI and deploys.

### Catch failures before CI

- **Git hooks run lint and format on staged files** (for example `lefthook` or `pre-commit`). A pull request then rarely fails CI for formatting.
- **One local command runs the quick check** (for example `npm run check` or `make check`). Agents run it before they mark a pull request ready.
- **Use `[skip ci]` in the commit message** for documentation-only or work-in-progress pushes on a ready pull request.

### Keep the suite healthy

- **Fix or delete flaky tests within a week.** Do not add automatic retries: a retry hides the problem and doubles the cost.
- **Use a shallow checkout** (`fetch-depth: 1`, the default). Fetch full history only in jobs that need it.
- **Review the slowest 10 tests every month** and cut or speed up the top ones.

## Red flags

- A repository with no deploy has automatic CI.
- CI runs on draft pull requests, or on every push of an agent's work in progress.
- Heavy jobs (Docker, browsers, large compiles) start automatically on pull requests.
- Many workflow files in one repository, or the same tests in two workflows.
- A daily usage above 1,600 hosted minutes, or one repository above 25% of the month.

## Starter workflow

This repository provides the organization starter workflow **Lean CI (Node)** in [`workflow-templates/`](workflow-templates/). In any TRND repository, open **Actions → New workflow** and pick it from the "By TRND" section. It ships at level 1; comments in the file show how to move to level 0 or level 2.

## Auditing a repository

1. Check its level (section 1). Remove every automatic trigger the level does not allow.
2. List recent runs: `gh run list --limit 100 --json name,event,createdAt,updatedAt`.
3. Find slow steps: `gh run view <run-id> --json jobs`.
4. Put each check in a place: quick check, smoke, manual, or delete.
5. Record hosted minutes before and after in the pull request description.
