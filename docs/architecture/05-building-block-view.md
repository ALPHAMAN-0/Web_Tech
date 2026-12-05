# 5. Building block view

## Level 1: the exercise groups

```mermaid
flowchart TD
    repo["Web_Tech repository"]
    repo --> mid["MID TERM static labs"]
    repo --> port["Portfolio page"]
    repo --> stud["Student management page"]
    repo --> basics["PHP basics and forms"]
    repo --> sess["Session login demo"]
    repo --> book["Book library app"]
    repo --> ide["VS Code run settings"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| MID TERM static labs | Numbered HTML, CSS and JavaScript lab pages. Each one shows one lab task. | `MID TERM/LAB_TASK_01.html`, `MID TERM/Lab_Task_1.1/`, `MID TERM/Lab_Task_3.2/` and the other Lab_Task folders and files under MID TERM |
| Portfolio page | Personal portfolio with sections for home, about, projects and contact. | `MID TERM/Lab_Task_Portfolio/` |
| Student management page | Front-end list of students with add, edit, delete, search, sort and attendance counts. | `MID TERM/Student_Management/` |
| PHP basics and forms | Short PHP scripts for variables, operators, control flow and form input. | `Final Term/Php language/` |
| Session login demo | Login, dashboard and logout with PHP sessions. Two copies. | `Final Term/Lab Task (Understand Session cokkiee)/` |
| Book library app | PHP app for books, split into controller, model, view and config. | `Final Term/LabTask(08.05.2026)/` |
| VS Code run settings | Tasks and a launch profile that start the PHP built-in server. | `.vscode/tasks.json`, `.vscode/launch.json` |

Two more folders hold material and are not code: `MID TERM/PDF/` (lab instruction PDFs) and `MID TERM/IMAGE/` (images for the single-file labs). `Final Term/Lab Task/task.md` and one `task.md` in the session demo folder are empty.

## Level 2: the book library app

The app has four layers. A view calls the controller through one endpoint. The controller calls the model. The model reads its connection from the config folder.

```mermaid
flowchart TD
    browser["Browser"]
    view["View: index.php page with JavaScript"]
    ajax["View: ajax_handler.php endpoint"]
    ctrl["Controller: BookController.php handleRequest"]
    model["Model: BookModel.php data functions"]
    cfg["Config: db.php getConnection"]
    sql["Config: database.sql schema and sample rows"]
    db["MySQL database library_db"]

    browser --> view
    view -->|"fetch with action"| ajax
    ajax --> ctrl
    ctrl --> model
    model --> cfg
    cfg --> db
    sql -.->|"creates table books"| db
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| View page | Shows the form, the stats and the table. Calls the endpoint with `fetch`. Escapes text with `escHtml`. | `Final Term/LabTask(08.05.2026)/View/index.php` |
| AJAX endpoint | Sets the JSON content type. Reads the `action` value from `$_REQUEST` and passes it to the controller. | `Final Term/LabTask(08.05.2026)/View/ajax_handler.php` |
| Controller | Handles the actions `getAll`, `getOne`, `add`, `update` and `delete`. Checks required fields and builds the JSON reply. | `Final Term/LabTask(08.05.2026)/Controllers/BookController.php` |
| Model | Runs the SQL for each action. Escapes strings and casts ids to integers. | `Final Term/LabTask(08.05.2026)/Model/BookModel.php` |
| Config | Opens a `mysqli` connection from environment variables. | `Final Term/LabTask(08.05.2026)/config/db.php` |
| Schema | Creates the `library_db` database and the `books` table, and adds five sample rows. | `Final Term/LabTask(08.05.2026)/config/database.sql` |

The view page, the endpoint and the controller all belong to the view side of the app. The file layout matches the roles, but the view file holds both HTML and JavaScript. (inferred from the file contents)
