# Security policy

**This image is deprecated and receives no further fixes.** Its replacement is
[`lotuswebagency/angie`](https://github.com/LotusWebAgency/docker-images-angie), and a fix
for a vulnerability found here ships there, not as a rebuild of these tags. See
[SUPPORT.md](SUPPORT.md).

## Reporting a vulnerability

Please report privately rather than opening a public issue.

- [GitHub private vulnerability reporting on the successor](https://github.com/LotusWebAgency/docker-images-angie/security/advisories/new) (preferred)
- `security@lotuswebagency.com`

Useful in a report: the tag or digest you found it in, the CVE or a
reproduction, and what an attacker gets out of it. If you have a fix, a pull
request is welcome, but send the report first.

## Response targets

None for this repository: no fix will be published for `dementev/angie`. Reports
are handled against the successor's
[SECURITY.md](https://github.com/LotusWebAgency/docker-images-angie/blob/main/SECURITY.md).

## What is already automated

Every build up to the final December 2026 release ran a Trivy scan and
failed on any *fixable* CRITICAL or HIGH finding before the image could be
published. `main` is branch-protected. Published digests carry an SBOM, max-mode SLSA provenance and a keyless Cosign signature, all
produced by the shared pipeline in
[vdementev/docker-workflows](https://github.com/vdementev/docker-workflows).

Verify a digest you already pulled:

```sh
cosign verify \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/vdementev/docker-workflows/\.github/workflows/build-image\.yml@' \
  --certificate-github-workflow-repository vdementev/angie-docker \
  dementev/angie:latest
```

Findings that are accepted rather than fixed (no upstream fix available, or not
reachable in this image) are recorded in a `.trivyignore` file in this
repository together with the reason, so the gate stays meaningful instead
of being switched off.

## Scope

In scope: anything shipped from this repository, and anything in a published
`dementev/angie` image.

Out of scope: vulnerabilities in upstream projects that we only package — report
those upstream, and tell us so we can pin or patch around them; findings that
require an already-compromised host or Docker daemon; and unfixable CVEs already
listed in `.trivyignore` with a reason.
