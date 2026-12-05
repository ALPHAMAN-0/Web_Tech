# 11. Risks and technical debt

Each risk has a suggested mitigation. These are suggestions for the student, not requirements. Severity
is a judgement from reading the code. (inferred) The list is ordered by priority, highest first.

| ID | Risk or debt | Where | Severity (inferred) | Suggested mitigation |
|----|--------------|-------|---------------------|----------------------|
| R-01 | Book API has no login. Anyone who can reach the endpoint can change data. | `Final Term/LabTask(08.05.2026)/View/ajax_handler.php` | High if the server is ever reachable from others. Low on a local machine. | Add a login check in the endpoint before any write action. Keep the server on localhost. |
| R-02 | The same endpoint reads both GET and POST through `$_REQUEST`. A delete can be sent as a GET request. | `Final Term/LabTask(08.05.2026)/View/ajax_handler.php` | Medium | Read write actions from POST only. Reject GET for `add`, `update` and `delete`. |
| R-03 | No CSRF token on write actions. | `Final Term/LabTask(08.05.2026)/View/index.php` | Medium | Add a per-session token to each form and check it in the controller. |
| R-04 | SQL is built with string values. Strings are escaped with `mysqli_real_escape_string`, not bound as parameters. | `Final Term/LabTask(08.05.2026)/Model/BookModel.php` | Medium | Use prepared statements with bound parameters. |
| R-05 | Inline `onclick` handler built from book title. `escHtml` does not escape single quotes. | `Final Term/LabTask(08.05.2026)/View/index.php` | Medium | Put the id and title in data attributes and attach handlers with `addEventListener`. |
| R-06 | Database error text is printed to the visitor. | `Final Term/LabTask(08.05.2026)/config/db.php` | Low | Log the error on the server. Return a generic message. |
| R-07 | Status value is not checked against the two allowed values. | `Final Term/LabTask(08.05.2026)/Controllers/BookController.php` | Low | Check the value against `available` and `unavailable` in the controller before the query. |
| R-08 | Default database user is `root` with an empty password when the variables are not set. | `Final Term/LabTask(08.05.2026)/config/db.php` | Low on a local machine. Medium if the file is reused elsewhere. | Remove the defaults for `DB_USER` and `DB_PASS`. Make the script fail when they are missing. |
| R-09 | Demo login uses one fixed user name and password, compared with `==`. | `Final Term/Lab Task (Understand Session cokkiee)/Lab Task/login.php` and `Final Term/Lab Task (Understand Session cokkiee)/Sample Task/login.php` | Low. It is a teaching example. | Label the file as a demo. Do not reuse the check in a real app. |
| R-10 | Session demo has no session regeneration after login. | Same login files as R-09 | Low | Call `session_regenerate_id(true)` after a successful login. |
| R-11 | Contact form shows "sent successfully" without sending a message. | `MID TERM/Lab_Task_Portfolio/script.js` | Low, but misleading to a visitor. | Either connect the form to a real sender, or change the message to say that nothing was sent. |
| R-12 | Public repository includes personal contact details in the portfolio page. The values are not copied into these docs. | `MID TERM/Lab_Task_Portfolio/index.html` | Medium for privacy. | Decide whether the contact details should stay public. Remove them from the page if not. |
| R-13 | The PHP Forms files are incomplete. `phpFromValidation.php` has no opening PHP tag. `from Validation.php` posts to a file that is not in the repository. | `Final Term/Php language/PHP Forms /phpFromValidation.php` and `Final Term/Php language/PHP Forms /from Validation.php` | Low | Add the opening tag. Add the missing target page or change the form action. |
| R-14 | One `task.md` holds only a link, not the lab text. The other `task.md` holds the session brief. | `Final Term/Lab Task/task.md` | Low | Paste the lab task text into the file, or point it at the brief. |
| R-15 | No automated tests exist. | Whole repository | Medium for the book app. Low for the static labs. | Add a small test suite for the model and controller in a later change. |
| R-16 | Lab folder names are not consistent. | `MID TERM/` and `Final Term/` | Low | Keep the names. Do not rename files that other notes refer to. |

## Technical debt notes

- The book app view file holds HTML, CSS and JavaScript in one file.
- The student page and the portfolio page each have their own theme code. Nothing is shared, because of the self-contained rule ([ADR-0006](../04-adr/0006-keep-each-exercise-folder-self-contained.md)).
- The session demo exists in two folders with nearly the same code. Both are kept, and the duplication is noted here. (observed)
