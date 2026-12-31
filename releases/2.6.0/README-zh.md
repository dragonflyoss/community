# Dragonfly v2.6.0 与 Nydus v3.0.0 发布了

Dragonfly v2.6.0 与 Nydus v3.0.0 发布了！🎉🎉🎉 感谢为此版本做出贡献的 [Dragonfly](https://github.com/dragonflyoss/dragonfly/graphs/contributors) 和 [Nydus](https://github.com/dragonflyoss/nydus/graphs/contributors) 贡献者们，欢迎访问 [d7y.io](https://d7y.io) 网站。

![dragonfly](images/dragonfly-linear.png)

## Dragonfly v2.6.0

### 轻量部署

Dragonfly 现已支持轻量部署，只需部署 Scheduler、Peer 和 Seed Peer，不再依赖 Manager、MySQL/PostgreSQL 和 Redis。
各组件直接从本地 `dynconfig.yaml`（在 Kubernetes 中通过 ConfigMap 挂载）加载动态配置，并通过 `scheduler.addr` 或 `scheduler.addrs` 发现 Scheduler。Helm Charts 已默认启用该模式（`manager.enable: false`）。

![轻量部署](images/lightweight-deployment-arch.svg)

更多信息，请参阅 [Deployment Models](https://d7y.io/docs/next/operations/deployment/deployment-models/) 和 [Lightweight Deployment](https://d7y.io/docs/next/getting-started/quick-start/kubernetes/lightweight-deployment/)。

### 支持无镜像仓库情况下拉取镜像（边缘场景）

Dragonfly 支持在不依赖镜像仓库的情况下，直接从 P2P 集群拉取已缓存的 OCI 镜像，适用于无镜像仓库的边缘环境，或上游镜像仓库不可达的场景。

按 Digest 拉取默认生效。无法访问镜像仓库时，Peer 直接从本地存储或其他 Peer 获取任务元数据，并通过 P2P 下载 Manifest 和镜像层。
按 Tag 拉取需开启 Manifest Tag 缓存（`proxy.manifestTagCache.enable: true`）。Scheduler 会在集群内缓存并共享 Tag 与 Manifest 的映射关系（支持内存或 Redis 存储），Peer 查到对应 Digest 后再按 Digest 拉取。

![Pull Images Without Registry](images/pull-images-without-registry.svg)

更多信息，请参阅 [Pull Images Without Registry](https://d7y.io/docs/next/advanced-guides/pull-images-without-registry/)。

### 基于 Digest 复用 Blob 与按镜像引用删除

Peer 默认基于 OCI Blob 和 Manifest 的 Digest 计算任务 ID，不同镜像或仓库中的相同层可直接复用同一缓存，避免重复下载和存储。
同时，本地存储会记录每个任务关联的镜像引用与平台信息，`PreheatImage` 也默认预热多架构镜像的全部平台。执行 `DeleteImage` 或 `dfctl task rm oci://<image>` 删除镜像时，仅清理不再被其他镜像或平台引用的 Blob，自动保留共享层。

![基于 Digest 复用 Blob 与按镜像引用删除](images/digest-blob-reuse.svg)

更多信息，请参阅 [Preheat](https://d7y.io/docs/next/advanced-guides/preheat/) 和 [dfctl](https://d7y.io/docs/next/reference/commands/client/dfctl/)。

### dfctl 命令行工具

`dfctl` 用于管理客户端本地存储中的普通任务、持久化任务和持久化缓存任务，并支持不依赖 Manager 直接通过 Scheduler 预热文件（HTTP/HTTPS、S3/OSS/GCS、HDFS）和 OCI 镜像。
除支持按镜像引用删除本地任务（`dfctl task rm oci://...`）外，预热还提供两种模式：默认的 Scheduler gRPC 模式（支持 `--scope`、`--ip`、`--count`、`--percentage`），以及面向 Seed Peer 的 Request SDK 模式（`--request-sdk --replicas <N>`，通过一致性哈希直连目标副本）。

![dfctl 常用命令示例](images/dfctl-shell.png)

更多信息，请参阅 [dfctl](https://d7y.io/docs/next/reference/commands/client/dfctl/)。

### 调度策略

Dragonfly 客户端新增 `schedulingPolicy` 选项（`auto` 或 `always`），可通过 Proxy 规则、`X-Dragonfly-Scheduling-Policy` 请求头或 `dfget --scheduling-policy` 配置。
`auto` 模式下，不超过 `16 MiB` 的文件和 Range 请求直接回源，跳过 Scheduler 调度以降低开销。
`always` 模式下，OCI Manifest 等小文件也会注册到 Scheduler，供其他 Peer 通过 P2P 共享。

![调度策略](images/scheduling-policy-flow.svg)

### 多语言 Request SDK（Rust、Go 和 C++）

Request SDK 已迁移至独立的 [dragonfly-sdk](https://github.com/dragonflyoss/dragonfly-sdk) 仓库，提供 Rust、Go 和 C++ 三种语言实现，并已接入 Nydus v3。
SDK 运行在应用进程内，根据任务 ID 通过一致性哈希定位多个 Seed Peer 副本，随机选择其一发起请求并在异常时自动故障转移，支持下载、文件与 OCI 镜像预热，以及 OCI 镜像查询与删除。

![Request SDK](images/request-sdk-arch.svg)

更多信息，请参阅 [Request SDK](https://d7y.io/docs/next/advanced-guides/request-sdk/)。

### 客户端存储与 Page Cache 优化

Peer 为每个任务文件引入带优先级的写队列，前台下载优先于预取，并按 2 MiB 对齐串行落盘以减少内核 inode 锁竞争（回写模式可通过 `storage.writebackMode` 配置）。
在配置了 cgroup 内存限制的容器中，后台 `PageCache` 任务会在内存使用率超过 80% 时回收冷分片的 Page Cache，并保留近期对外上传过的热分片。

![Peer 写队列与 cgroup Page Cache](images/client-write-queue-arch.svg)

### 支持拉取 OpenCSG 模型和数据集

Dragonfly 客户端现已支持通过 `dfget opencsg://` 直接使用 P2P 加速拉取 OpenCSG Hub 的模型和数据集仓库。

![OpenCSG 拉取命令示例](images/opencsg-shell.png)

更多信息，请参阅 [OpenCSG](https://d7y.io/docs/next/operations/integrations/opencsg/)。

### 安全增强

Peer 默认开启源站 TLS 证书校验（`backend.insecureSkipVerify: false`，支持通过 `backend.caCert` 配置自定义 CA），并支持从源码编译时启用 AWS-LC FIPS 模式（`--features dragonfly-client/fips`）。
HTTP Proxy 新增请求限流（`proxy.server.requestRateLimit`），Manager 和 Scheduler 支持通过环境变量覆盖配置项及自定义 root 密码，Manager 为 JWT Cookie 启用了 `HttpOnly` 属性。

### Helm Charts 升级

新增 `dragonfly-stack` 聚合 Chart，支持单次安装同时部署 Dragonfly 与 Nydus Snapshotter v3。`nydus-snapshotter` v2.0 Chart 重构为宿主机安装模式（DaemonSet），用于管理 `nydus-snapshotter-v3.service` 并同步配置与镜像仓库 Secret。

`dragonfly` Chart 使用官方 Valkey 替代 Bitnami Redis，Manager 新增 PostgreSQL 支持（`postgres.enable`），各组件支持 `extraInitContainers` 和 sysctl 参数调优。`dfinit` 仅在必要时重启 containerd 并支持 containerd v2/v3，dfdaemon 新增按文件大小进行的日志轮转配置。

更多信息，请参阅 [Dragonfly Helm Charts](https://github.com/dragonflyoss/helm-charts)。

### 重要修复

- 修复 Redis TLS 配置在 Manager 缓存和任务队列中未生效的问题。
- 修复 Scheduler 和 Seed Peer 一致性哈希环不稳定及健康检查阻塞服务发现的问题，改用稳定的 Hostname 作为哈希 Key 并并发执行健康检查。
- 修复 Scheduler 和 dfdaemon 中 gRPC 健康检查被请求限流拦截的问题。
- 修复客户端断开连接或任务结束时 `sync_pieces` 流泄漏的问题。
- 修复开启 TLS 时向 Scheduler 和 Peer 建立 HTTPS 连接失败的问题，并为 Proxy 自签证书补全 Authority Key Identifier 扩展。
- 修复 `/proc/<pid>/cgroup` 中 cgroup v2 路径解析逻辑，不再默认其位于第一行。

## Nydus v3.0.0

Nydus v3.0.0 是基于 Rust 重写的原生 EROFS 容器镜像格式（RAFS v7）与按需加载运行时。容器无需拉取完整镜像即可快速启动，文件数据在读取时按需加载。

### Nydus

Nydus 运行时支持 FUSE、内核 EROFS 和面向 MicroVM 的 `virtio-pmem`（UFFD）等多种挂载模式，结合元数据索引、Chunk Group 解码和本地缓存，在文件访问时按需从本地存储或镜像仓库获取数据。

![Nydus](images/nydus-runtime.svg)

### Nydus Snapshotter

Nydus Snapshotter 作为 containerd 远程快照插件，为每个镜像独立管理按 cgroup 隔离的 Nydus 挂载实例，并结合 OverlayFS 为容器提供根文件系统。

![Nydus Snapshotter](images/nydus-snapshotter-runtime.svg)

### Nydus Image Format

Nydus 镜像将每一层封装为包含 Data Region、EROFS Bootstrap、Blob Meta 与 Footer 的自包含 Blob，并在 Bootstrap Layer 中汇总生成合并后的 `image.boot` 与各层元数据。

![Nydus Image Format](images/nydus-image-format-layout.svg)

### 性能数据

#### 全局去重与构建性能

镜像层按内容切分为 Chunk Group，支持跨文件与跨层全局去重及流式构建。基于 [SWE-rebench-V2-PRs](https://huggingface.co/datasets/nebius/SWE-rebench-V2-PRs)（12 万+ 镜像）等数据集的基准测试显示，总存储占用节省 96%，镜像转换耗时、Bootstrap 体积与构建峰值内存较 Nydus v2 大幅下降。

![全局去重与构建性能](images/nydus-perf-build-dedup.svg)

#### 启动性能

启动阶段访问的热点 Chunk Group 可按访问轨迹打包为顺序的 Ondemand 层，在挂载时流式拉取。Nydus 和 Nydusify 直接通过 Dragonfly Request SDK 拉取数据以加速容器冷启动，同时支持 Nydus 与 OCI 镜像格式互转。

![Nydus v3 端到端冷启动性能](images/nydus-perf-startup.svg)

#### 多挂载模式性能

除 FUSE 外，新增内核 EROFS（`nbd`、`ublk`、`fileio`、`fanotify`）与面向 MicroVM 的 `virtio-pmem`（`userfaultfd`）等多种挂载模式，有效降低常驻内存占用与冷启动延迟。

![Nydus v3 挂载读路径性能对比](images/nydus-perf-modes.svg)

#### 块存储缓存性能

支持将 OCI 镜像层直接流式转为原生 EROFS Blob 并按 2 MiB 对齐写入缓存盘，提升 EBS 块级去重率、减少读 I/O 并缩短容器就绪时间。

![块存储缓存盘性能与 EBS 去重](images/nydus-perf-block-cache.svg)

### 重要修复

- 通过 `persist_noclobber` 原子写入 `.group.map` 和 `.blob.meta`。
- Nydus Snapshotter 将远程快照的创建与提交合并为单次 bbolt 原子事务。
- 修复并完善 Nydus v3 各 crate 的 `unsafe` 边界、整数溢出检查与锁中毒处理。

更多信息，请参阅 [Nydus 文档](https://github.com/dragonflyoss/nydus/blob/main/docs/README.md) 和 [性能报告](https://github.com/dragonflyoss/nydus/blob/main/docs/guides/performance.md)。

## 链接

- Dragonfly 网站：<https://d7y.io/>
- Dragonfly 仓库：<https://github.com/dragonflyoss/dragonfly>
- Nydus 仓库：<https://github.com/dragonflyoss/nydus>
- Dragonfly 客户端仓库：<https://github.com/dragonflyoss/client>
- Dragonfly SDK 仓库：<https://github.com/dragonflyoss/dragonfly-sdk>
- Dragonfly Injector 仓库：<https://github.com/dragonflyoss/dragonfly-injector>
- Dragonfly 控制台仓库：<https://github.com/dragonflyoss/console>
- Dragonfly Charts 仓库：<https://github.com/dragonflyoss/helm-charts>
- Dragonfly 监控仓库：<https://github.com/dragonflyoss/monitoring>

## Dragonfly Github

![qrcode](images/qrcode.webp)
