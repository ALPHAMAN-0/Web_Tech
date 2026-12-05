# C4 Level 4: Code, the book entity

This diagram shows the one domain entity in the code: a book. It is taken from the `books` table
in the schema. It is for developers. The book data has no classes; the fields below are the table
columns that the model reads and writes.

```mermaid
classDiagram
    class Book {
        +int id
        +string title
        +string author
        +string category
        +string status
        +timestamp created_at
    }
```

`status` is an `ENUM` with the values `available` and `unavailable`, and it defaults to `available`.
`title`, `author` and `category` are required by the controller, and the table requires them too.
`created_at` is set by the database when a row is inserted. There are no relations to other tables.

**Evidence:** `Final Term/LabTask(08.05.2026)/config/database.sql`, `Final Term/LabTask(08.05.2026)/Model/BookModel.php`,
`Final Term/LabTask(08.05.2026)/Controllers/BookController.php`
