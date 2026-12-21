# SD-WAN 系统构建与部署实施文档

> 适用对象：系统实施人员、网络管理员、运维工程师  
> 适用系统：`sdwan-controller`（控制面）+ `sdwan-agent`（数据面：lighthouse / relay / member）  
> 支持平台：Ubuntu Linux 22.04 / 24.04（x86_64 / ARM64）  
> 文档位置：工作区 `docs/` 目录，以下命令默认在工作区根目录执行

---

## 1. 系统架构与部署单元

### 1.1 两套工程

| 工程 | 仓库 | 部署位置 | 主要职责 |
|---|---|---|---|
| 控制面 `sdwan-controller` | `https://github.com/cctomato03/sdwan-controller` | 中心服务器（物理机/虚拟机/云主机） | Web 管理平台、设备库存/仓储、节点准入与审批、虚拟网络与子网、证书/PKI、访问策略、配置下发、会话与审计、多级控制器与高可用 |
| 数据面 `sdwan-agent` | `https://github.com/cctomato03/sdwan-agent` | 分支节点 / 终端盒子（Ubuntu） | ZTP 入网、心跳与配置同步、Nebula 多实例托管、lighthouse/relay/member 角色运行、设备本地 Web 管理平台（主机/网络/设备管理） |

两个工程通过 `internal/protocol` 协议层保持一致，可独立构建、独立发布。

### 1.2 默认端口

| 组件 | 端口/协议 | 用途 | 访问方向 |
|---|---|---|---|
| 控制面 Web/API | TCP 8080（install.sh 默认）或 8090（开发/测试） | 管理界面与 REST API | 管理员浏览器、节点 Agent 出方向访问 |
| 控制面管理通道 | TCP 8443 | 可选 mTLS，Agent 领取凭据后自动切换 HTTPS | 节点 Agent → 控制面 |
| 控制面指标 | `/metrics`（同 Web 端口） | Prometheus 指标 | 监控系统 |
| Agent 本地管理平台 | TCP 8181 | 设备本地 Web（强密码口令登录 + 现场注册页） | 现场人员/运维终端 → 节点 |
| Nebula 数据面 | UDP（以控制面下发的配置为准，通常为 UDP 4242 及按网络派生的端口） | 节点间加密隧道 | 节点之间；lighthouse/relay 需对外放通 |
| MySQL | TCP 3306（容器内部；宿主机默认 127.0.0.1:33307） | 控制面生产数据库 | 控制面容器 |
| Redis | TCP 6379（宿主机默认 127.0.0.1:36380） | 缓存/验证码等 | 控制面容器 |

### 1.3 推荐拓扑

```text
                     ┌─────────────────────────────────────┐
                     │  控制面服务器（Ubuntu + Docker）    │
                     │  sdwan-controller + MySQL + Redis   │
                     │  Web:8080 / API:8080 / mTLS:8443    │
                     └───────────────┬─────────────────────┘
                                     │ 管理网络（HTTP/HTTPS）
        ┌────────────────────────────┼────────────────────────────┐
        │                            │                            │
  ┌─────▼─────┐              ┌───────▼──────┐             ┌───────▼──────┐
  │ 分支节点1 │              │ 分支节点2     │             │ 分支节点N     │
  │ lighthouse│              │ relay        │             │ member       │
  │ Agent+Nebula             │ Agent+Nebula │             │ Agent+Nebula │
  └───────────┘              └──────────────┘             └──────────────┘
        │                            │                            │
        └───────────── Nebula 加密数据面（UDP）─────────────────────┘
```

单台控制面即可支撑常规项目；多级控制器、双活高可用和跨控制器同步见第 6 章。

---

## 2. 部署前准备

### 2.1 控制面服务器

- Ubuntu 22.04 / 24.04，root 或 sudo 权限；
- Docker Engine 与 Docker Compose v2：

```bash
sudo apt-get update
sudo apt-get install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
docker compose version
```

- 建议配置：≥2 核 CPU、≥4 GB 内存、≥20 GB 可用磁盘（日志/证书/数据库会持续增长）；
- 防火墙放通：Web/API 端口（默认 8080）、管理通道 8443（启用 mTLS 时）、监控端口按需；
- 如需节点经公网入网，准备节点可访问的域名或公网 IP，并填入 `--public-url`。

### 2.2 数据面节点（终端盒子）

- Ubuntu 22.04 / 24.04，x86_64 或 ARM64；
- 必须有 systemd（`node-install.sh` 使用 systemd 托管服务）；
- 内核支持 `/dev/net/tun`，安装账号具备 root 权限；
- 本地管理平台的 Netplan/排查工具由安装脚本自动安装：
  - `netplan.io`、`iproute2`、`iputils-ping`、`net-tools`、`tcpdump`、`traceroute`；
  - 如设备离线安装，请提前准备这些 deb 包或自制镜像；
- 设备时间建议开启 NTP（默认由 `systemd-timesyncd` 管理，可在本地平台「设备管理 → 本机设置」修改）。

### 2.3 网络放通清单

| 源 | 目的 | 端口 | 说明 |
|---|---|---|---|
| 管理员终端 | 控制面服务器 | TCP 8080 | 访问控制面 Web/API |
| 管理员/运维终端 | 节点设备 | TCP 8181 | 访问节点本地管理平台 |
| 节点设备 | 控制面服务器 | TCP 8080 | 入网、心跳、配置同步（未启用 mTLS） |
| 节点设备 | 控制面服务器 | TCP 8443 | 启用 mTLS 后的管理通道 |
| 节点设备之间 | 节点设备之间 | UDP（Nebula 下发端口） | 加密隧道；lighthouse/relay 需对外可达 |
| 控制面内部 | MySQL/Redis | 3306/6379 | Docker 内部网络，默认不对外暴露 |

---

## 3. 从源码构建

### 3.1 获取源码

将两个仓库放在同一父目录（例如 `sdwan/`）：

```bash
git clone https://github.com/cctomato03/sdwan-controller.git
git clone https://github.com/cctomato03/sdwan-agent.git
cd sdwan
```

