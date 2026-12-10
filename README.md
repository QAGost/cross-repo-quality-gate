# cross-repo-quality-gate

[![App CI](https://github.com/QAGost/cross-repo-quality-gate/actions/workflows/app-ci.yml/badge.svg)](https://github.com/QAGost/cross-repo-quality-gate/actions/workflows/app-ci.yml)

Stand-in for an app team's repo: its CI calls the Playwright API suite in
[playwright-qa-portfolio](https://github.com/QAGost/playwright-qa-portfolio) as a reusable workflow,
showing a cross-repo quality gate.

There is no application code here on purpose. The repository plays the role of "the app team's
repo" so the pipeline wiring can be shown working end to end.

## How it works

```
cross-repo-quality-gate (app team)          playwright-qa-portfolio (QA team)
──────────────────────────────────          ─────────────────────────────────
pull request opened
  └─ App CI (.github/workflows/app-ci.yml)
       └─ uses: …/reusable-api-tests.yml@main ─▶ Reusable API Tests (on: workflow_call)
                                              checks out the QA repo, runs the API suite
       ◀─ check "qa-api-suite / api-tests" ── pass / fail
merge button blocked until the check is green (ruleset on main)
```

- **Pull model**: the app's pipeline calls the QA suite, so the result is an ordinary check on the
  app's pull request and can be required like any other.
- **Ownership**: the QA team owns how the suite runs (setup, environment, reports) in one place;
  every app repo that calls it gets changes without editing its own pipeline.
- **The gate**: a ruleset on `main` requires the status check `qa-api-suite / api-tests`.

## The gate in practice

The `protect main` ruleset blocks direct pushes, force pushes and deletion of `main`, and has no
bypass list, so the owner goes through it too. Every change arrives as a pull request, and the
merge button stays disabled until `qa-api-suite / api-tests` is green. Open any merged pull request
in this repository to see the check that cleared it.

## Design notes

- **Versioning.** This demo calls `@main`. A real team pins the workflow and `tests-ref` to the same
  tag or SHA, so a test change cannot break an older release, and bumps the pin deliberately.
- **Pre-merge vs post-merge.** Fast, stable checks (API, contract tests) gate pull requests. Slow
  end-to-end UI runs belong after merge, against a staging deploy, gating the production release.
- **Other patterns.** An app pipeline can also check out the test repo as a step
  (`actions/checkout` with `repository:`), or trigger it after a deploy (`repository_dispatch`) and
  receive a commit status back. In Azure DevOps the equivalent is a `resources: pipelines:` trigger.
- **Access.** Both repositories are public, so no token is needed. With a private QA repo, allow
  access under its Settings → Actions → Access, and use a GitHub App token rather than a personal one
  for anything that writes back.

The suite runs against the public practice site
[practicesoftwaretesting.com](https://practicesoftwaretesting.com) by Testsmith; this repository is
not affiliated with it.
