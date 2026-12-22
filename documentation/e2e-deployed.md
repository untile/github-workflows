# E2E Deployed Workflow

Runs a project's Playwright BDD suite against a deployed environment (dev, staging) or against a Docker stack the job starts (**Docker mode**), and posts the result to the **#e2e-alerts** Slack channel, green runs included, so a missing message flags a run that never finished. The message comes from a separate job, so a run that times out or is cancelled still posts (except a cancelled Docker-mode PR run, see below).

- **Deployed mode** (default) tests a deploy: the built image and the environment's own configuration (auth, secrets, URLs).
- **Docker mode** (`compose_file` set) tests the code on a stack the job starts, e.g. on every PR and nightly. Use the environment name `docker`: `e2e-genip-docker`.

The workflow keeps the name `e2e-deployed.yml` in both modes, so a caller's `uses:` line never changes.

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
- **working_directory** (string, default `.`): directory with the Playwright project. The suite, the report and the Playwright install run here.
- **install_directory** (string, default `.`): directory with the lockfile, where `npm ci` runs. The repo root suits a monorepo whose suite lives in a package (KiVerify, GenIP). Set it to the suite's directory when that directory has its own lockfile.
- **npm_scope** (string, default `""`): scope of the private packages on GitHub Packages, e.g. `@untile`. Only needed when the project's `.npmrc` does not set that scope's registry.
- **node_version** (string, default `24`)
- **test_command** (string, default `npm run test:e2e`). Like `setup_command` and `report_command`, it runs as written: **never build it from `github.event.*` text** (PR title, branch name), which a PR author controls.
- **report_command** (string, default `""`): runs after the suite even when it fails, e.g. `npm run test:e2e:report` for Allure.
- **compose_file** (string, default `""`): Docker mode. The compose file of the stack, from the repo root, e.g. `docker-compose.e2e.yml`.
- **setup_command** (string, default `""`): runs **from the repo root** after the stack is up and before the suite: env files, migrations, seed data, OTP codes, a browser container. Several lines are fine. Dependencies are already installed in `install_directory`, and `NODE_AUTH_TOKEN` is set, so the command can install more if it needs to.
- **install_browsers** (boolean, default `true`): set `false` when the suite connects to a browser in Docker (e.g. `E2E_BROWSER_WS`).
- **java_version** (string, default `""`): sets up Java, e.g. `21`, when `allure generate` needs it.
- **bdd_tags** (string, default `not @flaky and not @visual`): exported as `BDD_TAGS`.
- **browsers** (string, default `chromium`): space-separated.
- **required_env** (string, default `""`): comma-separated `E2E_*` names that must be set in the environment. The run fails early with a clear error when one is missing, does not start with `E2E_` (only those are exported) or is not a valid variable name. Empty entries are ignored.
- **timeout_minutes** (number, default `20`): keep Playwright's `globalTimeout` under it.
- **report_retention_days** (number, default `7`)
- **extra_artifact_paths** (string, default `""`): more paths for the reports artifact, one per line, **from the repo root**, e.g. a results file the caller turns into a PR comment (`packages/e2e/reports/`) or a second suite's report (`playwright-report/`). Anyone with read access to the repo can download the artifact: never list env files or anything else holding secrets.
- **runs_on** (string, default `""`): empty uses the `RUNNER` variable, falling back to `ubuntu-latest`. **Linux only**, and the runner needs root or passwordless `sudo`: Playwright installs the browsers' system dependencies with apt. On a persistent self-hosted runner, that changes the host. The Slack post always runs on `ubuntu-latest`, so it still posts when that runner pool is down.

---

## 🔑 Secrets

- **slack_webhook_url** (optional): the incoming webhook of **#e2e-alerts**. Without it, the run logs a warning and posts nothing.
- **registry_token** (optional): token for private GitHub packages. Only the auth token is configured, so every public package still comes from npmjs. The scope's registry must come from the project's `.npmrc` (e.g. `@untile:registry=https://npm.pkg.github.com`) or from `npm_scope`. Without either, `npm ci` fails with a 404 on the private package.

Project secrets (test users, client IDs, etc.) go in the `e2e-<project>-<env>` environment, not here.

---

## 🐳 Docker mode

With `compose_file` set, the job:

