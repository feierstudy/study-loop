# study-loop · 私教学习闭环

把书、讲义、文档变成一座**统一学习库**，跑通「建库 → 授课 → 测验 → 订正 → 出图」的完整循环。

融合两个开源项目的思路并重新组织：

- [grace-coach](https://github.com/GraceXie0727/grace-coach) — 对话式私教：连载授课、学习反馈入库、认知点评、备考模式
- [tutor-skills](https://github.com/bevibing/tutor-skills) — StudyVault 建库、出题测验、掌握度跟踪

本项目是**独立重写与整合**，自包含可运行，不依赖上述项目的文件。

## 能做什么

| 你说 | 它做 |
|---|---|
| 「用我的资料建学习库」 | 把一堆 PDF/MD/网页/笔记整理成结构化学习库，含概念笔记、题库、依赖图 |
| 「带我读《X》」「继续下一篇」 | 连载式讲课，每篇末尾留出反馈区，你随便写，它帮你归档并点评 |
| 「出题考我」「刷题」「诊断哪里弱」 | 四类测验会话，逐题批改，按 5 级掌握度跟踪 |
| 「刷错题」 | 错题本 + 重练本，换场景重考，连错 2 道触发整篇重讲 |
| 「我要考 X」 | 备考模式：你的教材讲义出课件、出自测、记错题、报考点覆盖 |
| 「生成知识网」「出脑图」 | 调用 mindmap 生成离线可交互 HTML 脑图 |

## 安装

把整个目录放到技能目录即可：

```bash
# WorkBuddy
cp -r study-loop ~/.workbuddy/skills/study-loop

# Claude Code（若兼容该技能格式）
cp -r study-loop ~/.claude/skills/study-loop
```

出图功能可选依赖：Node.js + `markmap-cli`（首次调用时 `npx` 自动下载），以及本地安装的 `mindmap-html-generator` 技能。其余功能不依赖这些。

## 学习库结构

```
学习库/
├── INDEX.md                  总索引
├── 00-总览/                  学习计划 + 概念地图
├── 课件/{课题}/              连载文章
├── 题库/{课题}/答案/         题目与答案分离
├── 知识卡片/                 概念卡 + 判断卡（Obsidian 双链）
├── 复习笔记/                 每课题一本
├── 错题本/                   错题本 + 重练本
└── 脑图/                     离线 HTML 知识网
```

## 掌握度分级

⬜ 未测 → 🌱 初识（0-39%）→ 🌿 理解（40-69%）→ 🌳 掌握（70-89%）→ ✅ 吃透（90-100%）

状态由最近 5 次答题正确率决定，写在 `00-总览/学习计划.md` 的核心概念清单里，那是唯一真相源。

## 文件说明

- `SKILL.md` — 主流程：触发识别、统一库结构、四条工作流、备考模式
- `references/templates.md` — 学习库全部文件模板
- `references/quiz-engine.md` — 出题、批改、掌握度算法、错题重练
- `references/writing-rules.md` — 写作原则、反馈分类、认知点评

## 许可与署名

**本项目：CC BY-NC 4.0**（可自由使用、修改、分享，需保留署名，禁止商业用途）。

本项目改写、整合了以下作品的思路与结构，感谢它们：

- **dbs-learning** by [dontbesilent](https://github.com/dontbesilent2025/dbskill) — 连续学习循环、章节化文章、反馈区、自适应梯度等机制源自该项目。其许可条款见 [原仓库 LICENSE](https://github.com/dontbesilent2025/dbskill/blob/main/LICENSE)。
- **grace-coach** by [Grace](https://github.com/GraceXie0727/grace-coach)（CC BY-NC 4.0）— 知识卡片入库、进卡前核实、认知点评、教回来核对、概念掌握进度、复习笔记、备考模式等扩展思路源自该项目。
- **tutor-skills** by [bevibing](https://github.com/bevibing/tutor-skills)（MIT）— StudyVault 分层建库、四类测验会话、掌握度分级的思路源自该项目。

本项目为独立重写整合，未复制上述项目的原文文件。上游 dbskill 于 2026-11-02 更新了许可条款，其中对再分发有更严格的限制；本项目仅借鉴其公开描述的方法思路，未分发其仓库内容。若你对许可有疑问，请以各原仓库的最新条款为准。

**商业用途需联系上述原作者单独获得授权。**
