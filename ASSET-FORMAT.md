# Asset Format

## Stable filenames

Each authorized Windows release contains:

| Asset | Meaning |
|---|---|
| `era-launcher.exe` | Windows x86_64 release executable. |
| `era-launcher.sha256` | Optional SHA-256 sidecar for manual verification. |

Do not rename assets per version. Do not add version numbers to these names.

## GitHub asset digest

GitHub publishes a digest for each uploaded release asset. The ARGUS updater
requires the `era-launcher.exe` digest in this form:

```text
sha256:<64 lowercase or uppercase hex characters>
```

Requirements:

- Exactly one asset named `era-launcher.exe`.
- The digest field must be present.
- The algorithm prefix must be `sha256:`.
- The value must be exactly 64 hexadecimal characters.
- The value is normalised to lowercase before comparison.
- The asset URL must be exactly
  `https://github.com/Vaelmir/argus-releases/releases/download/<tag>/era-launcher.exe`.

Missing, malformed, or mismatched digests are rejected before installation.

## Sidecar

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

The sidecar must match both the executable and GitHub's asset digest.

## Executable

- Built from the exact source tag.
- Windows x86_64 release profile.
- Between 1 MB and 15 MB, matching the updater's safety window.
- Nonempty and runnable on a supported Windows version.

No signature file or public key is part of this distribution format.
