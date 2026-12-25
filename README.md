# dc-opentelemetry-collector-with-openobserve

OpenTelemetry Collector + OpenObserve 快速部署方案。

## 快速启动

```bash
docker compose up -d
```

## 配置说明

### OpenObserve 登录凭证

支持通过 `.env` 文件自定义管理员账号，不配置则使用默认值：

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `ZO_ROOT_USER_EMAIL` | `root@example.com` | 管理员邮箱 |
| `ZO_ROOT_USER_PASSWORD` | `Complexpass#123` | 管理员密码 |

在项目根目录创建 `.env` 文件：

```
ZO_ROOT_USER_EMAIL=admin@your-domain.com
ZO_ROOT_USER_PASSWORD=your-secure-password
```

### Collector 认证 Token

`otel-collector-config.yaml` 中的 Authorization 也支持通过 `.env` 覆盖：

| 环境变量 | 默认值 |
| --- | --- |
| `OPENOBSERVE_AUTH_TOKEN` | `Basic cm9vdEBleGFtcGxlLmNvbTpDb21wbGV4cGFzcyMxMjM=` |

注意：修改 token 后，`.env` 中的 `OPENOBSERVE_AUTH_TOKEN` 应与 OpenObserve 实际的凭证保持一致，否则 Collector 无法向 OpenObserve 发送数据。

示例 `.env` 完整内容：

```
ZO_ROOT_USER_EMAIL=admin@your-domain.com
ZO_ROOT_USER_PASSWORD=your-secure-password
OPENOBSERVE_AUTH_TOKEN=Basic <your-base64-encoded-credentials>
```

## 容器内存与运行时长监控

Collector 使用 `docker_stats` receiver 通过 Docker Engine API 采集容器指标，无需修改容器内应用或 Azkaban 调度层。

> `docker_stats` receiver 由 contrib 发行版提供，因此 `docker-compose.yaml` 使用 `otel/opentelemetry-collector-contrib` 镜像，并只读挂载宿主机的 `/var/run/docker.sock`。

启用或更新 Collector 镜像后，执行：

```bash
docker compose pull otel-collector
docker compose up -d
```

### 已启用指标

| 指标 | 含义 |
| --- | --- |
| `container.memory.usage.total` | 当前内存使用量（字节，不含缓存） |
| `container.memory.usage.limit` | 容器内存上限 |
| `container.memory.percent` | 内存使用百分比（相对于 limit） |
| `container.cpu.usage.total` | 容器累计 CPU 使用时间 |
| `container.cpu.utilization` | 容器 CPU 使用率 |
| `container.uptime` | 容器自启动以来的存活时长（秒） |

采集间隔默认为 `10s`，可在 `otel-collector-config.yaml` 的 `receivers.docker_stats.collection_interval` 中调整。

> `docker_stats` receiver 默认还会采集 CPU 明细、blockio、network、memory_file、restarts 等指标。配置中的 `filter/container` processor 使用白名单，仅保留上表 6 个核心指标，其余指标会在导出前被过滤掉。

### 数据隔离

容器指标使用独立的 `metrics/docker` pipeline 导出到 OpenObserve，不与 OTLP 应用指标共用处理链路。OpenObserve 会按指标名自动创建对应的 `container_*` metrics stream，例如 `container_memory_usage_total`、`container_cpu_utilization`、`container_uptime`。

后续如果在同一 Collector 中增加 `hostmetrics`，也应使用独立 pipeline，避免容器指标与主机指标互相影响。

### 告警建议

- `container.memory.percent > 90`：容器接近内存上限，存在 OOM 风险。
- `container.uptime` 突然归零或大幅下降：容器发生了非预期重启。

### 权限与安全边界

- 挂载 `/var/run/docker.sock` 后，Collector 可以通过 Docker Engine API 读取（在可写挂载时甚至可以控制）宿主机上的容器，安全影响等效于宿主机 root 权限。
- 当前配置以只读方式挂载 socket（`:ro`），且 `docker_stats` receiver 仅调用查询类 API。
- 由于 Collector 镜像默认以非 root 用户运行，无法直接打开属于 `root:docker` 的 socket，因此 `docker-compose.yaml` 中通过 `user: "0:0"` 让 Collector 以 root 运行。生产环境建议改用 Docker socket proxy，或将 Collector 用户加入 socket 所属组（`group_add`）以降低风险。
- 只应在受信任的宿主机上启用该功能，并限制 Collector OTLP 端口的访问范围。
