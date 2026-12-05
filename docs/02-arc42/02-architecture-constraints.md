# 2. Architecture constraints

This section lists the limits that the team must work within.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Plain HTML, CSS and vanilla JavaScript on the front end. | No `package.json` and no bundler config in the repository. A code comment in `MID TERM/Lab_Task_Portfolio/index.html` says the teacher does not allow frameworks or libraries. [ADR-0002](../04-adr/0002-use-plain-html-css-and-vanilla-javascript.md) |
| Plain PHP on the back end, with no framework and no Composer autoload. | No `composer.json` in the repository. Files use `require_once` with `__DIR__`. [ADR-0003](../04-adr/0003-use-plain-php-without-framework.md) |
| PHP runs with the PHP built-in server. | `README.md` says to run `php -S localhost:8000`. `.vscode/tasks.json` starts the same server. |
| MySQL is the data store of the book app. | `Final Term/LabTask(08.05.2026)/config/database.sql` creates `library_db`. `Final Term/LabTask(08.05.2026)/config/db.php` uses `mysqli`. [ADR-0005](../04-adr/0005-mysqli-with-environment-configured-connection.md) |
| Connection settings come from environment variables. | `Final Term/LabTask(08.05.2026)/config/db.php` reads `DB_HOST`, `DB_USER`, `DB_PASS` and `DB_NAME`. |
| Browser support is the browser the student uses. | No browser list is stated anywhere. (inferred) |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Each exercise folder is self-contained. Do not merge or share code across the `Lab_Task` folders. | `CLAUDE.md` and `ARCHITECTURE.md` at the repository root. [ADR-0006](../04-adr/0006-keep-each-exercise-folder-self-contained.md) |
| The work follows the course units. The folder names show the unit and the lab date, for example `Lab_Task_14-03-2026` and `LabTask(08.05.2026)`. | Folder names only. No schedule file exists. |
| The repository is public. | Public on GitHub. Personal contact details must stay out of it. |

## Conventions

- Folder and file names are not consistent. Examples: `Lab_Task_1.1`, `LAB_TASK_01.html`, `Lab_Task_14-03-2026`. Keep the existing names. Do not rename them.
- The file `MID TERM/Lab_Task_3.2/Lab_Task_O8.js` uses the letter O in its name, not zero. Keep the name as it is.
- Some PHP folder names have spaces, and one has a trailing space (`Final Term/Php language/PHP Forms /`). Quote these paths in shell commands.
- Output in the book app is JSON with the fields `success` and `message`.

## Not applicable

- Legal and regulatory constraints: Not applicable: the repository holds course exercises and no regulated data.
- Budget and schedule: Not applicable: no budget or schedule is recorded in the repository.

**Evidence:** `README.md`, `CLAUDE.md`, `ARCHITECTURE.md`, `.vscode/tasks.json`, `Final Term/LabTask(08.05.2026)/config/db.php`,
`Final Term/LabTask(08.05.2026)/config/database.sql`, `Final Term/LabTask(08.05.2026)/Controllers/BookController.php`
