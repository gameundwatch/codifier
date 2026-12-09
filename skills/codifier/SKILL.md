---
name: codifier
description: Collect the articles already settled in a codebase and write them to docs/codifier/ - the data to articles.yaml, the page people read to index.html. Calls the four workers, then writes. Use when a project has articles buried in its code and history that were never recorded.
---

# codifier

Call the four, then write. **The four never touch a file. This one does.**

Read `TEMPLATE.yaml` in this directory for the form an article takes, and
`TEMPLATE.html` for the page generated from them.

## Input

A scan range the user names: a directory, a file, a range of commits. Ask for it
before starting. **Never take the whole repository on your own initiative.**

## Order

```
1. codifier-collect   range                  -> candidates, each carrying a timecode
2. codifier-disjoint  candidates, articles   -> duplicates, merge instructions
3. codifier-escalate  settled set, articles  -> granularity per article
4. codifier-graph     settled set, articles  -> cycle report, neighbourhood diagrams
5. write
```

Nothing reaches disk before step 5. A cycle reported in step 4 stops the run:
report it and write nothing.

## Data and view are separate

```
docs/codifier/
├── articles.yaml   the data. Machines read it. Written here, never generated whole
├── index.html      the view. People read it. Generated whole on every run
└── config.json     read only
```

Nothing goes anywhere else. The path is fixed; do not accept a replacement for it.
**Never write markdown for either** - a file that is both data and view mixes what
is regenerated with what is protected.

## articles.yaml

One file holds every article. It is the original and the index at once; there is
no separate index to rebuild. Everything that works across all articles reads this
one file once.

- One entry per article. No file per article, no directory per granularity
- Order entries by `id`. Order carries no meaning - which article is earlier is
  read from `timecode`, never from position
- Write each entry as one contiguous block, so two branches adding articles
  conflict as little as possible

### The id

English kebab-case, from the statement, e.g. `index-is-csv`. **An id never changes
once given** - not when granularity rises, not when part of the article is
overturned. `grounds.references` points at ids, and `index.html#<id>` is how
anyone outside points at an article.

An `id` is the article's name, not an attribute. Do not confuse it with an
identifier in the code, which a definition article may be about.

### What may change in an existing article

The statement of an article already in the file is never rewritten in place. A new
article whose id collides with an existing one: report and stop.

An existing article may only gain:

- the `rationale` a raised granularity requires
- entries in `overturned`, moved there from the live fields
- `grounds.references` redirected by a merge, or dropped because the target went

Who wrote an article is not recorded. An article written by a person and one
collected here are protected the same way.

### Overturning

Move the overturned text out of its field into `overturned`, with the field it
came from. **The text stays**, so what changed can still be read. A renamed
identifier is this case: the old statement moves to `overturned` and the new one
takes its place - never a quiet rewrite.

When nothing live remains, the entry goes, and every `grounds.references` naming
its id is dropped. One reference each, and it ends there.

## index.html

Generated from `articles.yaml` on every run and rewritten whole. Never edited by
hand - an edit that matters is an article, not an edit to the page.

- One page for all articles. Each article is a section with `id="<id>"`, so
  `index.html#<id>` opens it
- Each section holds its own neighbourhood diagram from `codifier-graph`. There is
  no diagram of the whole graph anywhere
- Diagrams are mermaid text, drawn by mermaid.js in the browser. Do not lay out
  graphs here
- Entries in `overturned` are shown struck through, beside the field they came from

## Timecode

Take what `codifier-collect` returns and write it into the entry. **Never stamp the
time of writing.** The value is the time the article settled, and running the same
range twice must produce the same value.

## Configuration

`docs/codifier/config.json`, read only. It carries the escalation thresholds.
When it is absent, use the defaults - a default is a starting point, not a rule.

## Stopping

On reaching something the articles do not settle, stop without writing it and say
what is missing. Filling that gap is an article, and articles are not made here.

## Language

Write statements and rationale in the language the project's existing documents
use. Where none exist, follow the language of the code comments and commit
messages. Keys and ids stay in English - they are form, not prose.
