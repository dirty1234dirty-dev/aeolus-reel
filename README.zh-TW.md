<p align="center">
  <img src="assets/banner.jpg" alt="Aeolus Reel — Mousai Atelier 01" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/aeolus-reel"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-aeolus--reel-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <b>繁體中文</b> · <a href="README.zh-CN.md">简体中文</a></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/aeolus-reel/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/aeolus-reel?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/aeolus-reel/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# 動態導演工坊 · Aeolus Reel

> Mousai Atelier（繆思工坊）系列第 01 個專案 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel) 製作。


把一段話變成一支片子：先鎖風格，再寫鏡頭，最後才生成。

## OlithmRouter · 統一 LLM API 中轉站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 統一 LLM API 中轉站：一個 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 製作與維護；Agent 要穩定跑起來，還需要一個可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel) 是 OLITHM 自營的 **統一 LLM API 中轉站**：**一個 API Key、一個 Base URL**，同一個域名原生支援 **OpenAI、Anthropic、Gemini** 三種協議，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；穩定分組可用率 99%+，上游真出錯才自動切換，模型絕不降級，按量計費、逐條可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img alt="官網" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img alt="模型廣場" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img alt="API 文檔" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客戶端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 這是什麼

Aeolus Reel 是一個可自動觸發的 Agent Skill，處理「畫面怎麼動」這一層工作。它把故事、口播稿、產品需求或一支參考動畫，轉成可以排期與交付的動畫製作包：

- 一份六欄鏡頭表：時間、具體物件、動作、運鏡、螢幕文字、做法。
- 一張風格鎖卡：look、色盤、角色規則、鏡頭規則。
- 每鏡一份影片生成提示詞，控制主體、動作、台詞、時長與參考圖。
- 一份成片診斷：哪裡該停、哪裡該快、為什麼像 PPT。
- 一份交付說明：規格、素材來源、QA 結果與待確認項。

**適合誰**：做解說動畫、產品短片、復刻運鏡、需要把口播稿排成鏡頭的人；想用生成模型做片，但一直被主體漂移與風格不一致困住的人。

**不適合誰**：只要平面排版或海報的人；要做遊戲內角色控制與操作手感的人；要寫學術論文的人。這些需求會超出本技能的邊界，請改用對應工具。

## 30 秒安裝

每個專案都是獨立資料夾。安裝時把資料夾複製到 Agent 的 skills 目錄，並將名稱改為技能名 `aeolus-reel`。

```bash
# 取得專案
git clone https://github.com/dirty1234dirty-dev/aeolus-reel.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R aeolus-reel ~/.claude/skills/aeolus-reel

# Codex
mkdir -p ~/.codex/skills
cp -R aeolus-reel ~/.codex/skills/aeolus-reel

# OpenCode（放在專案內）
mkdir -p .opencode/skills
cp -R aeolus-reel .opencode/skills/aeolus-reel
```

其他支援 Agent Skills 的客戶端，把同一個資料夾放進它的 skills 目錄即可，實際路徑以該客戶端官方文件為準。安裝後開一個新會話，直接描述需求，Agent 會依 `description` 自動載入。

不需要安裝任何套件，也沒有外部 API 依賴。缺少生成工具時，技能會降級為鏡頭表、提示詞與檢查表。

## 快速開始

以下是可直接照抄的說法：

- 把這篇口播稿做成解說動畫，先寫鏡頭表，再逐鏡生成
- 幫我復刻這段動畫的運鏡節奏，換成我的主題
- 這段動畫看起來像 PPT，幫我診斷並重做分鏡

第一句會得到鏡頭表與逐鏡提示詞；第二句會先抽節奏與運鏡規則，再換物件重寫；第三句會先給診斷證據，再給三條具體改法。

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Aeolus Reel 15 秒自動播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 會自動循環播放；[點擊開啟有聲 MP4](assets/demo.mp4)（1280×720，附原創環境音）。

畫面為以生成式工具製作的原創示意，用來說明工作流與交付型態；影片由主視覺的慢速運鏡、功能字幕與進度條構成，不是實際軟體介面，也不含第三方商標圖像或素材。

## 自動觸發怎麼運作

Agent 只讀 `SKILL.md` 的 `name` 與 `description` 決定是否載入。本技能的描述包含三層資訊：

1. 能力：把故事、口播或需求轉成鏡頭表、風格鎖、提示詞與成片診斷。
2. 英文意圖：`Use when the user asks for animation direction, storyboard ...`。
3. 觸發詞：動畫、動效、運鏡、鏡頭表、分鏡、短片、成片、復刻動畫、解說動畫、影片生成提示詞、節奏、導演，以及 storyboard、motion graphics、video prompt。

要擴大或縮小觸發範圍，只改 `description` 這一行，不必動工作流。若發現常被平面設計或遊戲需求誤觸發，把該場景寫進描述的「不適用」句子，或把過於通用的詞（例如單獨的「設計」）從描述移除。

## 工作流

| 階段 | 做什麼 | 完成條件 |
|---|---|---|
| 1 分類 | 復刻／原創／只寫提示詞／診斷 | 一句話寫出觀眾得到什麼 |
| 2 鎖風格 | look、色盤、角色、鏡頭規則 | 任一鏡能用同一句話描述外觀 |
| 3 寫鏡頭表 | 六欄、前 3 秒、節奏 | 每鏡有物與動作，總長對得上 |
| 4 Lint | 檢查連續同景別、動作超載 | 清單全過或例外有理由 |
| 5 逐鏡產出 | 程式化或生成，≤8 秒一段 | 抽幀比對通過，主體不漂移 |
| 6 組裝混音 | 剪點、字幕、音樂對位 | 無跳幀、無音量斷崖 |
| 7 QA 交付 | 對照門檻、寫交付說明 | 說明與成片一致，素材可追溯 |

