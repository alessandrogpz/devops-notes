# DevOps Notes

Notes on the tooling around building and shipping software — continuous integration,
containers, deployment, and the infrastructure that carries them.

Each top-level numbered folder is a topic, with its own `README.md` as the entry point.

---

## Topics

| Topic | Covers | Coverage |
| :--- | :--- | :--- |
| [01_GitHub_Actions](01_GitHub_Actions/README.md) | Workflows, jobs, runners, caching, artifacts, troubleshooting | **Under study** — 4 notes |

---

## Planned

Added as the material is worked through:

* **Containers** — Docker images, layers, multi-stage builds, compose
* **Git workflows** — branching models, rebasing, hooks, bisect
* **Shell and scripting** — bash beyond the basics, `set -euo pipefail`, portability
* **Build systems** — CMake in depth, reproducible builds, dependency management
* **Infrastructure as code** — declarative provisioning
* **Observability** — logging, metrics, tracing
* **Secrets and supply chain** — credential handling, dependency auditing, signing

---

## Conventions

* Topics are `<NN>_<Title_Case>` folders, each with a `README.md` index.
* Notes are `<NN>_<Title_Case>.md` within their topic.
* Links are relative markdown, so they resolve both locally and on GitHub.
* Examples are tested before being written down — a command that has not been run does not
  belong in a note.
