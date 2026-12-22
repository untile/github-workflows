# GitHub Workflows

Repository for **reusable GitHub Actions and workflows**.
Centralizes CI/CD pipelines, composite actions, and shared automation logic to keep projects consistent and maintainable.

---

## 📦 Structure

- `.github/workflows/` → Reusable workflows (CI, build, deploy, etc.)
- `actions/` → Composite actions (custom step groups)
- `documentation/` → Detailed documentation for workflows and their inputs/secrets

---

## 🚀 Available Workflows

This repository contains 6 reusable workflows:

### 1. [Audit Dependencies](documentation/audit-dependencies.md)

Reusable workflow for **dependency security auditing** with npm or bun:

- Scans for vulnerabilities in project dependencies
- Comments on PRs with detailed findings and remediation steps
- Blocks PRs on critical/high vulnerabilities (configurable)
- Creates tracking issues on scheduled runs
- Supports multiple package managers

Usage example:

```yaml
jobs:
  audit:
    uses: untile/github-workflows/.github/workflows/audit-dependencies.yml@v1
    with:
      package_manager: "npm"
      audit_level: "moderate"
      block_on_critical: true
```

Scheduled scan example:

```yaml
on:
  schedule:
    - cron: '0 9 * * 1'  # Weekly
jobs:
  audit:
    uses: untile/github-workflows/.github/workflows/audit-dependencies.yml@v1
```

---

### 2. [Mobile Pull Request](documentation/mobile-pull-request.md)
Reusable workflow to run the mobile project **test suite**, including:
- Node.js and Bun setup
- Dependencies installation
- Commit linting
- Lint checks

Usage example:

```yaml
jobs:
  test:
    uses: untile/github-workflows/.github/workflows/mobile-pull-request.yml@v1
    with:
      node_version: "20"
      bun_version: "latest"
      lint_commits: true
      commitlint_config: ".commitlintrc.cjs"
      cache_modules: true
```

---

### 3. [Mobile Publish App](documentation/mobile-publish-app.md)
Reusable workflow to **build and distribute** the iOS app with EAS:
- Builds with Expo EAS
- Optionally distributes to **Firebase App Distribution** and/or **TestFlight**

Usage example:

```yaml
jobs:
  release:
    uses: untile/github-workflows/.github/workflows/mobile-publish-app.yml@v1
    with:
      environment: preview
      publish_to_firebase: true
      publish_to_testflight: false
      node_version: "23"
      bun_version: "latest"
      firebase_groups: "internal-testers"
      release_notes: "CI build ${{ github.sha }}"
    secrets:
      EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
      PREVIEW_FIREBASE_APP_ID_IOS: ${{ secrets.PREVIEW_FIREBASE_APP_ID_IOS }}
      PRODUCTION_FIREBASE_APP_ID_IOS: ${{ secrets.PRODUCTION_FIREBASE_APP_ID_IOS }}
      PREVIEW_FIREBASE_SERVICE_ACCOUNT_JSON: ${{ secrets.PREVIEW_FIREBASE_SERVICE_ACCOUNT_JSON }}
      PRODUCTION_FIREBASE_SERVICE_ACCOUNT_JSON: ${{ secrets.PRODUCTION_FIREBASE_SERVICE_ACCOUNT_JSON }}
      APP_STORE_CONNECT_API_ISSUER_ID: ${{ secrets.APP_STORE_CONNECT_API_ISSUER_ID }}
      APP_STORE_CONNECT_API_KEY_ID: ${{ secrets.APP_STORE_CONNECT_API_KEY_ID }}
      APP_STORE_CONNECT_API_KEY: ${{ secrets.APP_STORE_CONNECT_API_KEY }}
```

---

### 4. [Semgrep SAST](documentation/semgrep-sast.md)

Reusable workflow for automated security scanning using [Semgrep](https://semgrep.dev):

- Runs configurable [Semgrep rule sets](https://semgrep.dev/explore)
- Generates PR comments with security findings
- Creates GitHub issues for critical vulnerabilities on master
- Supports custom scan paths and rule configurations

Usage example:

```yaml
jobs:
  semgrep:
    uses: untile/github-workflows/.github/workflows/semgrep-sast.yml@semgrep-sast
    with:
      path: packages/api
      semgrep-rules: p/owasp-top-ten p/nodejs p/typescript p/secrets
      skip-dependabot: false
      create-pr-comment: true
      create-issues: true
      fail-on-blocking-issues: true
```

---

### 5. [Jira Key Check](documentation/jira-key-check.md)

Reusable workflow that **warns when a PR has no Jira key** in its title, description or branch name:

- Turns the check red without blocking the merge
- Skips PRs opened by bots

Usage example:

```yaml
on:
  pull_request:
    types: [opened, edited, reopened, synchronize]
    branches: [development] # the branch feature PRs target; leaves release PRs out
jobs:
  jira-key:
    uses: untile/github-workflows/.github/workflows/jira-key-check.yml@v1
    with:
      project_keys: "ABC"
```

---

### 6. [E2E Deployed](documentation/e2e-deployed.md)

Reusable workflow that **runs the Playwright BDD suite against a deployed environment or a Docker stack**:

- One caller per project and environment, named `e2e-<project>-<env>` (e.g. `e2e-kiverify-dev`)
- Reads vars and secrets from the GitHub environment `e2e-<project>-<env>`
- Uploads the Allure and Playwright reports
- Docker mode boots a compose stack for PR and nightly runs, e.g. for suites that plant OTP codes
- Posts the result to the #e2e-alerts Slack channel

Usage example (`.github/workflows/e2e-kiverify-dev.yml`):

```yaml
name: e2e-kiverify-dev
on:
  schedule:
    - cron: '0 4 * * 1-5'
  workflow_dispatch:
jobs:
  e2e:
    uses: untile/github-workflows/.github/workflows/e2e-deployed.yml@v1
    with:
      project: kiverify
      environment: dev
    secrets:
      slack_webhook_url: ${{ secrets.E2E_SLACK_WEBHOOK_URL }}
```

---

## 🔖 Versioning

- Workflows and actions are referenced by **Git tags**.
- Use stable tags like `@v1` for compatibility, or `@v1.2.0` for a specific release.
- **Versions are tags only, created on demand**, not on every merge and with no GitHub Release: when `master` has something worth a version, tag it with the next patch after the latest tag (e.g. `v1.3.0 >> v1.3.1`) and move `v1` to the same commit.
- To see what a version changed: `git log v1.3.0..v1.3.1`, or compare the two tags on GitHub.

---

## 🛠️ Development

1. Create or update workflows under `.github/workflows/`
2. Create or update composite actions under `actions/`
3. Create or update documentation under `documentation/`
4. Test locally in another repository by referencing a branch (e.g., `@main`)
5. Merge the PR into `master`. When a version is due, tag `master` with the next patch and move `v1`:

```bash
git checkout master && git pull --tags
git tag --sort=-v:refname --list 'v*.*.*' | head -n 1   # latest, e.g. v1.3.0 → next is v1.3.1
git tag v1.3.1 && git push origin v1.3.1
git tag -f v1 && git push --force origin v1
```

---

## 📚 Resources

- [Reusable Workflows Docs](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
- [Creating Composite Actions](https://docs.github.com/en/actions/creating-actions/creating-a-composite-action)

---
