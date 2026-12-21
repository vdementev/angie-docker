# Support and lifecycle

**This image is deprecated.** It is replaced by
[`lotuswebagency/angie`](https://hub.docker.com/r/lotuswebagency/angie)
([source](https://github.com/LotusWebAgency/docker-images-angie)). The December
2026 build is the last one. Every tag below stays pullable, but none of them
gets another rebuild: no base-image patches, no package updates, no upstream
releases. Move to the successor's tag of the same name. The
[migration notes](https://github.com/LotusWebAgency/docker-images-angie#migrating-from-dementevangie)
list what differs.

## Tags

| Tag | Contents |
|---|---|
| `latest` | The newest build. Frozen at the December 2026 build. |
| `1.12.7` | The exact Angie version inside the image. |
| `1.12` | The newest patch release of that Angie minor. |

Version tags are read out of the image after it is built and tested, so a tag
can never claim a version the image does not actually run.

Architectures: `linux/amd64`, `linux/arm64`.

## What "supported" means

Nothing is supported here any more. The tags are kept pullable so existing deployments keep working, with the CVE and base-image state of the final build. Fixes, new upstream versions and support go to the successor.

## Pinning

Pin the digest, not the tag:

```dockerfile
FROM dementev/angie:1.12@sha256:...
```

That gives you a byte-identical base until you choose to move, while the tag in
front of it still says what it is. Renovate and Dependabot both understand this
form and will open a pull request when the digest changes.

## Patch cadence

None. The December 2026 build is the last one, and the weekly rebuild is removed.

## Getting help

Support and issues go to the successor:
[github.com/LotusWebAgency/docker-images-angie/issues](https://github.com/LotusWebAgency/docker-images-angie/issues).
Security reports go through [SECURITY.md](SECURITY.md).
