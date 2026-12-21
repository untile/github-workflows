# E2E Deployed Workflow

Runs a project's Playwright BDD suite against a deployed environment (dev, staging) and posts the result to the **#e2e-alerts** Slack channel, green runs included, so a missing message flags a run that never finished. The message comes from a separate job, so a run that times out or is cancelled still posts.

It tests a deploy, not the code: the built image and the environment's own configuration (auth, secrets, URLs).

---

## 🏷️ Naming

One caller per project and environment, all named `e2e-<project>-<env>`:

| What | Name | Example |
|---|---|---|
| Caller file | `.github/workflows/e2e-<project>-<env>.yml` | `e2e-kiverify-dev.yml` |
| Workflow `name:` | `e2e-<project>-<env>` | `e2e-kiverify-dev` |
| GitHub environment (caller repo) | `e2e-<project>-<env>` | `e2e-kiverify-dev` |
| Slack message title | `e2e-<project>-<env>` | `e2e-kiverify-dev` |

The job reads its vars and secrets from the GitHub environment `e2e-<project>-<environment>`. **Only vars and secrets whose names start with `E2E_` are exported to the suite**, under their own names, so the workflow needs no project-specific config. Values stay masked in logs.

- Name everything the suite needs `E2E_*` (e.g. `E2E_WEBAPP_URL`, `E2E_TEST_USERS_JSON`). A suite that reads other names (e.g. `VITE_*`) must map them from `E2E_*` itself.
- `E2E_PROJECT`, `E2E_ENVIRONMENT` and `E2E_SLACK_WEBHOOK_URL` are reserved: the workflow sets them and never exports a var or secret with those names.
- Repo- and org-level **vars** with an `E2E_` name are exported too. Repo- and org-level **secrets** are not: a reusable workflow only sees the environment's secrets and those passed explicitly, so put `E2E_*` secrets in the environment.
- **Do not use `secrets: inherit`.** Pass `registry_token` and `slack_webhook_url` explicitly, so the caller's other secrets stay out of the suite.

---

## 🔧 Inputs

- **project** (string, required): project name, lowercase, e.g. `kiverify`.
- **environment** (string, required): e.g. `dev`, `staging`.
- **ref** (string, default `""`): ref to check out the suite from, e.g. `development`. Empty uses the triggering ref.
- **working_directory** (string, default `.`): directory with the Playwright project.
- **node_version** (string, default `24`)
- **test_command** (string, default `npm run test:e2e`)
- **report_command** (string, default `""`): runs after the suite even when it fails, e.g. `npm run test:e2e:report` for Allure.
- **bdd_tags** (string, default `not @flaky and not @visual`): exported as `BDD_TAGS`.
- **browsers** (string, default `chromium`): space-separated.
- **required_env** (string, default `""`): comma-separated `E2E_*` names that must be set in the environment. The run fails early with a clear error when one is missing, does not start with `E2E_` (only those are exported) or is not a valid variable name. Empty entries are ignored.
- **timeout_minutes** (number, default `20`): keep Playwright's `globalTimeout` under it.
- **report_retention_days** (number, default `7`)
- **runs_on** (string, default `""`): empty uses the `RUNNER` variable, falling back to `ubuntu-latest`. **Linux only**, and the runner needs root or passwordless `sudo`: Playwright installs the browsers' system dependencies with apt. On a persistent self-hosted runner, that changes the host. The Slack post always runs on `ubuntu-latest`, so it still posts when that runner pool is down.

---

## 🔑 Secrets

- **slack_webhook_url** (optional): the incoming webhook of **#e2e-alerts**. Without it, the run logs a warning and posts nothing.
- **registry_token** (optional): token for private GitHub packages.

Project secrets (test users, client IDs, etc.) go in the `e2e-<project>-<env>` environment, not here.

---

## 📦 Artifacts

One artifact, `e2e-reports-<project>-<env>-<run_id>-<attempt>`, with `allure-report/`, `playwright-report/` and `test-results/` (whichever exist). The Slack message links to it.

---

## 📌 Example Usage

`.github/workflows/e2e-kiverify-dev.yml`:

```yaml
name: e2e-kiverify-dev

on:
  schedule:
    - cron: '0 4 * * 1-5'  # weekdays 04:00 UTC
  workflow_dispatch:

jobs:
  e2e:
    uses: untile/github-workflows/.github/workflows/e2e-deployed.yml@v1
    with:
      project: kiverify
      environment: dev
      ref: development
      working_directory: packages/webapp
      report_command: npm run test:e2e:report
      required_env: E2E_WEBAPP_URL,E2E_API_URL,E2E_TEST_USERS_JSON
    secrets:
      registry_token: ${{ secrets.WORKFLOW_TOKEN }}
      slack_webhook_url: ${{ secrets.E2E_SLACK_WEBHOOK_URL }}
```

Staging, called between the staging and production deploys so production waits on it (`e2e-kiverify-staging.yml`, or a job in the deploy workflow):

```yaml
  e2e-staging:
    needs: deploy-staging
    uses: untile/github-workflows/.github/workflows/e2e-deployed.yml@v1
    with:
      project: kiverify
      environment: staging
      # staging keeps no test data: leave out scenarios that write
      bdd_tags: not @flaky and not @visual and not @writes
      report_retention_days: 30
    secrets:
      slack_webhook_url: ${{ secrets.E2E_SLACK_WEBHOOK_URL }}
  # deploy-production:
  #   needs: e2e-staging
  #   ...
```

---

## 🚨 Blocking Behavior

A failed scenario or a failed report command fails the run. Uploading the reports, saving the browser cache and posting to Slack never fail it.

Runs on the same environment never overlap, and a running suite is never cancelled. GitHub keeps **only one pending run** per environment: a third run replaces the pending one, which is cancelled. If a production deploy `needs` an E2E job, a replaced run cancels that deploy too, so re-run it.
