# ADR-0004: Book app uses one JSON action endpoint and layers

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown. The folder name `LabTask(08.05.2026)` is the only date clue, and it is a lab date, not a decision date.

## Context
The book app must list, add, edit and delete books on one page without a reload. The folder is split by role into Controllers, Model, View and config folders. The page calls one file, `Final Term/LabTask(08.05.2026)/View/ajax_handler.php`, with an `action` value. The same file reads GET and POST data from `$_REQUEST`.

## Decision
We send all AJAX calls to `Final Term/LabTask(08.05.2026)/View/ajax_handler.php`. It passes the request to `handleRequest` in `Final Term/LabTask(08.05.2026)/Controllers/BookController.php`. The controller calls the data functions in `Final Term/LabTask(08.05.2026)/Model/BookModel.php`. Every reply is JSON with `success` and `message` fields.

## Alternatives Considered
### Alternative 1: One PHP file per action
- **Pros**: Each file is short and easy to follow.
- **Cons**: Each file repeats the setup and the connection. Adding an action means adding a file.
- **Why not**: (inferred) The single dispatcher keeps the reply format in one place.

### Alternative 2: RESTful routes with HTTP verbs
- **Pros**: Standard style. Verbs such as DELETE show intent.
- **Cons**: Needs a router or server rewrite rules. The labs do not use them.
- **Why not**: (inferred) No router exists in the repository. The course uses the built-in server.

### Alternative 3: Server-rendered pages with form posts
- **Pros**: No JavaScript needed.
- **Cons**: A full page reload for each action.
- **Why not**: (inferred) The lab asks for live updates on one page.

## Consequences
### Positive
- All actions are in one dispatcher, with one reply format.
- The controller, model and config roles are visible in the folder names.

### Negative
- `$_REQUEST` accepts GET for write actions. A delete can be sent as a GET request.
- The view file holds HTML, CSS and JavaScript together.

### Risks
- Write actions have no login and no CSRF token. See risks R-01 and R-03 in section 11.
