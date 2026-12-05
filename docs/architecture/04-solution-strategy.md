# 4. Solution strategy

The strategy is to keep each exercise simple and easy to run. The choices below follow from that.

| Choice | Why (inferred unless the source says so) | Decision record |
|--------|------------------------------------------|-----------------|
| Plain HTML, CSS and vanilla JavaScript on the front end. | Course rule seen in a code comment. No build step. | [ADR-0002](../adr/0002-use-plain-html-css-and-vanilla-javascript.md) |
| Plain PHP scripts with no framework and no Composer. | Runs with the PHP built-in server and no install step beyond PHP. | [ADR-0003](../adr/0003-use-plain-php-without-framework.md) |
| One JSON action endpoint for the book app, split into controller, model and view folders. | One page can add, edit, list and delete books without a reload. The folders show the roles. | [ADR-0004](../adr/0004-book-app-json-action-endpoint-with-layers.md) |
| MySQL through mysqli, with settings read from environment variables. | Book data needs a database. Environment variables keep settings out of code. | [ADR-0005](../adr/0005-mysqli-with-environment-configured-connection.md) |
| Each exercise is a self-contained folder. | Students can work on one lab without touching others. The rule is stated in `CLAUDE.md`. | [ADR-0002](../adr/0002-use-plain-html-css-and-vanilla-javascript.md) |
| Browser storage for the theme choice. | The theme is a local setting, so no server is needed. | Not recorded as an ADR. Minor choice. |

## Quality approach

- Safety of the book app is handled in the controller and the model, with escaping and integer casts. The approach is basic. Section 10 and section 11 list the gaps.
- Maintainability comes from the folder split and from the self-contained rule. There is no shared code to update.
- No automated tests exist. Verification is by running the pages by hand. (inferred)

## Structure

The structure follows the course units. `MID TERM/` holds the static work. `Final Term/` holds the PHP work. Section 5 gives the details.
