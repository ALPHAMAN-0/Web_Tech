# C4 Level 2: Container, inside the Web_Tech exercises

This diagram zooms into the system box. It shows the four runnable parts and how they talk. It is for
technical readers.

```mermaid
flowchart TB
    student(["<b>Student</b><br/>[Person]"])
    visitor(["<b>Visitor</b><br/>[Person]"])
    subgraph boundary ["Web_Tech exercises [Software System]"]
        static["<b>Static Lab Pages</b><br/>[Container: HTML, CSS, vanilla JavaScript]<br/>Mid-term labs, portfolio and student page"]
        php["<b>PHP Lab Scripts</b><br/>[Container: PHP, built-in server]<br/>PHP basics, forms, session demo and book app"]
        db[("<b>Library Database</b><br/>[Container: MySQL]<br/>Table books in library_db")]
        store[("<b>Browser Local Storage</b><br/>[Container: localStorage]<br/>Theme choice")]
    end
    img["<b>Image host</b><br/>[External System]<br/>Project images"]

    visitor -->|"Opens pages using<br/>[HTTP or file]"| static
    visitor -->|"Uses the book app and session demo using<br/>[HTTP on localhost:8000]"| php
    student -->|"Runs the PHP server and edits files using<br/>[local files]"| php
    static -->|"Reads and writes the theme using<br/>[localStorage]"| store
    static -->|"Loads project images using<br/>[HTTPS]"| img
    php -->|"Reads and writes book records using<br/>[SQL over mysqli]"| db

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class student,visitor c4person
    class static,php,db,store c4container
    class img c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Static Lab Pages | Container | HTML, CSS, vanilla JavaScript | Shows the mid-term labs, the portfolio and the student page. Opens directly in a browser. |
| PHP Lab Scripts | Container | PHP, PHP built-in server | Runs the PHP labs, the session demo and the book app. Keeps PHP session data on the server. |
| Library Database | Container (data store) | MySQL, database `library_db` | Stores the books table. Created by `database.sql`. |
| Browser Local Storage | Container (data store) | Browser `localStorage` | Keeps the dark or light theme choice. |
| Image host | External system | HTTPS image service | Serves the project images. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | Static Lab Pages | Opens pages | HTTP or file |
| Visitor | PHP Lab Scripts | Uses the book app and session demo | HTTP on `localhost:8000` |
| Student | PHP Lab Scripts | Runs the PHP server and edits the files | Local files, `php -S localhost:8000` |
| Static Lab Pages | Browser Local Storage | Reads and writes the theme choice | `localStorage` |
| Static Lab Pages | Image host | Loads project images | HTTPS |
| PHP Lab Scripts | Library Database | Reads and writes book records | SQL over mysqli |

The PHP Lab Scripts container runs the book app, whose internal parts are in
[Level 3](03-component.md). The static pages and the PHP scripts do not call each other.

**Evidence:** `MID TERM/Student_Management/app.js`, `MID TERM/Lab_Task_Portfolio/script.js`,
`Final Term/LabTask(08.05.2026)/View/index.php`, `Final Term/LabTask(08.05.2026)/config/db.php`,
`Final Term/LabTask(08.05.2026)/config/database.sql`, `README.md`