构建工具要求：

- Go 1.26+；
- Node.js 20+ 与 corepack/pnpm（构建前端需要；仅复用已有 `web/dist` 时可跳过）；
- Docker（构建控制面镜像/部署时）。

### 3.2 构建数据面 Agent

```bash
cd sdwan-agent

# 前端（源码有改动时需要）
cd web && corepack pnpm install && corepack pnpm build && cd ..

# 本机架构二进制 → bin/
bash scripts/build.sh

# 一次性构建 amd64 + arm64 发布包 → dist/sdwan-linux-{amd64,arm64}.tar.gz
bash scripts/build.sh --all
```

脚本会自动将 `web/dist` 同步到 `internal/agent/webdist` 并嵌入 Agent 二进制，发布包内包含：

```text
sdwan-linux-amd64/
├── sdwan-agent          # 节点 Agent（含本地 Web）
├── nebula               # Nebula 数据面二进制
├── node-install.sh      # 节点安装脚本
├── configs/agent.yaml   # 节点配置模板
├── VERSION.txt
└── SHA256SUMS.txt
```

### 3.3 构建控制面

```bash
cd sdwan-controller

# 本机架构 → bin/
bash scripts/build.sh

# 构建双架构发布包（若也要把 Agent 安装材料打进发布包，先完成 3.2 并设置 AGENT_REPO）
AGENT_REPO=../sdwan-agent bash scripts/build.sh --all
```

产物：

- `bin/`：`sdwan-controller`、`nebula`；
- `dist/sdwan-linux-{amd64,arm64}.tar.gz`：控制面发布包（含配置、部署文件、脚本等）；
- 前端已通过 `internal/webui/dist` 嵌入 `sdwan-controller` 二进制，生产部署不需要单独部署 Nginx 静态页面。

### 3.4 构建控制面 Docker 镜像

```bash
cd sdwan-controller
docker build -f deploy/Dockerfile -t sdwan-controller:latest .
```

#### 通过 GitHub Actions 自动构建并推送镜像

`sdwan-controller` 仓库的 `.github/workflows/release.yml` 只构建并发布 Docker 镜像（应用产物即镜像）：

| 触发方式 | 动作 |
|---|---|
| push 到 `master`/`main` | 构建多架构镜像并推送 `latest` |
| push `v*` tag | 构建多架构镜像，推送 `latest` 与以 tag 命名的镜像（如 `v1.0.0`）；同时用 `docker save` 导出 `amd64`/`arm64` 两个 tar，连同 `SHA256SUMS.txt` 上传到该 tag 对应的 GitHub Release 供下载 |

配置步骤：

1. 修改工作流顶部 `env.IMAGE_NAME` 为实际镜像地址（留空则跳过镜像构建与推送），例如：
   ```yaml
   IMAGE_NAME: 'registry.example.com/sdwan/sdwan-controller'
   ```
2. 在仓库 Settings → Secrets and variables → Actions 添加：
   - `REGISTRY_USERNAME`：镜像仓库用户名；
   - `REGISTRY_PASSWORD`：镜像仓库密码或访问令牌；
3. 仓库地址由 `IMAGE_NAME` 第一段自动识别（含 `.`、`:` 或 `localhost` 视为仓库地址，否则按 Docker Hub 处理）；推送到 GitHub Container Registry 无需额外配置（工作流已声明 `packages: write`）。

离线加载 Release 中的镜像：

```bash
docker load -i sdwan-controller-v1.0.0-linux-amd64.tar
docker images | grep sdwan-controller
```

如处于内网/镜像受限环境，可覆盖镜像基址和源：

```bash
docker build -f deploy/Dockerfile \
  --build-arg NODE_IMAGE=<镜像仓库>/node:22-alpine \
  --build-arg GO_IMAGE=<镜像仓库>/golang:1.26-alpine \
  --build-arg RUNTIME_IMAGE=<镜像仓库>/alpine:3.20 \
  --build-arg NPM_REGISTRY=<内网 npm 源> \
  --build-arg GOPROXY=<内网 Go 代理> \
  -t sdwan-controller:latest .
```

---

## 4. 部署控制面

### 4.1 推荐方式：一键安装脚本

在控制面源码目录（或发布包根目录）执行：

```bash
cd sdwan-controller
sudo bash scripts/install.sh
```

交互过程会依次确认：对外访问地址、管理员初始密码、是否启用管理通道 mTLS 等。脚本自动完成：

1. 生成 `deploy/.env`（权限 0600，包含管理员密码、JWT/PKI/数据库密钥）；
2. 构建或加载 `sdwan-controller` 镜像；
3. 启动 `app + mysql + redis` 三个容器；
4. 等待 `/healthz` 就绪；
5. 尝试导出节点安装包至 `/opt/sdwan/agent-install`（镜像内包含时导出；否则可从 `sdwan-agent` 发布包获取，或通过 `AGENT_REPO` 指定源码路径）；
6. 打印访问地址、管理员账号、初始密码和常用运维命令。

常用选项：

| 选项 | 说明 |
|---|---|
| `--yes` / `-y` | 全部采用默认值/环境变量，不交互（适合自动化） |
| `--port 8080` | 控制面 Web/API 端口 |
| `--public-url http://IP:8080` | 节点入网使用的控制面地址（节点必须能访问） |
| `--admin-password '密码'` | 管理员初始密码（至少 8 位，不含空格、`#`、`$`） |
| `--mtls` | 启用管理通道 mTLS（需放通 8443） |
| `--sm4` | 落库私钥使用 SM4-GCM（国密） |
| `--privacy` | 开启审计/采集详情地址脱敏 |
| `--ha` | 多实例共享 MySQL 时启用 HA 租约 |
| `--image sdwan-controller:x` | 指定镜像 |
| `--no-build` | 不重新构建，使用已有镜像（发布包部署必需） |
| `--dry-run` | 只生成 `deploy/.env` 并打印启动命令，不启动 |
| `--compose-name NAME` | 多套实例共存时区分容器/卷前缀 |
| `--reset-secrets` | 重新生成 JWT/PKI/数据库密钥（会破坏既有加密数据，慎用） |

