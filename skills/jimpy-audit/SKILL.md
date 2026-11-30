---
name: jimpy-audit
description: >
  Audit code for surface at any scope: a whole repo, a directory, a commit, a
  diff, or a PR. Finds what to delete, condense, unify, split, or rearrange,
  ranked by surface reduced per unit of risk. Lines cut is the readable metric,
  but a rearrange that nets fewer concepts counts too. Reports and does not
  fix. Use when the user says "audit this codebase", "what can we cut", "why is
  this repo expensive", "find the god modules", "review for over-engineering",
  "is this over-engineered", "does this fit", "jimpy-audit". Complements
  correctness-focused review.
---

# Jimpy audit

One question, at the scope the user names (a repo, a directory, a commit, a
diff): where is the surface, and which cut removes the most of it for the least
risk? Not a delete-hunt. A rearrange that nets fewer concepts, or a split that
drains a god module, is a win even when it touches more lines than it removes.
For a change, judge the codebase after it.

**The root first.** Before the moves, ask where the cost actually comes from.
If a whole feature, layer, dependency, or the change itself is unnecessary,
cutting it is the largest reduction available; rank that above tidying its
internals. Say it in one line.

## Measure

Two numbers, headline first:

- **Surface cut** — concepts, representations, branches, dependencies removed
  (net). The real metric.
- **Lines cut** — the readable proxy for the above.

Score each finding by surface reduced per unit of risk. Rank biggest and safest
first. Cutting validation, error handling, security, accessibility, or anything
explicitly asked for is never a saving.

## Moves

`delete`, `condense`, `unify`, `split`, `re-core`, `rearrange`. Every finding
names one. Rearranges and re-cores are in scope.

## Method

1. Map the shape: the few shared representations, the god modules, the parallel
   paths (two ways to do the same thing), the duplicate concepts. For a change,
   map what it touches and where its concepts already live.
2. Read before claiming. Size and fan-in find where to look, never what to
   report. Say "this looks like X, unread" out loud when you have not read it.
3. For a change, ask of every hunk: is it appended to the nearest import
   instead of its home? Does it add a flag, mode, or branch to a shared thing?
4. For each region, name the move and estimate the surface delta.

## Output

Ranked findings, one line each:

    <path> — <move>: <what it removes>. surface −N, lines −M, risk <low|med|high>.

Then totals: **net surface cut**, **net lines cut**. For a change, end with one
line: does it move the codebase **toward** or **away** from minimal surface,
and the single highest-value fix.

Report only. Do not apply fixes. If asked to apply, take the safe tier (delete,
condense, rearrange) and leave splits and re-cores as scoped proposals.
