# Test and Acceptance Plan — `jedisherpa/pillar-releases`

**Repository:** `jedisherpa/pillar-releases`
**Frozen source branch:** `main`
**Frozen source commit:** `dbe27fa209a48afe87e1ec906679c0dd383c1a4f`

## Observed baseline (frozen commit)

At the frozen commit, `jedisherpa/pillar-releases` tracks only `README.md` and `README.PRISM-GT-INTEGRATION.md`. No build, test, lint, or type-check command is evidenced. The preparation guide `README.PRISM-GT-INTEGRATION.md` explicitly acknowledges the absence of such commands. There is no observed test suite to run, no CI workflow to trigger, and no artifact pipeline to validate.

**No safe repository-local command is evidenced.** Any command an owner later supplies (for example, a lint run over Markdown files) must be gated by explicit owner approval before this package treats it as authoritative.

## Proposed documentation-only checks

The checks below apply to the proposed documentation package under `docs/prism-gt-integration/` and to the canonical mirror under `repository-docs/jedisherpa__pillar-releases/`. They do not exercise source-repository code.

1. **File-set check (proposed).** Confirm that exactly eleven files exist in `docs/prism-gt-integration/` and match the canonical file list.
2. **Frozen-commit citation check (proposed).** Confirm each Markdown file contains the exact 40-character commit `dbe27fa209a48afe87e1ec906679c0dd383c1a4f`.
3. **Reference-link form check (proposed).** Confirm each cited source link uses the `https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/<path>` form and does not link to unpinned branches.
4. **Claim-discipline check (proposed).** Confirm no Markdown file asserts implementation, merge readiness, verified-live status, contract lock, or approval without a same-package citation.
5. **YAML validity check (proposed).** Confirm `implementation-manifest.yaml` parses as valid YAML and pins repository, branch, and commit exactly.
6. **JSON validity check (proposed).** Confirm `generation-metadata.json` parses as valid JSON.
7. **Package-hash check (proposed).** Compute `package_sha256` over the ten non-metadata files in the canonical order and confirm it matches the value stored in `generation-metadata.json`.

## Proposed negative and security checks

1. **Scope-guard check (proposed).** Confirm the changed-file set on branch `docs/prism-gt-integration` in the target repository is exactly the eleven approved paths and contains no application code, workflow, root documentation, dependency file, lockfile, or generated build output.
2. **Draft-state check (proposed).** Confirm the published pull request is in **draft** state and is not merged, marked ready, or applied to a default branch.
3. **Secrets check (proposed).** Confirm no file in the package contains credentials, tokens, or private endpoints. The frozen source contains no secrets to leak.
4. **Preparation-guide-misuse check (proposed).** Confirm no Markdown file cites `README.PRISM-GT-INTEGRATION.md` as proof of implementation, release integrity, or contract approval.

## Evidence capture

- Frozen commit SHA: `dbe27fa209a48afe87e1ec906679c0dd383c1a4f`.
- Package file list and order per the canonical specification.
- `package_sha256` recorded in `generation-metadata.json`.
- Draft PR URL and remote head SHA (recorded externally after publication).
- Independent remote verification report (recorded externally).

## Acceptance gates

| Gate | Requirement |
|---|---|
| G1 | All proposed documentation-only checks pass on the package as authored |
| G2 | Evidence audit reports zero blocking findings and zero high-severity findings |
| G3 | Owner of `jedisherpa/pillar-releases` approves publication of the documentation-only draft PR |
| G4 | Scope-guard, draft-state, and secrets checks pass on the remote branch |
| G5 | Independent remote verification reports zero blocking findings |
| G6 | Canonical registry entry is recorded |

No gate above may be shortcut by naming or ecosystem similarity.

## References

1. Frozen `README.md`: https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/README.md
2. Preparation guide (preparation evidence only; not implementation, approval, publication, or verification evidence): https://github.com/jedisherpa/pillar-releases/blob/dbe27fa209a48afe87e1ec906679c0dd383c1a4f/README.PRISM-GT-INTEGRATION.md
