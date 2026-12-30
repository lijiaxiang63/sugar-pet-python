# AGENTS.md

本仓库的 AI 编码代理（Claude Code、Codex 等）工作规则。项目的整体说明见
[README.md](README.md)。

## 仓库结构

- `src/sugar_pet/`：Python 包和命令行（`uv run pytest`、`uv run ruff check .`）
- `tests/`：测试，图像都是合成的
- `scripts/`：重新生成内置图谱和分类流程图（`docs/classify-flow-*.svg`）
- `references/`：López-González 等人的原文

桌面 app 和用户指南在另一个仓库：https://github.com/lijiaxiang63/sugar-pet

## 规则

### 1. 修改代码后自动提交

- 每完成一项修改，确认测试通过后直接 `git commit`，不必先问我。
- 直接提交到 `main`，不要新建分支；不要 `git push`，除非我明确要求。
- 提交信息沿用仓库现有风格：英文、一句完整的祈使句，说明这次改动做了什么。

### 2. 与桌面 app 保持一致

- 桌面 app 的数值核心（`app/core`）是本包的 Go 移植版，并带有 `classify_text.json` 和 `report.css` 的副本。
- 改了数值算法、命令行选项、报告文案或样式表时，在回复里提醒我桌面 app 也要同步改。
