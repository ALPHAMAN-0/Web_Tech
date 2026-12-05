# 10. Quality requirements

This section turns the quality goals of section 1 into scenarios that can be checked. The status shows
what a reader finds when checking the code by reading it. No test was run.

## Quality tree

```mermaid
flowchart LR
    q["Quality of Web_Tech"]
    q --> learn["Learnability"]
    q --> maint["Maintainability"]
    q --> func["Functional correctness"]
    q --> sec["Security of the book app"]
    q --> usab["Usability"]

    learn --> qs1["QS-01, QS-02"]
    maint --> qs2["QS-03"]
    func --> qs3["QS-04"]
    sec --> qs4["QS-05, QS-06, QS-07"]
    usab --> qs5["QS-08, QS-09"]
```

The tree shows the ISO 25010 names used in section 1 (learnability is a usability sub-characteristic,
shown here as in the goals list). No target numbers are set in the repository.

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement | Status from reading the code |
|----|---------|----------|---------|---------------------|------------------------------|
| QS-01 | Learnability | A student opens a static lab page in a browser with no install step. | Target not defined | FR-01 | Met. Static pages load their own CSS and script files. |
| QS-02 | Learnability | A student runs a PHP lab with the PHP built-in server. | Target not defined | FR-17 | Met for the documented folders. The server command is in `README.md`. |
| QS-03 | Maintainability | A student changes one lab folder without affecting another. | Target not defined | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Met. No shared code exists between lab folders. |
| QS-04 | Functional correctness | The student page adds a student, then sorts and searches the list. | Target not defined | FR-06, FR-08 ([RTM](../05-rtm/README.md#functional-requirements)) | Met by reading. Not run. |
| QS-05 | Security | A book title with a single quote is shown and its Delete button still works. | Target not defined | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Not met by reading. The inline `onclick` handler breaks on a single quote. See section 11. |
| QS-06 | Security | A visitor who has no login cannot change book data. | Target not defined | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Not met. The book app has no login. |
| QS-07 | Security | A database error does not show internal details to the visitor. | Target not defined | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Not met. `getConnection` prints the connection error text. |
| QS-08 | Usability | The book app form and stats fit a narrow screen. | Target not defined | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Met by reading. A media query at 600 pixels changes the layout. |
| QS-09 | Usability | The contact form tells the visitor when a message was sent. | Target not defined | FR-05 ([RTM](../05-rtm/README.md#functional-requirements)) | Not met. The page shows a success message without sending anything. |

Status values describe the code at the time of this review (commit `d6d0d42`, checked 2026-12-06).
