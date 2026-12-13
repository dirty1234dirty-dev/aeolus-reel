<p align="center">
  <img src="assets/banner.jpg" alt="Aeolus Reel — Mousai Atelier 01" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/aeolus-reel"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-aeolus--reel-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>简体中文</b></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/aeolus-reel/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/aeolus-reel?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/aeolus-reel/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# 动态导演工坊 · Aeolus Reel

> Mousai Atelier（缪思工坊）系列第 01 个项目 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel) 制作。


把一段话变成一支片子：先锁风格，再写镜头，最后才生成。

## OlithmRouter · 统一 LLM API 中转站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 统一 LLM API 中转站：一个 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 制作与维护；Agent 要稳定跑起来，还需要一个可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel) 是 OLITHM 自营的 **统一 LLM API 中转站**：**一个 API Key、一个 Base URL**，同一个域名原生支持 **OpenAI、Anthropic、Gemini** 三种协议，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；稳定分组可用率 99%+，上游真出错才自动切换，模型绝不降级，按量计费、逐条可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img alt="官网" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img alt="模型广场" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img alt="API 文档" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客户端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 这是什么

Aeolus Reel 是一个可自动触发的 Agent Skill，处理「画面怎么动」这一层工作。它把故事、口播稿、产品需求或一支参考动画，转成可以排期与交付的动画制作包：

- 一份六栏镜头表：时间、具体对象、动作、运镜、屏幕文本、做法。
- 一张风格锁卡：look、色盘、角色规则、镜头规则。
- 每镜一份视频生成提示词，控制主体、动作、台词、时长与参考图。
- 一份成片诊断：哪里该停、哪里该快、为什么像 PPT。
- 一份交付说明：规格、素材来源、QA 结果与待确认项。

**适合谁**：做解说动画、产品短片、复刻运镜、需要把口播稿排成镜头的人；想用生成模型做片，但一直被主体漂移与风格不一致困住的人。

**不适合谁**：只要平面排版或海报的人；要做游戏内角色控制与操作手感的人；要写学术论文的人。这些需求会超出本技能的边界，请改用对应工具。

## 30 秒安装

每个项目都是独立文件夹。安装时把文件夹拷贝到 Agent 的 skills 目录，并将名称改为技能名 `aeolus-reel`。

```bash
# 取得项目
git clone https://github.com/dirty1234dirty-dev/aeolus-reel.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R aeolus-reel ~/.claude/skills/aeolus-reel

# Codex
mkdir -p ~/.codex/skills
cp -R aeolus-reel ~/.codex/skills/aeolus-reel

# OpenCode（放在项目内）
mkdir -p .opencode/skills
cp -R aeolus-reel .opencode/skills/aeolus-reel
```

其他支持 Agent Skills 的客户端，把同一个文件夹放进它的 skills 目录即可，实际路径以该客户端官方文档为准。安装后开一个新会话，直接描述需求，Agent 会依 `description` 自动加载。

不需要安装任何套件，也没有外部 API 依赖。缺少生成工具时，技能会降级为镜头表、提示词与检查表。

## 快速开始

以下是可直接照抄的说法：

- 把这篇口播稿做成解说动画，先写镜头表，再逐镜生成
- 帮我复刻这段动画的运镜节奏，换成我的主题
- 这段动画看起来像 PPT，帮我诊断并重做分镜

第一句会得到镜头表与逐镜提示词；第二句会先抽节奏与运镜规则，再换对象重写；第三句会先给诊断证据，再给三条具体改法。

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Aeolus Reel 15 秒自动播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 会自动循环播放；[点击打开有声 MP4](assets/demo.mp4)（1280×720，附原创环境音）。

画面为以生成式工具制作的原创示意，用来说明工作流与交付型态；视频由主视觉的慢速运镜、功能字幕与进度条构成，不是实际软件接口，也不含第三方商标图像或素材。

## 自动触发怎么运作

Agent 只读 `SKILL.md` 的 `name` 与 `description` 决定是否加载。本技能的描述包含三层信息：

1. 能力：把故事、口播或需求转成镜头表、风格锁、提示词与成片诊断。
2. 英文意图：`Use when the user asks for animation direction, storyboard ...`。
3. 触发词：动画、动效、运镜、镜头表、分镜、短片、成片、复刻动画、解说动画、视频生成提示词、节奏、导演，以及 storyboard、motion graphics、video prompt。

要扩大或缩小触发范围，只改 `description` 这一行，不必动工作流。若发现常被平面设计或游戏需求误触发，把该场景写进描述的「不适用」句子，或把过于通用的词（例如单独的「设计」）从描述移除。

## 工作流

| 阶段 | 做什么 | 完成条件 |
|---|---|---|
| 1 分类 | 复刻／原创／只写提示词／诊断 | 一句话写出观众得到什么 |
| 2 锁风格 | look、色盘、角色、镜头规则 | 任一镜能用同一句话描述外观 |
| 3 写镜头表 | 六栏、前 3 秒、节奏 | 每镜有物与动作，总长对得上 |
| 4 Lint | 检查连续同景别、动作超载 | 清单全过或例外有理由 |
| 5 逐镜产出 | 程序化或生成，≤8 秒一段 | 抽帧比对通过，主体不漂移 |
| 6 组装混音 | 剪点、字幕、音乐对位 | 无跳帧、无音量断崖 |
| 7 QA 交付 | 对照门槛、写交付说明 | 说明与成片一致，素材可追溯 |

