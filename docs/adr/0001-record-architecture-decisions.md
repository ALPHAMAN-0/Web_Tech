# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written.

## Context
Web_Tech is a set of course exercises written over several lab sessions. Its root notes (`README.md`, `ARCHITECTURE.md`, `CLAUDE.md`) describe the folders and the rules. They do not explain why the main choices were made. Future changes, such as a database move or a new framework, need that history to be judged fairly.

## Decision
We record architecture decisions as ADRs in `docs/adr/`, one file per decision, in the Nygard format. Accepted ADRs are never rewritten. A change of direction gets a new ADR that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep decisions only in ARCHITECTURE.md
- **Pros**: One file to read. It already exists at the repository root.
- **Cons**: It describes the current state. It does not keep the reasons or the history of each choice.
- **Why not**: (inferred) A single state file mixes what is with why it is. Separate records keep the reasons for each choice.

### Alternative 2: Record decisions in the pull request descriptions only
- **Pros**: No extra files.
- **Cons**: Pull request text is hard to find later. It is not kept in the repository next to the code.
- **Why not**: (inferred) The decisions should stay with the code they describe.

## Consequences
### Positive
- New readers find the reasons for the main choices in one folder.
- Each decision has a status, so a reader can tell what still holds.

### Negative
- Each decision needs a short written record. This adds a small amount of work.

### Risks
- Records written later can miss the real reasons. Items marked (inferred) need the owner to check them.
