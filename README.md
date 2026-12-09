# ARGUS Releases

Public distribution repository for ARGUS (EraLauncher) Windows builds.

- Source code: <https://github.com/Vaelmir/era-launcher>
- Downloads: <https://github.com/Vaelmir/argus-releases/releases>

This repository contains release metadata and, when authorized, release
assets. It does not contain source code, signing keys, or user data.

## Status

**No production release is authorized yet.** The repository is being prepared
for signed releases. Do not treat any file here as a production ARGUS build
until a release is announced by the project.

## Stable asset names

Every authorized release uses exactly:

```text
era-launcher.exe
era-launcher.sha256
era-launcher.sha256.minisig
```

See:

- [RELEASE-POLICY.md](RELEASE-POLICY.md)
- [ASSET-FORMAT.md](ASSET-FORMAT.md)
- [SIGNATURE-VERIFICATION.md](SIGNATURE-VERIFICATION.md)
- [SOURCE-PROVENANCE.md](SOURCE-PROVENANCE.md)

## Verification

Always verify the manifest signature and the executable hash before running a
downloaded build. The production Minisign public key is not published here
yet; it will be announced with the first authorized release and must match the
key embedded in the ARGUS source at that tag.

Do not trust an `untrusted comment` line, a mirror, or a key pasted into an
issue as the sole source of trust.
