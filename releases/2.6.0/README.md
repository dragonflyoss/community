# Dragonfly v2.6.0 and Nydus v3.0.0 are released

Dragonfly v2.6.0 and Nydus v3.0.0 are released!🎉🎉🎉 Thanks to all [Dragonfly](https://github.com/dragonflyoss/dragonfly/graphs/contributors) and [Nydus](https://github.com/dragonflyoss/nydus/graphs/contributors) contributors who made this release possible. Visit [d7y.io](https://d7y.io) to learn more.

![dragonfly](images/dragonfly-linear.png)

## Dragonfly v2.6.0

### Lightweight Deployment

Dragonfly now supports a lightweight deployment mode that runs only Scheduler, Peer, and Seed Peer, removing the dependency on Manager, MySQL/PostgreSQL, and Redis.
Components load dynamic configuration from a local `dynconfig.yaml` (mounted via a Kubernetes ConfigMap) and discover Scheduler instances through `scheduler.addr` or `scheduler.addrs`. This mode is enabled by default in the Helm chart (`manager.enable: false`).

![Lightweight Deployment](images/lightweight-deployment-arch.svg)

For more information, please refer to [Deployment Models](https://d7y.io/docs/next/operations/deployment/deployment-models/) and [Lightweight Deployment](https://d7y.io/docs/next/getting-started/quick-start/kubernetes/lightweight-deployment/).

### Pull Images Without Registry

Dragonfly can pull cached OCI images directly from the P2P cluster without contacting a registry, covering edge environments that lack a local registry as well as upstream registry outages.

Pulling by digest works out of the box. When the registry is unreachable, Peer resolves task metadata from local storage or other Peers and fetches the manifest and layers over P2P.
Pulling by tag requires enabling the manifest tag cache (`proxy.manifestTagCache.enable: true`). Scheduler caches tag-to-manifest mappings across the cluster in memory or Redis, so Peer resolves the digest from Scheduler and pulls the image over P2P.

![Pull Images Without Registry](images/pull-images-without-registry.svg)

For more information, please refer to [Pull Images Without Registry](https://d7y.io/docs/next/advanced-guides/pull-images-without-registry/).

### Digest-Based Blob Reuse and Reference-Aware Image Deletion

Peer now computes task IDs from OCI blob and manifest digests by default, so identical layers across images or registries share a single cached task instead of being downloaded and stored twice.
Local storage tracks the image references and platforms associated with each task, and `PreheatImage` preheats all platforms of a multi-arch image by default. When you delete an image via `DeleteImage` or `dfctl task rm oci://<image>`, Peer removes only unreferenced blobs and keeps shared layers intact.

![Digest-Based Blob Reuse and Reference-Aware Deletion](images/digest-blob-reuse.svg)

For more information, please refer to [Preheat](https://d7y.io/docs/next/advanced-guides/preheat/) and [dfctl](https://d7y.io/docs/next/reference/commands/client/dfctl/).

### dfctl Command Line Tool

`dfctl` manages local tasks, persistent tasks, and persistent cache tasks on the client, and preheats files (HTTP/HTTPS, S3/OSS/GCS, HDFS) or OCI images directly through Scheduler without Manager.
It supports reference-aware image deletion via `dfctl task rm oci://...` and two preheat modes: the default Scheduler gRPC mode (`--scope`, `--ip`, `--count`, `--percentage`), and Request SDK mode (`--request-sdk --replicas <N>`), which targets Seed Peers selected by consistent hashing.

![dfctl command examples](images/dfctl-shell.png)

For more information, please refer to [dfctl](https://d7y.io/docs/next/reference/commands/client/dfctl/).

### Scheduling Policy

Dragonfly Client adds a `schedulingPolicy` option (`auto` or `always`) that can be set per proxy rule, through the `X-Dragonfly-Scheduling-Policy` header, or with `dfget --scheduling-policy`.
In `auto` mode, files and range requests up to `16 MiB` bypass Scheduler and download directly from the origin to avoid scheduling overhead.
In `always` mode, even small objects such as OCI manifests register with Scheduler so other Peers can share them over P2P.

![Scheduling Policy](images/scheduling-policy-flow.svg)

### Multi-Language Request SDK (Rust, Go, and C++)

Request SDK now lives in its own [dragonfly-sdk](https://github.com/dragonflyoss/dragonfly-sdk) repository with Rust, Go, and C++ implementations, and is already integrated with Nydus v3.
Running in-process on the client, it maps each task ID to multiple Seed Peer replicas on a consistent hash ring, routes requests to a random replica with automatic failover on error, and supports downloads, file and OCI image preheating, and OCI image querying and deletion.

![Request SDK](images/request-sdk-arch.svg)

For more information, please refer to [Request SDK](https://d7y.io/docs/next/advanced-guides/request-sdk/).

### Client Storage and Page Cache Optimization

Peer introduces a prioritized per-file write queue that schedules foreground downloads ahead of prefetch traffic and flushes writes in 2 MiB-aligned batches to reduce kernel inode lock contention, with configurable writeback behavior via `storage.writebackMode`.
In containers with a cgroup memory limit, a background `PageCache` task reclaims page cache for cold pieces once memory usage exceeds 80% while retaining recently uploaded pieces.

![Peer write queue and cgroup page cache](images/client-write-queue-arch.svg)

### Download Models and Datasets from OpenCSG

Dragonfly Client now supports downloading model and dataset repositories directly from OpenCSG Hub over P2P using `dfget opencsg://`.

![OpenCSG command examples](images/opencsg-shell.png)

For more information, please refer to [OpenCSG](https://d7y.io/docs/next/operations/integrations/opencsg/).

### Security Enhancements

Peer now verifies upstream TLS certificates by default (`backend.insecureSkipVerify: false`, with custom CA support via `backend.caCert`) and supports building with AWS-LC FIPS from source (`--features dragonfly-client/fips`).
The HTTP proxy adds request rate limiting (`proxy.server.requestRateLimit`), Manager and Scheduler support environment variable overrides and custom root passwords, and Manager sets the `HttpOnly` attribute on JWT cookies.

### Helm Charts Upgrade

A new `dragonfly-stack` umbrella chart deploys Dragonfly and Nydus Snapshotter v3 together in a single release. The `nydus-snapshotter` v2.0 chart has been reworked into a host-installer DaemonSet that manages `nydus-snapshotter-v3.service` and syncs configuration and registry secrets.

In the `dragonfly` chart, official Valkey replaces Bitnami Redis, Manager adds PostgreSQL support (`postgres.enable`), and components support `extraInitContainers` and optional sysctl tuning. `dfinit` now restarts containerd only when necessary and supports containerd v2 and v3, while dfdaemon adds size-based log rotation.

For more information, please refer to [Dragonfly Helm Charts](https://github.com/dragonflyoss/helm-charts).

### Significant bug fixes

- Fixed an issue where Redis TLS settings were not applied to Manager's cache and job queue.
- Stabilized Scheduler and Seed Peer consistent hash rings and non-blocking discovery by keying rings on stable hostnames and running health checks concurrently.
- Prevented request rate limiting from throttling gRPC health checks in Scheduler and dfdaemon.
- Fixed `sync_pieces` stream leaks when clients disconnect or tasks finish.
- Fixed HTTPS dialing to Scheduler and Peer under TLS, and added the Authority Key Identifier extension to proxy-generated certificates.
- Fixed cgroup v2 path lookup in `/proc/<pid>/cgroup` instead of assuming it appears on the first line.

## Nydus v3.0.0

Nydus v3.0.0 is a Rust rewrite of the EROFS-native container image format (RAFS v7) and lazy-loading runtime. Containers start without pulling the full image and load file data on demand.

### Nydus

The Nydus runtime supports FUSE, kernel EROFS, and MicroVM `virtio-pmem` (UFFD) mount modes. It combines EROFS metadata indexing, chunk group decoding, and local blob caching to fetch data on demand from local storage or container registries.

![Nydus](images/nydus-runtime.svg)

### Nydus Snapshotter

Nydus Snapshotter integrates with containerd as a remote snapshotter. It manages per-image, cgroup-isolated Nydus instances and mounts container rootfs over OverlayFS.

![Nydus Snapshotter](images/nydus-snapshotter-runtime.svg)

### Nydus Image Format

Each Nydus image layer is packaged as a self-contained blob with a Data Region, EROFS Bootstrap, Blob Meta, and Footer, while the Bootstrap Layer holds the merged `image.boot` and per-layer metadata.

![Nydus Image Format](images/nydus-image-format-layout.svg)

### Performance

#### Global Deduplication and Build Performance

Image layers are split into content-defined chunk groups for cross-file and cross-layer deduplication and streaming builds. On benchmarks including the [SWE-rebench-V2-PRs](https://huggingface.co/datasets/nebius/SWE-rebench-V2-PRs) dataset (120k+ images), Nydus v3 cuts total image storage by 96% and reduces conversion time, compressed bootstrap size, and peak build memory compared to Nydus v2.

![Global deduplication and build performance](images/nydus-perf-build-dedup.svg)

#### Startup Performance

Hot chunk groups accessed at startup can be packed into a sequential ondemand layer and streamed at mount time. Nydus and Nydusify pull blobs directly through Dragonfly Request SDK to speed up cold starts, and Nydusify supports Nydus-to-OCI conversion.

![Nydus v3 end-to-end startup performance](images/nydus-perf-startup.svg)

#### Multi-Mount Mode Performance

Beyond FUSE, Nydus adds kernel EROFS (`nbd`, `ublk`, `fileio`, `fanotify`) and MicroVM `virtio-pmem` (`userfaultfd`) mount modes to lower idle memory usage and cold-start latency.

![Nydus v3 mount read path comparison](images/nydus-perf-modes.svg)

#### Block-Device Cache Performance

OCI layers can stream directly into native EROFS blobs with 2 MiB alignment on cache disks, which improves EBS deduplication, cuts read I/O, and shortens container readiness time.

![Block-device cache disk performance and EBS deduplication](images/nydus-perf-block-cache.svg)

### Significant bug fixes

- Published `.group.map` and `.blob.meta` atomically via `persist_noclobber`.
- Batched remote snapshot creation and commit into a single atomic bbolt transaction in Nydus Snapshotter.
- Hardened unsafe blocks, integer overflow checks, and lock-poisoning handling across Nydus v3 crates.

For more information, please refer to [Nydus Documentation](https://github.com/dragonflyoss/nydus/blob/main/docs/README.md) and [Performance](https://github.com/dragonflyoss/nydus/blob/main/docs/guides/performance.md).

## Links

- Dragonfly Website: <https://d7y.io/>
- Dragonfly Repository: <https://github.com/dragonflyoss/dragonfly>
- Nydus Repository: <https://github.com/dragonflyoss/nydus>
- Dragonfly Client Repository: <https://github.com/dragonflyoss/client>
- Dragonfly SDK Repository: <https://github.com/dragonflyoss/dragonfly-sdk>
- Dragonfly Injector Repository: <https://github.com/dragonflyoss/dragonfly-injector>
- Dragonfly Console Repository: <https://github.com/dragonflyoss/console>
- Dragonfly Charts Repository: <https://github.com/dragonflyoss/helm-charts>
- Dragonfly Monitor Repository: <https://github.com/dragonflyoss/monitoring>

## Dragonfly Github

![qrcode](images/qrcode.webp)
