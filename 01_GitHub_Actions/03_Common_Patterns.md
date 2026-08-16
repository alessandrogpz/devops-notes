# Common Patterns

---

## Matrix — the same job across several configurations

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        compiler: [gcc, clang]
    steps:
      - uses: actions/checkout@v5
      - run: ./build.sh ${{ matrix.compiler }}
```

Runs six jobs, one per combination. `fail-fast: false` lets the rest finish after one fails,
which shows whether a failure is specific to one configuration or general.

Exclude combinations that make no sense:

```yaml
    matrix:
      os: [ubuntu-latest, windows-latest]
      compiler: [gcc, msvc]
      exclude:
        - os: ubuntu-latest
          compiler: msvc
```

---

## Caching — skip re-downloading dependencies

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.cache/pip
    key: pip-${{ hashFiles('requirements.txt') }}
    restore-keys: pip-
```

The `key` identifies the cache. Deriving it from a lockfile hash means a dependency change
produces a new key and a fresh cache. `restore-keys` allows a partial match when the exact key
is absent.

Most `setup-*` actions have caching built in:

```yaml
- uses: actions/setup-python@v6
  with:
    python-version: "3.12"
    cache: pip
```

Cache what is expensive to fetch, not what is expensive to compute — a stale build cache
causes confusing failures.

---

## Artifacts — keep files from a run

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: binaries
    path: build/bin/
    retention-days: 7
```

Artifacts appear at the bottom of the run summary as downloads. Use them for build outputs,
test reports, generated documentation, or a screenshot from a failing test.

Upload diagnostics even when a step fails:

```yaml
- uses: actions/upload-artifact@v4
  if: failure()
  with:
    name: logs
    path: build/Testing/
```

`if: failure()` runs only when a previous step failed. `if: always()` runs regardless.

---

## Conditionals

```yaml
- name: Only on main
  if: github.ref == 'refs/heads/main'
  run: ./deploy.sh

- name: Only on pull requests
  if: github.event_name == 'pull_request'
  run: ./check-pr.sh

- name: Skip on documentation-only changes
  if: "!contains(github.event.head_commit.message, '[skip ci]')"
  run: make
```

---

## Path filters — do not run everything on every change

```yaml
on:
  push:
    paths:
      - 'src/**'
      - 'CMakeLists.txt'
      - '.github/workflows/**'
```

Useful in a repository mixing prose and code: a workflow that compiles code has no reason to
run when only notes changed.

---

## Concurrency — cancel superseded runs

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

Pushing three times in a minute otherwise starts three full runs. This keeps the newest and
cancels the rest.

---

## Status badge

```markdown
![checks](https://github.com/USER/REPO/actions/workflows/checks.yml/badge.svg)
```

Renders as a live pass/fail badge in the README. The filename in the URL is the workflow file,
not the workflow's `name:`.

---

## Required checks on pull requests

Repository settings → Branches → branch protection rule → *Require status checks to pass*.

Selected checks must be green before a PR can merge. This is what converts CI from advisory
into enforcing.

---

## Scheduled runs

```yaml
on:
  schedule:
    - cron: '0 6 * * 1'    # 06:00 UTC every Monday
```

Catches breakage from things that change outside your repository — a dependency release, an
expiring credential, a runner image update. Scheduled runs use UTC and are not guaranteed to
fire at the exact minute.
