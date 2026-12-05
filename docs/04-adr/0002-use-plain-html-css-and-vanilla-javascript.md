---
status: accepted
date: 2026-02-11
decision-makers: project maintainers
---

# Use plain HTML, CSS and vanilla JavaScript for the front end

## Context and Problem Statement

The mid-term labs and the portfolio are plain web pages. Each lab has its own index page, and most
have a style sheet and a script. The repository has no `package.json` and no bundler
configuration. A code comment in `MID TERM/Lab_Task_Portfolio/index.html` says that the teacher
does not allow frameworks or libraries. Each exercise folder must stand alone (see
[ADR-0006](0006-keep-each-exercise-folder-self-contained.md)). Which front-end approach should the
pages use?

## Considered Options

* Plain HTML, CSS and vanilla JavaScript loaded with script tags
* A single-page framework such as React
* A bundler with npm, such as Vite or webpack

## Decision Outcome

Chosen option: "Plain HTML, CSS and vanilla JavaScript loaded with script tags", because the
course rule forbids frameworks (as the code comment says), no build step is in use, and the labs
teach the browser APIs directly (inferred).

### Consequences

* Good, because a lab opens in a browser by opening one file.
* Good, because each folder is easy to copy, read and mark.
* Bad, because shared behaviour, such as the theme toggle, is written again in each page.
* Bad, because DOM code by hand is longer and harder to test than component code.

### Confirmation

No `package.json`, bundler config or framework import exists in the repository. Check with
`git ls-files | grep -E "package.json|vite|webpack"`, which returns nothing. Any new front-end
change must keep plain script tags.

## Pros and Cons of the Options

### A single-page framework such as React

* Good, because components and state handling are built in, and the approach is common in industry.
* Bad, because it needs a build step and a package manager, and adds many files for small labs.
* Bad, because it breaks the course rule shown in the code comment (inferred).

### A bundler with npm, such as Vite or webpack

* Good, because it gives modules, bundling and a dev server.
* Bad, because it adds a `package.json` and a build step, and each folder would need its own setup.
* Neutral, because no bundler is in use, so the choice has no current cost to the code.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`MID TERM/LAB_TASK_01.html` (first lab page, added 2026-02-11), `MID TERM/Lab_Task_Portfolio/index.html`
(course-rule comment), and the absence of `package.json` and bundler files. The original reasoning
was not recorded; points marked (inferred) are reconstructed. The date is the first commit that
added a lab page.
