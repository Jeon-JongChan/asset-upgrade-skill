# Asset Up

![Asset Up](../assets/banner.png)

[English](../README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **简体中文** · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md)

Asset Up 是一款面向游戏开发编程智能体的 Markdown 技能。用日常语言描述“森林缺乏层次感”或“攻击没有打击感”等问题。智能体会找出场景实际使用的资源，制定改进计划并验证效果。

[23 套流程](../skills/asset-up/references/pipelines.md) · [470 个词条](../skills/asset-up/references/terms.md) · [按症状查找](../skills/asset-up/references/symptoms.md) · [执行指南](../skills/asset-up/references/run.md)

## 试试这样提问

> 用 asset-up 改善 2D 平台游戏里缺乏层次感的森林。保留碰撞判定和像素画调色板，修改前先让我选择美术方向。

[2D 场景流程](../skills/asset-up/references/pipelines/tile.md)涵盖明暗与层次（`tile-4`）、视差滚动（`tile-5`）和前景遮挡（`tile-6`）。选择美术方向后，可以检查镜头移动时敌人和落脚点是否始终清晰可见。

## 安装到项目

将整个 [`skills/asset-up/`](../skills/asset-up/) 文件夹复制到智能体的技能目录。打开下表中的目标路径，应能直接看到 `SKILL.md` 和 `references/`。加载技能无需运行脚本或安装依赖包。

| 智能体 | 项目内路径 | 调用方式 |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/asset-up/` | `$asset-up` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/asset-up/` | `/asset-up` |
| [Cursor](https://cursor.com/docs/context/skills) | `.agents/skills/asset-up/` | 输入 `/` 并选择 `asset-up` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/asset-up/` | 请 Gemini 使用 `asset-up` |
| [Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/asset-up/` | `/asset-up` |

Codex、Cursor 的智能体窗口、Gemini CLI 和 Antigravity 可共用一份安装。Claude Code 使用单独的目录。对于其他能读取文件的智能体，请在提出需求时提供 [SKILL.md](../skills/asset-up/SKILL.md) 的路径。

### 验证安装

> 请用 asset-up 查找 `prop-4`，列出相关技术和验收标准。不要修改文件。

回复应包含 **Bevel**、**Weighted Normals**，以及旋转物体时高光保持稳定这一标准。如果找不到[该步骤](../skills/asset-up/references/pipelines/prop.md)，请检查是否出现了 `asset-up/asset-up/` 这样的重复目录。

## 选择工作方式

- **完整改进** — “用 asset-up 改进这把剑。检查角色持剑时的轮廓、倒角和材质。”
- **仅做计划** — “规划夜市灯光的改进方案。列出改动和验收方法，不要修改文件。”
- **先选方案** — “提供两种法术特效方案，比较视觉效果和性能开销。等我选好再动手。”

## 查看工作结果

智能体只读取相关页面，记录步骤 ID，并按需添加步骤。报告会区分已修改并验证的内容、保留或排除的项目以及待验证的部分。运行场景和测量帧时间需要相应开发工具的访问权限。
