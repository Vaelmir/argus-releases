# ARGUS Releases

Public distribution repository for ARGUS (EraLauncher) Windows builds.

- Source code: <https://github.com/Vaelmir/era-launcher>
- Downloads: <https://github.com/Vaelmir/argus-releases/releases>

This repository contains release metadata and, when authorized, release
assets. It does not contain source code, signing keys, or user data.

## Status

**No production release is authorized yet.** Do not treat any file here as a
production ARGUS build until a release is announced by the project.

## Stable asset names

Every authorized release uses:

```text
era-launcher.exe
era-launcher.sha256
```

`era-launcher.sha256` is a manual-verification sidecar. The updater uses
GitHub's native SHA-256 digest for the executable asset.

See:

- [RELEASE-POLICY.md](RELEASE-POLICY.md)
- [ASSET-FORMAT.md](ASSET-FORMAT.md)
- [SHA256-VERIFICATION.md](SHA256-VERIFICATION.md)
- [SOURCE-PROVENANCE.md](SOURCE-PROVENANCE.md)

## Verification

Always verify the executable's SHA-256 against GitHub's release asset digest
and the published sidecar before running a downloaded build.

Download only from `Vaelmir/argus-releases`. Do not trust a mirror, a fork, or a
digest pasted into an issue as the sole source of trust.
