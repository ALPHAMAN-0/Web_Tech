---
status: accepted
date: 2026-05-10
decision-makers: project maintainers
---

# Use mysqli with an environment-configured connection

## Context and Problem Statement

The book app stores its records in MySQL, in the database `library_db` and the table `books`. The
schema is in `Final Term/LabTask(08.05.2026)/config/database.sql`. Each computer has its own
database server, so the connection settings should stay out of the code, and the app should still
run with little setup on a local machine. Which database API and which way of giving the settings?

## Considered Options

* The procedural `mysqli` functions, with settings from environment variables
* PDO with prepared statements
* Settings written in the config file
* A SQLite file

## Decision Outcome

Chosen option: "The procedural `mysqli` functions, with settings from environment variables",
because the settings stay out of version control, each machine can use its own values, and the
lab teaches `mysqli` (the repository does not say why it was chosen; inferred).

### Consequences

* Good, because no credentials are stored in the repository.
* Good, because each machine can use its own settings.
* Bad, because when the variables are not set, the defaults use the `root` user with an empty
  password (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-08).
* Bad, because opening a connection for each call is simple but does more work than a shared connection.

### Confirmation

`Final Term/LabTask(08.05.2026)/config/db.php` is the only place that calls `mysqli_connect`, and it
reads `DB_HOST`, `DB_USER`, `DB_PASS` and `DB_NAME`. Searching the repository for a literal password
returns nothing in the code.

## Pros and Cons of the Options

### PDO with prepared statements

* Good, because bound parameters reduce the injection risk.
* Bad, because it is a different API from the one the lab teaches (inferred).
* Neutral, because the model escapes strings by hand today (see
  [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-04).

### Settings written in the config file

* Good, because it is the simplest possible setup.
* Bad, because credentials sit in the code and in version control.

### A SQLite file

* Good, because no database server is needed.
* Bad, because the schema file uses MySQL syntax (`AUTO_INCREMENT`, `ENUM`), so the code and schema would need changes.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Final Term/LabTask(08.05.2026)/config/db.php`, `Final Term/LabTask(08.05.2026)/config/database.sql`,
`Final Term/LabTask(08.05.2026)/Model/BookModel.php` (first added 2026-05-10 in commit `5a90cad`).
The original reasoning was not recorded; points marked (inferred) are reconstructed.
