# Integration Contracts — `jedisherpa/pillar-releases`

**Repository:** `jedisherpa/pillar-releases`
**Frozen source branch:** `main`
**Frozen source commit:** `dbe27fa209a48afe87e1ec906679c0dd383c1a4f`

## Classification rules

Each contract slot below is classified as one of `observed`, `proposed`, `approved`, or `locked`. A slot may be `approved` or `locked` only when a signed owner decision is cited. Similar vocabulary across repositories is not evidence of contract agreement.

## Observed contracts

**None.** At the frozen commit, `jedisherpa/pillar-releases` tracks only `README.md` and `README.PRISM-GT-INTEGRATION.md`. No API, schema, event, file format, CLI, or wire protocol is defined in the tracked source. Therefore there are zero observed contracts.

## Proposed contract slots

The following slots are **proposed** documentation targets. Each is explicitly gated on an owner decision and is not approved or locked by this package.

### C1 — Release-artifact distribution description

- Status: `proposed`.
- Owner-decision gate: repository owner of `jedisherpa/pillar-releases`.
- Producer (proposed): the release process that would attach artifacts to GitHub Releases for this repository. Not evidenced in the frozen source.
- Consumer (proposed): downstream Pillar or Prism GT documentation that references public downloads.
- Payload/protocol (proposed): to be defined; may include artifact filename conventions, version tags, checksum files, and provenance attestations. No such conventions are evidenced in the frozen source.
- Security (proposed): checksum verification and provenance attestation prior to consumer trust. Not implemented at the frozen commit.
- Versioning (proposed): semantic version tags attached to GitHub Releases. Not evidenced at the frozen commit.
- Errors (proposed): missing artifact, missing checksum, missing signature, or version mismatch handling to be defined.
- Approval gate: owner decision required before this slot may be reclassified.

### C2 — Repository-role statement

- Status: `proposed`.
- Owner-decision gate: repository owner of `jedisherpa/pillar-releases`.
- Producer (proposed): the repository README, which today contains only `Public downloads for Pillar`.
- Consumer (proposed): Prism GT canonical documentation registry.
- Payload/protocol (proposed): a short, evidenced role statement in the repository README describing what the repository does and does not do.
- Security (proposed): none; documentation only.
- Versioning (proposed): tracked via Git history of the README.
- Errors (proposed): none applicable to documentation content.
- Approval gate: owner decision required before README changes are made in the source repository. This documentation package does not modify the source-repository README.

### C3 — Prism GT canonical registry entry

- Status: `proposed`.
- Owner-decision gate: Prism GT canonical maintainers.
- Producer (proposed): this documentation package plus a canonical registry record.
- Consumer (proposed): the canonical registry and independent remote verifier.
- Payload/protocol (proposed): canonical registry fields including repository identity, frozen commit, target branch, draft-PR URL, and independent-verification result.
- Security (proposed): draft-only publication, changed-file scope limited to the approved eleven paths.
- Versioning (proposed): canonical registry entries versioned by publication ledger.
- Errors (proposed): stop conditions defined in the publication governance document.
- Approval gate: canonical maintainer decision required before promotion.

## Approved contracts

**None.** No contract in this document is approved. Any prior usage of `approved` or `locked` in adjacent materials does not apply.

## Locked contracts

**None.**

## References

1. Frozen `README.md`: https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/README.md
2. Preparation guide (preparation evidence only; not implementation, approval, publication, or verification evidence): https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/README.PRISM-GT-INTEGRATION.md
