# 12. Glossary

Terms used in the code and in these docs, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short note on one decision. See the [ADR index](../04-adr/README.md). |
| AJAX | Calling the server from a page script without a full page reload. The book app uses `fetch` for this. |
| Action | A name such as `getAll`, `add`, `update` or `delete`. The book endpoint routes each request by its action. |
| arc42 | The architecture documentation template that this folder follows. |
| Book library app | The PHP app in `Final Term/LabTask(08.05.2026)/` that manages books. |
| C4 model | The set of diagrams (context, container, component, code, deployment) in [03-c4-model](../03-c4-model/README.md). |
| Controller | The PHP file that decides what to do for each action. Here, `BookController.php` in the book app. |
| CRUD | Create, read, update and delete. The book app supports all four. |
| CSRF | Cross-site request forgery. A request that a third-party page triggers in the visitor's browser. The book app has no protection against it. |
| ENUM | A MySQL column type with a fixed list of values. The `status` column allows `available` and `unavailable`. |
| Environment variable | A value set outside the code. The book app reads `DB_HOST`, `DB_USER`, `DB_PASS` and `DB_NAME`. |
| escHtml | The JavaScript function in the book page that escapes text before it is placed in HTML. |
| Lab task | One course exercise. Each lab task has its own folder or file. |
| localStorage | Browser storage that keeps a value after the page closes. The theme choice uses it. |
| MADR | Markdown Architectural Decision Records, the ADR format used in [04-adr](../04-adr/README.md). |
| mysqli | The PHP extension used to talk to MySQL. |
| Model | The PHP file that runs SQL queries. Here, `BookModel.php` in the book app. |
| PHP built-in server | The web server that comes with PHP. Started from the command line with `php -S localhost:8000`. |
| Prepared statement | A SQL query whose values are sent apart from the query text. Not used in this repository. |
| RTM | Requirements traceability matrix. See the [matrix](../05-rtm/README.md). |
| Session | Server-side data kept for one visitor between requests. The login demo uses PHP sessions. |
| SQL injection | An attack that changes a SQL query through input. Section 11 lists the related risk. |
| View | The page the visitor sees. Here, the view page `index.php` and the endpoint `ajax_handler.php` in the book app folder. |
| XSS | Cross-site scripting. Script code injected into a page. Section 11 lists the related risk. |
