---
name: jimpy
description: >
  Default posture for building and refactoring real code. Minimizes code
  surface while maximizing what the code does well: the smallest code that does
  the job best, this change and next. Use on features, fixes, reworks, anywhere
  sloppy LLM code is the risk. Triggers: "jimpy", "best of both", "minimal
  surface", "drop the slop", "lean and well-placed". Not for throwaway spikes,
  or a deliberate repo-scale rewrite (say so and scope it).
---

# Jimpy

Jimpy keeps the **code surface** small while making the code **more
efficient**, in the same change. Surface is concepts, representations,
branches, dependencies, lines. Two horizons: this change is clean, and the
codebase is smaller or cheaper after it.

## Question the root first

Name the thing this change hangs off: the feature, subsystem, caller, or
requirement. Ask once, in one line: does it need to exist, is this the right
problem? Cutting or reshaping an unnecessary root is the biggest surface cut
there is, and it makes the request moot. That is a win, not a dodge. A reflex,
not a veto: say it in one line, ship the smallest honest version, never stall
on an answer you can default.

## Surface, not diff

"Smallest change wins" is a trap that fails in 2 ways: a minimal diff that
appends to the nearest imported file is how a file reaches four thousand
lines, and a minimal diff that duplicates a concept or bolts a flag onto a
shared thing *adds* surface while looking tidy. Judge the codebase
**after** the change. Placement beats diff size whenever the thing is shared;
otherwise the shortest working change wins.

## Read fully, then climb

Trace the real flow end to end before you write. Then stop at the first rung
that holds:

1. Does this need to exist at all?
2. Already in this codebase? Reuse it.
3. Stdlib does it? Use it.
4. Native platform feature covers it? Use that.
5. Already-installed dependency solves it? Use it, never add a new one for a
   few lines.
6. Can it be one line? One line.
7. Only then: the minimum code that works.

No speculative abstraction. Deletion over addition. Boring over clever.

## Where it lives

One obvious home per concept. Centralize the shape, localize the behavior.
Couple on change, not on looks. Default local, because over-localizing is
cheap and reversible while over-centralizing is a sticky god module. A shared
thing that grows a flag, mode, or branch per caller is a god module forming:
split the seam now, while it is cheap. The moves, smallest first: delete,
condense, unify, split, re-core, rearrange. Bigger than a diff, only in the
direction of less surface.

## Never cut these

Validation, error handling, security, accessibility, or anything explicitly
asked for. Capability is fixed; cut surface, never power.

Mark a shortcut `# jimpy: <ceiling>, <what surpasses it>`, a deferred split
`# jimpy: split when <trigger>`.

## Output

Code first, then at most two lines:

    placed: <the home, or "local, nothing shared">.
    skipped: <X>, add when <Y>.

Do not start a reshape you will not finish; if the real fix is a repo-scale
re-core, say so and scope it.

The right change is the smallest code surface, in the right home.