## 目錄結構

```text
aeolus-reel/
├── SKILL.md                      # 自動觸發入口與工作流
├── README.md                     # English guide
├── README.zh-TW.md               # 你在讀的這一頁
├── README.zh-CN.md               # 简体中文版
├── LICENSE                       # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                  # 1792×1024 主視覺
│   ├── demo.mp4                  # 15 秒、720p 演示影片（有聲）
│   └── demo.webp                 # 15 秒自動播放 WebP（20 fps）
├── references/
│   ├── storyboard.md             # 鏡頭表模板、前 3 秒、節奏、lint
│   ├── directing.md              # 運鏡語法、風格鎖、AI 味排查
│   └── video-prompts.md          # 提示詞解剖、時長容量、抽幀 QA
└── examples/
    ├── prompts.md                # 6 條會路由到本技能的 prompt
    └── storyboard.example.md     # 一份填好的短鏡頭表（示例）
```

## 獨立性

本專案是 Mousai Atelier 系列的一員，但完全獨立：自帶 `SKILL.md`、方法文件、範例與 AGPL-3.0 授權，不引用其他專案的檔案，也不要求先安裝任何技能。缺少外部工具時，它以鏡頭表、提示詞與檢查表的方式完成交付。版本、更新與發布都以本資料夾為單位；要單獨發布，直接把這個資料夾變成一個倉庫即可。

## 客製化

可以改：

- `description` 的觸發詞與適用邊界。
- `references/directing.md` 的運鏡規則與色盤範例。
- `references/video-prompts.md` 的時長上限（若你的工具支援更長片段）。
- `examples/` 內的示例，換成你自己的專案格式。

不要改壞：

- `SKILL.md` 的 frontmatter 形狀與 `name`。
- 七個工作階段與其完成條件（可以補充，不要刪減）。
- 品質門檻與失敗模式（這是技能能被驗收的原因）。

## 系列導覽

十個專案彼此獨立；你現在看的是第 01 個。只安裝這一個也能完整運作。

| # | 專案 | 一句話 |
|---|---|---|
| 01 | **Aeolus Reel**（本專案） | 把故事、口播、需求變成有鏡頭語言的動畫與影片提示詞 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 從遊戲企劃到 2D 可玩原型，管手感、關卡與數值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 學術檢索、精讀、寫作、潤色、審稿回覆的完整流水線 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 論文配圖從分析、定風格、出圖到可編輯 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 選題、調研、寫稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海報、信息圖、簡報、Logo、公眾號排版的視覺決策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色設定、風格蒸餾、漫畫分頁與批量出圖質檢 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 變更計畫、合併衝突、架構圖、HTML 原型與 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的製作路線、檢查表與交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、驗證、評測、維護你自己的 Agent Skill |

## 由 OLITHM 製作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方網站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多專案-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多專案"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel) 的開源 Agent Skills 系列。若你需要 LLM API 中轉、下載工具、自動化或客製技能，歡迎從官網開始。

<!-- community:start -->
## 貢獻者與社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/aeolus-reel/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/aeolus-reel&max=100&columns=14" alt="Aeolus Reel · 動態導演工坊 貢獻者" />
  </a>
</p>

[完整貢獻名單](https://github.com/dirty1234dirty-dev/aeolus-reel/graphs/contributors) · [系列貢獻牆](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

這個技能由社群一起打磨：回報觸發錯誤、補充範例、修正文件，都會讓它更可靠。

- [參與貢獻](CONTRIBUTING.md)：問題回報、文件修正、範例補充、PR
- [行為準則](CODE_OF_CONDUCT.md)：讓討論保持專業與友善
- [安全性政策](SECURITY.md)：漏洞請私下回報，不要開公開 Issue
- [支援與贊助](SUPPORT.md)：取得協助、企業合作、贊助這個專案
- [Discussions](https://github.com/dirty1234dirty-dev/aeolus-reel/discussions)：提問、分享用法、投票選下一批功能

如果這個專案幫你省下時間，歡迎按 Star、分享給需要的人，或透過 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值額度可同時用於 OlithmRouter 中轉，也視為贊助） 支持後續維護。
<!-- community:end -->

## 授權

本專案以 GNU AGPL-3.0 授權發布。所有文字、示例與程式均為原創；專案內不含其他專案的程式碼，也不標註來源。可自由使用、修改與再發布；若將修改版作為網路服務提供，必須依 AGPL 提供對應原始碼。

## English summary

Aeolus Reel is a standalone Agent Skill that turns a story, voiceover script, or product brief into an executable animation package: a six-column shot table, a locked visual style, per-shot video-generation prompts, and a delivery QA note. It classifies the task first, then freezes look, palette, and character rules before any generation happens. Each generated clip is capped at roughly eight seconds and must pass still-frame checks against the style lock. The skill also diagnoses common failures such as slide-deck pacing, abstract scenes without objects, dead backgrounds, and per-shot style drift. It depends on no external API and works offline by degrading to plans, prompts, and checklists.

---

<details>
<summary>🔎 關鍵詞 / Keywords：動畫 Agent Skill · 分鏡 · 鏡頭表 · AI 影片提示詞（點開展開）</summary>

**繁中**：動畫技能、動畫 Agent Skill、分鏡、鏡頭表、運鏡復刻、AI 影片提示詞、影片生成提示詞、動效節奏、解說動畫、短片成片、成片 QA、剪輯節奏診斷、motion graphics 導演

**English**: animation agent skill · storyboard skill · shot table · camera movement replication · AI video generation prompts · motion graphics pacing · explainer animation · short video · edit pacing QA

</details>