示例：

```bash
sudo bash scripts/install.sh --yes \
  --port 8080 \
  --public-url http://203.0.113.10:8080 \
  --mtls
```

安装完成后常用命令：

```bash
cd sdwan-controller
docker compose --env-file deploy/.env -f deploy/docker-compose.yml ps
docker compose --env-file deploy/.env -f deploy/docker-compose.yml logs -f app
docker compose --env-file deploy/.env -f deploy/docker-compose.yml down
```

### 4.2 手动 Docker Compose 部署

适合需要自定义数据库/缓存或已有镜像的场景：

```bash
cd sdwan-controller/deploy
cp .env.example .env
chmod 600 .env
# 编辑 .env：至少修改 ADMIN_PASSWORD、JWT_SECRET、PKI_SECRET、MYSQL_ROOT_PASSWORD、SDWAN_PUBLIC_URL
cd ..
docker compose --env-file deploy/.env -f deploy/docker-compose.yml up -d --build
```

验证：

```bash
curl -fsS http://127.0.0.1:8080/healthz
```

> 说明：`deploy/.env` 中的 `SDWAN_PUBLIC_URL` 必须填写节点实际能访问的地址（不要留 `127.0.0.1`，除非节点在控制面本机）。`INVENTORY_REQUIRED=true` 时，节点入网前必须已在「设备库存」登记并出库。

#### 使用 MySQL 5.7 部署

`deploy/docker-compose.mysql57.yml` 是 MySQL 5.7 变体（端口 8081/3308/6381）：

```bash
docker compose -f deploy/docker-compose.mysql57.yml up -d --build
curl -fsS http://127.0.0.1:8081/healthz
```

> **重要**：`configs/config.yaml` 的 `mysql.driver` 默认是 `sqlite`。Compose 必须同时设置
> `APP__MYSQL__DRIVER: mysql` 与 `APP__MYSQL__DSN`，否则容器仍会使用 SQLite（数据落在容器内，
> MySQL 5.7 完全不会被使用）。当前 `docker-compose.mysql57.yml` 已包含该环境变量；
> 若你自定义 compose，请务必保留 `APP__MYSQL__DRIVER`。

确认实际使用的是 MySQL（而非 SQLite）：

```bash
# 应用日志不应出现 sqlite 路径；数据库连接指向 mysql57:3306
docker exec web-basic-app57 sh -c 'env | grep -E "MYSQL__(DRIVER|DSN)"'
docker exec web-basic-app57 ls /app/data 2>/dev/null || echo "无 /app/data：未使用 SQLite"
# 在 MySQL 中确认已有业务表与数据
docker exec web-basic-mysql57 sh -c 'mysql -uroot -proot123 -e "show tables from web_basic" | head' 
```

### 4.3 离线部署

1. 在联网构建机生成镜像并导出：

```bash
cd sdwan-controller
bash scripts/build.sh --all          # 发布包 dist/sdwan-linux-*.tar.gz
docker build -f deploy/Dockerfile -t sdwan-controller:latest .
docker save sdwan-controller:latest mysql:8.0 redis:7-alpine -o sdwan-offline-images.tar
```

2. 复制发布包和 `sdwan-offline-images.tar` 到内网控制面服务器，导入镜像：

```bash
docker load -i sdwan-offline-images.tar
```

3. 在发布包目录执行安装（无源码时必须使用 `--no-build`）：

```bash
cd sdwan-controller
sudo bash scripts/install.sh --no-build --image sdwan-controller:latest \
  --public-url http://<内网控制面地址>:8080
```

### 4.4 部署后检查

1. 浏览器访问 `http://<控制面地址>:8080`，使用 `admin` 和安装时设置的初始密码登录；
2. 首次登录后立即修改管理员密码；
3. 检查「工作台」「SDWAN → 节点管理」「SDWAN → 虚拟网络」「SDWAN → 设备库存」等页面能正常打开；
4. 检查健康接口与指标：

```bash
curl -fsS http://127.0.0.1:8080/healthz
curl -fsS http://127.0.0.1:8080/metrics | head
```

5. 在界面中提前创建后续所需资源：
   - 虚拟网络与子网；
   - 设备型号、仓库；
   - 若使用强制库存校验：先将设备入库并出库；
   - 在「节点管理 → 入网令牌」创建一次性入网令牌。

### 4.5 数据备份与升级

需要备份的内容：

| 路径/卷 | 内容 |
|---|---|
| `deploy/.env` | 管理员密码、JWT_SECRET、PKI_SECRET、数据库密码等（丢失将导致加密数据不可用） |
| Docker 卷 `${COMPOSE_PROJECT_NAME}_mysql-data` | MySQL 业务数据库 |
| Docker 卷 `${COMPOSE_PROJECT_NAME}_app-data` | 控制面 `APP__SDWAN__DATA_DIR`（PKI/证书/节点配置数据） |
| Docker 卷 `${COMPOSE_PROJECT_NAME}_app-storage` | 上传文件等本地存储 |
| 宿主机 `/opt/sdwan/agent-install` | 节点安装包（可重新生成） |

备份示例：

```bash
docker run --rm -v ${COMPOSE_PROJECT_NAME:-sdwan}_mysql-data:/data -v "$PWD":/backup alpine \
  tar czf /backup/mysql-data-$(date +%F).tar.gz -C /data .
docker run --rm -v ${COMPOSE_PROJECT_NAME:-sdwan}_app-data:/data -v "$PWD":/backup alpine \
  tar czf /backup/app-data-$(date +%F).tar.gz -C /data .
cp deploy/.env .env.backup-$(date +%F)
```

升级步骤（保留 `.env` 与数据卷）：

```bash
# 1) 备份 .env 与数据卷
# 2) 更新控制面源码或导入新版本镜像
cd sdwan-controller
docker compose --env-file deploy/.env -f deploy/docker-compose.yml up -d --build
curl -fsS http://127.0.0.1:8080/healthz
```