1. Names its Compose project `e2e-<project>-<run_id>-<attempt>` (`COMPOSE_PROJECT_NAME`, set for the whole job, so `setup_command`'s own compose files use it too). Runs that share a Docker daemon (two runners on one host, a PR run and the nightly) never share containers or volumes, and never tear down each other's stack. A run never reuses a volume an earlier run left behind. **Host ports are still shared:** if the compose file publishes fixed ports (e.g. `5432:5432`), two stacks on one daemon clash and the second `up` fails. Give each runner its own Docker daemon, or one Docker run per host at a time.
2. Runs `docker compose up -d --wait`: give every service a `healthcheck`, or `--wait` cannot tell when it is ready.
3. Runs `setup_command`, then the suite.
4. On failure, uploads `docker compose logs` as `e2e-docker-logs-<project>-<env>-<run_id>-<attempt>`.
5. Always runs `docker compose down -v --remove-orphans` at the end, so containers `setup_command` started go too.

The runner needs Docker with Compose v2. A run killed before its teardown (runner lost, job timeout) leaves its volumes behind: on a persistent self-hosted runner, prune them on a schedule (`docker volume prune`). The services' logs are **not masked** like the job log: keep secrets out of what they print.

---

## 🔐 One Time Password (OTP)

How the suite gets the code depends on where it runs:

| Where | How the suite gets the code | Set up |
|---|---|---|
| Docker | Planted in the stack's database, or read from a mail catcher (e.g. Mailpit) in the compose file | In `setup_command` or the suite. The stack is the suite's own, so this is safe |
| Deployed, authenticator app (TOTP) | The suite generates the code from the test account's TOTP seed | Store the seed as the secret `E2E_TOTP_SECRET` (one per account, e.g. inside `E2E_TEST_USERS_JSON`) |
| Deployed, email or SMS | A test inbox API, or a bypass that exists only in that environment | A design decision per project: agree it with the team before automating |

Rules:

- OTP seeds and bypasses belong only to **test accounts**, never to real users, and never reach production.
- Keep them in the `e2e-<project>-<env>` environment as secrets, never in the repo or in fixtures.
- A scenario that cannot get a code on a deployed environment stays on the Docker stack: tag it so the deployed runs leave it out (e.g. `not @otp` in `bdd_tags`).

---

## 📦 Artifacts

One artifact, `e2e-reports-<project>-<env>-<run_id>-<attempt>`, with `allure-report/`, `playwright-report/` and `test-results/` (whichever exist), plus any `extra_artifact_paths`. Paths outside `working_directory` change the layout inside the artifact: it is rooted at the folder all the paths share, e.g. `packages/e2e/allure-report/` instead of `allure-report/`. The Slack message links to it. Docker mode adds the stack's logs on failure (see above).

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

Docker mode, `.github/workflows/e2e-genip-docker.yml`: the OTP code is planted in the stack's database and the browser runs in Docker. It runs on every PR, and posts to Slack only on the nightly.

```yaml
name: e2e-genip-docker

on:
  pull_request:
    branches: [development, master]
  schedule:
    - cron: '0 3 * * 1-5'
  workflow_dispatch:

jobs:
  e2e:
    uses: untile/github-workflows/.github/workflows/e2e-deployed.yml@v1
    with:
      project: genip
      environment: docker
      ref: ${{ github.event_name == 'schedule' && 'development' || '' }}
      compose_file: docker-compose.e2e.yml
      setup_command: |
        cp apps/api/.env.e2e.example apps/api/.env.e2e
        cp apps/web/.env.e2e.example apps/web/.env.e2e
        npm run test:e2e:setup
        npm --prefix packages/e2e run e2e:browser:up
      install_browsers: false
      working_directory: packages/e2e
      test_command: npm run e2e
      report_command: npm run e2e:report
      java_version: '21'
      bdd_tags: ${{ github.event_name == 'pull_request' && '@smoke' || 'not @manual and not @flaky' }}
      timeout_minutes: 30
    secrets:
      registry_token: ${{ secrets.WORKFLOW_TOKEN }}
      # PR runs would flood #e2e-alerts: post the nightly only
      slack_webhook_url: ${{ github.event_name == 'schedule' && secrets.E2E_SLACK_WEBHOOK_URL || '' }}
```

Add `E2E_BROWSER_WS` (e.g. `ws://127.0.0.1:3333/`) as a var of the `e2e-genip-docker` environment.

---

## 🚨 Blocking Behavior

A failed scenario, report command, stack start or `setup_command` fails the run. Uploading the reports, saving the browser cache and posting to Slack never fail it.

**Docker mode:** each ref has its own concurrency group, so PRs never wait on each other. A new push to a PR cancels that PR's older run, and that cancelled run posts nothing to Slack. A PR run that times out looks the same (`cancelled`), so it posts nothing either: the PR's red check shows it. Deployed mode posts every cancelled run. Other runs on the same ref (`workflow_dispatch`, the nightly) queue instead, and GitHub keeps only one pending run per group: a third run replaces the pending one.

**Deployed mode:** runs on the same environment never overlap, and a running suite is never cancelled. GitHub keeps **only one pending run** per environment: a third run replaces the pending one, which is cancelled. If a production deploy `needs` an E2E job, a replaced run cancels that deploy too, so re-run it.
