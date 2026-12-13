<div align="center">
  <img src="assets/banner.jpg" alt="Aeolus Reel — Mousai Atelier 01" width="100%">
</div>

<h1 align="center">Aeolus Reel · Motion Direction Studio</h1>

<p align="center"><b>Turn a story, a voiceover script, or a product brief into an executable animation package — lock the style before you generate a single frame.</b></p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/aeolus-reel"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-aeolus--reel-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-blue?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">Part of <b>Mousai Atelier</b> — ten standalone Agent Skills. Built by <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel">OLITHM</a>.</p>

---

## OlithmRouter · Unified LLM API Gateway

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — unified LLM API gateway: one key for GPT, Claude, and Gemini" width="100%">
    </picture>
  </a>
</div>

Every skill in this series is built and maintained by OLITHM, and agents need a dependable model endpoint to run on. [**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel) is our own **unified LLM API gateway**: **one API key, one Base URL**. A single domain speaks the **OpenAI, Anthropic, and Gemini** protocols natively and serves GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, and more. Codex, Claude Code, Gemini CLI, and OpenCode connect by changing one line of Base URL. Stable groups hold a 99%+ availability rate, failover happens only when an upstream really errors, models are never silently downgraded, and usage is metered and itemised.

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img alt="Model catalog" src="https://img.shields.io/badge/models-live%20pricing-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel"><img alt="API docs" src="https://img.shields.io/badge/API%20docs-quick%20start-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="One-click Windows client" src="https://img.shields.io/badge/Windows%20client-one--click%20setup-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## What it is

Aeolus Reel is a standalone Agent Skill for the layer of work that decides how a scene moves. It converts a story, a voiceover script, a product brief, or a reference animation into a production package that can be scheduled, generated, reviewed, and handed off.

- A six-column shot table: time, concrete object, action, camera movement, on-screen text, and method.
- A style-lock card: look, palette, character rules, and camera rules.
- One video-generation prompt per shot: subject, action, dialogue, duration, and reference image.
- An edit diagnosis: where to hold, where to speed up, and why an edit feels like a slide deck.
- A delivery note: specs, source assets, QA results, and open questions.

## Who it is for

**Good fit:** Creators making explainer animations, product shorts, camera-movement recreations, or shot lists from a voiceover. Also for teams using generative video who keep losing subject identity and visual consistency.

**Not a fit:** Flat layout or poster design, in-game character control and game feel, or academic writing. Those tasks belong to other tools.

## What you get

- A classified job: replicate, original, prompts-only, or diagnosis.
- A locked visual style that every shot can be described against.
- A shot table whose total duration matches the script.
- Per-shot prompts capped at roughly eight seconds for reliable generation.
- A QA note that compares the final cut with the original promise.

## Install in 30 seconds

Each project is one self-contained folder. Copy it into your agent's skills directory and keep the folder name as the skill name.

```bash
git clone https://github.com/dirty1234dirty-dev/aeolus-reel.git

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/aeolus-reel/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/aeolus-reel?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/aeolus-reel/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R aeolus-reel ~/.claude/skills/aeolus-reel

# Codex
mkdir -p ~/.codex/skills
cp -R aeolus-reel ~/.codex/skills/aeolus-reel

# OpenCode (project-local)
mkdir -p .opencode/skills
cp -R aeolus-reel .opencode/skills/aeolus-reel
```

For other clients that support Agent Skills, copy the same folder into that client's skills directory; use the client's official documentation for the exact path. Open a new session after installing.

## Quick start

Ask naturally. These prompts are intended to route here:

- Turn this voiceover into an explainer animation. Write the shot table first, then generate shot by shot.
- Replicate the camera rhythm of this reference animation, but change the subject to my product.
- This edit feels like a PowerPoint. Diagnose it and rebuild the storyboard.

The first prompt produces a shot table and per-shot prompts. The second extracts timing and camera rules before rewriting the subject. The third gives evidence for the diagnosis first, then concrete fixes.

## Demo

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Aeolus Reel · Motion Direction Studio 15-second autoplay demo" width="100%"></a>
</p>

<sub>The 960×540, 20 fps WebP loops automatically. Click it to open the MP4 with audio (1280×720).</sub>

## How auto-trigger works

The agent reads only `name` and `description` from `SKILL.md` to decide whether to load this skill. The description packs four things into one line: the capability, English intent phrases, bilingual trigger words, and boundaries. That is why you can describe the task instead of calling a command.

The skill is selected when your request matches that intent. If it does not trigger, name it once explicitly, for example: “Use the Aeolus Reel skill to ...”. Then confirm that the installed folder is named `aeolus-reel`.

## Workflow

| Stage | Output | Done when |
|---|---|---|
| 1. Classify | Replicate / original / prompts-only / diagnosis | One sentence states what the audience gets |
| 2. Lock style | Look, palette, character and camera rules | Any shot can be described with the same visual sentence |
| 3. Write the shot table | Six columns, first three seconds, pacing | Every shot has an object and an action; total duration fits |
| 4. Lint | Repeated shot sizes and action overload | Checklist passes or exceptions are justified |
| 5. Generate | Programmatic or model-generated clips, ≤8 seconds each | Still-frame comparison passes; subject does not drift |
| 6. Assemble | Cut points, subtitles, music sync | No dropped frames or volume cliffs |
| 7. QA and deliver | Threshold review and delivery note | Note matches the cut; sources are traceable |

