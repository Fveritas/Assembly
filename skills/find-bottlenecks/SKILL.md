---
name: find-bottlenecks
description: Use when identifying what truly blocks a problem or need — "what blocks X", "find the bottleneck", "sharpen this", "break this down". Also the sharpening turn invoked repeatedly by propose-problem.
---

# Find Bottlenecks

One **sharpening turn**: given a node (a need, a gap, or a sub-problem), return its most feasible true blocker — or `SHELVE`. Stateless: everything comes from the input; the caller owns the loop, you own one turn.

## Input

A node statement and its need-trace. If either is missing, ask the caller for it.

## Steps

1. **List 3–7 candidate blockers.** What stands between this node and being solved? Sources: where published attempts stall, missing tools, missing theory, missing data. Each blocker must be a solvable statement, not a topic area. ✗ "tensor networks" · ✓ "no published method contracts this 2D tensor network at the required bond dimension within a day of compute".
   **Done when:** every candidate is falsifiable as stated.

2. **Keep true blockers.** For each candidate: if this were solved overnight, would the parent node clearly move? Write the answer in one line per survivor; drop the rest, each with a logged reason.
   **Done when:** every survivor has its "if solved, the parent moves because…" written down.

3. **Pick the most feasible survivor** — not the most important, the most feasible: a concrete next step exists *now* (method known, data available, compute affordable). A new tool or dataset often decides what is feasible — check for one before judging.
   **Done when:** exactly one pick, with the concrete next step named.

4. **Return exactly one verdict:**
   - `SHARPER` — the blocker restated as a standalone problem, plus: why it blocks (from step 2), confidence it truly blocks (high / medium / low), and the concrete next step.
   - `SHELVE` — no feasible true blocker, plus one line naming what would unblock it (which new tool, dataset, or result). A shelve is a wait state, not a rejection: the branch keeps its value and wakes when that catalyst arrives.

## One turn, from the GMR descent

Node: "cheap information storage is blocked by read-head sensitivity."

- Candidates: sharper wire coils; nanometer-thin magnetic films (new deposition tools just arrived); optical readout.
- True blockers: films — *if film resistance could be made field-sensitive enough, head sensitivity jumps*; coils — incremental, already near their limit (dropped); optical — no working mechanism (dropped).
- Verdict: `SHARPER` — "maximize the resistance change of nanometer-thin magnetic films in a magnetic field, at room temperature." Confidence: high. Next step: deposit and measure multilayer stacks.

That turn became giant magnetoresistance (Nobel 2007). The winning branch was the one a *new tool* had just made feasible.

## Common mistakes

- Choosing the most *interesting* blocker over the most feasible one.
- Vague blockers ("it is too hard") — a blocker must be solvable in principle.
- Iterating or second-guessing inside a turn: make the pick, record it, move on.
