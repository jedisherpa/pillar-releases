# Agent Handoff — `jedisherpa/pillar-releases`

**Repository:** `jedisherpa/pillar-releases`
**Frozen source branch:** `main`
**Frozen source commit:** `dbe27fa209a48afe87e1ec906679c0dd383c1a4f`
**Target repository path:** `docs/prism-gt-integration/`
**Canonical package path:** `repository-docs/jedisherpa__pillar-releases/`

## Exact source freeze

All current-state claims in this package must be evaluated against `jedisherpa/pillar-releases` at commit `dbe27fa209a48afe87e1ec906679c0dd383c1a4f` on branch `main`. Do not substitute a different commit, a moving branch tip, or a mirror.

## Safe start commands

The frozen source evidences **no** repository-local build, test, lint, or type-check command. Therefore no such command is prescribed here. The only inspection commands assumed safe for a reviewer working on their own machine against the frozen commit are read-only Git operations, for example listing tracked files at the frozen commit. Any command an owner or reviewer wishes to add (for example, a Markdown linter over the documentation package) must be treated as an approval gate: do not run it as authoritative until the owner records the decision.

## Package map

1. `README.md` — status, freeze, evidence boundary.
2. `CURRENT_STATE.md` — frozen observations.
3. `ROLE_IN_ECOSYSTEM.md` — role and non-roles.
4. `TARGET_ARCHITECTURE.md` — proposed documentation architecture.
5. `INTEGRATION_CONTRACTS.md` — proposed contract slots.
6. `IMPLEMENTATION_PLAN.md` — phased documentation plan.
7. `TEST_AND_ACCEPTANCE_PLAN.md` — checks and acceptance gates.
8. `RISKS_AND_OPEN_QUESTIONS.md` — risks and owner decisions.
9. `AGENT_HANDOFF.md` — this file.
10. `implementation-manifest.yaml` — manifest.
11. `generation-metadata.json` — provenance.

## Prohibited actions

- Do not modify any file in `jedisherpa/pillar-releases` outside the eleven approved paths under `docs/prism-gt-integration/`.
- Do not add source code, workflows, dependencies, lockfiles, or release automation.
- Do not mark the publication pull request as ready for review, merge it, or apply it to the default branch.
- Do not claim implementation, merge readiness, verified-live status, or contract lock.
- Do not cite `README.PRISM-GT-INTEGRATION.md` as proof of implementation, verification, or approval.
- Do not infer producers, consumers, protocols, or security guarantees from ecosystem vocabulary.
- Do not resolve owner-decision gates unilaterally.

## Remaining work

1. Evidence audit by a role separate from the package author.
2. Owner approval to publish the documentation-only draft PR.
3. Publication of branch `docs/prism-gt-integration` with exactly the eleven approved files, as a **draft** pull request.
4. Independent remote verification of branch, exact head, changed-file scope, blob hashes, draft state, and canonical registry entry.
5. Canonical registry reconciliation; repository status remains `documentation_pending` until the entire chain passes.

## Done conditions

- Package validates deterministically (file set, frozen-commit citations, YAML/JSON validity, package hash).
- Final evidence audit closes with zero blocking and zero high-severity findings; unresolved blocking or high-severity findings halt publication and may not be converted into publication-ready open questions.
- Draft PR exists in the target repository with the exact eleven-file changed set and confirmed draft state.
- Independent remote verification reports zero blocking findings.
- Canonical registry entry is present.

## Owner sign-off boundary

The repository owner of `jedisherpa/pillar-releases` and the Prism GT canonical maintainer are the sole parties who may reclassify any proposed contract or promote the repository beyond `documentation_pending`. Agents executing this handoff may not sign off on either.

## References

1. Frozen `README.md`: https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/README.md
2. Preparation guide (preparation evidence only; not implementation, approval, publication, or verification evidence): https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/README.PRISM-GT-INTEGRATION.md
