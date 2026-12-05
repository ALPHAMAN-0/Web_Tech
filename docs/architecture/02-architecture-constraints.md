# 2. Architecture constraints

## Technical constraints

| Constraint | Evidence |
|------------|----------|
| Plain HTML, CSS and vanilla JavaScript on the front end. | No package.json file and no bundler config in the repository. A code comment in `MID TERM/Lab_Task_Portfolio/index.html` says the teacher does not allow frameworks or libraries. |
| Plain PHP on the back end, with no framework and no Composer autoload. | No composer.json file in the repository. Files use require_once with __DIR__. |
| PHP runs with the PHP built-in server. | README.md says to run the PHP server on port 8000 with the command php -S localhost:8000. `.vscode/tasks.json` starts the same server. |
| MySQL is the data store of the book app. | `Final Term/LabTask(08.05.2026)/config/database.sql` creates `library_db`. `Final Term/LabTask(08.05.2026)/config/db.php` uses `mysqli`. |
| Connection settings come from environment variables. | `Final Term/LabTask(08.05.2026)/config/db.php` reads `DB_HOST`, `DB_USER`, `DB_PASS` and `DB_NAME`. |
| Browser support is the browser the student uses. | No browser list is stated anywhere. (inferred) |

## Organisational constraints

| Constraint | Evidence |
|------------|----------|
| Each exercise folder is self-contained. Do not merge or share code across the Lab_Task folders. | `CLAUDE.md` and `ARCHITECTURE.md` at the repository root. |
| The work follows the course units. The folder names show the unit and the lab date, for example Lab_Task_14-03-2026 and LabTask(08.05.2026). | Folder names only. No schedule file exists. |
| The repository is public. | The repository is public on GitHub. Personal contact details must stay out of it. |

## Conventions

- Folder and file names are not consistent. Examples: Lab_Task_1.1, LAB_TASK_01.html, Lab_Task_14-03-2026. Keep the existing names. Do not rename them.
- The file `MID TERM/Lab_Task_3.2/Lab_Task_O8.js` uses the letter O in its name, not zero. Keep the name as it is.
- Some PHP folder names have spaces, and one has a trailing space (`Final Term/Php language/PHP Forms /`). Quote these paths in shell commands.
- Output in the book app is JSON with the fields `success` and `message`.

## Not applicable

- Legal and regulatory constraints: Not applicable: the repository holds course exercises and no regulated data.
- Budget and schedule: Not applicable: no budget or schedule is recorded in the repository.
