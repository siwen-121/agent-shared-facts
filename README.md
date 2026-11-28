# Shared Facts

**Versioned, reviewable shared context for AI agents and multiple devices.**

让 Windows、macOS 和不同智能体读到同一条已发布事实，让离线草稿、审阅中的候选和已生效的状态有明确区别。

每条共享记录在指定 Git 分支上有一个固定 ID 和文件路径。智能体读取记录时同时得到 commit SHA。它可以整理候选，但候选必须经过对照、审阅和合并。第二个设备从上游读回实际内容后，才确认发布完成。

```mermaid
flowchart LR
    A["设备或智能体"] -->|"读取记录与版本"| B["共享 Git 分支"]
    A --> C["本地候选"]
    C --> D["审阅与合并"]
    D --> B
    B -->|"另一设备拉取并核对"| E["发布回执"]
```

## 架构定位与适用边界

Shared Facts 解决的是跨客户端的**事实发布与读回**，不是完整的 Agent Runtime、通用记忆数据库或多模型调度器。部署方可以将它接到已有工具路由、任务验收和文档检查流程中，而无需复制第二套状态。

| 层次 | 职责 |
| --- | --- |
| 业务原始证据 | 由所属系统保管，不以共享摘要替代 |
| 已发布事实 | 指定 Git 分支、固定记录 ID 和可核验版本 |
| 执行与审阅 | 调用方自己的 Agent、权限、任务与测试 |
| 交付确认 | 合并后从独立读取端核验实际记录 |

工具安装、升级或替换时，建议部署方在既有能力登记中更新宿主、版本、适用任务、调用入口、授权和备用路径；经过真实调用验收后，再发布必要的共享路由差异。工具注册或连接成功不等于业务完成。文档链接检查、入口长度预算、过时引用和代码变更提醒可作为部署方现有 CI 的补充；这些并不是本仓库内置的自动发现或文档治理功能。

## Agents MCP Skill

[**Agents MCP**](skills/agents-mcp/SKILL.md) 是一份独立的 Codex MCP 插件构建/独立审查 Skill。它位于本公开仓库中，但可以单独复制或安装；这不是 Shared Facts 事实同步功能的必要依赖。

## 五分钟跑通

下载或克隆仓库后，Windows 运行 `.\setup.cmd`，macOS/Linux 运行 `sh ./setup.sh`。入口会按需求选择路线、检查本机依赖，并可准备所选路线的本地安装。让智能体自动选型时使用 `--json`。详见[下载与安装](docs/quick-setup.md)。

需要 Git、Python 3.12+。MCP 验收还需要 Python 虚拟环境及下面的依赖。在本仓库根目录执行：

```sh
python -m pip install -r requirements-mcp.txt
python -m unittest discover -s tests -v
```

Windows 上可用 `py -3.12`，macOS/Linux 可用 `python3`。推荐先创建虚拟环境。测试只使用临时 Git 上游、两个独立克隆和合成记录，无需 GitHub 账号、模型 API、域名或隧道。默认部署是私有 Git 仓库加本地读写工具。支持 MCP 的客户端可以加一个只读服务，云端接入另按网络与认证能力选择。

| 读者 | 从这里开始 |
| --- | --- |
| 下载后安装、选型与生成配置 | [下载与安装](docs/quick-setup.md) |
| 接手部署或维护的智能体 | [AGENTS.md](AGENTS.md) |
| 第一次部署、第二台设备、审核及故障恢复 | [部署手册](docs/deployment.md) |
| Codex、Claude Code、Antigravity、Kimi、DeepSeek、Muse 和浏览器端 | [智能体接入](docs/agents.md) |
| Tailscale 或 Cloudflare 域名、隧道和认证 | [远程接入](docs/remote.md) |
| Windows 直连 Mac 或笔记本，逐设备接入 DevSpace MCP | [设备远控和 DevSpace](docs/devices.md) |
| 能力边界、证据和上线检查 | [验收标准](docs/acceptance.md) |

公开仓库存放程序、流程和合成示例。实际部署使用自己的共享数据仓库。研究原始文件、个人信息和凭据留在各自获准的位置，共享端只提交获准的摘要和可追溯的证据 ID。源文件与共享摘要的归属规则见部署手册。

## English

Shared Facts is an agent-first reference implementation for sharing reviewed records across devices. One Git branch owns the published version of each record. An agent can prepare a candidate offline, reconcile it after reconnecting, submit it for review, and confirm it by fetching the merged record from another clone. The optional MCP adapter exposes allowlisted records through stdio or authenticated Streamable HTTP.

Use this as a shared-state and publication layer, not as an agent scheduler or universal memory engine. Existing tool registries and CI may publish reviewed capability summaries; actual tool availability and workflow acceptance remain client-specific. Start with [AGENTS.md](AGENTS.md) or run the [setup launcher](docs/quick-setup.md) for your platform. Run `python -m pip install -r requirements-mcp.txt` in a virtual environment, then run `python -m unittest discover -s tests -v`. The demo uses synthetic data and two temporary local Git clones. See [deployment](docs/deployment.md), [client integration](docs/agents.md), [remote access](docs/remote.md), [device control and DevSpace](docs/devices.md), and [acceptance](docs/acceptance.md) for the full operator runbook.

Licensed under [MIT](LICENSE).
