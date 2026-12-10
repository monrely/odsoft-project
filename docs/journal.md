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
Reviewed earlier work against the assignment PDF and evaluation criteria.
Found that tag `base` existed only locally — pushed it to GitHub. Added
JaCoCo 0.8.8 (same version as the course example project) and captured
baseline coverage in `results.md`.
