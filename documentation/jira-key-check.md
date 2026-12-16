# Jira Key Check Workflow

Warns when a pull request has no Jira key in its title, description or branch name. Without a key, the PR is not linked to its ticket and the ticket does not move. Untile's git rules put the key in the description; the branch name counts too because Jira links a PR by it, and some repos name branches after the ticket. PRs opened by bots are skipped.

It only checks that a key is present. It does not check commits, or that the ticket exists in Jira. It runs only on `pull_request` events.

---

## 🔧 Inputs

- **project_keys** (string, required)  
  Jira project key. Separate several with `|`, e.g. `ABC|XYZ`. Spaces are ignored.

- **runs_on** (string, default `""`)  
  Runner label for the job. When empty, uses the `RUNNER` Actions variable (set at org level; a repository variable with the same name overrides it), falling back to `ubuntu-latest`.

---

## 🔑 Secrets

This workflow **does not require any secrets**.

---

## 📌 Example Usage

```yaml
name: Jira Key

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

Keep `edited` in `types`: without it, adding the key to the description does not re-run the check.

---

## 🚨 Blocking Behavior

The check turns red but does not block the merge. Do not add it to the required checks.
