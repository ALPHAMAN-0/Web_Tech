# C4 Level 1: System context, Web_Tech exercises

This diagram shows the Web_Tech exercises as one system, the people who use it and the one external
service it loads. It is for everyone.

```mermaid
flowchart TB
    student(["<b>Student</b><br/>[Person]<br/>Writes, runs and marks the lab exercises"])
    visitor(["<b>Visitor</b><br/>[Person]<br/>Opens the portfolio, labs and book app in a browser"])
    web["<b>Web_Tech exercises</b><br/>[Software System]<br/>Lab pages, portfolio, student page, PHP labs and book library app"]
    img["<b>Image host</b><br/>[External System]<br/>Serves the portfolio project images"]

    student -->|"Edits and runs the labs using<br/>[files and PHP built-in server]"| web
    visitor -->|"Views pages and uses the book app using<br/>[HTTP or file]"| web
    web -->|"Loads project images using<br/>[HTTPS]"| img

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class student,visitor c4person
    class web c4system
    class img c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Student | Person | Not applicable | Writes and runs the lab exercises. The repository owner. |
| Visitor | Person | Web browser | Opens the pages and uses the book app. |
| Web_Tech exercises | Software system | HTML, CSS, JavaScript, PHP, MySQL | The course exercises and the two small apps. |
| Image host | External system | HTTPS image service | Serves the project images on the portfolio page. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Student | Web_Tech exercises | Edits and runs the labs | Files, PHP built-in server on `localhost:8000` |
| Visitor | Web_Tech exercises | Views pages and uses the book app | HTTP on localhost, or opening a file |
| Web_Tech exercises | Image host | Loads project images | HTTPS |

The system has no inbound interface from the internet. The PHP server listens only while a student
starts it (inferred from the run instructions in `README.md`).

**Evidence:** `README.md`, `.vscode/tasks.json`, `MID TERM/Lab_Task_Portfolio/script.js`
