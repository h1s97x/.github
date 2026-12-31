# 👋 你好，我是 h1s97x

[English](README.en.md) | [简体中文](README.md)

<div align="center">
  
  [![GitHub followers](https://img.shields.io/github/followers/h1s97x?style=social)](https://github.com/h1s97x)
  [![GitHub stars](https://img.shields.io/github/stars/h1s97x?style=social)](https://github.com/h1s97x)
  
</div>

## 🚀 关于我

欢迎来到我的 GitHub 主页！我是一名充满热情的开发者，专注于构建创新解决方案并为开源项目做出贡献。

## 🛠️ 技术栈

```text
编程语言:  Python | JavaScript | TypeScript | Java | Go
前端:      React | Vue.js | HTML5 | CSS3
后端:      Node.js | Spring Boot | Django | FastAPI
数据库:    MySQL | PostgreSQL | MongoDB | Redis
运维:      Docker | Kubernetes | CI/CD | GitHub Actions
工具:      Git | Linux | VS Code | IntelliJ IDEA
```

## 📊 GitHub 统计

<div align="center">
  
  [![GitHub Stats](https://github-readme-stats-git-masterrstaa-rickstaa.vercel.app/api?username=h1s97x&show_icons=true&theme=radical&hide_border=true&count_private=true)](https://github.com/anuraghazra/github-readme-stats)
  
  [![Top Languages](https://github-readme-stats-git-masterrstaa-rickstaa.vercel.app/api/top-langs/?username=h1s97x&layout=compact&theme=radical&hide_border=true&langs_count=8)](https://github.com/anuraghazra/github-readme-stats)
  
</div>

## 🔥 最近动态

<!--RECENT_ACTIVITY:start-->
1. ✔️ Closed issue [#17](https://github.com/ZenKitX/ZenWeather/issues/17) in [ZenKitX/ZenWeather](https://github.com/ZenKitX/ZenWeather)
2. ✔️ Closed issue [#16](https://github.com/ZenKitX/ZenWeather/issues/16) in [ZenKitX/ZenWeather](https://github.com/ZenKitX/ZenWeather)
3. ✔️ Closed issue [#15](https://github.com/ZenKitX/ZenWeather/issues/15) in [ZenKitX/ZenWeather](https://github.com/ZenKitX/ZenWeather)
4. ✔️ Closed issue [#14](https://github.com/ZenKitX/ZenWeather/issues/14) in [ZenKitX/ZenWeather](https://github.com/ZenKitX/ZenWeather)
5. ✔️ Closed issue [#13](https://github.com/ZenKitX/ZenWeather/issues/13) in [ZenKitX/ZenWeather](https://github.com/ZenKitX/ZenWeather)
<!--RECENT_ACTIVITY:end-->

## 📫 联系方式

- 💼 GitHub: [@h1s97x](https://github.com/h1s97x)
- 📧 邮箱: [Yang1297656998@outlook.com](mailto:Yang1297656998@outlook.com)
- 🌐 网站: [https://h1s97x.github.io/](https://h1s97x.github.io/)

## 💡 精选项目

<!-- 在这里添加你的精选项目 -->

---

<div align="center">
  
  ![Profile Views](https://komarev.com/ghpvc/?username=h1s97x&color=blueviolet&style=flat-square)
  
  ⭐️ 来自 [h1s97x](https://github.com/h1s97x)
  
</div>

---

## 🧰 GitHub Actions 可复用模板

本仓库提供两个可被其他仓库调用的 `workflow_call` 模板，统一 GitHub Actions 的静态检查与 Node/pnpm CI。调用方在顶层声明 `permissions: contents: read`（或按需最小权限），被调用 workflow 不会放大调用方权限。

### 1. `workflow-lint.yml`：actionlint + zizmor

对调用方仓库的 `.github/workflows` 做两层检查：

- **actionlint**：workflow 语法、表达式、action 版本/runner 兼容性等；默认发现即失败（可通过 `fail-on-actionlint: false` 暂缓）。
- **zizmor**：安全审计（权限过度、未 pin SHA、脚本注入、缓存投毒等）；默认 `allow-zizmor-findings: true` 仅报告、不阻塞，结果写入 Job Summary，便于先分级清理存量。

调用示例（放在各业务仓 `.github/workflows/workflow-lint.yml`）：

```yaml
name: Workflow Lint

on:
  pull_request:
    paths:
      - '.github/workflows/**'
  push:
    branches: [main]
    paths:
      - '.github/workflows/**'
  workflow_dispatch:

permissions:
  contents: read

jobs:
  lint:
    uses: h1s97x/.github/.github/workflows/workflow-lint.yml@main
    with:
      workflow-paths: ".github/workflows"
      allow-zizmor-findings: true   # 试点期只报告；清理存量后改为 false 收紧
```

主要输入：

| 输入 | 默认 | 说明 |
|---|---|---|
| `workflow-paths` | `.github/workflows` | 换行分隔的目录/文件/通配符列表 |
| `actionlint-ignore` | 空 | 传给 `actionlint -ignore` 的正则 |
| `fail-on-actionlint` | `true` | actionlint 有发现时是否失败 |
| `actionlint-external-tools` | `false` | 是否允许 actionlint 调用 runner 上的 shellcheck/pyflakes（默认关闭以保证结果稳定） |
| `allow-zizmor-findings` | `true` | `true` 时 zizmor 仅报告不失败；`false` 时按严重级别失败 |
| `zizmor-min-severity` | `low` | 报告/拦截的最低严重级别：`informational`/`low`/`medium`/`high` |
| `zizmor-persona` | `regular` | `regular`/`pedantic`/`auditor` |
| `zizmor-offline` | `true` | 默认禁用需要 GitHub API 的在线审计 |

### 2. `ci-node.yml`：Node/pnpm CI 模板

统一 Node 版本、Corepack 启用 pnpm、安装/检查/测试/构建步骤：

- 按 `package.json` 的 `packageManager`（如 `pnpm@9.15.0`）自动用 Corepack 安装对应 pnpm；若字段缺失，可用 `pnpm-version` 输入兜底，否则直接报错。
- 默认跳过 `dependabot[bot]` PR 的重任务（`skip-dependabot: true`），避免无 secrets/大量依赖升级 PR 制造失败噪音。
- 默认 `permissions: contents: read`，`timeout-minutes: 20`，并带 `concurrency` 自动取消同 ref 的旧运行。

调用示例：

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  ci:
    uses: h1s97x/.github/.github/workflows/ci-node.yml@main
    with:
      node-version: "22"
      install-command: pnpm install --frozen-lockfile
      lint-command: pnpm lint
      test-command: pnpm test
      build-command: pnpm build
      timeout-minutes: 20
```

主要输入：`node-version`、`working-directory`、`pnpm-version`（兜底）、`install-command`、`lint-command`、`test-command`、`build-command`、`timeout-minutes`、`skip-dependabot`；空字符串的可选命令会自动跳过。

### 使用注意事项

- **Secrets 缺失先报错**：依赖 `CNB_TOKEN`、`CLOUDFLARE_API_TOKEN`、`TAURI_SIGNING_PRIVATE_KEY` 等项目 secrets 的 workflow，应在重任务前显式检查并 `exit 1`，避免跑到后半段才失败。例如：
  ```yaml
  - name: Check required secrets
    env:
      CNB_TOKEN: ${{ secrets.CNB_TOKEN }}
    run: |
      if [ -z "$CNB_TOKEN" ]; then
        echo "::error::CNB_TOKEN secret is missing"
        exit 1
      fi
  ```
- **Dependabot 跳过重任务**：Dependabot PR 通常拿不到项目 secrets，且升级 PR 多；除 `ci-node.yml` 默认跳过后，其他 workflow 也建议对重任务加 `if: github.event.pull_request.user.login != 'dependabot[bot]'`（注意用 PR 作者而不是可被重跑触发的 `github.actor`）。
- **Action 固定到 SHA**：本仓库模板已固定 action SHA 并保留版本注释；业务仓新增/升级 action 也请固定 SHA，避免 tag 被移动。reusable workflow 调用按本 README 使用 `@main`；若开启 zizmor 严格模式，可在该行加 `# zizmor: ignore[unpinned-uses]` 并说明信任边界（试点仓已这样处理）。
- **`@main` 的影响面**：上述调用默认跟随本仓库 `main`。修改 reusable workflow 会立即影响所有调用方，较大调整建议先在分支/ tag 验证再合并。
- **权限最小化**：调用方只在 workflow 顶层授予所需权限；`workflow-lint` 与 `ci-node` 只需 `contents: read`。不要把仓库写权限传给 PR 触发的检查任务。