## Quality gates

- Every shot has a concrete object and an action; no abstract mood boards pretending to be shots.
- The style lock is written before generation and checked against extracted frames.
- The first three seconds carry a reason to keep watching.
- Clip length stays within the capacity of the chosen generation tool.
- The final note distinguishes measured results from assumptions.

## Common failure modes

- Scenes made of adjectives instead of objects.
- Dead backgrounds and repeated medium shots.
- Subject drift between shots because the style lock was never enforced.
- Slide-deck pacing: every shot arrives and leaves at the same rhythm.

## Repository layout

```text
aeolus-reel/
├── SKILL.md                      # Auto-trigger entry and workflow
├── README.md                     # This page (English)
├── README.zh-TW.md               # Traditional Chinese guide
├── README.zh-CN.md               # Simplified Chinese guide
├── LICENSE                       # AGPL-3.0
├── assets/
│   ├── banner.jpg                # 1600×500 series banner
│   ├── demo.png                  # 1792×1024 key visual
│   ├── demo.mp4                  # 15-second, 720p demo (with audio)
│   └── demo.webp                 # 15-second autoplay WebP (20 fps)
├── references/
│   ├── storyboard.md             # Shot-table template, first 3 seconds, pacing, lint
│   ├── directing.md              # Camera grammar, style locks, AI-tell review
│   └── video-prompts.md          # Prompt anatomy, duration budget, frame QA
└── examples/
    ├── prompts.md                # Six prompts that route here
    └── storyboard.example.md     # A filled short shot table
```

## Independence

This repository is one self-contained folder. It does not import code from other Mousai Atelier projects, does not require a package manager, and does not call a paid API. Without a video generator it still produces shot tables, prompts, and checklists.

## Customization

You can change:

- Edit trigger words and boundaries in `description`, then update `examples/prompts.md` and rerun routing.
- Replace camera rules and palette examples in `references/directing.md`.
- Raise the duration ceiling in `references/video-prompts.md` if your tool supports longer clips.
- Replace the sample storyboard in `examples/` with your own format.

Keep these invariants:

- Keep the frontmatter shape and the skill `name` intact.
- Keep all seven stages and their completion conditions; add stages rather than deleting them.
- Keep the quality gates and failure modes that make the skill reviewable.

## Mousai Atelier

Mousai Atelier is a set of ten independent, auto-triggering Agent Skills. Each folder installs and ships on its own; use only the ones you need.

| # | Skill | What it delivers |
|---|---|---|
| 01 | [**Aeolus Reel** (this project)](https://github.com/dirty1234dirty-dev/aeolus-reel) | Shot tables, style locks, video prompts, edit QA |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D playable slice, sprites, level pacing, balance |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | Literature review, reading cards, drafts, review replies |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | Figure contracts, journal-style figures, editable PPTX |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | Topics, research, long-form drafts, de-AI editing |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | Posters, infographics, decks, logos, article layout |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | Character sheets, style distillation, batch QC |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | Change plans, merge triage, diagrams, PR summaries |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush routes, checklists, handoff |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md, triggers, routing tests, evaluation, maintenance |

<!-- community:start -->
## Contributors and community

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/aeolus-reel/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/aeolus-reel&max=100&columns=14" alt="Aeolus Reel contributors" />
  </a>
</p>

[Full contributor list](https://github.com/dirty1234dirty-dev/aeolus-reel/graphs/contributors) · [Series contributors wall](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

This skill is polished by its community: trigger bug reports, extra examples, and documentation fixes all make it more reliable.

- [Contributing](CONTRIBUTING.md): bug reports, documentation fixes, examples, and pull requests
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional and welcoming
- [Security policy](SECURITY.md): report vulnerabilities privately, never in a public issue
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, sponsor the project
- [Discussions](https://github.com/dirty1234dirty-dev/aeolus-reel/discussions): ask questions, share usage, vote on the roadmap

If this project saves you time, star it, share it with someone who needs it, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

## License

AGPL-3.0. See [LICENSE](LICENSE). You may use, modify, and redistribute this skill under the GNU Affero General Public License v3.0; if you make a modified version available over a network, you must offer its corresponding source.

## Made by OLITHM

[OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=aeolus-reel) builds agent skills, LLM tooling, and cross-platform software. Visit [olithm.com](https://olithm.com/) for products, services, and support.

If this skill saves you time, star the repository or share it with someone who needs it.

---

## Star history

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/aeolus-reel&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/aeolus-reel&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/aeolus-reel&type=Date" alt="Star history of aeolus-reel" width="600">
    </picture>
  </a>
</p>

<details>
<summary>🔎 關鍵詞 / Keywords：動畫 Agent Skill · 分鏡 · 鏡頭表 · AI 影片提示詞（點開展開）</summary>

**繁中**：動畫技能、動畫 Agent Skill、分鏡、鏡頭表、運鏡復刻、AI 影片提示詞、影片生成提示詞、動效節奏、解說動畫、短片成片、成片 QA、剪輯節奏診斷、motion graphics 導演

**English**: animation agent skill · storyboard skill · shot table · camera movement replication · AI video generation prompts · motion graphics pacing · explainer animation · short video · edit pacing QA

</details>
