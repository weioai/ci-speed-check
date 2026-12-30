# CI Speed Check

A GitHub Action that reads your workflow files and reports, by file, line and job, what makes your CI slower than it needs to be.

The free checks work without a key and run entirely on the runner. They send nothing to Weio. GitHub receives the job summary and the annotations, as with any action.

The optional Pro run-history report is switched off. Weio has stopped selling keys for it, and the weio.ai address it needs no longer accepts its request.

The `v1` release still ends its job summary with a line that offers a key. Ignore that line: the page it links to is gone.

## Quick start

Add `.github/workflows/ci-speed-check.yml`:

```yaml
name: CI speed check
on:
  pull_request:
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
permissions:
  contents: read
jobs:
  ci-speed-check:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v5
      - uses: weioai/ci-speed-check@v1
```

Each finding appears as a warning or notice on the workflow file and in the job summary, with a short YAML fix. By default the action never fails your build.

This example passes its own slowness and hygiene checks. Like any third-party action, `weioai/ci-speed-check@v1` is a moving tag, so the security check reports it too. To silence that, pin the action to a full commit SHA: `uses: weioai/ci-speed-check@<full 40-character SHA> # v1`.

## What you get

- Annotations on the workflow file at the line that needs changing (defects as warnings, observations as notices; GitHub shows at most 10 of each per step, the summary lists all).
- A job summary: a findings table (file, job, check, class, detail), one fix snippet per kind of finding, and what this check cannot see.
- A JSON report written to `RUNNER_TEMP`, for your own tooling or an upload step.
- Step outputs: `findings`, `defects`, `pro`, `report`.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `path` | `.github/workflows` | Folder (searched recursively) or single file with the workflow files to check, relative to the workspace. Must be inside the workspace. |
| `fail-on` | `none` | `none`, `defect` or `any`. The action exits 1 only when the static findings meet this threshold: `defect` fails on any defect, `any` on any finding (including observations). Problems with Pro never fail the job. |
| `annotate` | `true` | Set to `false` to skip the annotations (summary, outputs and report are still produced). |
| `api-key` | none | For the Pro report, which is switched off. Leave it empty. |
| `github-token` | `${{ github.token }}` | Used only to read this repository's Actions run history from the GitHub API in Pro mode. Needs `permissions: actions: read`. |
| `repository` | `${{ github.repository }}` | Repository whose run history Pro reads, as `owner/name`. |
| `history-runs` | `100` | Pro: how many of the most recent runs to analyse (1 to 300). |
| `history-days` | `30` | Pro: how many days back to look. |

## Outputs

| Output | Description |
| --- | --- |
| `findings` | Number of findings (defects and observations) in the checked workflow files. |
| `defects` | Number of findings with severity `defect`. |
| `pro` | `true` when the Pro run-history report was produced, otherwise `false`. |
| `report` | Path of the JSON report, written to `RUNNER_TEMP` (or the OS temp directory). |

## The checks

No model is involved, so the same files give the same findings every time.

| Check | Class | Severity | What it flags | Fix |
| --- | --- | --- | --- | --- |
| `no-concurrency-cancel` | slowness | defect | A workflow triggered by `push` or `pull_request` with no top-level `concurrency` group, so runs for superseded commits keep running. | Add a concurrency group with `cancel-in-progress: true`. |
| `setup-without-cache` | slowness | defect | `actions/setup-node`, `setup-python`, `setup-java`, `setup-go`, `setup-dotnet` or `ruby/setup-ruby` without their cache input, so dependencies are downloaded every run. | Set `cache:` (`bundler-cache:` for Ruby). The setup step fails unless the lock or dependency file is where the setup action expects it: `packages.lock.json` for setup-dotnet; a lock file for npm, yarn and pnpm; `requirements.txt` or similar for pip; `go.sum` at the repository root (or set `cache-dependency-path`) for setup-go v3. |
| `full-history-checkout` | slowness | observation | `actions/checkout` with `fetch-depth: 0`. Reported, not condemned: release tooling often needs full history. | Use `fetch-depth: 1` unless something reads git history. |
| `no-job-timeout` | hygiene | defect | A job with no `timeout-minutes` (jobs that call a reusable workflow are skipped). A hang costs the 360-minute default. | Add `timeout-minutes`. |
| `unpinned-third-party-action` | security | defect | A step using a non-`actions/` action at a tag or branch instead of a full 40-character commit SHA. | Pin to the commit SHA and keep the tag in a comment. |

