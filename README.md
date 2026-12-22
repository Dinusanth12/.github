# .github

Shared GitHub Actions for all my repositories. Each repo keeps a short caller workflow; the real
steps live here once, so a fix or upgrade happens in one place.

Call a workflow like this (pinned to the `v1` tag):

```yaml
jobs:
  quality:
    uses: Dinusanth12/.github/.github/workflows/python-quality.yml@v1
    with:
      install-command: python -m pip install pytest
```

## Workflows

**python-quality** sets up Python (pip cache turns on by itself when the repo has a requirements file
or pyproject), runs ruff, then the tests.
Inputs: `python-version` (3.12), `install-command` (pip install pytest), `lint-select` (E9,F63,F7,F82:
real bugs only), `lint-blocking` (true), `test-command` (python -m pytest -q), `working-directory`,
`timeout-minutes` (15).

**node-quality** sets up Node (npm cache turns on by itself when there is a lockfile), runs `npm ci`
if a lockfile exists, then lint, typecheck, test and build. Lint, test and build only run when the
script exists in package.json.
Inputs: `node-version` (22), `run-lint`, `lint-blocking`, `run-test`, `run-build` (all true),
`typecheck-command` (empty), `working-directory`, `timeout-minutes`.

**pages-deploy** publishes a site to GitHub Pages. The caller decides when it runs and must grant
`pages: write` and `id-token: write`. Either copy plain files (`copy-paths`) or build first
(`build-command`, optional `node-version`, `cache-path`, `cache-prefix` and `cache-hash-files`).
Inputs: `ref`, `copy-paths`, `build-command`, `node-version`, `cache-path`, `cache-prefix`, `cache-hash-files`, `site-dir`
(_site), `timeout-minutes` (10).

**hygiene** lints the repo's workflow files with actionlint, scans for leaked secrets with gitleaks,
and fails on files over a size limit or leftover merge-conflict markers.
Inputs: `max-file-mb` (5), `secret-scan` (true), `timeout-minutes`.

**dependabot-automerge** squash-merges a Dependabot pull request after the tests pass. Give the
calling job `needs: <your quality job>` and `permissions: contents: write, pull-requests: write`.

## Rules

- Everything is free: no paid actions or services.
- Third-party actions are pinned to a major version.
- Every job has a timeout.
- Tag a release (`v1`) after changes; move the `v1` tag forward for backward-compatible fixes.
