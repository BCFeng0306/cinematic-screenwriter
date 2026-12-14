# Cinematic Screenwriter · 交互式影视主笔编剧与调度技能

![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-red.svg) ![Skill](https://img.shields.io/badge/AI_Skill-Screenwriter-teal.svg) ![Portable](https://img.shields.io/badge/Compatible-Antigravity_%7C_Claude_%7C_Codex_%7C_Cursor-blue.svg)

> 主笔编剧室三阶渐进共创流水线：从破题梗概、纯台词打磨到含全量视听调度的导演版完整剧本

> [!IMPORTANT]
> **非商用开源与严禁倒卖声明（CC BY-NC-SA 4.0）**
> 本项目采用 **[CC BY-NC-SA 4.0（署名-非商业性使用-相同方式共享 4.0 国际）](./LICENSE)** 协议免费开源，仅供个人学习、非商业创作与技术交流。
> **严禁任何个人或机构将本技能（或其修改版）用于商业售卖、电商/二手平台打包倒卖、付费社群/课程捆绑引流、收费代安装或商业软件集成！** 二次演绎或分发必须保留原仓库署名并以相同非商用协议免费开源。

---

## 核心特性 (Key Highlights)

- **三阶渐进防返工共创流**：严格按「Phase 0 破题提问 → Stage 1 剧情梗概 → Stage 2 纯台词剧本 → Stage 3 全量导演版完整剧本」推进，每阶确认零返工。
- **反无聊逻辑审计与零废话终审**：内置人物地位博弈心理、潜台词韵律、边做边说场面调度同步机制，拒绝空洞说教与水词。
- **全题材微短片与长片适配**：全面覆盖写实对手戏、日式动漫、CG 动画、高燃动作戏、小剧场喜剧及 15 秒至 3 分钟微短片。
- **无缝直连下游导演与生图技能**：Stage 3 输出标准化 Master Production Script 及按需可选的角色/场景/道具视觉资产清单，跨平台兼容主流 AI Agent。

---

## 仓库目录结构 (Directory Structure)

```text
cinematic-screenwriter/
├── LICENSE
├── README.md
├── SKILL.md
├── agents/
  ├── openai.yaml
├── references/
  ├── blocking-acting-sync.md
  ├── character-status-psychology.md
  ├── dialogue-prosody-subtext.md
  ├── genre-medium-playbooks.md
  ├── story-structure-pacing.md
```

---

## 快速安装与使用 (Installation)

本仓库采用业界通用的 `SKILL.md` 根目录标准结构，支持 **Antigravity / Claude Code / OpenAI Codex / Cursor / WorkBuddy / CodeBuddy** 等主流 AI Agent 工具开箱即用。

### 方式一：通过 Git 克隆到技能目录（推荐）

进入你所使用的 AI 助手的 `skills` 配置目录，直接克隆本仓库即可自动识别：

```bash
git clone https://github.com/BCFeng0306/cinematic-screenwriter.git cinematic-screenwriter
```

### 方式二：下载 ZIP 压缩包手动放入

1. 点击本页面右上绿色的 **`<> Code`** 按钮 → 选择 **`Download ZIP`**。
2. 解压后将文件夹重命名为 `cinematic-screenwriter`（确保打开该文件夹第一层就能看到 `SKILL.md`）。
3. 将 `cinematic-screenwriter` 文件夹放入对应工具的 `skills/` 目录下，重启会话或直接按自然语言调用即可。

---

## 开源许可 (License)

本项目基于 **[CC BY-NC-SA 4.0 (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International)](./LICENSE)** 许可协议发布。
- **允许**：免费学习、非商业视频/图文创作、保留署名的非商业分享与同协议开源改进。
- **禁止**：任何形式的商业使用、打包售卖与闭源分发。
