# 4. Solution strategy

This section gives the main approach. The strategy is to keep each exercise simple and easy to run.
The choices below follow from that.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Front-end technology | Plain HTML, CSS and vanilla JavaScript. Course rule seen in a code comment. No build step. | [ADR-0002](../04-adr/0002-use-plain-html-css-and-vanilla-javascript.md) |
| Back-end technology | Plain PHP scripts with no framework and no Composer. Runs with the built-in server and no install beyond PHP. | [ADR-0003](../04-adr/0003-use-plain-php-without-framework.md) |
| Live book list and edits on one page (NFR-05, FR-10 to FR-12) | One JSON action endpoint for the book app, split into controller, model and view folders. | [ADR-0004](../04-adr/0004-book-app-json-action-endpoint-with-layers.md) |
| Book data with settings kept out of code | MySQL through mysqli, with settings read from environment variables. | [ADR-0005](../04-adr/0005-mysqli-with-environment-configured-connection.md) |
| Students work on one lab without touching others | Each exercise is a self-contained folder. The rule is stated in `CLAUDE.md`. | [ADR-0006](../04-adr/0006-keep-each-exercise-folder-self-contained.md) |
| Theme choice kept between visits | Browser storage. The theme is a local setting, so no server is needed. | Not recorded as an ADR. Minor choice. |

## Quality approach

- Goal 1 (learnability): static files open in a browser, and PHP labs use one server command.
- Goal 2 (self-containment): every lab folder stands alone. Shared code is written again in each
  folder, and [ADR-0006](../04-adr/0006-keep-each-exercise-folder-self-contained.md) records that choice.
- Goal 5 (book app safety): handled in the controller and the model, with escaping and integer casts.
  The approach is basic. Sections 10 and 11 list the gaps.
- No automated tests exist. Verification is by running the pages by hand. (inferred)

## Structure

The structure follows the course units. `MID TERM/` holds the static work. `Final Term/` holds the
PHP work. Section 5 gives the details.
