# SHA-256 Verification

## Trust source

ARGUS uses the SHA-256 digest GitHub publishes for the `era-launcher.exe`
release asset in `Vaelmir/argus-releases`. There is no public signing key and
no signature file in this distribution format.

The sidecar `era-launcher.sha256` is a convenience for manual checks. It is not
trusted unless it matches GitHub's asset digest.

## Verify on Windows

Download `era-launcher.exe` and `era-launcher.sha256` from the same official
release.

```powershell
$actual = (Get-FileHash .\era-launcher.exe -Algorithm SHA256).Hash.ToLowerInvariant()
$line = (Get-Content .\era-launcher.sha256 -Raw).Trim()
if ($line -notmatch '^([0-9a-f]{64})  era-launcher\.exe$') {
  throw 'malformed SHA-256 sidecar'
}
if ($actual -ne $matches[1]) {
  throw "sidecar mismatch: expected $($matches[1]), got $actual"
}
Write-Host "local SHA-256: $actual"
```

Compare that value with the digest shown in the GitHub release metadata and on
the official page. All must agree.

## Reject the release if

- GitHub has no digest for `era-launcher.exe`.
- The digest does not start with `sha256:`.
- The hex value is not exactly 64 characters.
- The downloaded executable's digest differs.
- The sidecar differs from GitHub's digest.
- The asset URL is not under `Vaelmir/argus-releases`.
- The download is truncated or interrupted.

## Residual risk

A digest check protects against a modified download. It does not protect
against compromise of the GitHub account or release repository itself. Treat
unexpected releases, changed tags, or unexplained asset replacement as a
security incident.

Legacy ARGUS builds may use older update endpoints and may not verify digests.
See the source repository's migration document.
