# System-as-is

Snapshot at git tag **`base`** (commit `f306350`). 
 

## What we read in `pom.xml`

- `pt.psoft.g1:psoft-g1:0.0.1-SNAPSHOT`, jar, Java 17,
  Spring Boot parent `3.2.5`.
- JUnit 4 (`junit:junit`) is declared alongside JUnit 5 pulled in by
  `spring-boot-starter-test` — two frameworks on the test classpath.
- No plugin declared for test coverage, mutation testing, or static
  analysis.

## What we observed at the repo root

- `mvnw` and `mvnw.cmd` exist, but `.mvn/wrapper/` does not.
- No `Jenkinsfile`, no `Dockerfile`, no per-environment config folders.

## First build attempt

Running `./mvnw.cmd --version` and `./mvnw.cmd clean test` from a clean
checkout: both fail before Maven starts, because the wrapper cannot
load its launcher class.
Evidence: [evidence/02-mvnw-version.txt](evidence/02-mvnw-version.txt),
[evidence/03-first-build.txt](evidence/03-first-build.txt).

## Findings

| ID | Finding | Status |
|---|---|---|
| F1 | Delivered code had uncommitted work from the previous team. | Resolved by the `base` snapshot. |
| F2 | Maven Wrapper incomplete → project not reproducible out of the box. | **Confirmed.** |

## TBD
