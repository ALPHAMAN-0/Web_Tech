# ADR-0005: Use mysqli with environment-configured connection

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The book app stores its records in MySQL, in the database `library_db` and the table `books`. The schema is in `Final Term/LabTask(08.05.2026)/config/database.sql`. Each computer has its own database server settings. The connection settings should stay out of the code, and the app should still run with no setup on a local machine. (inferred)

## Decision
We connect with the procedural `mysqli` functions from one function, `getConnection`, in `Final Term/LabTask(08.05.2026)/config/db.php`. The settings come from the environment variables `DB_HOST`, `DB_USER`, `DB_PASS` and `DB_NAME`. Each variable has a default. Each model function opens its own connection and closes it.

## Alternatives Considered
### Alternative 1: PDO with prepared statements
- **Pros**: Bound parameters. Fewer injection risks.
- **Cons**: A different API from the one the lab teaches.
- **Why not**: (inferred) The repository does not say why `mysqli` was chosen. The model still escapes strings by hand.

### Alternative 2: Settings written in the config file
- **Pros**: Simplest possible setup.
- **Cons**: Credentials sit in the code and in version control.
- **Why not**: (inferred) Environment variables keep credentials out of the repository.

### Alternative 3: SQLite file
- **Pros**: No database server needed.
- **Cons**: The schema file is written for MySQL, so the code would need changes.
- **Why not**: (inferred) The schema uses MySQL syntax (`AUTO_INCREMENT`, `ENUM`).

## Consequences
### Positive
- No credentials are stored in the repository.
- Each machine can use its own settings.

### Negative
- When the variables are not set, the defaults use the `root` user with an empty password. See risk R-08 in section 11.
- Opening a connection for each call is simple but does more work than a shared connection.

### Risks
- String escaping is the only protection against SQL injection in the model. See risk R-04 in section 11.
