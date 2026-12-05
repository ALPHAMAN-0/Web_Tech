# 3. Context and scope

This section shows who uses the system and what the system talks to. The system diagram is in
[C4 Level 1: System context](../03-c4-model/01-system-context.md) and the parts are in
[C4 Level 2: Container](../03-c4-model/02-container.md).

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Student | Lab code, files and the PHP server command | Running pages and a local book app |
| Visitor (browser user) | Page requests, and book add, edit and delete requests | Pages, book lists and JSON replies |
| Image host | Nothing (the browser fetches images) | Project images |

The repository is a learning record. It holds the work for a web technology course, with one unit
for static pages and one for PHP. The data in the code is sample data written for the labs.
(inferred) The book app models a library, but it is a lab exercise, not a live service.

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Local web server | HTTP, port 8000 on localhost | Browser to PHP built-in server |
| Book data | SQL over mysqli | PHP to MySQL, settings from `DB_HOST` and `DB_NAME` |
| Book replies | JSON with `success` and `message` | PHP to the page script (`fetch`) |
| Project images | HTTPS | Browser to an external image host |
| Theme choice | `localStorage` | Script to browser storage |
| Profile and contact links | Links (`mailto:` and external URLs) | Browser to external sites |

The system has no inbound interface from the internet. The PHP server listens only when a student
starts it. (inferred from the local run instructions in `README.md`)

## Scope

In scope:

- The static HTML, CSS and JavaScript exercises under `MID TERM/`.
- The PHP exercises, the session demo and the book app under `Final Term/`.
- The IDE run settings under `.vscode/`.

Out of scope:

- Any hosting, deployment or CI. No such files exist.
- Real user accounts. The session demo uses one fixed login (see section 8).
- Any external service beyond the image host and the profile links used by the portfolio page.

## Related notes

The root notes `ARCHITECTURE.md` and `CLAUDE.md` describe the same folders in a shorter form. They
are outside this docs folder and are not changed by it.

**Evidence:** `README.md`, `.vscode/tasks.json`, `MID TERM/Lab_Task_Portfolio/script.js`, `MID TERM/Student_Management/app.js`,
`Final Term/LabTask(08.05.2026)/config/db.php`, `Final Term/LabTask(08.05.2026)/View/ajax_handler.php`
