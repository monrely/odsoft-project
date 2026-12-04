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
