# prompts.md: A9 Pipeline Rescue, Claude log

**Student:** Christopher Tang (GitHub: ChrisgwTang)
**Repo:** https://github.com/ChrisgwTang/a9-pipeline-rescue
**Board:** https://github.com/users/ChrisgwTang/projects/2
**Final green run:** [run #15 (47757549381)](https://github.com/ChrisgwTang/a9-pipeline-rescue/actions/runs/47757549381), commit `f01f790`, release [v0.2.15](https://github.com/ChrisgwTang/a9-pipeline-rescue/releases/tag/v0.2.15)

> **How Claude was used.** Claude was a log reader and pair. For each failure I pasted the
> `gh run view <id> --log-failed` output (or a screenshot) and asked what it meant. The kit's
> CLAUDE.md says "explain, don't fix." My professor confirmed by email that AI-assisted fixes are
> allowed, so Claude also proposed edits. I reviewed every diff and ran the tests myself before each PR.
> Guardrails kept throughout: never disable a check, delete or weaken a test, over-grant a
> permission, or remove the prod approval to get green.

---

## Index

| # | Stage → step | Issue | PR | Log run | Area | Claude's first answer |
|---|---|---|---|---|---|---|
| 1 | Lint → `ruff check portal` | #2 | #3 | 47745232718 | app | Right |
| 2 | Test → `pytest` (RBAC) | #4 | #5 | 47747369002 | governance | Right |
| 3 | Build → `auth@v2` (OIDC) | #6 | #7 | 47749093111 | pipeline | Right |
| 4 | Deploy dev → Cloud Run (port) | #8 | #9 | 47751364606 | docker | Right |
| 5 | Deploy dev → Smoke test 404 | #10 | #11 | 47754096438 | app / pipeline | **Wrong, then corrected** |
| 6 | Deploy prod → no approval (never red) | #12 | #13 | 47755513852 (run #11) | governance | Right (off by one line) |
| 7 | Release → HTTP 403 | #14 | #15 | 47755513852 (run #11), run #13 | pipeline | Right |

Prompts quoted in the Part 5 reflection: **Prompt 3** (an answer that was right) and **Prompt 5** (an answer that was wrong).

---

## Prompt 1: Lint fails on an unused import (Issue #2 → PR #3)

**Prompt**
> read this piece of error log
> [pasted output of `gh run view 47745232718 --log-failed | tail -20`]

**Claude's answer**
- **Failing stage / step:** Lint → `Run ruff check portal`.
- **Proof line:** ``portal/app.py:13:8: F401 [*] `json` imported but unused``
- **Meaning:** ruff (a Python linter) found that line 13 of `portal/app.py` imports `json`, but nothing in the file uses it. F401 is the "unused import" rule. `[*]` / `fixable with the --fix option` means ruff could remove it automatically.
- **Why the pipeline stopped:** `Found 1 error.` makes ruff exit with code 1. GitHub Actions treats any non-zero exit as a failed step, so Lint fails and Test, Build, Deploy and Release are skipped. Each failure hides the next one.
- **Suggested fix:** delete line 13 (`import json`). Verify locally with `python3 -m ruff check portal` → `All checks passed!` Do not silence the rule in `ruff.toml` or with `# noqa`.

**Right / Wrong**
- **Right:** correct step, line and cause. It explained why one lint error skips every later stage, and it warned against silencing the rule instead of fixing it.
- **Wrong / missed:** nothing in the diagnosis.

---

## Prompt 2: Test fails because analysts see raw email (Issue #4 → PR #5)

**Prompt**
> now read the error log for next error
> [pasted output of `gh run view 47747369002 --log-failed | tail -40`]

**Claude's answer**
- **Failing stage / step:** Test → `Run python -m pytest -q portal/tests`, with `1 failed, 5 passed`.
- **Proof lines:** `FAILED portal/tests/test_app.py::test_rbac_analyst_sees_masked_email` and `portal/tests/test_app.py:37: AssertionError`.
- **Meaning:** the test logs in as `ana` (a US analyst). It expects the page to contain the masked email `m***@example.com` and NOT the raw `mary.smith@example.com`. The page shows raw emails, so the first half of the assert fails.
- **Root cause:** the test is correct; the app is wrong. In `portal/app.py`, `visible_rows()` (line 52 originally, line 51 after Bug 1 removed a line):
  `shown = email if a["role"] in ("owner", "steward", "analyst") else mask(email)`
  `"analyst"` is in the tuple of roles allowed to see raw email, so `mask()` never runs for analysts. The inline comment (`# RBAC: analysts see masked email`) states the intended policy. This is a governance/RBAC bug: PII leaks to a role that should not see it.
- **Suggested fix:** drop `"analyst"` from the tuple → `("owner", "steward")`. Do not edit or delete the test. Verify with `python3 -m pytest -q portal/tests` (6 passed).

**Right / Wrong**
- **Right:** it pointed at the app, not the test, and named the exact expression. It also caught that line numbers had shifted by one after Bug 1, and it framed the bug as a PII/governance problem rather than just a failing test.
- **Wrong / missed:** nothing in the diagnosis. (Process note: in the first attempt, before I set up the template workflow, it handed me `sed` fix commands directly despite the "explain, don't fix" rule in CLAUDE.md. See Process notes.)

---

## Prompt 3: Build auth gets no OIDC token (Issue #6 → PR #7). *Used in Part 5.*

**Prompt**
> [pasted output of `gh run view 47749093111 --log-failed | tail -40`] and asked Claude to read the next failure

**Claude's answer**
- **Failing stage / step:** Build → `Run google-github-actions/auth@v2`. This is the first time the pipeline reached Build, because PR runs skip it (`if: github.event_name != 'pull_request'`).
- **Proof line:** `google-github-actions/auth failed with: GitHub Actions did not inject $ACTIONS_ID_TOKEN_REQUEST_TOKEN or $ACTIONS_ID_TOKEN_REQUEST_URL into this job. This most likely means the GitHub Actions workflow permissions are incorrect`
- **Meaning:** keyless login (Workload Identity Federation) works by GitHub minting a short-lived OIDC token, which Google exchanges for service-account credentials. GitHub only mints that token if the job has the `id-token: write` permission. Without it, the two env vars are never injected, so the auth step fails before it reaches Google. The WIF provider and service-account values in the log are correct, so the GCP side is fine.
- **Root cause:** `.github/workflows/deliver.yml` lines 19–21. The top-level `permissions:` block grants only `contents: read` and `pull-requests: read` and is missing `id-token: write`. The file's own header comment (line 8) says the pipeline relies on `id-token: write`.
- **Suggested fix:** add `id-token: write` to the `permissions:` block. Do not add broad permissions (`write-all`) or switch to a JSON service-account key.

**Right / Wrong**
- **Right:** everything. It explained the OIDC/WIF mechanism, ruled out the GCP side from the values in the log, and pushed a least-privilege fix. The fix worked on the first try (Build green in run 47751364606).
- **Wrong / missed:** it noted that PR runs skip Build, so the fix could only be verified after merging to `main`. That was correct, but it meant this fix had no pre-merge CI evidence.

---

## Prompt 4: Deploy dev container never becomes healthy (Issue #8 → PR #9)

**Prompt**
> [pasted output of `gh run view 47751364606 --log-failed | tail -40`] (Deploy dev hung on "Creating Revision....." for about 9 minutes, then failed)

**Claude's answer**
- **Failing stage / step:** Deploy dev → `Deploy the image to Cloud Run (dev)`. Build now passes, which confirms the Bug 3 fix.
- **Proof line:** `ERROR: (gcloud.run.deploy) Container failed to become healthy. Startup probes timed out after 4m (1 attempts with a period of 4m each).`
- **Meaning:** Cloud Run starts the container, and its startup probe checks the port in `$PORT` (8080). If nothing answers on that port, the revision never becomes Ready. The long "Creating Revision......" is gcloud waiting for it. The image built and pushed fine, so this is a runtime/config problem, not a build problem.
- **Root cause:** `portal/Dockerfile` line 14: `CMD exec gunicorn --bind :5000 ...`. The Dockerfile sets `ENV PORT=8080` / `EXPOSE 8080` (lines 11–12), and Cloud Run probes 8080, but gunicorn listens on 5000.
- **Suggested fix:** bind gunicorn to Cloud Run's port with `--bind :$PORT`. This is a shell-form CMD, so `$PORT` expands, and Cloud Run injects it. Do not "fix" it by relaxing probe settings; the log's probe-tuning hint is a red herring here.
- **How to verify before merging:** in Cloud Shell, `docker build`, then `docker run -e PORT=8080 -p 8080:8080`, then `curl localhost:8080/healthz`.

**Right / Wrong**
- **Right:** correct cause, and it correctly dismissed the log's "adjust the probe settings" hint. In diff review it caught my typo (`--bind :PORT`, missing `$`) before I committed. When the Docker Hub pull stalled in Cloud Shell, it suggested pulling the base image from `mirror.gcr.io`, which worked. It also explained that the `JSONArgsRecommended` warning is safe to ignore here, because JSON-form CMD would not expand `$PORT` and `exec` already handles signals.
- **Wrong / missed:** nothing in the diagnosis. The local `docker run` test proved the port fix, but it could not reveal the next bug (Prompt 5).

---

## Prompt 5: Smoke test 404 and the reserved `/healthz` path (Issue #10 → PR #11). *Used in Part 5.*

**Prompt**
> read the error message, locate the problem, tell me why this issue is raised
> [pasted output of `gh run view 47754096438 --log-failed | tail -40`]

**Claude's first answer**
- **Failing stage / step:** Deploy dev → `Smoke test`. The previous step (`Deploy the image to Cloud Run (dev)`) passed and produced a URL, which confirms the Bug 4 port fix: the service is live.
- **Proof lines:** `curl -fsS "$URL/health"` → `curl: (22) The requested URL returned error: 404` → `Process completed with exit code 22.`
- **Meaning:** `curl -f` turns any HTTP error (≥ 400) into a non-zero exit (22). The container answered, but with 404 Not Found. Because the step runs with `bash -e`, the first failing command ends the step.
- **Root cause (WRONG):** "`deliver.yml` line 109 calls `/health`, but the app only defines `/healthz`; the prod smoke test already uses `/healthz`."
- **Suggested fix (WRONG):** change the dev smoke test to `$URL/healthz`, and do *not* add a `/health` route to the app.

**Follow-up prompt**
> [pasted] `curl -fsS https://a9-chrisgwtang-portal-dev-xyziiskopa-uc.a.run.app/healthz` → `curl: (22) The requested URL returned error: 404`

**Claude's corrected answer**
- `/healthz` also returns 404 on Cloud Run, even though it works in a local `docker run`. Cloud Run's Google Front End reserves URL paths ending in `z` (such as `/healthz`). It answers those requests with Google's own 404 and never forwards them to the container. The planted bug is that the app's only health route is unreachable on Cloud Run, not that the smoke test called the wrong path.
- **Real root cause:** `portal/app.py` line 114 defines only `@app.route("/healthz")`, which Cloud Run reserves. The dev smoke test (`deliver.yml` line 109) correctly calls `/health`, but the app had no such route, so Flask returns 404. The prod smoke test (line 141) called `/healthz`, so it would get Google's 404.
- **Corrected fix:** add `@app.route("/health")` to the existing health handler and keep `/healthz` for local/Kubernetes use. Revert the workflow change on line 109, and point the prod smoke test at `/health` too, so prod does not fail the same way.
- **Verified:** Flask test client `GET /health` → 200; pytest 6 passed; run #11 (47755513852) had both the dev and prod smoke tests green; prod `/health` → `{"status":"ok","target":"prod"}` and prod `/healthz` → HTTP 404.

**Right / Wrong**
- **Right:** it read the 404 / exit-22 / `bash -e` mechanics correctly and noticed that the dev and prod smoke tests disagreed. Once shown the real-environment evidence, it found the true cause quickly and backed it with sources.
- **Wrong:** it assumed the app's route was the contract and told me *not* to add `/health`. It missed a platform-level behavior (Cloud Run reserving paths ending in `z`) that a local docker test cannot reveal. I caught it only because I curled the real dev URL before merging. **Lesson:** treat the answer as a hypothesis and verify it against the real environment, not just locally.

---

## Prompt 6: Prod deploys without approval, the one that never turns red (Issue #12 → PR #13)

**Prompt**
> [screenshot of run #11: Lint, Test, Build and Deploy dev all green; "Deploy prod (needs approval)" already running auth/setup-gcloud 4 s after start, with no "Review deployments" prompt]

**Claude's answer**
- **What happened:** Deploy dev passed, which confirms the Bug 5 fix. Deploy prod started **immediately**, with no pause and no reviewer prompt. Nothing is red, but this breaks what `setup_a9.sh` promised in step 4: "prod (waits for YOUR approval)".
- **Why:** an approval gate in GitHub Actions lives on the *environment*, not on the job name. `setup_a9.sh` created an environment named **`prod`** with me as required reviewer. In `.github/workflows/deliver.yml`, the deploy-prod job says `environment: name: production`. GitHub silently auto-creates any environment a job references, so `production` was created on the fly with **no protection rules**, and the job ran unapproved. The job title "(needs approval)" is only a label; it enforces nothing.
- **Evidence:** `gh api repos/ChrisgwTang/a9-pipeline-rescue/environments --jq '.environments[] | {name, rules: [.protection_rules[].type]}'` returned `dev: []`, `prod: [required_reviewers]` and `production: []`. Run #11 deployed prod revision `a9-chrisgwtang-portal-prod-00001` in 31 s with no review.
- **Root cause:** `deliver.yml` line 123, `environment: name: production`, should be `prod`. The CLAUDE.md facts list says the environments are named `dev` and `prod`.
- **Suggested fix:** change `name: production` → `name: prod`. Do not add reviewers to `production` instead; that would leave the pipeline pointing at an environment that setup never meant to exist. After fixing, delete the stray `production` environment.
- **Verified:** run #13 paused with "Deploy prod (needs approval) is waiting for prod deployment approval", and it deployed only after I approved it. The `production` environment was deleted.

**Right / Wrong**
- **Right:** it compared the pipeline's behavior with the setup script's promise, which is exactly what the assignment hint asked for. It explained that GitHub auto-creates environments and that a job title enforces nothing, and it chose the fix that matches the intended design.
- **Wrong / missed:** the line number was off by one (it said ~122 from the original kit file; the repo copy had shifted to 123 after Bug 3 added a line). It also had to wait for me to notice the missing pause, because it cannot watch the Actions UI.

---

## Prompt 7: Release fails with HTTP 403 (Issue #14 → PR #15)

**Prompt**
> [screenshot of run #11: Release job failed in 5 s; step "Cut a release with notes generated from merged PRs" shows `HTTP 403: Resource not accessible by integration (https://api.github.com/repos/ChrisgwTang/a9-pipeline-rescue/releases)`]

**Claude's answer**
- **Failing stage / step:** Release → `Cut a release with notes generated from merged PRs` (`gh release create ... --generate-notes`).
- **Proof line:** `HTTP 403: Resource not accessible by integration (.../releases)`
- **Meaning:** "integration" here is the workflow's built-in `GITHUB_TOKEN` (`GH_TOKEN: ${{ github.token }}`). A 403 means the token authenticated fine but was not *allowed* to do this. Creating a release (and its tag) is a write to repository contents.
- **Root cause:** in `.github/workflows/deliver.yml`, the top-level `permissions:` block (lines 19–22) grants `contents: read`, and the `release` job has no `permissions:` of its own, so its token can read but cannot create releases.
- **Suggested fix (least privilege):** add a job-level block to the `release` job only: `permissions: contents: write`. Job-level permissions replace the top-level ones for that job, and `write` includes read, which is enough for checkout. Do **not** raise the top-level block to `contents: write` or `write-all`; that would hand write access to Lint, Test, Build and Deploy, which do not need it.
- **Sequencing:** run #11 also showed that Deploy prod passed **without approval** (Bug 6), so fix Bug 6 first. That way the final green run proves both fixes.
- **Verified:** run #15 (47757549381) had all six stages green, and Release published v0.2.15 with notes listing PRs #3, #5, #7, #9, #11, #13 and #15.

**Right / Wrong**
- **Right:** correct cause and a least-privilege fix scoped to one job. It also sequenced Bug 6 before Bug 7, so the final run is evidence for both.
- **Wrong / missed:** nothing in the diagnosis.

---

## Process notes: where Claude helped or slipped outside the diagnoses

| Situation | What happened | Right / Wrong |
|---|---|---|
| Reading logs from Cloud Shell | Suggested `gh run view --log-failed \| tail -40` without a run ID. Piping makes gh non-interactive, so it fails with "run or job ID required". Fixed by passing the ID. | Wrong (minor) |
| First attempt at bug cards | Filed issues with `gh issue create --body`, which bypassed the *Pipeline bug* template, and gave fix commands directly. I deleted and recreated the repo and restarted with the template. | Wrong (process) |
| Merging PR #9 | Ran `gh pr checks --watch` straight after `gh pr create`. No checks had started yet, so I merged before CI ran on the PR. Afterwards it added `sleep 15` before watching. | Wrong (process) |
| Reverting and restarting cleanly | Explained the revert vs. reset options and the safe delete/re-run of `setup_a9.sh` (which pieces to remove: repo, board, local clone). | Right |
| Docker Hub pull stalled | Suggested `mirror.gcr.io/library/python:3.12-slim`, which unblocked the local build. | Right |
| Guardrails | Consistently rejected shortcuts: `# noqa`, editing tests, `write-all`, JSON keys, relaxing probes, adding reviewers to the wrong environment. | Right |

---

## Takeaways for Part 5

- **Most useful:** turning a long log into the stage, the proving line, and the file and line, fast. That held for 6 of the 7 failures on the first answer.
- **Biggest miss:** Bug 5 (`/healthz`). Claude reasoned from the code and missed a platform behavior. Verification in the real environment (curling the deployed URL) caught it.
- **Most dangerous failure:** Bug 6. It never turns red, and unreviewed code reaches prod. Guardrails: a pre-deploy step that fails if the target environment has no `required_reviewers` rule; a policy or lint check that only allows the protected environment names (`dev`, `prod`), plus CODEOWNERS review on `.github/workflows/`; and an audit that every prod deployment has an approval record.
