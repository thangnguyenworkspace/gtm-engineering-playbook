# AGENTS.md

The agent entry point for this repository. The human entry point is [README.md](README.md); read it for what the book is and why it exists. This file is how to ingest the book and answer questions about it without loading the whole thing.

## What this is

A frozen book: twelve chapters of authored prose on AI-assisted go-to-market, in `chapters/`. There is nothing to build, run, or test. The payload is the text. `artifactType` is `content` and `maturity` is `snapshot` (see `repo-manifest.json`).

## How to work with it

- **Load by chapter, not by book.** Each file in `chapters/` carries `title`, `summary`, and `tags` frontmatter; read that to decide which single chapter a question concerns, then load only that file. The chapters are large; loading all twelve is almost never necessary.
- **Chapter 1 is the lens.** `chapters/01-foundations.md` states the operating principles every later chapter applies. If a question is about why a later rule exists, the answer is usually grounded there.
- **Reading order is the numeric order.** Chapters cross-reference each other in prose ("Chapter 5 develops X"); follow those pointers rather than guessing.

## Conventions an answer must honor

- **Quote the book's own confidence.** The text grades its evidence: many figures are vendor-sourced and flagged as directional. When you cite a number, carry its caveat; never present a hedged figure as a hard datum.
- **The examples are anonymized on purpose.** Do not attempt to re-identify a company or person behind a worked example; the pattern is the point.
- **Do not invent sources.** The book deliberately ships without an inline citation list. If asked for a primary source, say it is not included rather than fabricating one.

## Boundaries

| Scope | Paths |
|-------|-------|
| Safe to read and quote | `chapters/**`, `README.md` |
| Do not edit | everything (this is a frozen snapshot; changes belong upstream, not here) |

## Where things are

- `chapters/01-foundations.md` through `chapters/12-state-future-gtm-engineering.md`: the book, in order.
- `README.md`: the table of contents with a one-line description per chapter, plus provenance and limitations.
- `repo-manifest.json`: machine-readable identity, maturity, type, and entry points.
