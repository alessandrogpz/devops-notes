# Anatomy of a Workflow

Every field in a workflow file, and what it controls.

---

## Skeleton

```yaml
name: checks              # shown in the Actions tab

on:                       # what triggers a run
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:      # adds a "Run workflow" button

jobs:
  build:                  # job id — arbitrary
    name: Build and test  # display name
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - name: Compile
        run: make
```

---

## `on` — triggers

| Trigger | Fires when |
| :--- | :--- |
| `push` | A commit is pushed. Restrict with `branches: [main]` |
| `pull_request` | A PR is opened or updated |
| `workflow_dispatch` | Manually, from a button in the Actions tab |
| `schedule` | On a cron expression |
| `release` | A release is published |

Multiple triggers are allowed. `workflow_dispatch` is worth including on every workflow — it
lets you re-run without pushing a commit.

---

## `jobs`

Each job runs on its **own fresh machine**, in parallel with other jobs by default.

Consequences:

* Jobs do not share files. Passing data between them requires artifacts.
* A slow job does not delay a fast one.
* One job failing does not stop the others; the run as a whole is marked failed.

Use separate jobs for independent concerns — checking documentation and compiling code are
independent. Use separate *steps* within one job when they depend on each other.

Sequencing is expressed with `needs:`:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps: [...]

  deploy:
    needs: build          # only runs if build succeeded
    runs-on: ubuntu-latest
    steps: [...]
```

---

## `runs-on` — the machine

| Value | Machine |
| :--- | :--- |
| `ubuntu-latest` | Current Ubuntu LTS |
| `windows-latest` | Windows Server |
| `macos-latest` | macOS |

The runner is a clean VM every time. Anything you install is gone at the end of the job.

Pre-installed software is a fixed set decided by GitHub. Its versions are typically **older
than a rolling-release desktop** — this is the single most common surprise.

---

## `steps`

A step either uses an action or runs a command.

### `uses:` — a prepackaged action

```yaml
- uses: actions/checkout@v5
- uses: actions/setup-python@v6
  with:
    python-version: "3.12"
```

`actions/checkout` clones your repository into the runner. **Without it the working directory
is empty** — this is the most common omission.

Pin actions to a major version (`@v5`). Deprecated versions produce warnings in the run
summary.

### `run:` — a shell command

```yaml
- name: Check links
  run: python3 scripts/check_links.py
```

Multi-line uses a block:

```yaml
- name: Install dependencies
  run: |
    sudo apt-get update
    sudo apt-get install -y ninja-build
```

Long single commands fold with `>`:

```yaml
- name: Configure
  run: >
    cmake -S . -B build -G Ninja
    -DCMAKE_BUILD_TYPE=Debug
```

---

## Exit codes decide everything

A step passes if its command exits `0` and fails otherwise. This is the entire contract.

A script intended to gate CI must exit non-zero on failure:

```python
if problems:
    print(f"{len(problems)} violations")
    return 1
return 0
```

A script that prints errors but exits `0` will never fail a build.

By default a failed step stops the job and skips the rest. Override per step:

```yaml
- name: Optional check
  run: ./might-fail.sh
  continue-on-error: true
```

---

## Working directory and environment

```yaml
- name: Build in a subdirectory
  working-directory: ./src
  run: make

- name: With environment variables
  env:
    BUILD_TYPE: Release
  run: cmake -DCMAKE_BUILD_TYPE=$BUILD_TYPE ..
```

Each `run:` step starts in a fresh shell. Shell state — `cd`, exported variables, functions —
does **not** persist between steps. Use `working-directory:` or combine into one step.

---

## Secrets

Repository settings → Secrets and variables → Actions.

```yaml
- run: ./deploy.sh
  env:
    API_KEY: ${{ secrets.API_KEY }}
```

Secrets are masked in logs. Never write a credential into the workflow file itself — it is
committed like any other file.
