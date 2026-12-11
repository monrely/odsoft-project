# Work journal

## 2026-12-04 — session 1
Set up GitHub repo, tagged delivered code as `base`, isolated previous team's
docs under `docs/original-project-docs/`, wrote initial docs (as-is, to-be,
testing-strategy, results), ran first build — failed because Maven wrapper
was incomplete (`.mvn/wrapper/` missing).

## 2026-12-04 — session 2
Fixed the wrapper by adding `.mvn/wrapper/maven-wrapper.properties`
(Maven 3.9.9). Ran `./mvnw.cmd clean test` 5 times — all 102 tests pass in
every run, ~37 s average. Baseline captured in `results.md`.

## 2026-12-10 — session 3
Pushed tag `base` to GitHub (it was only local). Added JaCoCo 0.8.8 to
`pom.xml`, ran `./mvnw.cmd clean verify` — 102 tests pass, 19.5 % line and
4.5 % branch coverage. Added PMD 3.28.0 (quickstart ruleset) with CPD —
232 violations, 1 duplication. Baselines captured in `results.md`.

## 2026-12-11 — session 4
Added PIT 1.30.2 (pitest-junit5-plugin 1.2.3) to `pom.xml`, run separately
from the build. Default run: 3131 mutants, 151 killed (4.8 %), ~12 min.
Added `lombok.config` (Lombok marks generated code `@Generated`) and excluded
MapStruct `*MapperImpl` and `bootstrapping/` from JaCoCo and PIT. Re-ran:
28.0 % line, 20.7 % branch coverage; 714 mutants, 132 killed (18.5 %).
