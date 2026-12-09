# Release Policy

## Scope

This policy covers releases in `Vaelmir/argus-releases` and any transitional
mirror release announced for a legacy update endpoint.

## Version tags

- Production tags use `vMAJOR.MINOR.PATCH`, for example `v0.2.5`.
- The tag must equal `v` plus the `version` field in `Cargo.toml` at the source
  commit.
- Tags are immutable. Never move, delete, or recreate a release tag.
- Migration bridge tags are plain numeric tags. Do not use a pre-release
  suffix such as `-beta`: the legacy updater parses unparseable components as
  zero and may ignore the release.

## Source

- Every release is built from an exact tag in `Vaelmir/era-launcher`.
- The release body records the source commit and workflow run.
- Do not upload a binary built from an uncommitted tree or a different commit.

## Assets

- Asset names are fixed by `ASSET-FORMAT.md`.
- Assets are immutable. Never replace, re-upload, or silently overwrite an
  existing asset.
- The executable's SHA-256 must match GitHub's native asset digest.
- The sidecar is for manual verification only; it is not the updater's trust
  source.
- If a release is defective, publish a higher version and mark the old release
  as superseded. Do not delete evidence.
- `overwrite_files` must remain `false` in the publishing workflow.

## Release creation

- Do not create a duplicate release for an existing tag.
- Create a release only after the distribution tag exists deliberately.
- The release must be newer than the current latest release.
- Only authorized release owners may approve publication.
- A release must not be published until its executable digest has been
  independently checked.

## Latest release

The updater reads GitHub's latest release metadata. Only the newest authorized
version may be marked latest. Publishing an older tag as latest is forbidden.

## Withdrawal

- Do not delete a release merely because it is old.
- A compromised release may be marked as such and superseded.
- If an asset is unsafe, document the issue and publish a fixed version.
- Removing a release requires a recorded security decision because old clients
  may depend on it for migration.

## Prohibited content

This repository must never contain:

- Private signing keys or passphrases.
- GitHub App private keys or installation tokens.
- User data or access tokens.
- Source archives used as a substitute for the source repository.
- A digest presented as official without GitHub release metadata to match it.
