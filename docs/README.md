# Web_Tech documentation

Last updated: 2026-12-05

Web_Tech is a collection of web technology course exercises. It holds static HTML, CSS and JavaScript labs (mid term), PHP labs (final term), a small PHP book library app, and a personal portfolio page. The code runs from plain files. There is no build step and no package manager.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections). |
| [adr/README.md](adr/README.md) | Architecture Decision Records: the decisions behind the code, plus the template for new ones. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: each requirement, its design, code, tests and status. |

## Docs as code

These rules apply to every change in this repository:

- Docs live in the repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- Documentation changes go in the same pull request as the code they describe.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. If a decision changes, write a new ADR that supersedes the old one, and set the old status to superseded.
- The requirements traceability matrix gets one row for every new requirement.
- Keep the arc42 sections and the RTM in step with the code. Mark anything that is inferred from the code as (inferred).

## Other notes in the repository

The repository root also holds `README.md`, `ARCHITECTURE.md` and `CLAUDE.md`. These are notes written outside this docs set. This set links to them where they add facts, and it does not change them.
