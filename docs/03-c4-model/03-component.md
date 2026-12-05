# C4 Level 3: Component, inside the containers

Level 3 shows the parts inside one container. Only the book library app has enough internal structure
to draw. It is for developers.

## Book library app (inside PHP Lab Scripts)

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])
    db[("<b>Library Database</b><br/>[Container: MySQL]")]
    subgraph appBoundary ["PHP Lab Scripts: book library app [Container]"]
        view["<b>Book View Page</b><br/>[Component: PHP page with JavaScript]<br/>Shows the form, the stats and the table"]
        endpoint["<b>Book AJAX Endpoint</b><br/>[Component: PHP]<br/>Sets JSON output and reads the action"]
        ctrl["<b>Book Controller</b><br/>[Component: PHP]<br/>Checks input and routes each action"]
        model["<b>Book Model</b><br/>[Component: PHP with mysqli]<br/>Runs the SQL for each action"]
        cfg["<b>Database Config</b><br/>[Component: PHP mysqli]<br/>Opens the connection from environment variables"]
    end

    visitor -->|"Adds, edits, lists and deletes books in<br/>[HTTP]"| view
    view -->|"Calls with fetch and an action value<br/>[HTTP, JSON reply]"| endpoint
    endpoint -->|"Passes the request to<br/>[PHP function call]"| ctrl
    ctrl -->|"Calls the data functions<br/>[PHP function call]"| model
    model -->|"Gets a connection from<br/>[PHP function call]"| cfg
    cfg -->|"Opens a connection to<br/>[mysqli over TCP]"| db
    model -->|"Runs SELECT, INSERT, UPDATE and DELETE on<br/>[SQL via mysqli]"| db

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class visitor c4person
    class db c4container
    class view,endpoint,ctrl,model,cfg c4component
    style appBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Book View Page | Component | PHP page with JavaScript | Shows the form, the stats and the table. Checks the three fields, then calls the endpoint with `fetch`. | `Final Term/LabTask(08.05.2026)/View/index.php` |
| Book AJAX Endpoint | Component | PHP | Sets the JSON content type, reads `action` from `$_REQUEST` and passes it to the controller. | `Final Term/LabTask(08.05.2026)/View/ajax_handler.php` |
| Book Controller | Component | PHP | Handles `getAll`, `getOne`, `add`, `update` and `delete`. Checks required fields and builds the JSON reply. | `Final Term/LabTask(08.05.2026)/Controllers/BookController.php` |
| Book Model | Component | PHP with mysqli | Runs the SQL for each action. Escapes strings and casts ids to integers. | `Final Term/LabTask(08.05.2026)/Model/BookModel.php` |
| Database Config | Component | PHP mysqli | Opens a connection with `getConnection`, using `DB_HOST`, `DB_USER`, `DB_PASS` and `DB_NAME`. | `Final Term/LabTask(08.05.2026)/config/db.php` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | Book View Page | Adds, edits, lists and deletes books | HTTP |
| Book View Page | Book AJAX Endpoint | Calls with an action value | HTTP, JSON reply |
| Book AJAX Endpoint | Book Controller | Passes the request | PHP function call |
| Book Controller | Book Model | Calls the data functions | PHP function call |
| Book Model | Database Config | Gets a connection | PHP function call |
| Database Config | Library Database | Opens a connection | mysqli over TCP |
| Book Model | Library Database | Runs the SQL | SQL via mysqli |

## Other containers

No component diagram for Static Lab Pages: each lab folder is a single page with its own style sheet
and script. The student page and the portfolio are each one script, described in
[arc42 section 5](../02-arc42/05-building-block-view.md).

No component diagram for the session demo and the PHP basics: each file is one short script.

No component diagram for Library Database and Browser Local Storage: they are data stores.

**Evidence:** `Final Term/LabTask(08.05.2026)/View/index.php`, `Final Term/LabTask(08.05.2026)/View/ajax_handler.php`,
`Final Term/LabTask(08.05.2026)/Controllers/BookController.php`, `Final Term/LabTask(08.05.2026)/Model/BookModel.php`,
`Final Term/LabTask(08.05.2026)/config/db.php`
