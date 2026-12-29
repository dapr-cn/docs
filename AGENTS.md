# AGENTS.md

面向在本仓库工作的 AI 代理。给人看的概述见 [README.md](README.md)。

## 仓库定位

- Dapr 官方文档的中文翻译库，由 dapr-cn 维护。默认分支为 `main`。
- 工作流形态为 `local-hub-source`：在 `main` 上提交，推送到 `origin`（本地中转库），由中转库同步到 GitHub。不要直接推送 `github` 远端，不要强制推送。只在用户要求时提交或推送。
- 本仓库没有构建或测试命令：`package.json` 的 `scripts` 为空，`pnpm-workspace.yaml` 的 `allowBuilds` 为空。
- `src/` 是旧版布局的历史快照，不是当前构建源（见 `SRC_TRANSLATION_BUILD_ANALYSIS.md`）。

## 目录

| 路径 | 内容 |
| --- | --- |
| `src/content/` | 旧版英文内容快照 |
| `src/translated_content/zh_CN/` | 旧版中文译文 |
| `src/scripts/` | 旧版脚本与工作流模板：`update_config_zh.sh` 用 sed 改写 `config.toml`，`zh-build.yml` 是 GitHub Pages 模板（含 `%%tag%%` 占位符） |
| `tools/crowdin/` | Crowdin 相关 Pipfile |
| `tools/youtube/` | 视频下载辅助（`download.ps1`、`config.json`） |
| `.github/workflows/` | GitHub 实际运行的工作流，目前只有 `issues-assign-bot.yml` |
| `.github/*.yml`（根目录） | `crowdin-download.yml`、`crowdin-update-source.yml`、`pull_request_to_docs_zh.yml`、`repo-sync.yml`，不在 `workflows/` 下，GitHub 不会运行它们 |
| `.gitea/workflows/` | `sync-main.yml`：把本地中转库的 `main` 快进同步到 GitHub |
| `.all-contributorsrc` | all-contributors 配置 |

## 与 mono 根目录的关系

- 上游源码（`repos/vX.Y`）与中文数据（`repos/vX.Y_zh`）由 mono 根目录管理，不在本仓库内克隆或同步。
- 在 mono 根目录执行：`pnpm run sync:repos`、`pnpm run zh:data:sync`、`pnpm run zh:data:check`。
- 默认版本是 `.hagicode/monospecs.yaml` 中登记的最新 `vX.Y`（当前为 v1.19），`--version` 可覆盖。
- `.gitignore` 忽略 `repos/`、`src/source_docs/`、`tmp/` 与 `.deja/`。

## 约定与陷阱

- 不要把 `src/` 下的旧快照当作翻译来源或构建来源。
- `.github/` 根目录的 yml 不会生效。其中 `repo-sync.yml` 指向 dapr/docs 的 v1.0–v1.2 分支，已不是当前流程，不要当作现行工作流修改。
- README 中的贡献者段（all-contributors）与 Crowdin 统计段是历史数据，除非用户要求更新，不要改动。
- 保持 README 的中文表述。
