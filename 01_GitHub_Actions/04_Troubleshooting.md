# Troubleshooting

---

## Reading a failure

A failed run has three levels of detail, and only the deepest one is useful.

| Level | Where | Contains |
| :--- | :--- | :--- |
| Run summary | Actions tab → the run | Which jobs failed |
| **Annotations** | Panel on the run page | *That* a step failed, exit code only |
| **Step log** | Job in the sidebar → click the step | The actual error |

The annotations panel typically shows only `Process completed with exit code 1`. It names the
failing step and nothing more.

**To reach the real error:** open the run → click the failing job in the left sidebar → click
the failing step to expand it. That is where compiler output, stack traces and error messages
appear.

Downloading the full log is available from the gear icon at the top right of the job view.

---

## The runner is not your machine

The most frequent cause of "works locally, fails in CI".

GitHub runners carry a fixed set of pre-installed software, generally **older than a
rolling-release desktop**. A project built against a recent compiler, CMake or language
runtime may find the runner's version too old.

Symptoms are unhelpfully indirect — an unsupported flag, a missing feature, a generator error
that does not mention versions at all.

Check what a runner actually has by printing it:

```yaml
- name: Toolchain versions
  run: |
    cmake --version
    g++ --version
    python3 --version
```

Then either install what you need, or pin a version:

```yaml
- run: sudo apt-get install -y g++-15

- uses: jwlawson/actions-setup-cmake@v2
  with:
    cmake-version: "4.4.2"
```

---

## Empty working directory

Every job starts with nothing checked out. Omitting `actions/checkout` produces
"file not found" for files that plainly exist in the repository.

---

## Shell state does not persist between steps

```yaml
- run: cd build          # this directory change is lost
- run: make              # runs in the repository root
```

Each `run:` is a separate shell. Combine the commands, or use `working-directory:`.

---

## A check that never fails

A script printing errors while exiting `0` produces a permanently green run that verifies
nothing. Confirm the exit code directly:

```bash
python3 scripts/check.py > /dev/null 2>&1; echo "exit $?"
```

Beware of pipes — `cmd | tail` reports `tail`'s exit status, not `cmd`'s.

Test every checker against deliberately broken input before trusting it.

---

## Deprecated actions

Warnings such as *"Node.js 20 is deprecated"* appear in the run summary. They do not fail the
build until the runtime is removed. Fix by bumping the major version:

```yaml
- uses: actions/checkout@v5        # was @v4
- uses: actions/setup-python@v6    # was @v5
```

---

## Iterating without pushing noise

Every workflow change requires a commit to test, which produces a cluttered history when
debugging.

Options:

* `workflow_dispatch` — re-run manually without a new commit, useful when the failure is
  environmental rather than in the file.
* Work on a branch and squash before merging.
* [`act`](https://github.com/nektos/act) — runs workflows locally in Docker. Approximate, but
  it catches syntax and logic errors without a round trip.

Validate the YAML before pushing:

```bash
python3 -c "import yaml; yaml.safe_load(open('.github/workflows/checks.yml'))"
```

This catches indentation errors, which are the most common workflow mistake and produce
confusing behaviour — a misindented step silently belongs to the wrong job.

---

## Inspecting runs from the terminal

The REST API is readable without authentication for public repositories:

```bash
curl -s "https://api.github.com/repos/USER/REPO/actions/runs?per_page=5"
curl -s "https://api.github.com/repos/USER/REPO/actions/runs/RUN_ID/jobs"
```

Job logs require authentication and return `403` without a token. Use the web interface, or
the `gh` CLI:

```bash
gh run list
gh run view --log-failed
```

`gh run view --log-failed` prints only the failing step's output, which is usually exactly
what is wanted.

---

## When to stop

A check that is repeatedly difficult to make work in CI may be testing something the runner
environment cannot reasonably provide.

Judge by what the check catches. A check for failures that are invisible locally is worth
persisting with. A check duplicating something already run on every local change is worth
dropping when it becomes expensive to maintain — its absence costs little, while a permanently
failing job trains you to ignore the result.
