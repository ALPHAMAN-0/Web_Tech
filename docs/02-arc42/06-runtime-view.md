# 6. Runtime view

This section shows four scenarios: two book app flows, the session login demo and the browser-only
student page. The participants use the same names as the [C4 Level 2 and 3 diagrams](../03-c4-model/README.md).

## Scenario 1: the book list loads

When the page opens, its script asks the endpoint for all books. The reply fills the table and the stats.
The endpoint is called with GET (`ajax_handler.php?action=getAll`). Source: `Final Term/LabTask(08.05.2026)/View/index.php`.

```mermaid
sequenceDiagram
    participant B as Browser
    participant V as Book View Page
    participant A as Book AJAX Endpoint
    participant C as Book Controller
    participant M as Book Model
    participant D as Library Database

    B->>V: open the page
    V->>A: GET with action getAll
    A->>C: handleRequest with getAll
    C->>M: getAllBooks
    M->>D: SELECT all books ORDER BY id DESC
    D-->>M: rows
    M-->>C: array of books
    C-->>A: JSON success true and books
    A-->>V: JSON reply
    V-->>B: render table and stats
```

## Scenario 2: a book is added

The form sends a POST request with `action=add`. The page checks the three fields first. The
controller checks them again. If the check passes, the model inserts the row. The status is taken from
the form (`available` or `unavailable`, default `available`), and the controller does not check it
against those two values (see [section 11](11-risks-and-technical-debt.md), R-07).

```mermaid
sequenceDiagram
    participant B as Browser
    participant V as Book View Page
    participant A as Book AJAX Endpoint
    participant C as Book Controller
    participant M as Book Model
    participant D as Library Database

    B->>V: click Add Book
    V->>V: check title, author and category are filled
    V->>A: POST with action add and fields
    A->>C: handleRequest with add
    alt a required field is empty
        C-->>A: JSON success false and message
    else all fields present
        C->>M: addBook
        M->>D: INSERT into books
        D-->>M: result
        M-->>C: true or false
        C-->>A: JSON success and message
    end
    A-->>V: JSON reply
    V-->>B: show toast, reset form and reload list
```

Notable points: the controller trims the text fields. The model escapes each string with
`mysqli_real_escape_string` before it is placed in the SQL text. Source paths:
`Final Term/LabTask(08.05.2026)/Controllers/BookController.php`, `Final Term/LabTask(08.05.2026)/Model/BookModel.php`.

## Scenario 3: the session login demo

The login page (`index.html`) posts the form to `login.php`. A correct login stores the user name in the
session and redirects to `dashboard.php`. The dashboard checks the session and sends the visitor back
to `index.html`, the login page, when there is no session. Logout clears and destroys the session and
redirects to `index.html`. The lab brief in `Final Term/Lab Task (Understand Session cokkiee)/Lab Task/task.md`
describes this flow.

```mermaid
sequenceDiagram
    participant B as Browser
    participant L as login.php
    participant S as PHP session
    participant D as dashboard.php

    B->>L: POST username and password
    L->>S: session_start and store user on success
    alt login is correct
        L-->>B: redirect to dashboard.php
        B->>D: GET dashboard.php
        D->>S: read user
        D-->>B: welcome page
    else login is wrong
        L-->>B: text Invalid username or password
    end
```

## Scenario 4: a student is added in the browser

The student page runs only in the browser. No request leaves the page. Deleting a student asks for
confirmation first.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Student page script
    participant L as Student list in the page

    U->>P: type name and roll, then click Add
    P->>P: check that the name is not empty
    P->>L: append a list item with buttons
    P->>P: update total, present and absent counts
    P->>P: apply the search filter
    P-->>U: cleared inputs and disabled Add button
```

**Evidence:** `Final Term/LabTask(08.05.2026)/View/index.php`, `Final Term/LabTask(08.05.2026)/View/ajax_handler.php`,
`Final Term/Lab Task (Understand Session cokkiee)/Lab Task/login.php`, `.../dashboard.php`, `.../logout.php`,
`MID TERM/Student_Management/app.js`
