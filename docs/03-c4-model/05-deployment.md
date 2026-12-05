# C4 Deployment: how the parts run on a student computer

The repository has no deployment target: no hosting file, no container file and no CI workflow. This
diagram shows how the parts run locally, which is the only way they run. Production hosting is
unknown. It is for developers and operators.

```mermaid
flowchart TB
    subgraph laptop ["Student computer [Deployment node: developer machine]"]
        browser["<b>Web browser</b><br/>[Deployment node: browser]<br/>Runs the page scripts and holds the theme"]
        files["<b>Static Lab Pages</b><br/>[Container: HTML, CSS, JavaScript files]<br/>Opened from disk or served"]
        php["<b>PHP Lab Scripts</b><br/>[Container: PHP built-in server on port 8000]<br/>Started with php -S localhost:8000"]
        dbI[("<b>Library Database</b><br/>[Container: MySQL on localhost]<br/>Database library_db (inferred from the default DB_HOST)")]
    end

    browser -->|"Opens files from<br/>[file system]"| files
    browser -->|"Requests pages from<br/>[HTTP on localhost:8000]"| php
    php -->|"Connects with DB_HOST and DB_NAME<br/>[mysqli, local TCP]"| dbI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class files,php,dbI c4container
    style laptop fill:none,stroke:#444444
```

## Notes

- The static pages need only a browser. The PHP labs need PHP and the built-in server, started from
  the PHP folder. `.vscode/tasks.json` starts the server on port 8000 for one folder.
- The book app needs a MySQL server. Its database and table are created by `database.sql`.
- Environment variables set the database settings. The defaults are `localhost`, `root`, an empty
  password and `library_db`. See [arc42 section 7](../02-arc42/07-deployment-view.md).
- Nothing is deployed to a server. Production hosting is unknown (no evidence in the repository).

**Evidence:** `README.md`, `.vscode/tasks.json`, `Final Term/LabTask(08.05.2026)/config/db.php`,
`Final Term/LabTask(08.05.2026)/config/database.sql`, `.gitignore`
