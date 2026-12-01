# ADR-0001: Local MongoDB image workaround for Oracle kernel 7.x

- Date: 2026-12-02
- Status: Accepted

## Context

The Yalla production host was upgraded to Ubuntu 24.04.5 LTS on ARM64 and booted kernel `7.0.0-1017-oracle`. The production image `mongodb/mongodb-community-server:7.0-ubuntu2204` resolved to MongoDB 7.0.40.

Its `/usr/local/bin/docker-entrypoint.py` called `enforce_kernel_compatibility()` before starting `mongod`. The guard parsed `platform.release()`, which returned `7.0.0-1017-oracle`, and exited with status 1 because the parsed major/minor version exceeded the hard-coded cutoff `(6, 19)`. The message referred to MongoDB 8.0+ although the image contained MongoDB 7.0.40.

A separate, disposable smoke test showed that the MongoDB 7.0.40 server process itself could start on this host kernel, reach `Waiting for connections`, and shut down cleanly. No production data volume was used in that test.

## Decision

For the affected production deployment, build and run a local derived image from the exact upstream image digest, changing only the entrypoint startup path by removing the call to `enforce_kernel_compatibility()` for `mongod`.

Recorded image:
- Tag: `yalla-mongodb:7.0.40-kernel7-fix1`
- Derived image ID: `sha256:f0665abc9eb64f3b56d0eb6a241859f49d946c91b3f87c8966bef1591d7b38c8`
- Upstream base digest: `sha256:b8ad4bae000f0d29745f1cd4f34e061bf77224de48ee6db11205833899f8206f`

Preserve MongoDB 7.0.40, the existing production data and config volumes, authentication environment, bridge network, localhost-only port binding, and restart policy. Do not use the repository's local-development Compose file to recreate the production database container.

## Rationale

- It addresses the observed entrypoint guard without changing the MongoDB server version or production data layout.
- The exact upstream base digest is pinned, making the derived image reproducible against the recorded source image.
- The patch is narrow and was smoke-tested in a disposable container before production use.
- The production database was cold-backed up and the original container and image were retained for rollback.

## Alternatives considered

1. Downgrade the host kernel: rejected for this incident because it would alter the host runtime and require another production reboot.
2. Upgrade MongoDB to another major/minor release: rejected because it introduces an unrelated database-version migration.
3. Set an undocumented environment variable or GLIBC tunable: rejected because inspection showed no supported environment-variable bypass in the active guard path.
4. Recreate MongoDB using the repository's local Compose file: rejected because it is explicitly for local development and does not represent the observed production container configuration.

## Consequences, trade-offs, and risks

- The local derived image must be rebuilt and retested when the upstream image digest or MongoDB version changes.
- Removing the guard bypasses that image's conservative startup check. It is justified here only by the observed MongoDB 7.0.40 binary smoke test and production validation; it is not a general recommendation for MongoDB 8.0+ or other kernel/allocator combinations.
- Keep the original container, original image tag, and cold backup archives until a fresh local and off-host backup has completed and production stability has been observed.
- The production host's MongoDB listener must remain bound to `127.0.0.1:27017`; do not expose port 27017 publicly.
- The image patch is currently an operational host-side artifact. A future repository-managed Dockerfile/patch workflow should be considered if this workaround must be maintained across rebuilds.

## Validation evidence

- Disposable MongoDB 7.0.40 smoke test on kernel 7.0.0-1017: ready and clean shutdown.
- Derived image smoke test: entrypoint passed, MongoDB reached `Waiting for connections`, TCP connection succeeded, clean stop.
- Production MongoDB authentication and ping succeeded.
- Production database reported 35 collections and 1,320 objects at validation time.
- Temporary insert/read-back/delete test succeeded and removed its temporary collection.
- Yalla API health and Customer/Partner web endpoints returned HTTP 200.

## Related documentation

- [MongoDB kernel compatibility recovery](../16-mongodb-kernel-compatibility.md)
- [Oracle Cloud production operations](../12-oracle-cloud-migration.md)