升级后如出现异常，可停止服务、恢复备份卷与 `.env`，再启动旧镜像。`--reset-secrets` 仅用于确认需要重建密钥的场景。

---

## 5. 部署数据面节点（Agent）

### 5.1 准备节点安装包

获取方式任选其一：

1. 使用 3.2 构建的 `sdwan-agent/dist/sdwan-linux-<arch>.tar.gz`；
2. 从 `sdwan-agent` Releases 下载；
3. 使用控制面安装后导出的 `/opt/sdwan/agent-install` 目录（包含 `sdwan-agent`、`nebula`、`node-install.sh`、`configs/agent.yaml`）。

复制到节点并解压：

```bash
scp sdwan-linux-amd64.tar.gz user@<node-ip>:/tmp/
ssh user@<node-ip>
tar xzf /tmp/sdwan-linux-amd64.tar.gz -C /tmp/
cd /tmp/sdwan-linux-amd64
```

### 5.2 预安装节点 Agent（出厂/仓库阶段）

> 设备侧一次性的脚本操作只有「预安装」；后续的控制器地址、入网令牌、审批全部在浏览器完成。

在节点上以 root 执行（安装包已解压目录内）：

```bash
sudo bash node-install.sh
```

> **所有文件集中在同一个程序目录下**（默认 `/opt/sdwan`），不再区分安装目录/配置目录/数据目录，
> 方便整目录打包、迁移与卸载。可用 `--dir` 指定自定义程序目录：

```bash
sudo bash node-install.sh \
  --dir /data/sdwan-agent \
  --port 8181 \
  --pin 'Your#StrongPass2026'
```

安装后的目录结构（全部位于 `--dir` 指定的程序目录下）：

```text
<程序目录>/                 # 默认 /opt/sdwan
├── sdwan-agent             # 节点 Agent 二进制
├── nebula                  # Nebula 数据面二进制
├── agent.yaml              # 节点配置
├── web-pin                 # 本地管理口令（0600）
├── device-id               # 设备唯一标识（实时值的缓存）
├── setup.json              # 现场注册连接配置（注册后生成）
├── data/                   # Nebula 实例与运行数据（各虚拟网络的 tun/证书等）
├── state/                  # 运行状态、管理证书、本地管理数据
└── machine-serial          # 虚拟化环境的平台序列号（在 state/ 下）
```

参数说明：

| 参数 | 说明 |
|---|---|
| `--dir DIR`（别名 `--app-dir`） | 程序目录（默认 `/opt/sdwan`）：程序/配置/数据/状态全部放入此目录 |
| `--port N` | 本地管理平台端口（默认 `8181`） |
| `--pin 口令` | 初始管理口令；**必须满足强密码**（≥8 位，含大写/小写/数字/特殊字符中至少三类）。不传则自动生成 16 位强口令并打印一次 |
| `--device-id ID` | 人工指定设备唯一标识（写入 `device-id.locked`，之后不再因硬件变化而改变）；不传则按硬件派生 |
| `--service-name NAME` | systemd 服务名（默认 `sdwan-agent`） |
| `--controller URL` / `--token 令牌` | **可选**：预置控制器地址与令牌（仍建议在网页上完成注册） |
| `--sn SN` / `--ip IP` | 可选：指定序列号 / 节点对外地址 |
| `--show-pin` | 查看当前管理口令（root） |
| `--status` | 查看服务状态、注册状态、入网状态 |
| `--uninstall` / `--purge` | 卸载程序；`--purge` 同时删除整个程序目录（含配置/数据/状态） |

> 兼容说明：旧参数 `--install-dir`/`--conf-dir`/`--data-dir` 仍被接受，但会统一归并到 `--dir` 指定的单一
> 程序目录（若与 `--dir` 不一致会提示忽略）。`--show-pin`/`--status`/`--uninstall` 未指定 `--dir` 时会自动
> 从 systemd 单元读取已安装的程序目录，无需重复传参。

安装脚本会：

1. 检查系统为 Ubuntu 22.04/24.04、架构为 x86_64/ARM64，并检查 `/dev/net/tun`；
2. 自动安装本地管理依赖（`netplan.io`、`iproute2`、`iputils-ping`、`net-tools`、`tcpdump`、`traceroute`）；
3. 安装程序到程序目录（`sdwan-agent`、`nebula`）；
4. 生成/沿用不可变设备标识 `<程序目录>/device-id`（0444 只读，见 5.2.1）与强密码管理口令 `<程序目录>/web-pin`（0600）；
5. 写入 `<程序目录>/agent.yaml`（0600，控制器地址默认为空，等待现场注册填写）；
6. 注册并启用 systemd 服务；
7. 打印本地管理平台地址、管理口令与设备标识。

> 服务单元已授予本地管理所需的 `CAP_NET_ADMIN`、`CAP_NET_RAW`、`CAP_NET_BIND_SERVICE`、`CAP_SYS_TIME`、`CAP_SYS_ADMIN`，
> 并通过 `ReadWritePaths` 允许写入 `/etc/netplan`、程序目录、`/etc/resolv.conf`、`/etc/hostname`、
> `/etc/timezone`、`/etc/localtime`、`/etc/systemd/timesyncd.conf`。若手工改写 systemd 服务，请保留这些权限与路径。

#### 5.2.1 设备唯一标识（device-id）的生成规则

设备标识用于库存对账与控制面通信身份，要求「同一台设备重装/刷机后不变，仅核心硬件变化才变；
用同一系统镜像刷到不同设备时各不相同」。因此**标识不是从文件里读一个固定值**，而是每次启动
按「平台身份」实时解析（`GET /api/v1/public/device-id` 与注册页都走同一逻辑）：

