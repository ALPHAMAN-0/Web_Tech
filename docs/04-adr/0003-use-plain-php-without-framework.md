---
status: accepted
date: 2026-04-21
decision-makers: project maintainers
---

# Use plain PHP without a framework

## Context and Problem Statement

The final-term labs and the book app are written in PHP. They run with the PHP built-in server
(see `README.md`). The repository has no `composer.json` and no `vendor` folder. The PHP files load
each other with `require_once` and a path based on `__DIR__`. The labs are short scripts that
teach one topic each. Should the server code use a framework?

## Considered Options

* Plain PHP scripts, with no framework and no Composer autoloading
* Laravel or Symfony
* Composer with a PSR-4 autoloader

## Decision Outcome

Chosen option: "Plain PHP scripts, with no framework and no Composer autoloading", because each
script runs with only PHP installed, and the labs teach PHP basics and HTTP handling directly
(inferred).

### Consequences

* Good, because each script runs with only PHP installed.
* Good, because the files are easy to read in a lab.
* Bad, because there is no router. Each endpoint is its own file or an action in a shared file.
* Bad, because escaping and validation are written by hand in each file.

### Confirmation

No `composer.json` or `vendor` folder exists in the repository, and PHP files load shared code with
`require_once`. A new framework dependency would need a new ADR that supersedes this one.

## Pros and Cons of the Options

### Laravel or Symfony

* Good, because routing, database layer, validation and templates come in one package.
* Bad, because it needs Composer, a project skeleton and a longer setup.
* Bad, because it hides the basics that the labs teach (inferred).

### Composer with a PSR-4 autoloader

* Good, because class loading follows a standard.
* Bad, because it needs `composer.json` and an install step.
* Neutral, because the book app has only a few files, so autoloading would add little (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Final Term/Lab Task (Understand Session cokkiee)/Lab Task/login.php` (first PHP file, added
2026-04-21), `Final Term/LabTask(08.05.2026)/Controllers/BookController.php` (`require_once`
with `__DIR__`), `README.md` (built-in server), and the absence of `composer.json`. The original
reasoning was not recorded; points marked (inferred) are reconstructed.
