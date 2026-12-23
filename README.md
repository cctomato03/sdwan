# SD-WAN 平台（工程总库）

基于 [slackhq/nebula](https://github.com/slackhq/nebula) 的 SD-WAN 系统，工程按**控制面 / 数据面**拆分，本仓库负责整体编排与文档，
两侧代码以 **git submodule** 方式集成。

## 仓库结构

```text
sdwan/                        # 本仓库：工程编排 + 文档
├── sdwan-controller/         # submodule：控制面（集中管控平台，Web + API）
├── sdwan-agent/              # submodule：数据面（节点 Agent / lighthouse / relay / member）
├── docs/                     # 全部项目文档
├── 技术指标.txt               # 产品技术指标
└── README.md
```

| 目录 | 说明 | 仓库 |
|---|---|---|
| `sdwan-controller/` | 控制面：设备库存与项目档案、网络规划、节点审批、证书、策略、会话、流量采集、审计、多级与高可用 | [cctomato03/sdwan-controller](https://github.com/cctomato03/sdwan-controller) |
| `sdwan-agent/` | 数据面：ZTP 入网、心跳与配置同步、Nebula 多实例托管、设备本地管理平台（主机/网络/设备管理） | [cctomato03/sdwan-agent](https://github.com/cctomato03/sdwan-agent) |
| `docs/` | 项目文档（部署、操作手册、验收测试、指标核查、开发手册等） | 本仓库 |

## 克隆

首次拉取需要连同子模块一起：

```bash
git clone --recurse-submodules git@github.com:cctomato03/sdwan.git
cd sdwan
```

已经克隆过但目录为空时补齐子模块：

```bash
git submodule update --init --recursive
```

## 更新子模块到最新

```bash
# 拉取两个子工程的最新提交（跟随各自默认分支）
git submodule update --remote --merge

# 或进入子工程手动切换版本后，回到主仓库提交指针更新
cd sdwan-controller && git pull && cd ..
git add sdwan-controller sdwan-agent
git commit -m "chore: 更新子模块到最新版本"
```

> 主仓库只记录子模块的**提交指针**（commit SHA）。子工程的日常开发在各自仓库进行并推送，
> 需要整体升级版本时再回到主仓库提交指针。

## 文档

文档统一放在 [`docs/`](./docs/README.md)：

| 文档 | 面向对象 |
|---|---|
| [SD-WAN系统构建部署实施文档](./docs/SD-WAN系统构建部署实施文档.md) | 系统实施人员、网络运维工程师 |
| [SD-WAN系统操作使用手册](./docs/SD-WAN系统操作使用手册.md) | 产品使用者、客户 |
| [SD-WAN系统功能验收测试手册](./docs/SD-WAN系统功能验收测试手册.md) | 验收人员 |
| [技术指标核查报告](./docs/技术指标核查报告.md) | 技术负责人、验收方 |
| [技术指标-测试用例矩阵](./docs/技术指标-测试用例矩阵.md) | 测试人员 |
| [SD-WAN系统详细测试报告](./docs/SD-WAN系统详细测试报告.md) | 测试人员、验收方 |
| [开发手册](./docs/开发手册.md) | 二次开发者、维护工程师 |

当前核查发现的交付差距见《技术指标核查报告.md》。严格按《技术指标.txt》验收时，指标 38/40 尚未实现 Agent 侧实际采集与任务执行，指标 10/48 等也有明确边界。历史 `testbed/results/summary.json` 不代表当前工作区的完整回归结果。

## 快速上手

```bash
# 控制面（Docker 部署，推荐）
cd sdwan-controller
sudo bash scripts/install.sh

# 节点设备预安装（发布包内）
sudo bash node-install.sh --dir /opt/sdwan --port 8181
```

详细步骤见 `docs/SD-WAN系统构建部署实施文档.md`。

## 运行平台

仅支持 **Ubuntu Linux 22.04 / 24.04（x86_64 / ARM64）**。控制面以 Docker Compose 部署（控制器 + MySQL + Redis），
数据面以 systemd 服务运行在节点设备上。

## 分支与发布

- 主仓库 `main`：编排与文档；
- 子工程各自按 `master` 分支开发与发布（Release 产物由各自 CI 构建）；
- 升级整体版本时：更新子模块指针 → 打 tag → 发布。

## 相关链接

- 控制面仓库：[https://github.com/cctomato03/sdwan-controller](https://github.com/cctomato03/sdwan-controller)
- 数据面仓库：[https://github.com/cctomato03/sdwan-agent](https://github.com/cctomato03/sdwan-agent)
- Nebula：[https://github.com/slackhq/nebula](https://github.com/slackhq/nebula)
