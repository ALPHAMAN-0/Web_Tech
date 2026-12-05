# 6. Runtime view

Four scenarios show how the parts work together. Scenario 1 and scenario 2 cover the book app. Scenario 3 covers the session demo. Scenario 4 covers the student page, which runs only in the browser.

## Scenario 1: the book list loads

When the page opens, its script asks the endpoint for all books. The reply fills the table and the stats.

```mermaid
sequenceDiagram
    participant B as Browser
    participant V as View index page
    participant A as Ajax handler
    participant C as Book controller
    participant M as Book model
    participant D as MySQL library_db

    B->>V: open the page
    V->>A: GET with action getAll
    A->>C: handleRequest with getAll
    C->>M: getAllBooks
    M->>D: SELECT all books ordered by id
    D-->>M: rows
    M-->>C: array of books
    C-->>A: JSON success true and books
    A-->>V: JSON reply
    V-->>B: render table and stats
```

## Scenario 2: a book is added

The form sends a POST request with `action=add`. The controller checks the three required fields first. If the check passes, the model inserts the row.

```mermaid
sequenceDiagram
    participant B as Browser
    participant V as View index page
    participant A as Ajax handler
    participant C as Book controller
    participant M as Book model
    participant D as MySQL library_db

    B->>V: click Add Book
    V->>V: check title author and category are filled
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
    V-->>B: show toast then reset form and reload list
```

## Scenario 3: the session login demo

The login page posts the form to the login file. A correct login stores the user name in the session. The dashboard checks the session and sends the visitor back to the login page when there is no session.

```mermaid
sequenceDiagram
    participant B as Browser
    participant L as login php
    participant S as PHP session
    participant D as dashboard php

    B->>L: POST username and password
    L->>S: session_start and store user on success
    alt login is correct
        L-->>B: redirect to dashboard php
        B->>D: GET dashboard php
        D->>S: read user
        D-->>B: welcome page
    else login is wrong
        L-->>B: text Invalid username or password
    end
```

## Scenario 4: a student is added in the browser

The student page runs only in the browser. No request leaves the page.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Student page script
    participant L as Student list in the page

    U->>P: type name and roll then click Add
    P->>P: check that the name is not empty
    P->>L: append a list item with buttons
    P->>P: update total and present and absent counts
    P->>P: apply the search filter
    P-->>U: cleared inputs and disabled Add button
```
