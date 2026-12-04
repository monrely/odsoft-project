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

## Improved

*TBD — fill in after each improvement (coverage tooling, CI pipeline, etc.).*
