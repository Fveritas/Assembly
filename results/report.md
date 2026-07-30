# Problem Factory — Flight Report

launched 5: survivor 1, deferred 1, dead 3

| card | verdict | decisiveness | gradient/L | reason |
|---|---|---|---|---|
| xxz-j2-gap-001 | survivor | 5.49 | -0.0152 | decisiveness 5.49 >= 2.0 |
| xxz-j2-tiny-002 | dead | 0.02 | -0.0000 | no_signal: decisiveness 0.02 < 0.5 |
| xxz-bad-setup-003 | dead | — | — | setup_error: bethe_delta1 failed: E/N=-1.806179 vs -0.443147 |
| xxz-j2-deferred-004 | deferred | 0.93 | -0.0017 | signal visible (decisiveness 0.93) but below kill threshold 2.0 — worth a larger launch (gradient -0.0017/site) |
| xxz-j2-gap-001-dup | dead | — | — | duplicate_fingerprint |

## Mishap review

- **xxz-j2-tiny-002** — no_signal: decisiveness 0.02 < 0.5
- **xxz-bad-setup-003** — setup_error: bethe_delta1 failed: E/N=-1.806179 vs -0.443147
- **xxz-j2-gap-001-dup** — duplicate_fingerprint
