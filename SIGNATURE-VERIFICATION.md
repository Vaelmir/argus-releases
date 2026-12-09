# Signature Verification

## Trust anchor

ARGUS accepts prehashed Ed25519 Minisign signatures only. The authorized public
key must be:

1. embedded in `src/argus/update.rs` at the matching source tag; and
2. announced by the project through an official channel.

**No production public key is published yet.** Do not trust a key merely
because it appears in a release note, issue, mirror, or chat message.

## What is signed

The signature covers the exact bytes of `era-launcher.sha256`. The manifest
contains the SHA-256 of `era-launcher.exe`. Verify both layers:

1. Signature over the manifest.
2. Executable hash against the manifest.

## Verify on Windows

Download all three assets from the same release. Save the authorized public key
as `argus-releases.pub` in this format:

```text
untrusted comment: ARGUS release key
<42-byte base64 public key>
```

Then run with Minisign 2.0.1 or a compatible classic Ed25519 verifier:

```powershell
minisign -V -H -p .\argus-releases.pub `
           -m .\era-launcher.sha256 `
           -x .\era-launcher.sha256.minisig
```

`-H` requires a prehashed signature and rejects legacy `Ed`.

Check the executable hash:

```powershell
$actual = (Get-FileHash .\era-launcher.exe -Algorithm SHA256).Hash.ToLowerInvariant()
$manifest = (Get-Content .\era-launcher.sha256 -Raw).Trim()
$expected = ($manifest -split '\s+')[0]
if ($actual -ne $expected) { throw "hash mismatch" }
Write-Host "verified $actual"
```

## Reject the release if

- Minisign reports an invalid signature or comment signature.
- The signature algorithm is `Ed` or `SL`, not `ED`.
- The signature blob is not 74 bytes.
- The public key is not 42 bytes or is not an `Ed` key.
- The key ID in the signature does not match the public key.
- The executable hash does not match the manifest.
- The asset is not from the announced release URL.
- The public key cannot be tied to the official announcement.

## Minisign 2.x note

Minisign 2.x defaults to SLH-DSA. ARGUS uses classic Ed25519 keys selected
with `-E`. Do not use `-l` (legacy) and do not accept an `SL` signature.

Older ARGUS builds may use an older update endpoint and may not verify
signatures. This document applies to the signed release pipeline and any
bridge build that embeds the new verifier.
