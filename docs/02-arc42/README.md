# arc42: architecture of Web_Tech

This folder holds the whole architecture of Web_Tech in the arc42 template (https://arc42.org). Each
section is one file.

Web_Tech is a collection of course exercises, not one application. It has three parts. The mid-term
part is static HTML, CSS and JavaScript pages, including a portfolio page and a student management
page. The final-term part is PHP lab code, including a session login demo and a small book library
app that uses MySQL. Each exercise folder is self-contained. The code has no build step and no
package manager.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The course exercises, their key features, five quality goals and the stakeholder roles. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Plain front end and PHP, MySQL for the book app, environment settings, and the self-contained folder rule. |
| 3 | [Context and scope](03-context-and-scope.md) | Who uses the system, the local interfaces, and what is out of scope (no hosting, no real accounts). |
| 4 | [Solution strategy](04-solution-strategy.md) | Simple, local, no build: each choice with its ADR. |
| 5 | [Building block view](05-building-block-view.md) | The exercise groups, and the four layers of the book library app. |
| 6 | [Runtime view](06-runtime-view.md) | Book list, book add, the session login and the browser-only student page. |
| 7 | [Deployment view](07-deployment-view.md) | Runs on the student computer only, with the four database settings. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Authentication, validation, escaping, persistence, errors and styling. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The six ADRs: the decision list with status and date. |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and nine scenarios, with the status found by reading the code. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Sixteen risks with severity and mitigation, most important first. |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these docs. |

## Quick tour

Read §1 for the goals, §3 for the context, §4 for the strategy and §5 for the parts. Then the
[C4 Level 2 container diagram](../03-c4-model/02-container.md) shows the same parts as a picture.

The decisions behind the design are in the [ADR folder](../04-adr/README.md). The requirements
are in the [traceability matrix](../05-rtm/README.md).
