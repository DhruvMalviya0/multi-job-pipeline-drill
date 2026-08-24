# Pipeline Audit — `multi-job-pipeline-drill`

## Overview

This document audits every job in `.github/workflows/pipeline.yml`.
For each job it records:

1. **Purpose** — what the job is supposed to do.
2. **Current Problems** — what is wrong with the existing configuration.
3. **Correct Fix** — what must change to make the job work properly.

---

## Job: `lint`

### Purpose
Run ESLint against the `src/` directory to enforce code-style rules and catch
syntax errors before any tests or build steps run.

### Current Problems
| # | Problem |
|---|---------|
| 1 | **No `needs:` dependency declared** — the job runs immediately in parallel with every other job instead of being the mandatory first gate. If lint fails, test and build jobs still start, wasting runner minutes and producing misleading results. |
| 2 | **No `timeout-minutes:` set** — a hung `npm ci` or linter invocation will consume the full 6-hour GitHub default before being killed. |

### Correct Fix
- Add `needs:` to downstream jobs (not lint itself — lint is the root).
- Add `timeout-minutes: 10` to the job.

---

## Job: `unit-tests`

### Purpose
Execute Jest unit tests (`src/api.test.js`) to verify individual API route
handlers return the correct HTTP status codes and response bodies.

### Current Problems
| # | Problem |
|---|---------|
| 1 | **No `needs: [lint]`** — unit tests run immediately at pipeline start regardless of whether lint passes. A linting failure should block all downstream jobs. |
| 2 | **No `timeout-minutes:` set** — no upper bound on how long the test suite is allowed to run. |

### Correct Fix
- Add `needs: [lint]` so unit tests only run after lint succeeds.
- Add `timeout-minutes: 15`.

---

## Job: `build`

### Purpose
Compile/bundle the application — currently implemented as
`mkdir -p dist && cp src/api.js dist/api.js` — and produce the `dist/`
directory that downstream jobs depend on.

### Current Problems
| # | Problem |
|---|---------|
| 1 | **No `needs: [lint]`** — the build runs without waiting for the lint gate. |
| 2 | **No `actions/upload-artifact` step** — the `dist/` directory is created on this runner's ephemeral file system and is immediately discarded when the job completes. The `integration-tests` job runs on a *different* runner and therefore never sees the built output. |
| 3 | **No `timeout-minutes:` set**. |

### Correct Fix
- Add `needs: [lint]`.
- After `npm run build`, add an `actions/upload-artifact@v4` step that uploads
  the `dist/` directory under the name **`app-build`**.
- Add `timeout-minutes: 20`.

---

## Job: `integration-tests`

### Purpose
Run Jest integration tests (`src/integration/`) against the *built* artefact
(`dist/api.js`). The test suite asserts that `dist/api.js` physically exists,
so it requires the build output to be present.

### Current Problems
| # | Problem |
|---|---------|
| 1 | **No `needs: [build]`** — integration tests start in parallel with the build job and therefore race against it. Even if build finishes first by luck, the two jobs run on separate runners so `dist/` is never available. |
| 2 | **No `actions/download-artifact` step** — there is no mechanism to retrieve the `dist/` artifact produced by the build job. The integration test always fails with *"Build output not found"* because `dist/api.js` does not exist. |
| 3 | **No `timeout-minutes:` set**. |

### Correct Fix
- Add `needs: [build]`.
- Before `npm run test:integration`, add an `actions/download-artifact@v4` step
  that downloads the artifact named **`app-build`** (must match exactly).
- Add `timeout-minutes: 30`.

---

## Job: `deploy-staging`

### Purpose
Deploy the application to the staging environment after tests pass, but only
when merging to `main`.

### Current Problems
| # | Problem |
|---|---------|
| 1 | **No `needs:` declaration** — staging deploys in parallel with lint, tests, and build instead of waiting for them to succeed. A broken build or failing tests will still trigger a deployment. |
| 2 | **No `if:` condition for branch gating** — the deploy runs on *every* branch and every PR, not just `main`. This risks deploying untested feature branches to the staging environment. |
| 3 | **No `timeout-minutes:` set**. |

### Correct Fix
- Add `needs: [unit-tests, integration-tests]` so deployment waits for all
  quality gates.
- Add `if: github.ref == 'refs/heads/main'` so staging deployments only happen
  on the `main` branch.
- Add `timeout-minutes: 15`.

---

## Job: `deploy-production`

### Purpose
Deploy to production after staging is validated, exclusively on the `main`
branch.

### Current Problems
| # | Problem |
|---|---------|
| 1 | **No `needs: [deploy-staging]`** — production deploys can run before (or instead of) staging deploys, eliminating the staging-first safety gate. |
| 2 | **No `if:` condition** — production deployments run on every branch and every push, including feature branches and draft PRs. |
| 3 | **No `timeout-minutes:` set**. |

### Correct Fix
- Add `needs: [deploy-staging]`.
- Add `if: github.ref == 'refs/heads/main'`.
- Add `timeout-minutes: 15`.

---

## Job: `notify`

### Purpose
Send a pipeline notification (Slack, email, etc.) to inform the team of the
final pipeline status — whether it succeeded or failed.

### Current Problems
| # | Problem |
|---|---------|
| 1 | **No `needs:` declaration** — notify runs immediately at pipeline start rather than at the very end, so it fires before any real work is done. |
| 2 | **No `if: always()`** — without this condition, if any upstream job fails GitHub marks the `notify` job as skipped. The team never receives a failure notification, defeating the job's entire purpose. |
| 3 | **No `timeout-minutes:` set**. |

### Correct Fix
- Add `needs: [deploy-staging, deploy-production]` so notify always runs last.
- Add `if: always()` so the job runs regardless of upstream success or failure.
- Add `timeout-minutes: 5`.

---

## Summary Table

| Job | Missing `needs:` | Missing `if:` | Missing artifact upload/download | Missing `timeout-minutes:` |
|-----|:---:|:---:|:---:|:---:|
| `lint` | — | — | — | ✗ |
| `unit-tests` | ✗ | — | — | ✗ |
| `build` | ✗ | — | upload ✗ | ✗ |
| `integration-tests` | ✗ | — | download ✗ | ✗ |
| `deploy-staging` | ✗ | ✗ | — | ✗ |
| `deploy-production` | ✗ | ✗ | — | ✗ |
| `notify` | ✗ | ✗ | — | ✗ |

**Total issues found: 16**
