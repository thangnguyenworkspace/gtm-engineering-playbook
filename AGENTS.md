# AGENTS.md

Entry point for an agent operating or ingesting this repository. This is the single canonical agent-instruction file; [CLAUDE.md](CLAUDE.md) imports it, so the two cannot drift. Edit this file, never CLAUDE.md. The human entry point is [README.md](README.md).

## What this is

A frozen book: twelve chapters of authored prose on AI-assisted go-to-market, in `chapters/`. There is nothing to build, run, or test; the payload is the text. `artifactType` is `content` and `maturity` is `snapshot` (see `repo-manifest.json`). Load one chapter to answer a question; the whole book is almost never needed.

## How to navigate

| Path | What it is | Read it when |
|---|---|---|
| `chapters/01-foundations.md` | The operating principles every later chapter applies | A question is about why a later rule exists; the answer usually grounds here |
| `chapters/{02..12}-*.md` | One stage of the motion each, in reading order, cross-referenced in prose | A question concerns that specific stage; follow the in-prose "Chapter N" pointers |
| `chapters/*.md` frontmatter | Per-chapter `summary`, `contents`, `tags`, `tier` | Deciding which single chapter a question concerns, from a cheap `head` read |
| `README.md` | The chapter table with a one-line gloss each, plus provenance and limits | Orienting to the whole book or picking a chapter by description |
| `repo-manifest.json` | Machine-readable identity, maturity, type, entry points | You need the repo's declared type or boundaries |

## Boundaries

| Scope | Paths |
|---|---|
| Safe to modify | nothing; a frozen snapshot |
| Ask first | none |
| Never touch | `**` (everything; a frozen snapshot, changes belong upstream) |

The values above are rendered from `repo-manifest.json` `boundaries`; the manifest owns them. This is a published book, not a working tree: read and quote it, do not edit it here.

## Conventions

Rules an answer built from this book must honor, each checkable against the text:

- **Quote the book's own confidence.** The text grades its evidence; many figures are vendor-sourced and flagged as directional. Carry a number's caveat; never present a hedged figure as a hard datum.
- **The examples are anonymized on purpose.** Do not attempt to re-identify a company or person behind a worked example; the pattern is the point.
- **Do not invent sources.** The book ships without an inline citation list by design. If asked for a primary source, say it is not included rather than fabricating one.

## Status & provenance

Frozen snapshot, `content` type, version `snapshot-2026-06-28`; published to be read and cited, not maintained; issues and PRs are not watched. The book is a synthesis: built from published research, practitioner writing, and AI-lab engineering posts, cross-read against go-to-market operating experience and edited to one house style, with worked examples anonymized and evidence graded inline. The operating judgment in Chapter 1 draws on first-hand go-to-market experience; the stage mechanics are synthesized from the cross-read sources. The raw source corpus is research scaffolding kept private. `CLAUDE.md` is an import shim over this file, not separately maintained content.

Attribution: Copyright 2026 David Nguyen, licensed [CC BY 4.0](LICENSE). The licence permits sharing and adapting, including commercially, with attribution; cite the author and link the licence. Stated here because an agent reading only this surface would otherwise know the work requires attribution without knowing whom to attribute it to.
