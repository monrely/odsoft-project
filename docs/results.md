# Results

Baseline vs improved metrics.

## Baseline (tag `base` + wrapper fix)

Measured on Windows 11, Java 17 (Temurin 17.0.21.1), Maven 3.9.9,
5 consecutive `./mvnw.cmd clean test` runs
(1 cold-cache + 4 warm-cache). Evidence: `evidence/05` through `evidence/09`.

| Metric | Value |
|---|---|
| Tests run / passed / failed / skipped | 102 / 102 / 0 / 0 (every run) |
| Build time, cold cache                | 40.29 s |
| Build time, warm cache (avg of 4)     | 36.76 s (min 36.13, max 37.02) |
| Stability                              | all 102 pass in every run |

### Coverage (JaCoCo 0.8.8)

One `./mvnw.cmd clean verify` run on the same machine; all 139 classes
counted, no exclusions. Evidence: `evidence/10` (build log),
`evidence/11` (per-class CSV).

| Metric | Value |
|---|---|
| Line coverage   | 19.5 % (558 / 2868) |
| Branch coverage | 4.5 % (117 / 2579) |

## Improved

*TBD — fill in after each improvement (coverage tooling, CI pipeline, etc.).*
