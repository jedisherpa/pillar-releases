# Risks and Open Questions — `jedisherpa/pillar-releases`

**Repository:** `jedisherpa/pillar-releases`
**Frozen source branch:** `main`
**Frozen source commit:** `dbe27fa209a48afe87e1ec906679c0dd383c1a4f`

## Risk register

### R1 — Minimal source; role inferred from name

- Evidence: the frozen commit tracks only `README.md` (a single line: `Public downloads for Pillar`) and `README.PRISM-GT-INTEGRATION.md` (preparation-only).
- Risk: readers may infer that the repository actively hosts, signs, or attests release artifacts. The frozen source does not prove any such capability.
- Mitigation: label all release-distribution statements as `proposed` and gate them on an owner decision (see `INTEGRATION_CONTRACTS.md` C1).

### R2 — Preparation guide misread as implementation

- Evidence: `README.PRISM-GT-INTEGRATION.md` describes a documentation program and explicitly labels itself as preparation evidence.
- Risk: downstream consumers may treat the preparation guide as proof of contract approval, verification, or Signal Room promotion.
- Mitigation: this package cites the preparation guide only as preparation context and never as implementation proof.

### R3 — No repository-local commands

- Evidence: no build, test, lint, or type-check command is present at the frozen commit.
- Risk: reviewers may expect an executable validation step that does not exist.
- Mitigation: `TEST_AND_ACCEPTANCE_PLAN.md` limits validation to documentation-only checks and marks any owner-supplied command as an approval gate.

### R4 — Ownership not evidenced in tracked files

- Evidence: no `CODEOWNERS`, `MAINTAINERS`, `AUTHORS`, or license file is tracked at the frozen commit.
- Risk: contract approval owners cannot be named from the frozen source alone.
- Mitigation: name the ownership decision as an open question (Q1 below) rather than assigning it silently.

### R5 — Publication-scope creep

- Evidence: the approved publication scope is exactly the eleven files under `docs/prism-gt-integration/`.
- Risk: an author or tool might modify additional files (README, workflows, release configuration) during publication.
- Mitigation: scope-guard check in `TEST_AND_ACCEPTANCE_PLAN.md`; publication governance requires abort-and-restore on any out-of-scope change.

### R6 — Branch/PR conflicts on `docs/prism-gt-integration`

- Evidence: none in the frozen source, but the target branch name is standardized across the program.
- Risk: an existing branch or PR with the same name may exist and could be inadvertently overwritten.
- Mitigation: stop conditions `blocked_branch_conflict` and `blocked_pr_conflict` in the publication governance document.

### R7 — Confusion with any Prism GT canonical repository

- Evidence: the preparation guide references a canonical Prism-GT-Broadcast-Integration repository.
- Risk: readers may treat this repository as part of the canonical repository set.
- Mitigation: `ROLE_IN_ECOSYSTEM.md` explicitly lists non-roles and treats Prism GT integration as proposed documentation only.

## Contradictions found

None within the frozen source itself. `README.md` and `README.PRISM-GT-INTEGRATION.md` are consistent: the former is minimal, and the latter explicitly labels itself as preparation-only.

## Owner decisions required

### Q1 — Who owns `jedisherpa/pillar-releases`?

The frozen source does not record ownership. An external owner-of-record decision is required before contract slot C1 (release-artifact distribution) or C2 (repository-role statement) may be reclassified beyond `proposed`.

### Q2 — Are release artifacts attached to this repository?

The frozen source does not evidence any release artifacts. Whether GitHub Releases attached to the repository host artifacts is a factual question the owner must answer before any downstream consumer is documented as trusting downloads from `pillar-releases`.

### Q3 — Should the repository README be expanded?

Any expansion of `README.md` in the source repository is outside this documentation-only package and requires an independent owner decision.

### Q4 — Does the Prism GT canonical maintainer accept this package?

Acceptance into the canonical registry is a separate decision and is not implied by the existence of this package.

## Stop conditions

- If the frozen commit `dbe27fa209a48afe87e1ec906679c0dd383c1a4f` becomes unretrievable, record `blocked_source_unavailable` and halt.
- If publication would change any file outside the eleven approved paths, abort and restore.
- If the draft-PR state cannot be confirmed, do not retain the pull request.

## References

1. Frozen `README.md`: https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/README.md
2. Preparation guide (preparation evidence only; not implementation, approval, publication, or verification evidence): https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/README.PRISM-GT-INTEGRATION.md
