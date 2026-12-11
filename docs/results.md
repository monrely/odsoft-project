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

Re-measured in the PMD run (`evidence/12`): identical values.

### Static analysis (PMD 7.17.0, maven-pmd-plugin 3.28.0)

Same `./mvnw.cmd clean verify` command; PMD `quickstart` ruleset
(123 rules); main code only, MapStruct-generated sources excluded.
Evidence: `evidence/12` (build log), `evidence/13` (PMD report),
`evidence/14` (CPD report).

| Metric | Value |
|---|---|
| PMD violations                | 232 (in 63 files) |
| — by priority 1 / 2 / 3 / 4   | 4 / 10 / 161 / 57 |
| CPD duplications              | 1 (10 lines) |

### Mutation testing (PIT 1.30.2, pitest-junit5-plugin 1.2.3)

One `./mvnw.cmd clean test-compile org.pitest:pitest-maven:mutationCoverage`
run on the same machine; default settings (all classes, default mutators,
1 thread). Evidence: `evidence/15` (log), `evidence/16` (mutation report).

| Metric | Value |
|---|---|
| Mutants generated                    | 3131 |
| Killed / survived / no coverage      | 151 / 87 / 2893 |
| Mutation score (killed / generated)  | 4.8 % |
| Test strength (killed / covered)     | 63.4 % |
| Run time (whole command, single run) | 12 min 05 s |

### Coverage and mutation, generated code excluded

Excluded from JaCoCo and PIT: Lombok-generated methods (`lombok.config`
marks them `@Generated`, both tools skip such code), MapStruct `*MapperImpl`
classes and the demo-data loader `bootstrapping/` (excluded in `pom.xml`).
PMD unchanged. Same machine and commands as above.
Evidence: `evidence/17` (`clean verify` log), `evidence/18` (JaCoCo CSV),
`evidence/19` (PIT log), `evidence/20` (mutation report).

| Metric | Value |
|---|---|
| Tests run / passed                       | 102 / 102 |
| Classes measured by JaCoCo               | 78 (was 139) |
| Line coverage                            | 28.0 % (481 / 1715) |
| Branch coverage                          | 20.7 % (111 / 537) |
| PMD violations / CPD duplications        | 232 / 1 (unchanged) |
| Mutants generated                        | 714 |
| Killed / survived / no coverage          | 132 / 63 / 519 |
| Mutation score (killed / generated)      | 18.5 % |
| Test strength (killed / covered)         | 67.7 % |
| PIT run time (whole command, single run) | 8 min 48 s |

## Improved

*TBD — fill in after each improvement (coverage tooling, CI pipeline, etc.).*
