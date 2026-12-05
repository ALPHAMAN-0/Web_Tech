# 8. Crosscutting concepts

This section covers the concepts that run through more than one part of the code: login, validation,
escaping, storage, errors, logging, styling and dependencies.

## Authentication and authorisation

- The book app has no login. Any visitor who can reach the endpoint can read, add, change and delete books.
- The session demo checks one fixed user name and password in the login file. It stores the user name in `$_SESSION`, and the dashboard file checks that key. The values are not copied here. This is a teaching example, not a real login. The logout file clears and destroys the session.
- No `session_regenerate_id` call is in the demo code. (observed)

## Input validation

- Book app, server side: the controller trims the text fields and rejects empty title, author or category. For update it also rejects an id of zero.
- Book app, client side: the view page checks the same three fields before it sends the request.
- The `status` value is not checked against the two allowed values (`available` and `unavailable`) in the controller. The database `ENUM` type is the only check. (observed)
- PHP form examples use `htmlspecialchars` and `trim` in their helper function. The helper lives in `Final Term/Php language/PHP Forms /phpFromValidation.php`, which has no opening PHP tag (see section 11, R-13).
- Student page and portfolio page: browser-side checks only. The student page rejects an empty name. The portfolio contact form checks the name, email, subject and message.

## Output escaping

- Book app page: the `escHtml` function in the view page puts text through a DOM element to escape it. It is used for titles, authors and categories in the table.
- `escHtml` does not escape single quotes. The title is also placed inside an inline `onclick` attribute with single quotes. A title that contains a single quote breaks that attribute. See section 11.
- Session dashboard: prints the user name from the session without escaping. The name is a fixed value in this demo. (observed)

## Confirmation before deleting

- Both delete actions ask the user to confirm first: the book page (`confirm` with the book title) and the student page (`confirm` before a student is removed). A cancelled confirmation sends no request.

## Persistence

- Book data: MySQL table `books` in database `library_db`. The model opens and closes a `mysqli` connection for each function call.
- Theme choice: browser local storage. The student page uses the key `studentManagementTheme`. The portfolio page uses the key `theme`.
- Session demo: PHP session storage on the server.
- The portfolio project list is a JavaScript array in `MID TERM/Lab_Task_Portfolio/script.js`. It is not stored.

## Error handling

- The book app returns a JSON envelope with `success` and `message` for every action. Unknown actions return `success` false with a message.
- If the database connection fails, `getConnection` in `Final Term/LabTask(08.05.2026)/config/db.php` prints a JSON error with the connection error text and stops the script. The text is shown to the visitor. See section 11.
- The page shows the error message in a red toast or table row. Network failures show a generic message.

## Logging

Not applicable: the code writes no server log. The lab pages use `console.log` for a few messages, which appear only in the browser console.

## Internationalisation

Not applicable: the interface text is English only. No translation files exist.

## Styling

Each exercise has its own CSS. The book app has its CSS inside the page. A media query at 600 pixels changes the form and stat layout. The portfolio style sheet has media queries at 768 and 480 pixels.

## Dependencies

Not applicable: no package manager and no third-party library is used. The portfolio page loads its project images from an external image host.

**Evidence:** `Final Term/LabTask(08.05.2026)/View/index.php`, `Final Term/LabTask(08.05.2026)/Controllers/BookController.php`,
`Final Term/LabTask(08.05.2026)/config/db.php`, `Final Term/Lab Task (Understand Session cokkiee)/Lab Task/dashboard.php`,
`MID TERM/Student_Management/app.js`, `MID TERM/Lab_Task_Portfolio/script.js`, `MID TERM/Lab_Task_Portfolio/style.css`
