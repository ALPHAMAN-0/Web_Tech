# 3. Context and scope

## Business context

The repository is a learning record. It holds the work for a web technology course, with one unit for static pages and one for PHP. The data in the code is sample data written for the labs. (inferred) The book app models a university library, but it is a lab exercise, not a live service.

## Scope

In scope:

- The static HTML, CSS and JavaScript exercises under `MID TERM/`.
- The PHP exercises, the session demo and the book app under `Final Term/`.
- The IDE run settings under `.vscode/`.

Out of scope:

- Any hosting, deployment or CI. No such files exist.
- Real user accounts. The session demo uses one fixed login (see section 8).
- Any external service beyond the image host and the profile links used by the portfolio page.

## Technical context

```mermaid
flowchart TD
    student["Student or visitor with a browser"]
    web["Static pages in MID TERM folder"]
    php["PHP scripts run by PHP built-in server"]
    db["MySQL database library_db"]
    img["External image host used by portfolio"]
    links["External profile links in portfolio"]

    student -->|"opens pages"| web
    student -->|"opens PHP pages on localhost 8000"| php
    php -->|"SQL over mysqli"| db
    web -->|"loads images"| img
    student -->|"follows links"| links
```

## External interfaces

| Interface | Direction | Used by |
|-----------|-----------|---------|
| HTTP on localhost, port 8000 | Browser to PHP built-in server | `Final Term/LabTask(08.05.2026)/View/index.php`, `Final Term/LabTask(08.05.2026)/View/ajax_handler.php`, and the session demo pages. |
| MySQL protocol through mysqli | PHP to MySQL | `Final Term/LabTask(08.05.2026)/config/db.php`, `Model/BookModel.php`. |
| Image host | Browser to external host | `MID TERM/Lab_Task_Portfolio/script.js` (project card images). |
| Local storage in the browser | Script to browser | `MID TERM/Student_Management/app.js`, `MID TERM/Lab_Task_Portfolio/script.js`. |
| Profile and contact links | Browser to external sites | `MID TERM/Lab_Task_Portfolio/index.html`. |

The system has no inbound interface from the internet. The PHP server listens only when a student starts it. (inferred from the local run instructions in `README.md`)

## Related notes

The root notes `ARCHITECTURE.md` and `CLAUDE.md` describe the same folders in a shorter form. They are not part of this docs set.
