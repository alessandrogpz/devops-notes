# Worked Example

The workflow from the `game-engine-notes` repository, annotated. Two jobs: one checks the
documentation, one builds the C++ project.

---

## The file

`.github/workflows/checks.yml`

```yaml
name: checks

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

jobs:
  vault:
    name: Links and math
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5

      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"

      - name: Check links resolve
        run: python3 scripts/check_links.py

      - name: Check math renders on GitHub
        run: python3 scripts/check_math.py

  code:
    name: Build and test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5

      - name: Install GCC 15 and Ninja
        run: |
          sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
          sudo apt-get update
          sudo apt-get install -y g++-15 ninja-build

      - name: Configure
        run: >
          cmake -S 90_Code -B build -G Ninja
          -DCMAKE_BUILD_TYPE=Debug
          -DCMAKE_CXX_COMPILER=g++-15

      - name: Build
        run: cmake --build build -j 1

      - name: Test
        run: ctest --test-dir build --output-on-failure
```

---

## What each part does

**`on: push` restricted to `main`** — runs on every push to the main branch. `pull_request`
runs the same checks before a merge. `workflow_dispatch` adds a manual button.

**Two jobs, not one.** Documentation checks and the C++ build are independent, so they run in
parallel on separate machines. The documentation result arrives in seconds regardless of how
long compilation takes, and a compiler problem does not hide a broken link.

**`actions/checkout@v5`** appears in both jobs. Each job gets a fresh machine with an empty
working directory, so each must clone the repository itself.

**`actions/setup-python@v6`** installs a specific Python rather than relying on whatever the
image happens to ship.

**The two check scripts** are ordinary Python files in the repository. They can be run locally
in exactly the same way — the workflow adds no magic. They exit non-zero when they find a
problem, which is what makes the job fail.

**Installing a compiler** — the runner's default GCC is too old for this project's C++
modules, so a newer one is added from a PPA. Installing toolchains at the start of a job is
routine.

**`ctest --output-on-failure`** prints the output of failing tests. Without it a failure shows
only the test name, and the log is the only diagnostic available.

---

## Why these particular checks

The two documentation checks catch failure modes that are **invisible locally**:

* Relative links break when a file moves. Everything looks correct in the editor.
* GitHub's LaTeX renderer rejects macros that Obsidian accepts, replacing the equation with an
  error box — visible only after pushing.

Both classes of failure had occurred before the checks existed. The C++ test suite, by
contrast, is run locally on every change, so CI adds less there — it mainly proves the project
builds on a machine other than the author's.

That is the general principle: **automate the checks you cannot perform yourself**, and treat
duplicating a local check as a lower priority.

---

## What a check script looks like

Nothing special is required — a plain script with a meaningful exit code:

```python
def main() -> int:
    problems = scan()
    print(f"Scanned {len(files)} files.")
    if problems:
        print(f"\n{len(problems)} violation(s):\n")
        for p in problems:
            print(f"  {p}")
        return 1          # fails the job
    print("All clear.")
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

Verify the exit code before trusting it to gate anything:

```bash
python3 scripts/check_links.py > /dev/null; echo "exit $?"
```

A checker that never fails is worse than no checker, because it produces a green mark that
means nothing. Test it against deliberately broken input.