## 目录结构

```text
aeolus-reel/
├── SKILL.md                      # 自动触发入口与工作流
├── README.md                     # English guide
├── README.zh-TW.md               # 你在读的这一页
├── README.zh-CN.md               # 简体中文版
├── LICENSE                       # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                  # 1792×1024 主视觉
│   ├── demo.mp4                  # 15 秒、720p 演示视频（有声）
│   └── demo.webp                 # 15 秒自动播放 WebP（20 fps）
├── references/
│   ├── storyboard.md             # 镜头表模板、前 3 秒、节奏、lint
│   ├── directing.md              # 运镜语法、风格锁、AI 味排查
│   └── video-prompts.md          # 提示词解剖、时长容量、抽帧 QA
└── examples/
    ├── prompts.md                # 6 条会路由到本技能的 prompt
    └── storyboard.example.md     # 一份填好的短镜头表（示例）
```

## 独立性

本项目是 Mousai Atelier 系列的一员，但完全独立：自带 `SKILL.md`、方法文档、范例与 AGPL-3.0 授权，不引用其他项目的文件，也不要求先安装任何技能。缺少外部工具时，它以镜头表、提示词与检查表的方式完成交付。版本、更新与发布都以本文件夹为单位；要单独发布，直接把这个文件夹变成一个仓库即可。

## 客制化

可以改：

- `description` 的触发词与适用边界。
- `references/directing.md` 的运镜规则与色盘范例。
- `references/video-prompts.md` 的时长上限（若你的工具支持更长片段）。
- `examples/` 内的示例，换成你自己的项目格式。

不要改坏：

- `SKILL.md` 的 frontmatter 形状与 `name`。
- 七个工作阶段与其完成条件（可以补充，不要删减）。
- 品质门槛与失败模式（这是技能能被验收的原因）。

## 系列导览

十个项目彼此独立；你现在看的是第 01 个。只安装这一个也能完整运作。

| # | 项目 | 一句话 |
|---|---|---|
| 01 | **Aeolus Reel**（本项目） | 把故事、口播、需求变成有镜头语言的动画与视频提示词 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 从游戏企划到 2D 可玩原型，管手感、关卡与数值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 学术检索、精读、写作、润色、审稿回复的完整流水线 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 论文配图从分析、定风格、出图到可编辑 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 选题、调研、写稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海报、信息图、演示文稿、Logo、公众号排版的视觉决策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色设置、风格蒸馏、漫画分页与批量出图质检 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 变更计划、合并冲突、架构图、HTML 原型与 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的制作路线、检查表与交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、验证、评测、维护你自己的 Agent Skill |

## 由 OLITHM 制作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方网站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多项目-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多项目"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel) 的开源 Agent Skills 系列。若你需要 LLM API 中转、下载工具、自动化或客制技能，欢迎从官网开始。

<!-- community:start -->
## 贡献者与社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/aeolus-reel/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/aeolus-reel&max=100&columns=14" alt="Aeolus Reel · 动态导演工坊 贡献者" />
  </a>
</p>

[完整贡献名单](https://github.com/dirty1234dirty-dev/aeolus-reel/graphs/contributors) · [系列贡献墙](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

这个技能由社群一起打磨：回报触发错误、补充范例、修正文档，都会让它更可靠。

- [参与贡献](CONTRIBUTING.md)：问题回报、文档修正、范例补充、PR
- [行为准则](CODE_OF_CONDUCT.md)：让讨论保持专业与友善
- [安全性政策](SECURITY.md)：漏洞请私下回报，不要开公开 Issue
- [支持与赞助](SUPPORT.md)：取得协助、企业合作、赞助这个项目
- [Discussions](https://github.com/dirty1234dirty-dev/aeolus-reel/discussions)：提问、分享用法、投票选下一批功能

如果这个项目帮你省下时间，欢迎按 Star、分享给需要的人，或通过 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值额度可同时用于 OlithmRouter 中转，也视为赞助） 支持后续维护。
<!-- community:end -->

## 授权

本项目以 GNU AGPL-3.0 授权发布。所有文本、示例与程序均为原创；项目内不含其他项目的代码，也不标注来源。可自由使用、修改与再发布；若将修改版作为网络服务提供，必须依 AGPL 提供对应源码。

## English summary

Aeolus Reel is a standalone Agent Skill that turns a story, voiceover script, or product brief into an executable animation package: a six-column shot table, a locked visual style, per-shot video-generation prompts, and a delivery QA note. It classifies the task first, then freezes look, palette, and character rules before any generation happens. Each generated clip is capped at roughly eight seconds and must pass still-frame checks against the style lock. The skill also diagnoses common failures such as slide-deck pacing, abstract scenes without objects, dead backgrounds, and per-shot style drift. It depends on no external API and works offline by degrading to plans, prompts, and checklists.

---

<details>
<summary>🔎 关键词 / Keywords：动画 Agent Skill · 分镜 · 镜头表 · AI 视频提示词（点开展开）</summary>

**繁中**：动画技能、动画 Agent Skill、分镜、镜头表、运镜复刻、AI 视频提示词、视频生成提示词、动效节奏、解说动画、短片成片、成片 QA、剪辑节奏诊断、motion graphics 导演

**English**: animation agent skill · storyboard skill · shot table · camera movement replication · AI video generation prompts · motion graphics pacing · explainer animation · short video · edit pacing QA

</details>
