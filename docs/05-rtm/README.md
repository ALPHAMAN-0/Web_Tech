# Requirements Traceability Matrix

The requirements below come from the README and the root notes, from the `task.md` lab briefs in
the repository, and from behaviour that the code clearly implements (marked `Inferred from code`).
The repository has no requirements document and no issue list. They were traced against commit
`d6d0d42` on 2026-12-06. Four rows were added in this trace: FR-18, FR-19, FR-20 and NFR-06.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Show the numbered mid-term HTML, CSS and JavaScript lab pages in a browser. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `MID TERM/LAB_TASK_01.html`, `MID TERM/Lab_Task_1.1/index.html`, `MID TERM/Lab_Task_3.2/Lab_Task_O8.js` | None (no automated test) | Implemented |
| FR-02 | Show a portfolio page with home, about, projects and contact sections. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-use-plain-html-css-and-vanilla-javascript.md) | `MID TERM/Lab_Task_Portfolio/index.html`, `MID TERM/Lab_Task_Portfolio/style.css` | None (no automated test) | Implemented |
| FR-03 | Build the portfolio project cards from a list of projects in the script. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `MID TERM/Lab_Task_Portfolio/script.js` | None (no automated test) | Implemented |
| FR-04 | Check name, email, subject and message in the portfolio contact form before it accepts input. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `MID TERM/Lab_Task_Portfolio/script.js` | None (no automated test) | Implemented |
| FR-05 | Send the contact form message to the site owner. | Inferred from code (the page offers a Send Message button) | [§11](../02-arc42/11-risks-and-technical-debt.md) R-11, [§10](../02-arc42/10-quality-requirements.md) QS-09 | `MID TERM/Lab_Task_Portfolio/script.js` (shows the success text without sending) | None (no automated test) | Not implemented |
| FR-06 | Add, edit and delete students that have a name and a roll number. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) scenario 4 | `MID TERM/Student_Management/app.js`, `MID TERM/Student_Management/index.html` | None (no automated test) | Implemented |
| FR-07 | Mark each student as present or absent, and show the present and absent counts. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `MID TERM/Student_Management/app.js` | None (no automated test) | Implemented |
| FR-08 | Search the student list, sort it A to Z, and highlight the first student. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) scenario 4 | `MID TERM/Student_Management/app.js` | None (no automated test) | Implemented |
| FR-09 | Remember the dark or light theme in browser storage on the student page and the portfolio page. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `MID TERM/Student_Management/app.js`, `MID TERM/Lab_Task_Portfolio/script.js` | None (no automated test) | Implemented |
| FR-10 | Show all books, with the total, available and unavailable counts. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) scenario 1, [ADR-0004](../04-adr/0004-book-app-json-action-endpoint-with-layers.md) | `Final Term/LabTask(08.05.2026)/View/index.php`, `Final Term/LabTask(08.05.2026)/Controllers/BookController.php`, `Final Term/LabTask(08.05.2026)/Model/BookModel.php` | None (no automated test) | Implemented |
| FR-11 | Add, edit and delete a book. | Inferred from code | [§6](../02-arc42/06-runtime-view.md) scenario 2, [ADR-0004](../04-adr/0004-book-app-json-action-endpoint-with-layers.md) | `Final Term/LabTask(08.05.2026)/View/ajax_handler.php`, `Final Term/LabTask(08.05.2026)/Controllers/BookController.php`, `Final Term/LabTask(08.05.2026)/Model/BookModel.php` | None (no automated test) | Implemented |
| FR-12 | Require a title, an author and a category for each book. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `Final Term/LabTask(08.05.2026)/Controllers/BookController.php`, `Final Term/LabTask(08.05.2026)/View/index.php` | None (no automated test) | Implemented |
| FR-13 | Store books in a MySQL table that has an availability status. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-mysqli-with-environment-configured-connection.md), [C4 Level 4](../03-c4-model/04-code.md) | `Final Term/LabTask(08.05.2026)/config/database.sql`, `Final Term/LabTask(08.05.2026)/Model/BookModel.php` | None (no automated test) | Implemented |
| FR-14 | Log in with one fixed demo account, show a dashboard that needs a session, and log out. The demo exists in two copies. | `Final Term/Lab Task (Understand Session cokkiee)/Lab Task/task.md` (lab brief) | [§6](../02-arc42/06-runtime-view.md) scenario 3, [§8](../02-arc42/08-crosscutting-concepts.md) | `Final Term/Lab Task (Understand Session cokkiee)/Lab Task/login.php`, `Final Term/Lab Task (Understand Session cokkiee)/Lab Task/dashboard.php`, `Final Term/Lab Task (Understand Session cokkiee)/Lab Task/logout.php`, `Final Term/Lab Task (Understand Session cokkiee)/Sample Task/login.php` | None (no automated test) | Implemented |
| FR-15 | Show PHP basics examples for variables, operators and control flow. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Final Term/Php language/php Basic/Variables.php`, `Final Term/Php language/php Basic/Operations.php`, `Final Term/Php language/php Basic/controlFlow.php` | None (no automated test) | Implemented |
| FR-16 | Show PHP form examples that check required fields. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§11](../02-arc42/11-risks-and-technical-debt.md) R-13 | `Final Term/Php language/PHP Forms /phpfromRequired.php`, `Final Term/Php language/PHP Forms /phpFromValidation.php` | None (no automated test) | Partial |
| FR-17 | Run the PHP labs locally with the PHP built-in server. | `README.md` | [§7](../02-arc42/07-deployment-view.md), [C4 Deployment](../03-c4-model/05-deployment.md) | `README.md`, `.vscode/tasks.json`, `.vscode/launch.json` | None (no automated test) | Implemented |
| FR-18 | Let the user set a book's availability (`available` or `unavailable`) when adding or editing it. | Inferred from code | [§6](../02-arc42/06-runtime-view.md) scenario 2, [§8](../02-arc42/08-crosscutting-concepts.md), [C4 Level 4](../03-c4-model/04-code.md) | `Final Term/LabTask(08.05.2026)/View/index.php`, `Final Term/LabTask(08.05.2026)/Controllers/BookController.php`, `Final Term/LabTask(08.05.2026)/config/database.sql` | None (no automated test) | Implemented |
| FR-19 | Show a menu button on small screens and a button that scrolls back to the top of the portfolio page. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `MID TERM/Lab_Task_Portfolio/index.html`, `MID TERM/Lab_Task_Portfolio/script.js` | None (no automated test) | Implemented |
| FR-20 | Ask the user to confirm before a book or a student is deleted. | Inferred from code | [§6](../02-arc42/06-runtime-view.md) scenario 4, [§8](../02-arc42/08-crosscutting-concepts.md) | `Final Term/LabTask(08.05.2026)/View/index.php`, `MID TERM/Student_Management/app.js` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Keep each exercise folder self-contained, with no code shared between folders. | `ARCHITECTURE.md`, `CLAUDE.md` | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0006](../04-adr/0006-keep-each-exercise-folder-self-contained.md) | `MID TERM/Lab_Task_1.1/index.html`, `MID TERM/Lab_Task_2.1/index.html`, `MID TERM/Lab_Task_Portfolio/index.html` | None (no automated test) | Implemented |
| NFR-02 | Run without a build step or a package manager. | Inferred from code | [§4](../02-arc42/04-solution-strategy.md), [ADR-0002](../04-adr/0002-use-plain-html-css-and-vanilla-javascript.md), [ADR-0003](../04-adr/0003-use-plain-php-without-framework.md) | `MID TERM/Student_Management/index.html`, `Final Term/LabTask(08.05.2026)/View/index.php` | None (no automated test) | Implemented |
| NFR-03 | Escape text from the database before it is shown on the book page (protection against XSS). | Inferred from code (a comment in the page says "Escape HTML to prevent XSS") | [§8](../02-arc42/08-crosscutting-concepts.md), [§11](../02-arc42/11-risks-and-technical-debt.md) R-05 | `Final Term/LabTask(08.05.2026)/View/index.php` | None (no automated test) | Partial |
| NFR-04 | Protect the book queries from SQL injection. | Inferred from code (a comment in the model says "Escape to prevent SQL injection") | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0005](../04-adr/0005-mysqli-with-environment-configured-connection.md), [§11](../02-arc42/11-risks-and-technical-debt.md) R-04 | `Final Term/LabTask(08.05.2026)/Model/BookModel.php` | None (no automated test) | Partial |
| NFR-05 | Adapt the book page layout to narrow screens. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md) QS-08 | `Final Term/LabTask(08.05.2026)/View/index.php` | None (no automated test) | Implemented |
| NFR-06 | Adapt the portfolio page layout to narrow screens (media queries at 768 and 480 pixels). | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) styling | `MID TERM/Lab_Task_Portfolio/style.css` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 26 (20 FR, 6 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 22 / 3 / 1 / 0 / 0 |

Partial: FR-16, NFR-03, NFR-04. Not implemented: FR-05.

## Gaps

- **No automated test:** all 26 requirements. There is no test file in the repository.
- **Stated but not implemented:** FR-05 (the portfolio contact form shows a success message, but it does not send the message).
- **Partial:** FR-16 (`Final Term/Php language/PHP Forms /from Validation.php` posts to `welcome.php`, which is not in the repository, and `phpFromValidation.php` has no opening PHP tag). NFR-03 (`escHtml` does not escape single quotes, so the inline `onclick` breaks on such a title). NFR-04 (strings are escaped, not bound).
- **Not verified by reading:** none. Layout rules (NFR-05, NFR-06) are judged from the media queries, not by viewing the pages.

**Gaps in the code that are not stated as requirements** (observed, listed for the owner to decide):

- The book app has no login. Any visitor who can reach the endpoint can change books. See risk R-01 in [section 11](../02-arc42/11-risks-and-technical-debt.md).
- The status value of a book is not checked in the controller. See risk R-07.
- The book endpoint reads GET and POST data for write actions. See risk R-02.
