# Vintage Dossier — AI Documentary Video Production Pack

> **Mô tả (Tiếng Việt):** Bộ công cụ, Master Prompt và hệ thống AI Skill hoàn chỉnh để tự động hóa sản xuất video tài liệu YouTube phong cách **Vintage Dossier** (hồ sơ lưu trữ cổ điển, không gian bàn làm việc 2.5D liên tục, bản đồ lịch sử sống động, đồng bộ khung hình theo từng từ giọng đọc bằng Remotion + Python + FFmpeg). Tích hợp **cơ chế AI tự học & tích luỹ kinh nghiệm** (`_ledger.md` + `_experience.md`) giúp AI rút kinh nghiệm sau mỗi video và ngày càng làm tốt hơn.

A complete, code-driven YouTube documentary production system (built on **Remotion + React + TypeScript + Python + FFmpeg**) designed so an AI agent can research, script, synchronize, animate, mix SFX, QA, and render **Vintage Dossier** videos end-to-end — while **learning and accumulating experience** after every video.

> **Style**: Dark archival desk in one continuous 2.5D space. Physical archival photo prints drop onto the desk with red pins, typewriter labels on black redaction tape, hand-drawn red-pen circles, red evidence strings, rubber stamps, historical-border maps with glowing nations and animated war/case icons, and a smooth gliding camera with motion blur.

---

## Key Features

- **Autonomous Bootstrap + Strict 8-Stage Gate**: One copy-paste prompt ([BOOTSTRAP-PROMPT.md](BOOTSTRAP-PROMPT.md)) sets up the environment, verifies rendering visually, and walks step-by-step through Topics → Research → Length → Script → Asset List → Collection → Build → Revisions.
- **Voice-Driven Frame-Accurate Sync**: Word-level forced alignment (`pocketsphinx`) drives `timeline.json`, which acts as the single source of truth for both Remotion animations and procedural SFX mixing.
- **100% Procedural Craft**:
  - Textures (`desk.jpg`, `paper.jpg`, `mapplate.jpg`, `grain0-3.png`) generated via fBm noise with per-video seeds.
  - Full archival SFX library synthesized in Python (`make_sfx_dossier.py`) — typewriter keys, carriage bell, paper slides, whips, stamps, pen scratches, strings, projector loop, planes, tanks, explosions.
  - Historical borders (1700–2010) projected from `historical-basemaps` GeoJSON into SVG plates.
- **Anti-Template + Self-Learning Memory**:
  - [`02-videos/_ledger.md`](02-videos/_ledger.md): Tracks topics, desk seeds, camera paths, and composition grammars so no two videos feel templated.
  - [`02-videos/_experience.md`](02-videos/_experience.md): Captures revision feedback, QA catches, technical fixes, and winning creative recipes at Stage 8 so the AI gets measurably better with every video.

---

## Repository Structure

```text
VintageDossier-Pack/
├── README.md                         # Overview & GitHub guide
├── BOOTSTRAP-PROMPT.md               # Copy-paste kickoff prompt (from Extraction Master Prompt.docx)
├── MASTER-PROMPT.md                  # Full 8-stage production contract + Style Bible
├── CLAUDE.md                         # Concise agent rules & memory pointers
├── START-HERE.md                     # Quick-start guide for creators
├── .claude/skills/
│   ├── vintage-dossier/SKILL.md      # ★ Master orchestrator + Self-Learning skill
│   ├── dossier-script/SKILL.md       # Stages 1–5: topics, research, script, asset list
│   ├── dossier-pipeline/SKILL.md     # Stage 7: voice prep, alignment, Remotion build, QA, render
│   ├── dossier-voice-sync/SKILL.md   # Word-level sync & timeline.json rules
│   ├── dossier-style/SKILL.md        # Locked visual/motion/sound rules & bans
│   └── dossier-creative-toolkit/     # Component catalogue (kit.tsx) + genre recipes
├── 00-setup/
│   ├── setup.sh                      # 7-step idempotent setup & self-test
│   ├── engine/                       # Remotion 4 + React 18 + TypeScript project
│   │   └── src/styles/dossier/       # tokens.ts + kit.tsx (WorldCam, WPrint, MapBase, icons...)
│   └── tools/                        # Python & Bash pipeline tools (trim, align, mix, maps, QA, render)
├── 01-assets/                        # Downloaded historical basemaps & shared assets
├── 02-videos/
│   ├── _ledger.md                    # Anti-template ledger
│   ├── _experience.md                # ★ Self-learning & experience accumulation log
│   └── _example-ww2/                 # Approved calibration reference (World.tsx, timeline.json, words.json)
└── 99-exports/                       # Final rendered MP4s, trimmed voiceovers, credits
```

---

## Quick Start

1. Clone this repository (or attach it to your AI coding agent: Claude Code, Antigravity, Cursor, Codex, etc.).
2. Open **[BOOTSTRAP-PROMPT.md](BOOTSTRAP-PROMPT.md)** and paste the kickoff prompt into a new chat.
3. The AI will automatically:
   - Read all contracts, skills, `_ledger.md`, and `_experience.md`
   - Run `bash 00-setup/setup.sh` and visually verify `99-exports/selftest.jpg`
   - Report render speed & 10-minute video estimate
   - Present **Stage 1 (10 topic ideas)** and pause for your selection
4. Follow the stage gate (`next` / topic choice / changes), provide your voiceover + requested images at Stage 6, and type **`start`** at Stage 7.

---

## How the AI Learns Across Videos

After every video (Stage 8), the agent updates two persistent memory files:
1. **`02-videos/_ledger.md`** — logs every chapter's composition grammar, camera path, desk seed, and topic to prevent repetition.
2. **`02-videos/_experience.md`** — logs concrete lessons from user revisions, QA catches, and technical discoveries, distilling recurring patterns into **Golden Rules** that are loaded automatically at Stage 0 of the next video.

Commit both files back to GitHub after each finished project to build a growing institutional memory for your channel.

---

## Credits & Attribution

- Historical borders: [`historical-basemaps`](https://github.com/aourednik/historical-basemaps) by André Ourednik.
- Fonts: `@fontsource/courier-prime` and `@fontsource/libre-baskerville`.
- Video engine: [Remotion](https://www.remotion.dev/).
