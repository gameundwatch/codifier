---
name: codifier
description: Collect the articles already settled in a codebase and write them to docs/codifier/ - the data to articles.yaml, the page people read to index.html. Calls the two workers, settles the graph, then writes. Use when a project has articles buried in its code and history that were never recorded.
---

# codifier

Call the two, settle the graph, then write. **The two never touch a file. This one does.**

Read `TEMPLATE.yaml` in this directory for the form an article takes, and
`TEMPLATE.html` for the page generated from them.

## Input

A scan range the user names: a directory, a file, a range of commits. Ask for it
before starting. **Never take the whole repository on your own initiative.**

## Order

```
1. codifier-collect   range                 -> candidates, each carrying a timecode
2. codifier-disjoint  candidates, articles  -> duplicates, merge instructions
3. cycles             the settled set       -> stop, or go on
4. granularity        the settled set       -> granularity raised, rationale to add
5. write              articles.yaml, then index.html
```

Steps 3 and 4 are done here, on the settled set held in memory. Nothing reaches
disk before step 5.

## Cycles

Build the edges from `grounds.references`: an edge runs from the citing id to the
id it rests on. A cycle leaves no way to say which article is the original, and
the page cannot give it a depth. **Report it and write nothing.**

A reference that crosses granularities is not a fault. A `choice` may rest on a
`principle` directly; granularity orders nothing, and the graph is not a ladder.

## Granularity

Counted, not declared. An article's in-degree is how many `grounds.references`
name its id. Nobody names the granularity; the same graph gives the same answer to
whoever counts it.

| Granularity | Held when | Carries |
| --- | --- | --- |
| choice | below the first threshold | statement, timecode, grounds |
| convention | at or above the first | and a rationale of one line |
| principle | at or above the second | and a rationale of several lines |

Thresholds come from `config.json`. How many times a thing must be followed before
it is a convention depends on how long the project has been running.

**It only goes up.** Compare the counted granularity with the one already written and
take the larger. References disappear - articles are overturned, duplicates are
merged away - and the count falls with them; the granularity and the rationale stay.

A raised granularity adds `rationale` and sets `granularity`, nothing else. Writing the
rationale is the one judgement here: say why so much rests on this article, from
its grounds and from what cites it.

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

`codifier-collect` returns overturns, a rename among them. Move the overturned text out of its field into `overturned`, with the field it
came from. **The text stays**, so what changed can still be read. A renamed
identifier is this case: the old statement moves to `overturned` and the new one
takes its place - never a quiet rewrite.

When nothing live remains, the entry goes, and every `grounds.references` naming
its id is dropped. One reference each, and it ends there - the articles that cited
it are not overturned, and a deletion that cascaded would take the whole graph.

## index.html

Generated from `articles.yaml` on every run and rewritten whole. Never edited by
hand - an edit that matters is an article, not an edit to the page.

Copy `TEMPLATE.html` and fill two placeholders: `LANG`, and `ARTICLES_AS_JSON` -
`articles.yaml` converted to a JSON array with its keys unchanged. Nothing else is
written per article; the page draws itself. One file, no external resources.

What the page is:

- One canvas for all articles. Each article is a card; each `grounds.references`
  is an arrow from the citing card to the cited one
- Vertical position is dependency depth: an article resting on nothing sits at
  the top, every other one a level below the deepest article it rests on. Levels
  carry no label. **Depth is not granularity** - a choice may sit above a principle
- Connected articles are laid out one connected group at a time, groups side by
  side. Articles with no reference in or out sit in a grid below - they never
  widen a level
- Arrows leave the top of the citing card and enter the bottom of the cited one;
  arrows sharing a card are spread along its edge, never through one point
- Selecting a card lights its neighbourhood - outgoing three hops, incoming one -
  and dims the rest, at every granularity alike. The sidebar shows the full
  article
- `index.html#<id>` selects that card, so an id is also a link
- Entries in `overturned` are shown struck through, on the card and in the sidebar
- UI labels are one word each, never a sentence

Do not compute positions or draw diagrams here. Layout is the page's job, and the
same `articles.yaml` always gives the same picture.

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