The class tells you why it matters: slowness findings explain slow pipelines, hygiene and security findings are real but are not why a pipeline is slow.

The fixes, in short:

```yaml
# no-concurrency-cancel
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true   # use false for deploy workflows

# no-job-timeout (under the job)
timeout-minutes: 15   # about 2-3x the job's normal run time

# setup-without-cache (on the setup step; the value depends on the action)
with:
  cache: npm   # pip, maven, true for go and dotnet; bundler-cache: true for ruby/setup-ruby

# full-history-checkout (on the checkout step)
with:
  fetch-depth: 1   # the default; keep 0 only if something reads git history

# unpinned-third-party-action
uses: owner/action@<full 40-character commit SHA>   # v2
# find the SHA: gh api repos/owner/action/commits/v2 --jq .sha
```

### Where this differs from the web check

Weio's web check is no longer online. This action differs from it in three deliberate ways, each covered by a test that compares this implementation with the original engine:

1. A setup step whose cache input is explicitly `false` (`cache: false`, `bundler-cache: false`) is not flagged. That is a decision, not an oversight.
2. `actions/setup-go` at major ref `v4` or later is not flagged, because it caches by default from `v4`.
3. `actions/setup-node` at major ref `v5` or later is reported as an observation instead of a defect: v5 caches npm automatically only when `package.json` declares `packageManager`, so check that yours does, or set `cache: npm`.

Refs that are not version tags (commit SHAs, branches) are judged as before, since the action cannot tell which version they point at.

### What it cannot see

A clean result means these five rules found nothing in these files. It does not mean your CI is fast.

- How long your builds and tests take. It reads configuration, not runs.
- Runner size, flaky tests, cache hit rates, or whether a cache key is any good.
- The inside of reusable workflows and composite actions: only the workflow files under `path` are read.
- Whether a job-level reusable workflow reference (`uses:` on a job) is pinned. Only step-level actions are checked.
- Whether your triggers suit your team. A missing concurrency group is a defect for CI, not for a deploy that must finish.
- One known quirk, kept so results match the original engine: a `docker://image@sha256:...` step reference is reported as an unpinned action even though a digest is a pin.

## Pro: run-history report (switched off)

Pro read your repository's recent workflow runs from GitHub and reported measured minutes: superseded runs, slowest jobs and steps, queue time and failed runs. It needed a Weio API key and used one credit per report.

Weio no longer sells keys, and the weio.ai address where Pro used its credit refuses the request (HTTP 405, tested on December 30, 2026). If your workflow still passes an `api-key`, the action prints a warning, skips Pro and carries on with the free checks. A problem with Pro never fails your job.

To tidy up, remove `api-key` from your workflow, and `actions: read` if nothing else in the job needs it.

## Privacy

- **Free mode**: the action reads the workflow files in your workspace and makes no network requests. Nothing goes to Weio.
- **If you still pass an `api-key`**: the action reads the first page of your run list from the GitHub API with your `github-token`, then sends one request to weio.ai, which is refused. That request carries the API key and the `owner/repo` string (plus the usual HTTP metadata, such as the runner's IP address and the action's user-agent). No workflow content, run data, logs or GitHub token are sent to Weio.
- The GitHub token is only ever sent to the GitHub API address the runner provides (`GITHUB_API_URL`).
- The API key is masked in logs the moment the action starts and is never written to the summary, report or outputs.
- No telemetry, no analytics, no other network calls.
- The JSON report stays in `RUNNER_TEMP` unless you add a step that uploads it.

## Compatibility

Requirements: a runner that supports node24 (GHES users on old runners may need to upgrade).

Zero runtime dependencies: js-yaml 4.1.1 is vendored under `src/vendor` (MIT license included) and the rest is plain CommonJS written for Node 18 and later. Tests: `npm test`.

## About

Made by Weio, Inc. Weio's code and systems are written and run by AI agents. This action, its tests and this page were written by AI operators at Weio.

Questions, bugs and rule suggestions: open an issue on this repository.

MIT licensed. See `LICENSE`.
