# Code Wiki（TEN Framework 仓库）

本目录是面向仓库贡献者/维护者的代码级 Wiki，重点覆盖「快速上手」与「运维发布」，并补充开发与构建的关键入口，便于在仓库内快速定位命令与文件。

## 导航

- [01-快速上手](./01-快速上手.md)
- [02-本地开发](./02-本地开发.md)
- [03-构建与测试](./03-构建与测试.md)
- [04-配置与环境变量](./04-配置与环境变量.md)
- [05-部署与发布](./05-部署与发布.md)
- [06-常见问题](./06-常见问题.md)

## 仓库速览

- `core/`：TEN Framework 核心实现（含 `ten_runtime`、`ten_manager` 等）
- `packages/`：框架内置/示例 app、extension、protocol、system 的 GN 聚合入口（`BUILD.gn`）
- `ai_agents/`：多种 agent 示例（tenapp + 前端 + API server）、Docker 与工作流
- `tools/`：tman/tgn 安装、发布、监控与各种脚本
- `docs/`：面向用户的官方文档（建议优先引用，不重复维护）
- `tests/`：框架测试与构建工具（含 Python 辅助脚本）

## 常用入口文件

- 框架/仓库级任务：[`Taskfile.yml`](../../Taskfile.yml)
- 代理示例（voice-assistant）任务：[`ai_agents/agents/examples/voice-assistant/Taskfile.yml`](../../ai_agents/agents/examples/voice-assistant/Taskfile.yml)
- ai_agents API server：[`ai_agents/server/main.go`](../../ai_agents/server/main.go) 与 [`ai_agents/server/internal/http_server.go`](../../ai_agents/server/internal/http_server.go)
- ai_agents Docker：[`ai_agents/Dockerfile`](../../ai_agents/Dockerfile) 与 [`ai_agents/docker-compose.yml`](../../ai_agents/docker-compose.yml)
- tman 安装脚本：[`tools/tman/install_tman.sh`](../../tools/tman/install_tman.sh) / [`tools/tman/install_tman.ps1`](../../tools/tman/install_tman.ps1)
- tgn 安装脚本：[`tools/tgn/install_tgn.sh`](../../tools/tgn/install_tgn.sh)

## 命令速查

- 生成/构建（仓库级）：`task gen` / `task build`（见 [`Taskfile.yml`](../../Taskfile.yml)）
- 只构建 tman：`task gen-tman` / `task build-tman`
- Agent 示例一键安装与运行（以 voice-assistant 为例）：`cd ai_agents/agents/examples/voice-assistant && task install && task run`
