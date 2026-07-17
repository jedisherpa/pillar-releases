# Target Architecture (Proposed) — `jedisherpa/pillar-releases`

**Repository:** `jedisherpa/pillar-releases`
**Frozen source branch:** `main`
**Frozen source commit:** `dbe27fa209a48afe87e1ec906679c0dd383c1a4f`

> Everything in this document is **proposed**. Nothing here is implemented at the frozen commit. Adoption requires owner approval recorded outside this package.

## Scope of the proposal

The proposed target architecture is a **documentation-only** structure under `docs/prism-gt-integration/` in the target repository. It does not add source code, workflows, dependencies, lockfiles, generated build output, or production configuration to `jedisherpa/pillar-releases`. It does not change the repository's role in any ecosystem.

## Proposed component layout

1. `docs/prism-gt-integration/README.md` — documentation package entry point and status.
2. `docs/prism-gt-integration/CURRENT_STATE.md` — frozen observations for `jedisherpa/pillar-releases`.
3. `docs/prism-gt-integration/ROLE_IN_ECOSYSTEM.md` — repository role and explicit non-roles.
4. `docs/prism-gt-integration/TARGET_ARCHITECTURE.md` — this file.
5. `docs/prism-gt-integration/INTEGRATION_CONTRACTS.md` — proposed contract slots.
6. `docs/prism-gt-integration/IMPLEMENTATION_PLAN.md` — phased documentation plan.
7. `docs/prism-gt-integration/TEST_AND_ACCEPTANCE_PLAN.md` — validation approach.
8. `docs/prism-gt-integration/RISKS_AND_OPEN_QUESTIONS.md` — risk register.
9. `docs/prism-gt-integration/AGENT_HANDOFF.md` — handoff instructions.
10. `docs/prism-gt-integration/implementation-manifest.yaml` — manifest.
11. `docs/prism-gt-integration/generation-metadata.json` — provenance.

This eleven-file set is the entire proposed change surface. No other files in `jedisherpa/pillar-releases` are targeted.

## Proposed data flows

Because the frozen source at commit `dbe27fa209a48afe87e1ec906679c0dd383c1a4f` contains no code, no service, and no runtime artifacts, there are no runtime data flows to describe. The proposed architecture introduces documentation flows only:

- Author → target-repository branch `docs/prism-gt-integration` (documentation-only PR).
- Reviewer → target-repository draft pull request (documentation review only).
- Canonical registry ← independent verifier (records exact head and PR).

No user data, no artifact bytes, no credentials, and no service traffic are introduced by this proposal.

## Proposed migration boundary

Migration is defined narrowly as adding the nine Markdown files, `implementation-manifest.yaml`, and `generation-metadata.json` under `docs/prism-gt-integration/`. There is no migration of source code, schema, storage, or workflow. If the repository owner later chooses to expand `pillar-releases` beyond its currently tracked two-file inventory, that expansion is outside this proposal and requires its own decision.

## Proposed security and operations controls

- Documentation-only: no secrets, service accounts, or credentials are added.
- Draft pull request only: no merge, no branch protection change, no default-branch modification.
- Frozen source anchor: all current-state claims cite the 40-character commit `dbe27fa209a48afe87e1ec906679c0dd383c1a4f`.
- Owner-decision gate: any statement about release-artifact integrity, provenance, or distribution guarantees must be labeled proposed until the repository owner records an approval.

## Approval dependencies

- Repository owner of `jedisherpa/pillar-releases` must approve publication of the documentation-only draft pull request.
- Prism GT canonical maintainers must accept the package into the canonical registry.
- Any contract described in `INTEGRATION_CONTRACTS.md` remains `proposed` until an owner decision is recorded outside this package.

## References

1. Frozen `README.md`: https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/README.md
2. Preparation guide (preparation evidence only; not implementation, approval, publication, or verification evidence) (not implementation evidence): https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/README.PRISM-GT-INTEGRATION.md
