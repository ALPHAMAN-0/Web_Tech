# ADR-0002: Use plain HTML, CSS and vanilla JavaScript

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The mid-term labs and the portfolio are plain web pages. Each lab has its own index page, and most have a style sheet and a script. The repository has no package.json file and no bundler configuration. A comment in `MID TERM/Lab_Task_Portfolio/index.html` says the teacher does not allow frameworks or libraries. Each exercise folder must stand alone (see the root note ARCHITECTURE.md).

## Decision
We write front-end code as HTML pages, CSS files and vanilla JavaScript loaded with script tags. We do not use a framework, a bundler or a package manager.

## Alternatives Considered
### Alternative 1: A single-page framework such as React
- **Pros**: Components and state handling. Common in industry.
- **Cons**: Needs a build step and a package manager. Adds many files for small labs.
- **Why not**: (inferred) The course rule in the code comment forbids frameworks. The labs are meant to teach the browser APIs directly.

### Alternative 2: A bundler with npm, such as Vite or webpack
- **Pros**: Modules, bundling and a dev server.
- **Cons**: Adds a `package.json` and a build step. Each folder would need its own setup.
- **Why not**: (inferred) No bundler is in use, and the self-contained folder rule means each lab would repeat the setup.

## Consequences
### Positive
- A lab opens in a browser by opening one file.
- Each folder is easy to copy, read and mark.

### Negative
- Shared behaviour, such as the theme toggle, is written again in each page.
- DOM code by hand is longer and harder to test than component code.

### Risks
- Repeated code can drift between folders. The self-contained rule accepts this.
- No automated tests exist for the scripts. See section 11 of the architecture docs.