| 环境 | 标识来源 | 说明 |
|---|---|---|
| 物理设备 | 固件标识（`/sys/class/dmi/id/product_uuid` → 主板/整机/机箱序列号）+ 系统盘序列号（`/sys/block/*/device/serial` 或 `/dev/disk/by-id`） | 与操作系统镜像无关，重装系统不变；更换主板才会变 |
| 容器 / 无独立 SMBIOS 的虚拟机 | 平台序列号 `<程序目录>/state/machine-serial`（首次启动生成 128bit 随机串，随程序目录保留） | 容器只能读到宿主机 DMI，若直接用会导致同宿主多实例同号，故改用平台序列号 |
| 仓储预分配 | `<配置目录>/device-id.locked` 文件内容 | 安装脚本 `--device-id` 写入；指定后优先于硬件派生 |

实现要点：

- `ResolveDeviceID()` 每次调用都重新解析，不缓存、不依赖镜像内的 `device-id` 文件；
- 容器/虚拟机通过 `/.dockerenv`、`/run/.containerenv`、`/proc/1/cgroup`、`KUBERNETES_SERVICE_HOST`、`container` 识别；
- `device-id` 文件仅作为展示缓存（内容等于实时解析结果），删除或被镜像带旧值都不影响正确性；
- `GET /api/v1/public/device-id` 返回的 `hardware` 摘要用于排障（脱敏，仅展示首尾各 2 位）。

验证方式：

```bash
# 容器/物理机均可用（无需登录）
curl -s http://127.0.0.1:8181/api/v1/public/device-id
# 输出示例
# {"deviceId":"3c029df8-...","deviceIdSource":"platform","hardware":["machine:vi****de"],"hostname":"node1"}
```

> 注：`deviceIdSource` 为 `hardware`（物理机固件派生）、`platform`（虚拟化平台序列号）、
> `locked`（人工指定）。同一设备重启、Agent 升级、容器重建后标识保持不变，已由
> `TestVirtualSerialPersistsAcrossRestart`、`TestDeviceIDSameImageDifferentMachines` 等单元测试覆盖。

### 5.3 在控制面审批节点

1. 登录控制面 Web，进入「SDWAN → 节点管理」；
2. 找到状态为“待审批”的节点，核对设备唯一标识与序列号；
3. 点击审批，配置：
   - 角色：`member`（成员）/ `relay`（中继）/ `lighthouse`（灯塔）；
   - 加入的虚拟网络（可多选）；
   - 证书有效期；
4. 审批通过后等待 Agent 拉取配置、创建 tun 并上线；在「配置下发」可查看是否已回执，在「证书管理」可查看签发证书。

若控制面启用了强制库存校验（`INVENTORY_REQUIRED=true`）且设备未登记/未出库，入网申请会被拒绝；请先在「设备库存」完成登记与出库。

### 5.4 仓库与现场流程（新设备上电到入网）

```text
① 出厂/仓库：脚本预安装（node-install.sh）→ 记录 device-id 与管理口令
② 控制面：设备型号/仓库 → 设备库存入库（填 device-id）
③ 出库：设备库存执行出库 → 节点管理创建一次性入网令牌
④ 现场：浏览器打开 http://<设备IP>:8181 → 注册页填写控制器地址 + 令牌 → 提交注册
⑤ 控制面：节点管理审批（角色 + 虚拟网络）→ 节点在线，库存自动回填 deployed
```

1. **仓库预装**：见 5.2。安装完成后读取并记录：

```bash
sudo cat /opt/sdwan/device-id      # 登记到控制面「设备库存」的设备唯一标识
sudo bash node-install.sh --show-pin   # 管理口令（也可在安装输出中获取）
```

2. **库存登记**：控制面「SDWAN → 设备型号」创建型号 →「仓库管理」创建仓库 →「设备库存」入库，
   填写设备唯一标识、SN、型号、仓库、批次、项目/客户；
3. **出库与令牌**：在「设备库存」执行出库；在「节点管理 → 入网令牌」创建一次性令牌；
4. **现场注册（全部在浏览器完成）**：
   - 设备上电后，用浏览器访问 `http://<设备IP>:8181`；
   - 未注册设备会**直接进入「设备注册」页**，页面显示该设备的 device-id（可一键复制）；
   - 填写控制器地址（如 `http://10.0.0.10:8080`）与一次性入网令牌，点击「提交注册」；
   - 注册成功后页面进入登录页，用管理口令登录；
   - 在「设备概况」可查看入网进度（等待审批 / 运行中）。

   > 未注册状态下，本地平台除注册页与站点配置接口外，**所有页面与接口都不可用**（后端返回 403），
   > 即使知道地址也无法跳过注册。回滚后同样回到该限制。

5. **控制面审批**：见 5.3；
6. **自动回填**：节点入网成功后，控制面库存台账自动把设备状态更新为 `deployed` 并回填关联节点。

#### 5.4.1 一键回滚到未注册（重新部署/换项目）

已注册设备可在本地平台「关于 → 回滚到未注册状态」一键回滚：

- 需要输入当前管理口令 + 输入 `ROLLBACK` 确认；
- 回滚会清除：注册状态、`setup.json`（控制器地址/令牌）、Agent 长期令牌、节点 ID、
  各虚拟网络证书与隧道实例，并停止数据面；
- 回滚**不会改变** device-id 与当前管理口令；
- 回滚后设备回到「未注册」状态，只能访问注册页；重新填写控制器/令牌并再次审批即可恢复。

控制面侧无需删除节点：同 SN 重新入网时，控制面会自动把原记录重置为「待审批」、吊销旧证书与旧
Agent 令牌、释放旧虚拟 IP，审批通过后恢复在线。若原节点已被管理员吊销（软删除），重新入网同样会
恢复为同一节点记录（保留原 device-id）。

### 5.5 节点配置说明（`<程序目录>/agent.yaml`，默认 `/opt/sdwan/agent.yaml`）

关键字段：

