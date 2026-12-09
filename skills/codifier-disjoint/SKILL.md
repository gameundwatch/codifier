---
name: codifier-disjoint
description: Find articles that say the same thing and direct the merge into the earlier one. Use when new candidates have to be checked against what is already recorded.
---

# codifier-disjoint

Two articles never say the same thing. Find where they do. **Return instructions;
never write.**

## What to read

`docs/codifier/articles.yaml` and the candidates handed in. Read it once; it holds
every article. **Never read `index.html`** - it is a view for people and may lag
behind.

## What counts as duplication

Compare the `statement` field. Two articles are duplicates when overturning one
would leave the other saying the same thing.

**A reference is not a duplication.** One article resting on another is evidence
that they are different, not that they are the same. Raising these merges away the
articles that carry grounds.

## Direction of the merge

The earlier one stays. Earlier means the smaller `timecode`, never the earlier entry
in the file - entry order carries no meaning.

```
1. the later one's grounds move to the earlier one
2. `grounds.references` elsewhere naming the later id now name the earlier id
3. the later one is gone; its id is not reused
```

The rewriting runs one way only. Nothing that pointed at the earlier one is touched.

## What this sets off

The earlier one gains incoming references, so its in-degree rises. Granularity may
follow. That is `codifier-escalate`'s work, not this one's - report the merge and
let the count be taken again.

## What comes back

- the pairs found, and which of each is earlier
- the grounds to move, and the references elsewhere to redirect, by id

## Language

Write the report in the language the project's existing documents use.
