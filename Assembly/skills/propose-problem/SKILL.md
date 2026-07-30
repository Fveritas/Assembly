---
name: propose-problem
description: Use when the user wants a research problem proposed for a field — "propose a problem", "find a research problem", "what should I work on in X", "problem factory". Takes a field as its argument.
---

# Propose Problem

Produce one problem **card** for `<field>` — a well-posed problem whose value is traced to a durable human need. This skill owns the selection loop; the `find-bottlenecks` skill owns each sharpening turn.

## What value is (the deep intent)

Two kinds only:

1. **A physical state the world demands** — cheaper in energy, time, space, or information. *Haber 1909: food bought with energy instead of land — now feeds half of humanity.*
2. **A prediction the world demands** — fewer bits or less compute to predict the known facts. *Carnot 1824: a certified ceiling on any engine — it ended everyone's search, and every engine since is designed against it.*

Worth = demand × cost drop. The chain of justification must end **outside** the field — at experimental data, at another discipline, at a durable need. A chain ending at the same community's own papers is circulation, not value. Value and feasibility are separate axes: admit on value, schedule on feasibility — never blend them into one score.

## The card

Five fields; the first three are structure (pass/fail), the last two are price (recorded once, never re-argued):

1. **Statement** — frozen; a stranger could restate it identically.
2. **Checker** — a program that judges a claimed solution from the result alone, never from how it was produced.
3. **Progress score** — a number that ranks partial attempts.
4. **Value** — the need-trace plus one judgment on the declared scale (2 = solid funded project, 5 = era-defining).
5. **Difficulty** — one estimate against nearest neighbors ("harder than solved X, easier than open Y").

A candidate that cannot ship fields 1–3 is a research *direction*, not a problem. Do not freeze directions. The failure mode to fear is **perfectly posed, worthless**: well-posedness is a constraint, never the objective.

## The loop, learned from one example (GMR, 1988)

- *Need:* cheaper information storage — durable, names no technology.
- *What truly blocks?* Read-head sensitivity. (Rival routes: pack magnetic grains tighter; replace the disk entirely.)
- *Most feasible blocker?* Nanometer-thin magnetic films — new deposition tools had just made them makeable.
- *Card:* maximize the resistance change of thin magnetic films in a magnetic field, at room temperature.
- *Outcome:* giant magnetoresistance → read heads by 1997 → ~100× disk capacity in a decade → Nobel 2007. Then the binding cost moved (grain stability), and the loop turned again.

The anatomy: value entered at the need, once; each sharpening turn multiplied it by that turn's probability of truly blocking; the card froze only when concrete; the outcome re-priced the map. No literature mining could have found this card — nobody had declared it open.

## Steps

1. **Gather at least 5 candidates — needs first.** If a map file exists (`maps/<field>.md` in the current project), read it: a candidate duplicating a frozen or shelved card there is rejected and logged on sight.
   - *Durable needs (the essential source):* start from the two kinds of deep value. Name such a need within the field's reach, then use the literature — review and textbook introductions carry the big picture — only to locate what currently blocks it. Record: need → blocker → state of the art.
   - *Declared gaps (secondary):* SOTA tables, gaps between proven bounds, disputed results. Each must still be traced back to one of the two value kinds; the trace is the value.
   **Done when:** every candidate carries a one-line **need-trace** ("this matters because…") — or is rejected and logged on the spot.

2. **Filter with the tests, in writing.**
   - *Durable:* the need can be restated without naming any technology or fashionable technique.
   - *Ends outside:* the chain terminates at experimental data, at another field, or at a durable physical need — not at the same community's own papers.
   - *Understanding exception:* a field-internal need passes only if it compresses known facts, transfers to foreign instances, accelerates a prediction, or bounds what is possible.
   - *Binding:* imagine the card's cost dropped to zero — the need's end price must actually move. If it would not, the index does not bind: a huge movement on a non-binding index pays almost nothing (the fission trap).
   - *Unsubstituted:* name the best rival route to the same need; worth is capped by the advantage over it.
   **Done when:** each survivor has its passing tests written down; every rejection is logged with a reason.

3. **Pick one.** Highest demand × cost drop among survivors that have any feasible next step. Check the evidence channel — experiment, computation, or derivation — and its cost: an important need with no affordable evidence channel is a value trap, shelve it (for agent-solvable cards, computation is the cheap channel). Add a one-line crowding note — who else is on this; the loudest leaderboard is usually the worst pick. Present the pick and its need-trace to the user for ratification.

4. **Sharpen.** Loop:
   - Invoke the `find-bottlenecks` skill on the current node.
   - `SHARPER` → adopt the sharper node; log the turn (blocker, confidence).
   - `SHELVE` → park the branch in the map file with its need-trace intact; return to step 3 with a different candidate.
   Stop when the node is concrete: statement freezable, checker writable as code, progress score nameable. If a turn made the node easier but its need-trace visibly weaker, back up one turn — that is over-sharpened.

5. **Freeze and price.** Write the five fields as one YAML card. Hard requirements — a card missing any dies at the gate as uncrystallizable: **frozen gate with a kill criterion · baseline-first parameter grid · a literature anchor (pinned number + reference)**. Prefer models in the launch site's solver registry, at sizes its first-principles solver can actually run; a non-registry model is allowed but lands as a capability signal, not a verdict. Record value and difficulty exactly once — no revising in hindsight; new evidence goes into the next card.

6. **Save and report.** Emit the card as `cards/<id>.yaml` in the current project, in this shape:

```yaml
id: <kebab-case-id>
model: <model>                  # solver-registry name preferred
convention: spin
setup:
  boundary: pbc
  sizes: [<L, ...>]             # first-principles-feasible sizes
  params: {<axis>: [<baseline first>, ...]}
observable: {name: <obs>, definition: <def>, sector: <sector>}
gate: {type: <type>, frozen: true, kill_if: {<metric>_below: <x>}}
static_fire: [<first-principles checks>]
quality_rationale: "<filter tests passed + difficulty estimate + crowding note>"
value_claim: "<need-trace: which of the two value kinds; expected publishable unit>"
provenance: {papers_mined: [...], run_id: "<date>"}
```

Append the descent trace and the rejection/shelve log to `maps/<field>.md` in the current project. Against a new launch site, emit exactly ONE card first — batch only after the interface is confirmed to hold. Report the card to the user.

The map file is also the loop's memory: when verdicts arrive on prior cards, record them there — a failure is a difficulty datum, a success drops the cost and re-prices the card's parent and siblings — and re-check shelved branches whenever a new tool or dataset appears.

## Common mistakes

- Proposing from fashion ("X is hot") — the durable test exists to kill this; apply it in writing.
- A need-trace that ends at the community's own papers — that is circulation; reject or re-anchor it.
- A checker described in prose ("compare with the literature") instead of a program with defined input and verdict.
- Gathering one famous candidate and skipping the map — the pick is only as good as the set it was picked from.
- Re-arguing a recorded judgment. Record once, move on.
- A card without a kill criterion, a baseline-first grid, or a literature anchor — it dies at the gate as uncrystallizable.
