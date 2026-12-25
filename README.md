# skillhub

个人 AI Agent 技能仓库，集中存放可直接安装使用的 Skill 包。

## 已收录技能

### bestpaper-writing（v1.2）

按 CVPR / ICCV / NeurIPS 获奖论文的写法起草标题、摘要、引言、方法、实验与配图；未提供的数据、基线与引用一律保留 `[TODO]`，不编造。

- **目录**：`bestpaper-writing/`（入口为 `bestpaper-writing/SKILL.md`）
- **上游**：https://github.com/gulucaptain/Best-Paper-Writing-Skill
- **许可**：原创内容 CC BY 4.0；范例短句版权归原论文作者，详见 `bestpaper-writing/NOTICE.md`
- **安装**：将 `bestpaper-writing/` 复制到 `~/.workbuddy/skills/`、`~/.claude/skills/` 或 `~/.agents/skills/`，重启 Agent 即可
- **中文说明**：`Best-Paper-Writing-Skill-中文使用说明.html`（离线单页网页）
- **配套资源**：`bestpaper-writing/assets/intake_form.html`（中文离线信息表）、`bestpaper-writing/repo-extras/template/CVPR2027/`（官方 LaTeX 模板）、`bestpaper-writing/scripts/`（检查器，需 Python 3）

### typewriter-video（v1.1）

VS Code 风格打字机动画视频生成技能：逐字出现 + 机械键盘音效，支持 4 种打字节奏、幽灵补全、删除重打、中文吐字/拼音输入法、内嵌图片、动画复选框、手绘图层（Beta）、8 套主题、4 套音效包、16:9/9:16/1:1 与旁白逐帧同步（A-roll）。基于 Remotion。

- **目录**：`typewriter-video/`（入口为 `typewriter-video/SKILL.md`）
- **上游**：https://github.com/yammaku/typewriter-video
- **许可**：MIT，详见 `typewriter-video/THIRD_PARTY_LICENSES.md`
- **安装**：将 `typewriter-video/` 复制到 `~/.workbuddy/skills/`、`~/.claude/skills/` 或 `~/.agents/skills/`，重启 Agent 即可
- **中文说明**：`Typewriter-Video-Skill-中文使用说明.html`（离线单页网页）
- **配套资源**：`typewriter-video/assets/template/`（完整 Remotion 项目模板，含 53 个音效与 3 个字体）

### writing-dna-skill

从至少 20 篇完整文章蒸馏可复用的写作 DNA：语言、文章结构、选题逻辑、素材策略、认知框架与视觉风格六层分析，生成 `Writing-DNA.md`；按 DNA 写作前强制读完全部分层产物与 5 篇最接近的原文，并附「去 AI 味」白名单规则集。

- **目录**：`writing-dna-skill/`（入口为 `writing-dna-skill/SKILL.md`）
- **上游**：https://github.com/larashero3-dotcom/writing-dna-skill
- **许可**：PolyForm Noncommercial License 1.0.0（仅非商业用途；商业授权见 https://lieflat.work/skills/writing-dna/#pricing ）
- **安装**：将 `writing-dna-skill/` 复制到 `~/.workbuddy/skills/`、`~/.claude/skills/` 或 `~/.agents/skills/`，重启 Agent 即可
- **中文说明**：`writing-dna-skill-中文使用说明.html`（离线单页网页，12 节）
- **配套资源**：`writing-dna-skill/templates/author-corpus/zh/` 与 `en/`（中英文产物模板）、`writing-dna-skill/skills/lieflat-less-ai-tone/SKILL.md`（去 AI 味规则集）

### rw-research-skill（v0.15.3）

科研工作流技能集，把研究任务拆成「可以核验、可以交接、可以继续推进」的一步：研究问题 → 文献 → 证据 → 设计 → 写作 → 核验 → 投稿。共 22 个 Skill（4 个对外入口 + 18 个内部模块），包含 674 条知识原子、225 条运行公理、192 个案例与反例、340 条行为合同；每次只选一个主流程，不清楚就停下问，不编造文献、数据或 DOI。

- **目录**：`rw-research-skill/skills/rw-*/`（4 个对外入口：`rw-research-router`、`rw-paper-extractor`、`rw-research-referee`、`rw-phd-write`，入口文件为各自目录下的 `SKILL.md`）
- **上游**：https://github.com/ozrwayne/rw-research-skill
- **许可**：Apache-2.0
- **安装**：将 22 个 `rw-*/` 目录复制到 `~/.workbuddy/skills/`、`~/.claude/skills/` 或 `~/.agents/skills/`，新建一次对话即可
- **中文说明**：`RW-Research-Skill-新手入门指南.html`（离线单页网页，10 节，含 4 入口路由图、22 技能速查表、9 条场景口令与排障）
- **配套资源**：42 个 Python 脚本（Python 3.10+，核心仅用标准库；PDF 深度解析可选 Pillow / PyMuPDF / pypdf）
