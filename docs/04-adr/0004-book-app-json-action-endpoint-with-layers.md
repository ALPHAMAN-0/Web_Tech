---
status: accepted
date: 2026-05-10
decision-makers: project maintainers
---

# Book app uses one JSON action endpoint and layers

## Context and Problem Statement

The book app must list, add, edit and delete books on one page without a reload. The book code is
split by role into `Controllers/`, `Model/`, `View/` and `config/` folders. The page calls one file,
`Final Term/LabTask(08.05.2026)/View/ajax_handler.php`, with an `action` value. How should the
requests reach the data code?

## Considered Options

* One JSON action endpoint that dispatches to a controller, a model and a config layer
* One PHP file per action
* RESTful routes with HTTP verbs
* Server-rendered pages with form posts

## Decision Outcome

Chosen option: "One JSON action endpoint that dispatches to a controller, a model and a config
layer", because one page can add, edit, list and delete books without a reload, the reply format
stays in one place, and the folder names show each role (inferred).

### Consequences

* Good, because all actions are routed by one dispatcher, with one reply format.
* Good, because the controller, model and config roles are visible in the folder names.
* Bad, because `$_REQUEST` accepts GET for write actions, so a delete can be sent as a GET request.
* Bad, because the view file holds HTML, CSS and JavaScript together.

### Confirmation

`Final Term/LabTask(08.05.2026)/View/ajax_handler.php` is the only endpoint the page calls, and it
passes `$_REQUEST` to `handleRequest` in `Final Term/LabTask(08.05.2026)/Controllers/BookController.php`.
A new action would be added to that `switch`. Write actions still have no login and no CSRF token
(see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-01 and R-03).

## Pros and Cons of the Options

### One PHP file per action

* Good, because each file is short and easy to follow.
* Bad, because each file repeats the setup and the connection, and adding an action means adding a file.

### RESTful routes with HTTP verbs

* Good, because it is the standard style, and verbs such as DELETE show intent.
* Bad, because it needs a router or server rewrite rules, which the labs do not use (inferred).

### Server-rendered pages with form posts

* Good, because no JavaScript is needed.
* Bad, because each action reloads the full page, while the lab asks for live updates on one page (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Final Term/LabTask(08.05.2026)/View/ajax_handler.php`, `Final Term/LabTask(08.05.2026)/Controllers/BookController.php`
(first added 2026-05-10 in commit `5a90cad`). The folder name `LabTask(08.05.2026)` is a lab
date, not the decision date. The original reasoning was not recorded; points marked (inferred) are
reconstructed.
