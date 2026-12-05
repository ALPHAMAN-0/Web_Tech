# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    q["Quality of Web_Tech"]
    q --> learn["Learnability"]
    q --> maint["Maintainability"]
    q --> func["Functional correctness"]
    q --> sec["Security of the book app"]
    q --> usab["Usability"]

    learn --> l1["Runs without build or install beyond PHP"]
    maint --> m1["Each exercise folder is self-contained"]
    func --> f1["Each page does what its lab task asks"]
    sec --> s1["Input is escaped and queries are protected"]
    usab --> u1["Book app layout adapts to narrow screens"]
```

No target numbers are set in the repository. The scenarios below describe the behaviour in the code. The status column shows what a reader finds when checking the code by reading it. No test was run.

## Quality scenarios

| ID | Quality | Scenario | Status from reading the code |
|----|---------|----------|------------------------------|
| QS-01 | Learnability | A student opens a static lab page in a browser with no install step. | Met. Static pages load their own CSS and script files. |
| QS-02 | Learnability | A student runs a PHP lab with the PHP built-in server. | Met for the documented folders. The server command is in `README.md`. |
| QS-03 | Maintainability | A student changes one lab folder without affecting another. | Met. No shared code exists between lab folders. |
| QS-04 | Functional correctness | The student page adds a student, then sorts and searches the list. | Met by reading. Not run. |
| QS-05 | Security | A book title with a single quote is shown and its Delete button still works. | Not met by reading. The inline `onclick` handler breaks on a single quote. See section 11. |
| QS-06 | Security | A visitor who has no login cannot change book data. | Not met. The book app has no login. |
| QS-07 | Security | A database error does not show internal details to the visitor. | Not met. `getConnection` prints the connection error text. |
| QS-08 | Usability | The book app form and stats fit a narrow screen. | Met by reading. A media query at 600 pixels changes the layout. |
| QS-09 | Usability | The contact form tells the visitor when a message was sent. | Not met. The page shows a success message without sending anything. |

Status values describe the code at the time of this review (2026-12-05).
