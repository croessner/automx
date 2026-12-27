# Container security and software bill of materials

The release container is built from
`python:3.14.11-slim-trixie`. The base image resolved to digest
`sha256:6d1ef73b35eb9aa9e2e268517bc82e2e8ec7a74dbac397b46c70b020331084d0`
when the multi-platform manifest was checked on 2026-12-27.

The runtime image:

- upgrades Debian packages before the application is copied;
- contains no compiler or build toolchain;
- runs as the fixed unprivileged user and group `10001`;
- is compatible with a read-only root filesystem and dropped Linux capabilities;
- exposes only the ASGI service on port 8000.

`make sbom` creates SPDX JSON and CycloneDX JSON inventories in `dist/sbom/`
with Syft. `make scan` scans that generated CycloneDX inventory for fixed high
and critical vulnerabilities and separately scans the image filesystem for
secrets with Trivy.

## 2026-08-24 assessment

The first scan identified fixed high-severity vulnerabilities in the Debian
`util-linux` package family. Rebuilding with current Debian security updates
upgraded those packages from `2.41-5` to `2.41-5+deb13u1`. The follow-up scan
reported no high or critical vulnerabilities in the generated image SBOM and
no embedded secrets.

Trivy's direct image inventory also imported stale Python package records from
third-party base-image attestations for packages that were absent from both the
runtime filesystem and the application virtual environment. The vulnerability
gate therefore uses the SBOM generated directly from the final filesystem by
Syft. The separate Trivy secret scan continues to inspect the image itself.

Run `make e2e` to additionally prove that the Compose service runs as a
non-root user on a read-only root filesystem and that its public protocol
endpoints remain usable.

Release publication applies the same hardened runtime contract to
`ghcr.io/croessner/automx` and `ghcr.io/croessner/automx-mojo`. GitHub Actions
adds build provenance and an OCI SBOM, records the exact upstream Python base
manifest digest, and proves anonymous manifest access after logging out of
GHCR. The scheduled stable refresh rebuilds only images whose recorded base
digest no longer matches that upstream manifest.

Local final-filesystem scans remain authoritative for vulnerability policy:

```console
make scan IMAGE=automx:dev
make scan-mojo MOJO_IMAGE=automx-mojo:dev
```

See [Releases and GitHub supply chain](../releasing.md) for tag aliases,
scheduled refresh behavior, and public-package visibility.
