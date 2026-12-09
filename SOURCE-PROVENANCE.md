# Source Provenance

## Source repository

- Repository: `Vaelmir/era-launcher`
- URL: <https://github.com/Vaelmir/era-launcher>
- Canonical branch: `master`
- Canonical push remote: `vaelmir`
- Release workflow: `.github/workflows/windows-release.yml`

## Release-to-source mapping

For a release tag `vX.Y.Z`:

1. The tag exists in `Vaelmir/era-launcher`.
2. `Cargo.toml` at that tag has `version = "X.Y.Z"`.
3. The release body records:

```text
Tag: vX.Y.Z
Source: Vaelmir/era-launcher@<40-character commit>
era-launcher.exe SHA-256: <64-character digest>
Workflow run: <run URL>
```

4. The distribution tag exists in `Vaelmir/argus-releases` and the release was
   created from that tag.
5. The workflow run checked out the exact source tag and verified that
   `HEAD` equalled the tag's commit.

If any of these do not agree, do not trust the release.

## Build reproducibility

- `Cargo.lock` is tracked in the source repository.
- Builds and tests use `--locked`.
- The Rust toolchain is pinned in the workflow.
- Minisign 2.0.1 is pinned and its Windows archive is checked by SHA-256.
- The Minisign private key is held offline. Only the signature is submitted to
  the publishing workflow.
- No binary is rebuilt or replaced after publication.

## Transitional releases

A migration bridge may be published at a legacy endpoint
(`AngKool-Dev/argus-releases`, Codeberg, or a restored legacy repository). The
same source provenance applies: the bridge must be built from an announced
source tag, and its release notes must identify the new update source.

A legacy binary's old update endpoint is not proof of provenance. Verify the
new release against the authorized key and the recorded source commit.

## Prohibited claims

- "Built from master" is not provenance.
- A matching version number alone is not provenance.
- A checksum without a verified signature is not provenance.
- A mirror is not authoritative unless the project announces it.
