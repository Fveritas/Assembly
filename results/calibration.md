# Calibration Gate Report

calibration: dev 5/5 pos; test 1/1 pos -> CALIBRATED

| set | candidate | expected | got | class | failed checks |
|---|---|---|---|---|---|
| dev | issue-124-kagome-bracket | accept | accept | record | - |
| dev | issue-125-j1j2-leaderboard | accept | accept | record | - |
| dev | issue-126-aklt-gap-theorem | accept | accept | record | - |
| dev | issue-127-contraction-cost | accept | accept | record | - |
| dev | issue-128-trotter-bounds | accept | accept | record | - |
| dev | neg-anchor-no-scalar | reject | reject | - | certificate_gate, single_scalar, publishable_unit |
| dev | neg-vague-hubbard | reject | reject | - | literature_anchor, certificate_gate, single_scalar, publishable_unit |
| dev | neg-xxz-signal-detection | reject | reject | - | literature_anchor, certificate_gate, publishable_unit |
| test | issue-112-magnon-erosion | accept | accept | map | - |
| test | test-neg-map-no-analytic | reject | reject | - | curve_merit |
| test | test-neg-map-no-uncharted | reject | reject | - | uncharted_region |
