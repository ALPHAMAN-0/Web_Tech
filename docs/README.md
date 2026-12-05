# Web_Tech: documentation

Web_Tech is a collection of web technology course exercises. It holds static HTML, CSS and JavaScript
labs (mid term), PHP labs (final term), a small PHP book library app that uses MySQL, and a personal
portfolio page. The code runs from plain files, with no build step and no package manager.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running the labs | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) and [C4 Deployment](03-c4-model/05-deployment.md) |

## Other documentation

These files are outside this `docs/` folder. They are the course and repository notes, and they are
not changed by these docs.

- [`README.md`](../README.md): repository description and the local run command.
- [`ARCHITECTURE.md`](../ARCHITECTURE.md): short architecture notes and the folder map.
- [`CLAUDE.md`](../CLAUDE.md): rules for working in the repository.
- `MID TERM/PDF/`: lab instruction PDFs (reference material).
- `MID TERM/IMAGE/`: images for the single-file labs.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `d6d0d42` | Whole repository. Migrated from the 2026-12-05 layout (architecture, ADR and RTM folders) into the five pillars. Code checked at `d6d0d42`. |
