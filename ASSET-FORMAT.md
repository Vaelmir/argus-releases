# Asset Format

## Stable filenames

Each authorized Windows release contains exactly these three assets:

| Asset | Meaning |
|---|---|
| `era-launcher.exe` | Windows x86_64 release executable. |
| `era-launcher.sha256` | SHA-256 manifest for the executable. |
| `era-launcher.sha256.minisig` | Minisign signature of the manifest bytes. |

Do not rename assets per version. Do not add version numbers to these names.

## Manifest

`era-launcher.sha256` is one line:

```text
<lowercase sha256>  era-launcher.exe
```

Requirements:

- Exactly 64 lowercase hexadecimal characters.
- Exactly two spaces between the digest and the filename.
- The filename is exactly `era-launcher.exe`; no directory prefix.
- A single trailing LF.
- UTF-8 without a byte-order mark.
- No comments, extra lines, or additional entries.

The updater verifies the signature over these exact bytes before parsing them.

## Signature

`era-launcher.sha256.minisig` is exactly four lines:

```text
untrusted comment: ...
<base64 74-byte signature blob>
trusted comment: ...
<base64 64-byte global signature>
```

The 74-byte blob is:

```text
[0..2]   algorithm tag, must be ED (0x45 0x44, prehashed Ed25519)
[2..10]  key ID, must match the public key
[10..74] Ed25519 signature
```

Rejected formats:

- Legacy `Ed` (0x45 0x64).
- Minisign2 `SL` (0x53 0x4c).
- Raw Ed25519 blobs.
- Any blob whose length is not 74 bytes.
- A key ID that does not match the authorized public key.

## Executable

- Built from the exact source tag.
- Windows x86_64 release profile.
- Between 1 MB and 15 MB, matching the updater's safety window.
- Nonempty and runnable on a supported Windows version.

## Public key

The authorized Minisign public key is 42 bytes when decoded:

```text
[0..2]   algorithm tag Ed
[2..10]  key ID
[10..42] Ed25519 public key
```

The key ID must match the signature blob's key ID. The key is not published in
this repository until it is authorized.
