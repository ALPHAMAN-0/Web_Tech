---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the
current design are hard to recover. The root notes `README.md`, `ARCHITECTURE.md` and
`CLAUDE.md` describe the folders and the rules, but not why the main choices were made. How
should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed with the code, and has a well-known structure that records options and
trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

Changes to the architecture include a new ADR in the same commit (or pull request) as the code
change. The [ADR index](README.md) lists every record.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`ARCHITECTURE.md`, `CLAUDE.md`, `docs/04-adr/`. This record replaces the 2026-12-05
Nygard-format record `0001-record-architecture-decisions.md`. The original reasoning was not
recorded; points marked (inferred) are reconstructed. MADR: https://adr.github.io/madr/
