# System-to-be

Target development.

## Decisions made so far

- **D1 — Keep the previous team's git history, mark the delivered state
  with tag `base`.** Rationale: we need an immutable "before" reference
  for later comparisons.
- **D2 — Trunk-based branching; environments reached by promoting the
  same artefact.** Rationale: matches "build once, deploy many" and the
  assignment's CI emphasis.
- **D3 — Host on personal GitHub (private repo).** Rationale: full
  control of the webhook and tokens we will need for Jenkins.
- **D4 — Documentation lives in `docs/` next to the code.** Rationale:
  every claim gets tied to a commit (traceability for C4.2).

## To be designed

- CI/CD pipeline stages and the tooling in each stage.
- Environment layout (dev / staging / prod) and how promotion works.
- Which concrete tools we commit to (coverage, mutation, static
  analysis, CI host).

These will be added as separate sections — with the alternatives we
considered — when we actually decide them.