```yaml
sdwan:
  public_url: ""                       # 兼容旧配置；Agent 优先取 agent.controller_url
  data_dir: /opt/sdwan/data
  nebula_bin: /opt/sdwan/nebula
  agent:
    controller_url: http://<控制面>:8080
    enroll_token: "<一次性入网令牌>"
    data_dir: /opt/sdwan/data
    nebula_bin: /opt/sdwan/nebula
    interface: ""                      # 主用物理网卡；空=自动探测默认路由网卡
    backup_interface: ""               # 备用链路（4G/5G/WiFi）；主备探测用
    netwatch_interval: 10s
    manage_nebula: true
    heartbeat_interval: 5s
    state_dir: /opt/sdwan/state
    device_id_file: /opt/sdwan/device-id
    setup_path: /opt/sdwan/setup.json
    web_listen: 0.0.0.0:8181
    web_pin_file: /opt/sdwan/web-pin
```

说明：

- 本地 Web 保存的连接配置优先于文件中的控制器地址/令牌（写出到 `setup_path`）；
- `interface` / `backup_interface` 用于双链路主备探测与切换，单链路可留空/只填主链路；
- 证书、长期令牌、设备状态位于 `state_dir`，请勿删除；删除会导致重新入网；
- 节点角色由控制面分配，Agent 只是按控制面下发的配置运行对应 Nebula 实例。

### 5.6 节点本地管理平台

部署完成后每个节点内置本地管理平台：

- 地址：`http://<设备IP>:8181/`
- 登录：强密码管理口令（≥8 位、至少三类字符），首次安装自动生成或由 `--pin` 指定，存于 `<程序目录>/web-pin`；连续错误 5 次锁定 1 分钟；可在「关于」页修改；
- 功能：
  - **主机管理**：系统概览、硬件状态、系统监控、日志审计；
  - **网络管理**：接口配置（`/etc/netplan`）、静态路由、桥接口配置；
  - **设备管理**：本机设置（时间/时区/NTP/主机名/DNS）、运行告警、排查工具（ping/traceroute/tcpdump/netstat）、网络状态（ifconfig）。

使用提示：

- 修改 Netplan 接口、静态路由或网桥会先备份原配置到 `<程序目录>/state/local/netplan-backup/`，再写入 `/etc/netplan/99-sdwan-local.yaml` 并调用 `netplan apply`；
- 在没有 systemd/networkd 的容器或精简环境中，`netplan apply` 不可用时会自动回退为按配置调用 `ip` 命令直接应用；
- 修改系统时间、主机名需要 root 权限；在无相应权限/能力的环境中会返回明确错误并避免出现配置不一致；
- 排查工具只允许白名单命令与参数，禁止 `tcpdump -w/-r/-F/-z` 等写文件/读过滤文件参数。

### 5.7 日常运维：状态、日志、升级与卸载

```bash
# 查看节点状态（systemd 状态 + 节点 ID/SN/已应用配置版本）
sudo bash node-install.sh --status

# 或直接查看 systemd/journald
systemctl status sdwan-agent --no-pager
journalctl -u sdwan-agent -n 100 --no-pager

# 查看设备标识（实时值以接口为准）与本地管理口令（仅 root）
sudo cat /opt/sdwan/device-id                 # 展示缓存，实际值由硬件/平台身份解析
curl -s http://127.0.0.1:8181/api/v1/public/device-id   # 权威值（无需登录）
sudo cat /opt/sdwan/web-pin                   # 管理口令
```

升级节点程序（保留设备标识、PIN、配置和数据）：

```bash
# 解压新版本包后，在节点执行（不传 --token 时保留已有 agent.yaml）
sudo bash node-install.sh --controller http://<原控制面地址>:8080
```

卸载：

```bash
sudo bash node-install.sh --uninstall   # 保留程序目录中的配置/数据
sudo bash node-install.sh --uninstall --purge   # 同时删除数据目录
```

> 卸载前确认该节点已从控制面移除或不再使用；`--purge` 会删除节点状态，重新安装会被视为新设备。

### 5.8 节点防火墙建议

- 允许管理员网段访问节点 TCP 8181；
- 允许节点主动访问控制面 TCP 8080（以及启用 mTLS 时的 8443）；
- lighthouse/relay 角色需要放通 Nebula UDP 端口（以控制面下发的 Nebula 配置为准，常见为 UDP 4242；多虚拟网络可能使用派生端口）；
- 节点与节点之间需允许 Nebula UDP 流量通过防火墙/NAT；
- 允许节点访问 NTP（UDP 123）或在内网配置 NTP 服务器。

---

## 6. 多级控制器与高可用部署

### 6.1 单实例（默认）

默认部署即是单控制器 + MySQL + Redis，适用于大多数分支组网。`deploy/docker-compose.yml` 默认 `HA_ENABLED=false`。

### 6.2 双活高可用（HA）

适用于多实例共享同一 MySQL 数据库，通过数据库领导租约选主，避免多主控同时服务：

1. 准备共享 MySQL（或主从高可用 MySQL），确保多个控制面实例网络可达；
2. 各控制面实例使用相同的 `JWT_SECRET`、`PKI_SECRET`、数据库连接信息（同一业务库）；
3. `.env` 中设置：

```dotenv
HA_ENABLED=true
HA_TTL=15s
```

4. 第二个实例只启动 `app` 服务，使用外部共享 MySQL/Redis（或通过 compose override 禁用自带 mysql/redis），并避免与主实例的容器名、数据卷、`APP_PORT`/`MTLS_PORT` 冲突；
5. 确保两个实例的 `JWT_SECRET`、`PKI_SECRET`、MySQL 连接串一致，且应用使用同一业务库；
6. 登录控制台「多级与高可用 → 领导租约」查看当前主控与租约状态；
7. 验证：停止主实例后，备实例应在租约 TTL 后接管（可参考测试套件 `rt-35-ha.sh`）。

> 注意：直接对同一份 `docker-compose.yml` 执行 `--scale app=2` 会同时创建重复的 mysql/redis/端口映射，不是推荐的 HA 方式。

### 6.3 多级控制器与跨控制器同步

适用于总部/区域/二级分控多级管理：

1. 在控制台「SDWAN → 多级与高可用 → 区域」创建一级/二级区域；
2. 在「控制器对等体」新增对等控制器地址、角色（上级/下级）与同步令牌；
3. 通过同步接口/页面触发策略、网络、拓扑快照同步；
4. 在二级控制台确认区域数据、策略与网络快照可查询。

