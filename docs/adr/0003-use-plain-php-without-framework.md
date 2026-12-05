# ADR-0003: Use plain PHP without a framework

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The final-term labs and the book app are PHP. They run with the PHP built-in server (see `README.md`). The repository has no composer.json file and no vendor folder. The PHP files load each other with require_once and a path based on the current folder. The labs are short scripts that teach one topic each.

## Decision
We write server code as plain PHP scripts. We use no framework and no Composer autoloading. Shared code is loaded with `require_once`.

## Alternatives Considered
### Alternative 1: Laravel or Symfony
- **Pros**: Routing, database layer, validation and templates in one place.
- **Cons**: Needs Composer, a project skeleton and a longer setup. Hides the basics the labs teach.
- **Why not**: (inferred) The labs teach PHP basics and HTTP handling directly.

### Alternative 2: Composer with a PSR-4 autoloader
- **Pros**: Standard loading of classes.
- **Cons**: Needs `composer.json` and an install step.
- **Why not**: (inferred) No such file exists, and the book app has only a few files.

## Consequences
### Positive
- Each script runs with only PHP installed.
- The files are easy to read in a lab.

### Negative
- There is no router. Each endpoint is its own file or an action in a shared file.
- Escaping and validation are written by hand in each file.

### Risks
- Hand-written security checks are easy to miss. See the risk list in section 11 of the architecture docs.
