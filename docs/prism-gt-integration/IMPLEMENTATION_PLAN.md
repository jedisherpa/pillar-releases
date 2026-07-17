# Implementation Plan — `jedisherpa/pillar-releases`

**Repository:** `jedisherpa/pillar-releases`
**Frozen source branch:** `main`
**Frozen source commit:** `dbe27fa209a48afe87e1ec906679c0dd383c1a4f`

> This plan is documentation-only. It does not modify source-code scope, dependencies, workflows, or release automation in `jedisherpa/pillar-releases`.

## Phase 0 — Evidence lock (entry)

- Entry gate: frozen source commit `dbe27fa209a48afe87e1ec906679c0dd383c1a4f` is retrievable on branch `main`.
- Activities: enumerate tracked files (observed: `README.md`, `README.PRISM-GT-INTEGRATION.md`); confirm no code, no workflows, no manifests are present.
- Exit gate: package `CURRENT_STATE.md` cites only files present at the frozen commit.
- Owner: package author.
- Rollback: not applicable; discovery only.
- Artifact: `CURRENT_STATE.md` in this package.

## Phase 1 — Package authoring

- Entry gate: Phase 0 exit passed.
- Activities: produce the nine Markdown files, `implementation-manifest.yaml`, and `generation-metadata.json` under the canonical package path `repository-docs/jedisherpa__pillar-releases/` and mirror to `docs/prism-gt-integration/` in the target repository.
- Exit gate: every file cites the frozen commit, uses `proposed` labeling for non-observed claims, and ends with a References section.
- Owner: package author.
- Rollback: revise or discard drafts; no changes are yet published.
- Artifact: this package.

## Phase 2 — Evidence audit

- Entry gate: Phase 1 exit passed.
- Activities: an evidence auditor separate from the package author challenges every current-state claim for citation to the frozen commit and every proposed claim for correct labeling.
- Exit gate: zero blocking and zero high-severity audit findings; unresolved blocking or high-severity findings halt publication and may not be converted into publication-ready open questions.
- Owner: evidence auditor.
- Rollback: return to Phase 1 for corrections.
- Artifact: audit ledger (external to this package).

## Phase 3 — Publication of documentation-only draft PR

- Entry gate: Phase 2 exit passed; owner of `jedisherpa/pillar-releases` has approved publication of a documentation-only draft pull request.
- Activities: create branch `docs/prism-gt-integration` from the frozen base and open a **draft** pull request containing exactly the eleven approved files.
- Exit gate: PR is draft, changed-file set matches the approved eleven paths exactly, remote head equals the reviewed package head.
- Owner: publisher (separate from author and auditor).
- Rollback: close draft PR and delete branch; no other repository state is affected.
- Artifact: PR URL and remote head SHA recorded in the canonical publication ledger.

## Phase 4 — Independent remote verification

- Entry gate: Phase 3 exit passed.
- Activities: an independent verifier confirms branch existence, exact head, changed-file scope, blob hashes for the eleven files, draft state, and canonical registry entry.
- Exit gate: verification report shows zero blocking findings.
- Owner: remote verifier (separate role).
- Rollback: on any mismatch, re-audit the remote head before recording publication.
- Artifact: verification report (external to this package).

## Phase 5 — Canonical reconciliation

- Entry gate: Phase 4 exit passed.
- Activities: update the canonical Prism GT registry to record `jedisherpa/pillar-releases` with the frozen commit and the draft PR URL. Status remains `documentation_pending` because publication is a draft PR, not a merge.
- Exit gate: canonical registry entry present and consistent with the verification report.
- Owner: canonical maintainer.
- Rollback: revert registry entry if discrepancies arise.
- Artifact: canonical registry record.

## Dependencies and non-scope

- Depends on: repository-owner approval of the documentation-only draft PR.
- Depends on: canonical maintainer acceptance.
- Not in scope: adding release artifacts, workflows, code, or automation to `jedisherpa/pillar-releases`. Any such change is outside this plan and requires an independent decision by the repository owner.

## References

1. Frozen `README.md`: https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/README.md
2. Preparation guide (preparation evidence only; not implementation, approval, publication, or verification evidence): https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/README.PRISM-GT-INTEGRATION.md