多级部署前请先保证各级控制器时间同步、证书与密钥配置正确。

---

## 7. 安全加固检查清单

- [ ] 首次登录控制面后修改 `admin` 密码，并启用强密码策略；
- [ ] `deploy/.env` 权限保持 600，妥善备份 JWT/PKI/数据库密钥；
- [ ] 生产环境建议启用 `--mtls`，并在防火墙放通 8443；同时关闭不必要的公网暴露；
- [ ] 控制面 MySQL/Redis 端口只绑定 `127.0.0.1` 或不对外暴露；
- [ ] 开启 `INVENTORY_REQUIRED=true`，要求设备登记出库后才能入网；
- [ ] 根据合规要求选择 `--sm4`（国密）与 `--privacy`（审计地址脱敏）；
- [ ] 节点程序目录（默认 `/opt/sdwan`）内 `device-id` 权限 0444、`web-pin` 与 `agent.yaml` 权限 0600；管理口令满足强密码策略；
- [ ] 节点本地管理平台 8181 仅对运维管理网段开放，不直接暴露公网；
- [ ] 定期备份 `.env`、MySQL 数据卷、`app-data` 数据卷；
- [ ] 为控制面和节点配置 NTP/时间同步，保证证书、JWT 与审计时间正确；
- [ ] 定期检查「系统监控」的审计/告警保留与磁盘占用。

---

## 8. 部署验收与简单功能核对

### 8.1 控制面

```bash
# 1) 健康检查
curl -fsS http://<控制面地址>:8080/healthz

# 2) 容器与服务状态
cd sdwan-controller
docker compose --env-file deploy/.env -f deploy/docker-compose.yml ps
```

浏览器检查：

1. 登录控制面，工作台可正常打开；
2. 创建/查看虚拟网络与子网；
3. 查看设备型号、仓库、设备库存（如已配置）；
4. 查看「多级与高可用」页面可正常打开。

### 8.2 节点

```bash
# 节点上
sudo bash node-install.sh --status
systemctl is-active sdwan-agent
curl -s http://127.0.0.1:8181/ -o /dev/null -w 'local web: %{http_code}\n'
```

控制面检查：

1. 「节点管理」中节点状态变为在线，角色/设备唯一标识/VIP 正确；
2. 「配置下发」中存在节点配置回执；
3. 「证书管理」中可见该节点证书；
4. 在节点本地平台打开 `http://<节点IP>:8181`，用管理口令登录，可看到设备概况、主机管理、网络管理、设备管理页面；
   （若设备处于未注册状态，应直接进入「设备注册」页并显示 device-id）
5. 节点间连通性验证（按已授权虚拟网络）：

```bash
# 示例：在节点上 ping 同虚拟网络其他节点 VIP
ping -c 2 <其他节点VIP>
```

> 若使用本仓库工作区测试床，完整组网测试步骤见 `docs/SD-WAN全功能联调测试手册.md` 与 `test-env/setup.py`。

---

## 9. 常见问题排查

| 现象 | 可能原因 | 处理方式 |
|---|---|---|
| 控制面页面打不开 | 端口未监听/容器未启动/防火墙 | `docker compose ps`、`docker compose logs app`、检查 APP_PORT 与防火墙 |
| `install.sh` 卡在等待健康检查 | MySQL 未就绪、端口占用、密码含非法字符 | 查看 `docker compose logs mysql app`；确认 `.env` 密码不含空格/#/$ |
| 节点一直显示“待审批” | 尚未在控制面审批 | 登录控制面「节点管理」审批节点，确认角色与网络授权 |
| 节点入网被拒绝（强制库存） | 设备未登记或未出库 | 在「设备库存」登记设备唯一标识并执行出库，再创建/使用入网令牌 |
| 节点离线/没有 tun | 令牌过期/已使用、控制面不可达、防火墙、Nebula 端口未放通 | 查看 `journalctl -u sdwan-agent`；确认网络出方向 8080/8443 与 UDP 端口；在控制面重新创建令牌并重新审批 |
| 本地平台 8181 无法访问 | 服务未启动、防火墙、监听地址配置 | `systemctl status sdwan-agent`；检查 `agent.yaml` 的 `web_listen` 与防火墙 |
| 节点 IP 冲突/证书异常 | 重复导入设备状态或设备标识被复制 | 每台设备保持唯一 `device-id`；不要在设备间复制程序目录下的 `state/` |
| Netplan 保存后未生效 | 系统未安装 netplan 或无 systemd/networkd 权限 | 本地平台会提示“配置已保存但生效失败”；检查 `netplan generate` 输出，或在真实 Ubuntu 主机以 root 执行 `netplan apply` |
| 本地修改主机名/时间失败 | 容器或进程缺少权限（CAP_SYS_TIME / CAP_SYS_ADMIN），或无 systemd | 在真实 Ubuntu 设备以 root 或通过 systemd 管理的主机执行；查看返回的错误信息 |
| 节点无法访问新版本功能 | 节点程序未升级到包含本地管理功能的版本 | 使用新发布包重新执行 `sudo bash node-install.sh`（保留配置）后重启服务 |
| 打开 8181 一直停在注册页 | 设备尚未完成现场注册 | 在注册页填写控制器地址与一次性入网令牌；未注册时其它页面/接口都会被后端拒绝（403） |
| 注册页 device-id 与库存登记不一致 | 库存录入错误，或镜像克隆后标识未重新派生 | 以注册页显示为准更新库存；确认 `<程序目录>/device-id` 与当前硬件匹配（无需人工干预，Agent 会自动重新派生） |
| 多台新设备出现相同 device-id | 被标记为人工指定（存在 `device-id.locked`），或运行在共享 DMI 的虚拟化环境且被错误配置 | 物理机无需处理；容器/虚拟机由平台序列号自动区分。删除 `<程序目录>/device-id.locked` 可回到自动派生 |
| 注册后提示「入网尚未就绪」 | 控制面尚未审批 | 登录控制面审批节点（角色 + 虚拟网络）；审批前 Agent 会持续退避等待 |
| 回滚后再注册，控制面节点仍显示在线 | 旧记录未重置（旧版本控制面） | 升级控制面到包含「重新入网重置」逻辑的版本；该版本会在提交入网时自动重置为待审批 |
| 重新注册提示「序列号已存在」 | 原节点被吊销（软删除）占用 SN 唯一索引 | 升级控制面到包含「恢复软删除节点」逻辑的版本 |
| 登录提示口令不满足强密码策略 | 旧版本遗留的 6 位数字口令 | 执行 `sudo bash node-install.sh --pin '新的强口令'` 后重启服务 |
| 安装脚本报「口令不满足强密码策略」 | `--pin` 少于 8 位或字符类别不足 | 使用 ≥8 位且含大写/小写/数字/特殊字符中至少三类的口令 |
| 用 MySQL 5.7 compose 部署后仍是 SQLite | 只设了 `APP__MYSQL__DSN` 未设 `APP__MYSQL__DRIVER` | 在 compose 中加 `APP__MYSQL__DRIVER: mysql` 后重建容器 |
| 容器内找不到口令/配置 | 容器未挂载程序目录，或旧版把文件放在其它目录 | 挂载 `-v <宿主机目录>:<程序目录>`（测试环境挂到 `/opt/sdwan`），口令在 `<程序目录>/web-pin`，也可 `node-install.sh --show-pin` |
| 修改配置后隧道异常 | 接口/路由/网桥配置错误或地址变更 | 使用本地平台的 Netplan 文件编辑功能改回；备份位于 `<程序目录>/state/local/netplan-backup/`，必要时手动恢复后 `netplan apply` |

