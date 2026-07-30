# Learning loop: round 1 -> heuristics -> round 2

Round 2's fleet is generated under the lessons deposited by round 1
(every card names its `licensed_by` entries in `cards/round2/`).
Same pipeline, same gates — only the fleet changed.

| round | launched | survivor | deferred | dead | hop EDs | wasted on no_signal | waste rate |
|---|---|---|---|---|---|---|---|
| 1 (no heuristics) | 5 | 1 | 1 | 3 | 63 | 18 | 29% |
| 2 (heuristics applied) | 3 | 1 | 2 | 0 | 54 | 0 | 0% |

## Round-2 cards and their licenses

| card | licensed_by | verdict | decisiveness | reason |
|---|---|---|---|---|
| xxz-j2-boundary-101 | xxz-j2-tiny-002, xxz-j2-gap-001 | deferred | 1.85 | signal visible (decisiveness 1.85) but below kill threshold 2.0 — worth a larger launch (gradient -0.0037/site) |
| xxz-j2-boundary-102 | xxz-j2-tiny-002, xxz-j2-gap-001 | survivor | 3.70 | decisiveness 3.70 >= 2.0 |
| xxz-j2-relaunch-103 | xxz-j2-deferred-004 | deferred | 1.60 | signal visible (decisiveness 1.60) but below kill threshold 2.0 — worth a larger launch (gradient -0.0015/site) |

Heuristics library: 8 entries (3 deposited this flight).

Honesty note: the round-2 fleet is rule-generated with each choice
citing its heuristic entry — the demo shows the loop mechanism
(verdicts change the next fleet), not an LLM generator.
