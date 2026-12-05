# 7. Deployment view

Nothing is deployed. The repository has no hosting config, no container file and no CI workflow. Every exercise runs on the student's own computer.

## How the code runs

| Part | How to run it | Source |
|------|---------------|--------|
| Static pages (MID TERM) | Open the page's index file or the single HTML file directly in a browser. | `ARCHITECTURE.md`, `MID TERM/Student_Management/index.html` |
| PHP pages (Final Term) | Install PHP, then run the PHP built-in server (command php -S localhost:8000) inside the PHP folder. Open the page in the browser. | `README.md`, `.vscode/tasks.json` |
| Book app | Create the database by running the SQL file in MySQL. Then open the view page through the PHP server. | `Final Term/LabTask(08.05.2026)/config/database.sql` |
| Session demo | Run the PHP server inside the session demo folder, then open its index page. | `Final Term/Lab Task (Understand Session cokkiee)/Lab Task/index.html` |

The README.md file says that on a Mac with VS Code, PHP is installed with Homebrew (command brew install php). The VS Code tasks start the server on port 8000. The launch profile opens the PHP form page.

## Environment variables

The book app reads four variables. Each one has a default when it is not set.

| Variable | Default when unset | Used in |
|----------|--------------------|---------|
| `DB_HOST` | localhost | `Final Term/LabTask(08.05.2026)/config/db.php` |
| `DB_USER` | root | `Final Term/LabTask(08.05.2026)/config/db.php` |
| `DB_PASS` | empty | `Final Term/LabTask(08.05.2026)/config/db.php` |
| `DB_NAME` | library_db | `Final Term/LabTask(08.05.2026)/config/db.php` |

The repository has no env file. The `.gitignore` file excludes env files (names starting with .env), and it also excludes Docker override files.

## Infrastructure

```mermaid
flowchart TD
    laptop["Student computer"]
    php["PHP built-in server on port 8000"]
    mysql["MySQL server on localhost"]
    files["Repository files"]

    files --> php
    php -->|"mysqli with DB_HOST and DB_NAME"| mysql
    laptop --> php
    laptop --> files
```

## Build

Not applicable: no build step exists. The files are used as they are.

## Tests in the pipeline

Not applicable: no automated tests and no CI workflow exist in the repository.