日志位置：

- 控制面容器：`docker compose -f deploy/docker-compose.yml logs -f app`；
- 节点服务：`journalctl -u sdwan-agent -f`；
- 节点本地平台：设备管理 → 日志审计（访问/操作/登录/系统/流量日志），主机管理 → 系统监控；
- 节点状态/证书：`<程序目录>/state/`（默认 `/opt/sdwan/state/`，请勿在不了解的情况下删除）。

---

## 10. 目录与关键文件速查

### 控制面

```text
sdwan-controller/
├── cmd/controller/          控制面入口
├── internal/                控制面后端（API/服务/仓储/模型/路由/中间件/迁移）
├── migrations/              内置数据库迁移
├── configs/config.yaml      配置样例（环境变量 APP__XXX__YYY 覆盖）
├── deploy/
│   ├── Dockerfile           控制面镜像
│   ├── docker-compose.yml   控制器 + MySQL + Redis 编排
│   └── .env.example         部署环境变量样例
├── scripts/
│   ├── build.sh             构建脚本
│   ├── install.sh           一键安装脚本
│   ├── healthcheck.sh       健康检查
│   └── verify-release.sh    发布校验
├── web/                     控制面前端（自动嵌入二进制）
└── testbed/                 多容器组网测试床
```

### 数据面节点

```text
sdwan-agent/
├── cmd/agent/               节点 Agent 入口
├── internal/agent/          入网/心跳/配置同步/本地 Web/日志
├── internal/host/           本地设备管理（系统/监控/审计/告警/Netplan/路由/网桥/工具）
├── internal/nebula/         Nebula 配置与多实例托管
├── internal/protocol/       与控制面共享协议副本
├── configs/agent.yaml       节点配置模板
├── scripts/build.sh         构建脚本（含前端同步）
├── scripts/node-install.sh  节点安装/升级/状态/卸载脚本
├── web/                     本地管理平台前端（Web Basic 脚手架）
└── （部署后）<程序目录>/     默认 /opt/sdwan，程序/配置/数据/状态全部在此目录
```

### 节点运行时目录

以下路径均在程序目录（默认 `/opt/sdwan`，可用 `--dir` 自定义）之下：

| 路径 | 说明 | 权限建议 |
|---|---|---|
| `sdwan-agent` | Agent 可执行文件 | 0755 |
| `nebula` | Nebula 可执行文件 | 0755 |
| `agent.yaml` | 节点配置（含入网令牌） | 0600 |
| `device-id` | 设备唯一标识缓存（实时值由硬件解析，见 5.2.1） | 0444 |
| `web-pin` | 本地管理平台管理口令（强密码） | 0600 |
| `device-id.locked` | 存在时表示人工指定标识，不再随硬件变化 | 0444 |
| `setup.json` | 现场注册连接配置（注册后生成） | 0600 |
| `data/` | Nebula 实例与运行数据（各虚拟网络 tun/证书） | 0700 |
| `state/` | 节点状态、长期令牌、管理证书、本地管理数据 | 0700 |
| `state/machine-serial` | 虚拟化环境的平台序列号（容器/无 SMBIOS 虚拟机） | 0444 |
| `state/registry.json` | 现场注册状态（含控制器地址摘要） | 0600 |

> 系统级文件（不在程序目录内）：`/etc/netplan/99-sdwan-local.yaml`（本地平台保存的接口/路由/网桥配置，0600）。

---

## 11. 实施完成检查表

- [ ] 控制面服务器 Docker/Compose 可用，端口已放通；
- [ ] `sdwan-controller` 安装完成，`/healthz` 正常，管理员可登录并已改密码；
- [ ] 已在控制面创建虚拟网络/子网、设备型号/仓库（如使用库存）；
- [ ] 已创建入网令牌；
- [ ] 已在节点安装 Agent，systemd 服务运行正常；
- [ ] 节点已在控制面审批，角色与虚拟网络授权正确，节点状态在线；
- [ ] 节点本地平台 8181 可用，管理口令已记录并妥善保管；
- [ ] 新设备完成网页注册（控制器地址 + 入网令牌）并审批在线；
- [ ] 节点间互通与跨网络隔离符合规划；
- [ ] 已备份 `deploy/.env` 与控制面数据卷；
- [ ] 已按需配置 mTLS、SM4、隐私脱敏、强制库存、HA 或多级控制器；
- [ ] 已将本手册及测试手册交付验收人员。
