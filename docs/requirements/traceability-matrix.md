# Requirements traceability matrix

Last updated: 2026-12-05

## 1. Sources and legend

**Where the requirements come from.** The repository has no requirements document and no issue list. Most rows are inferred from the code, and their source column says so. Some rows use the root notes `README.md`, `ARCHITECTURE.md` and `CLAUDE.md`. The lab task texts are not in the repository, because the two `task.md` files are empty.

**Status legend**

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says, as far as static reading shows. |
| Partial | Some of the requirement is in the code. Gaps are named in the row or in section 4. |
| Not implemented | The requirement is described, but the code does not do it. |
| Unverified | Static reading cannot tell whether it works. No row uses this status now. |

**Design column.** Links go to arc42 sections (`§`) and to ADRs.

**Verification column.** No automated tests exist in this repository, so every row says `None (no automated test)`.

## 2. Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Show the numbered mid-term HTML, CSS and JavaScript lab pages in a browser. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `MID TERM/LAB_TASK_01.html`, `MID TERM/Lab_Task_1.1/index.html`, `MID TERM/Lab_Task_3.2/Lab_Task_O8.js` | None (no automated test) | Implemented |
| FR-02 | Show a portfolio page with home, about, projects and contact sections. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-use-plain-html-css-and-vanilla-javascript.md) | `MID TERM/Lab_Task_Portfolio/index.html`, `MID TERM/Lab_Task_Portfolio/style.css` | None (no automated test) | Implemented |
| FR-03 | Build the portfolio project cards from a list of projects in the script. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `MID TERM/Lab_Task_Portfolio/script.js` | None (no automated test) | Implemented |
| FR-04 | Check name, email, subject and message in the portfolio contact form before it accepts input. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `MID TERM/Lab_Task_Portfolio/script.js` | None (no automated test) | Implemented |
| FR-05 | Send the contact form message to the site owner. | Inferred from code (the page offers a Send Message button) | [§11](../architecture/11-risks-and-technical-debt.md) R-11 | `MID TERM/Lab_Task_Portfolio/script.js` (shows the success text without sending) | None (no automated test) | Not implemented |
| FR-06 | Add, edit and delete students that have a name and a roll number. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `MID TERM/Student_Management/app.js`, `MID TERM/Student_Management/index.html` | None (no automated test) | Implemented |
| FR-07 | Mark each student as present or absent, and show the present and absent counts. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `MID TERM/Student_Management/app.js` | None (no automated test) | Implemented |
| FR-08 | Search the student list, sort it A to Z, and highlight the first student. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `MID TERM/Student_Management/app.js` | None (no automated test) | Implemented |
| FR-09 | Remember the dark or light theme in browser storage on the student page and the portfolio page. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `MID TERM/Student_Management/app.js`, `MID TERM/Lab_Task_Portfolio/script.js` | None (no automated test) | Implemented |
| FR-10 | Show all books, with the total, available and unavailable counts. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-book-app-json-action-endpoint-with-layers.md) | `Final Term/LabTask(08.05.2026)/View/index.php`, `Final Term/LabTask(08.05.2026)/Controllers/BookController.php`, `Final Term/LabTask(08.05.2026)/Model/BookModel.php` | None (no automated test) | Implemented |
| FR-11 | Add, edit and delete a book. | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-book-app-json-action-endpoint-with-layers.md) | `Final Term/LabTask(08.05.2026)/View/ajax_handler.php`, `Final Term/LabTask(08.05.2026)/Controllers/BookController.php`, `Final Term/LabTask(08.05.2026)/Model/BookModel.php` | None (no automated test) | Implemented |
| FR-12 | Require a title, an author and a category for each book. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `Final Term/LabTask(08.05.2026)/Controllers/BookController.php`, `Final Term/LabTask(08.05.2026)/View/index.php` | None (no automated test) | Implemented |
| FR-13 | Store books in a MySQL table that has an availability status. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-mysqli-with-environment-configured-connection.md) | `Final Term/LabTask(08.05.2026)/config/database.sql`, `Final Term/LabTask(08.05.2026)/Model/BookModel.php` | None (no automated test) | Implemented |
| FR-14 | Log in with one fixed demo account, show a dashboard that needs a session, and log out. The demo exists in two copies. | Inferred from code | [§6](../architecture/06-runtime-view.md) scenario 3, [§8](../architecture/08-crosscutting-concepts.md) | `Final Term/Lab Task (Understand Session cokkiee)/Lab Task/login.php`, `Final Term/Lab Task (Understand Session cokkiee)/Lab Task/dashboard.php`, `Final Term/Lab Task (Understand Session cokkiee)/Lab Task/logout.php`, `Final Term/Lab Task (Understand Session cokkiee)/Sample Task/login.php` | None (no automated test) | Implemented |
| FR-15 | Show PHP basics examples for variables, operators and control flow. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Final Term/Php language/php Basic/Variables.php`, `Final Term/Php language/php Basic/Operations.php`, `Final Term/Php language/php Basic/controlFlow.php` | None (no automated test) | Implemented |
| FR-16 | Show PHP form examples that check required fields. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§11](../architecture/11-risks-and-technical-debt.md) R-13 | `Final Term/Php language/PHP Forms /phpfromRequired.php`, `Final Term/Php language/PHP Forms /phpFromValidation.php` | None (no automated test) | Partial |
| FR-17 | Run the PHP labs locally with the PHP built-in server. | `README.md` | [§7](../architecture/07-deployment-view.md) | `README.md`, `.vscode/tasks.json`, `.vscode/launch.json` | None (no automated test) | Implemented |
| NFR-01 | Keep each exercise folder self-contained, with no code shared between folders. | `ARCHITECTURE.md`, `CLAUDE.md` | [§2](../architecture/02-architecture-constraints.md), [ADR-0002](../adr/0002-use-plain-html-css-and-vanilla-javascript.md) | `MID TERM/Lab_Task_1.1/index.html`, `MID TERM/Lab_Task_2.1/index.html`, `MID TERM/Lab_Task_Portfolio/index.html` | None (no automated test) | Implemented |
| NFR-02 | Run without a build step or a package manager. | Inferred from code | [§4](../architecture/04-solution-strategy.md), [ADR-0002](../adr/0002-use-plain-html-css-and-vanilla-javascript.md), [ADR-0003](../adr/0003-use-plain-php-without-framework.md) | `MID TERM/Student_Management/index.html`, `Final Term/LabTask(08.05.2026)/View/index.php` | None (no automated test) | Implemented |
| NFR-03 | Escape text from the database before it is shown on the book page (protection against XSS). | Inferred from code (a comment in the page says "Escape HTML to prevent XSS") | [§8](../architecture/08-crosscutting-concepts.md), [§11](../architecture/11-risks-and-technical-debt.md) R-05 | `Final Term/LabTask(08.05.2026)/View/index.php` | None (no automated test) | Partial |
| NFR-04 | Protect the book queries from SQL injection. | Inferred from code (a comment in the model says "Escape to prevent SQL injection") | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-mysqli-with-environment-configured-connection.md), [§11](../architecture/11-risks-and-technical-debt.md) R-04 | `Final Term/LabTask(08.05.2026)/Model/BookModel.php` | None (no automated test) | Partial |
| NFR-05 | Adapt the book page layout to narrow screens. | Inferred from code | [§10](../architecture/10-quality-requirements.md) QS-08 | `Final Term/LabTask(08.05.2026)/View/index.php` | None (no automated test) | Implemented |

## 3. Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 17 |
| Non-functional requirements (NFR) | 5 |
| Total requirements | 22 |
| With automated tests | 0 |
| Implemented | 18 |
| Partial | 3 (FR-16, NFR-03, NFR-04) |
| Not implemented | 1 (FR-05) |
| Unverified | 0 |

## 4. Gaps

**Requirements without tests.** All 22 requirements have no automated test.

**Documented features missing from the code**

- FR-05: the portfolio contact form shows a success message, but it does not send the message.
- FR-16: the file `Final Term/Php language/PHP Forms /from Validation.php` posts its form to a page named welcome.php. That page is not in the repository.

**Gaps in the code that are not stated as requirements** (observed, listed for the owner to decide)

- The book app has no login. Any visitor who can reach the endpoint can change books. See risk R-01 in [section 11](../architecture/11-risks-and-technical-debt.md).
- The status value of a book is not checked in the controller. See risk R-07.
- The book endpoint reads GET and POST data for write actions. See risk R-02.
