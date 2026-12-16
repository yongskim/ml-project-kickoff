# ml-project-kickoff

面向**深度学习、机器学习与模型评测类科研实验项目**的 Agent Skill。在研究目标已明确、准备写代码或跑实验时，用于初始化项目文档与信息结构，或给已有实验仓库增量补齐同类结构与维护规则。

## 适用边界

- **适用**：深度学习、机器学习、模型评测等实验型科研项目的新仓库开工，或已有实验仓库的文档与规则补齐。
- **不适用**：常规 Web / 应用 / 纯工程工具开发，以及仅讨论选题、设计单项实验或直接运行已有实验的任务。

## 包含内容

核心定义见 [`SKILL.md`](./SKILL.md)，涵盖：

- **工作方式**：落地前提缺失时先确认、研究细节不足直接落盘并标 `待确定`；区分 `待实现` / `待验证` / `待确定`，避免空目录、占位脚本和假结果。
- **ML/DL 实验代码结构**：按实验执行流组织的默认目录布局（根目录入口、`preprocess/`、`model/`、`training/`、`evaluation/`、`configs/`、`experiments/`、`tests/`、`runs/<run_id>/`）与工程接线纪律；已有仓库和固定框架沿用原结构。
- **开工六份基础文档**：`README.md`、`AGENTS.md`、`HOW_TO_RUN.md`、`docs/CODE_OVERVIEW.md`、`docs/EXPERIMENTS.md`、`docs/METHOD.md`。
- **延迟结果页约定**：初始化阶段不预建结果页，将 `docs/RESULTS.md` 的创建条件（首个达标正式实验产出时自动创建）与 `EXP-xxx` / `run_id` 索引规则写入 `AGENTS.md`。

## 安装方式

将本仓库克隆到对应 Agent 的全局 skills 目录即可：

```bash
# Antigravity
git clone https://github.com/yongskim/ml-project-kickoff.git ~/.gemini/config/skills/ml-project-kickoff

# Codex
git clone https://github.com/yongskim/ml-project-kickoff.git ~/.codex/skills/ml-project-kickoff

# Claude Code
git clone https://github.com/yongskim/ml-project-kickoff.git ~/.claude/skills/ml-project-kickoff
```
