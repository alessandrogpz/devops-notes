# GitHub Actions

Continuous integration on GitHub: automated checks that run on your repository whenever you
push.

---

## What it is

A workflow is a YAML file in `.github/workflows/`. GitHub reads it, starts a fresh virtual
machine, checks out your code, and runs the commands you list. If any command exits non-zero,
the run is marked failed and appears as a red mark on the commit.

Nothing else is required. No server, no account setup, no configuration outside the file.

## What it is for

| Use | Example |
| :--- | :--- |
| Catch breakage you cannot see locally | A link that resolves on your machine but not in the repository |
| Run checks you would otherwise forget | Formatting, linting, spelling |
| Build on a machine that is not yours | Proves the project builds somewhere other than your setup |
| Run the test suite on every change | Without remembering to |
| Gate merges | A pull request cannot be merged while checks fail |

The value is highest for failures that are **invisible locally**. A test suite you already run
before committing gains little; a check for something you cannot observe on your own machine
gains a lot.

## What you need

* A GitHub repository.
* A file at `.github/workflows/<name>.yml`.
* Commands that exit `0` on success and non-zero on failure.

Public repositories get unlimited minutes on GitHub-hosted runners. Private repositories on
the Free plan get 2,000 minutes per month.

---

## Contents

1. [Anatomy of a workflow](01_Anatomy.md) — every field in the file, and what it does
2. [Worked example](02_Worked_Example.md) — a real workflow, annotated
3. [Common patterns](03_Common_Patterns.md) — matrices, caching, artifacts, badges
4. [Troubleshooting](04_Troubleshooting.md) — reading logs, and the failures that recur

---

## Minimal working example

```yaml
name: checks

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - run: echo "This runs on every push"
```

Commit that to `.github/workflows/checks.yml`, push, and the run appears under the repository's
**Actions** tab.
