# 7. Deployment view

This section describes where and how the code runs. Nothing is deployed. The repository has no hosting
config, no container file and no CI workflow. Every exercise runs on the student's own computer. The
diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## How the code runs

| Part | How to run it | Source |
|------|---------------|--------|
| Static pages (MID TERM) | Open the page's index file or the single HTML file directly in a browser. | `ARCHITECTURE.md`, `MID TERM/Student_Management/index.html` |
| PHP pages (Final Term) | Install PHP, then run `php -S localhost:8000` inside the PHP folder. Open the page in the browser. | `README.md`, `.vscode/tasks.json` |
| Book app | Create the database by running the SQL file in MySQL. Then open the view page through the PHP server. | `Final Term/LabTask(08.05.2026)/config/database.sql` |
| Session demo | Run the PHP server inside the session demo folder, then open its index page. | `Final Term/Lab Task (Understand Session cokkiee)/Lab Task/index.html` |

`README.md` says that on a Mac with VS Code, PHP is installed with Homebrew (`brew install php`). The
VS Code tasks start the server on port 8000 in the PHP Forms folder. The launch profile opens that
folder's form page.

## Environment variables

The book app reads four variables. Each one has a default when it is not set.

| Environment variable | Default when unset | Purpose | Required |
|----------------------|--------------------|---------|----------|
| `DB_HOST` | `localhost` | MySQL server host | No (default used) |
| `DB_USER` | `root` | MySQL user name | No (default used). The default is a risk, see section 11, R-08. |
| `DB_PASS` | empty | MySQL password | No (default used). The default is a risk, see section 11, R-08. |
| `DB_NAME` | `library_db` | Database name | No (default used) |

Names are read in `Final Term/LabTask(08.05.2026)/config/db.php`. The repository has no env file. The
`.gitignore` excludes files whose names start with `.env` and Docker override files.

## Infrastructure

The diagram of the local run is in [C4 Deployment](../03-c4-model/05-deployment.md). In short: the
browser opens the files, the PHP built-in server runs on port 8000 on the student computer, and the
PHP server connects to MySQL on the same machine (inferred from the default `DB_HOST`).

## Build

Not applicable: no build step exists. The files are used as they are.

## Tests in the pipeline

Not applicable: no automated tests and no CI workflow exist in the repository.

**Evidence:** `README.md`, `.vscode/tasks.json`, `.gitignore`, `ARCHITECTURE.md`, `Final Term/LabTask(08.05.2026)/config/db.php`,
`Final Term/LabTask(08.05.2026)/config/database.sql`
