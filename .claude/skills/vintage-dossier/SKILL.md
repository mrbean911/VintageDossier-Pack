---
name: vintage-dossier
description: Master skill for producing Vintage Dossier documentary videos end-to-end (Bootstrap -> Topics -> Research -> Script -> Assets -> Sync -> Remotion Build -> QA -> Render) with an integrated self-learning experience loop so the AI improves with every video.
---

# Vintage Dossier — Master Production & Self-Learning Skill

This skill synthesizes the complete **Vintage Dossier** documentary production system:
- **Bootstrap Protocol** (from `BOOTSTRAP-PROMPT.md` / `Extraction Master Prompt.docx`)
- **8-Stage Production Contract** (`MASTER-PROMPT.md`)
- **Modular Sub-Skills**: `dossier-script`, `dossier-style`, `dossier-voice-sync`, `dossier-creative-toolkit`, `dossier-pipeline`
- **Continuous Learning System** (`02-videos/_ledger.md` + `02-videos/_experience.md`)

---

## 1. Core Philosophy & Architecture

A Vintage Dossier video is **not a slideshow**. It is a tactile, continuous physical desk space rendered programmatically in **Remotion (React + TypeScript)** and synchronized frame-accurately to spoken narration:

1. **Voice is the Master Clock**: Every visual entrance, typewriter character, camera glide, and SFX trigger derives from word-level timestamps (`frame = round(sec * 30)`). `timeline.json` is the single source of truth shared by Remotion and `mix.py`.
2. **One Continuous World per Chapter**: Elements sit at fixed coordinates on a ~5000×3000 px archival desk. Instead of hard cuts, the camera glides (`WorldCam` with velocity-based motion blur), pulls back, arcs onto historical maps, and pushes in on new prints while old prints shrink aside.
3. **100% Procedural Craft**: Textures (`make_textures.py`), archival SFX (`make_sfx_dossier.py`), fonts (`@fontsource`), and historical vector borders (`make_map.py`) require zero external paid assets.
4. **Strict Stage Gate**: Execute **one stage per turn**, save deliverables to `02-videos/<slug>/`, update `STATUS.md`, then **STOP** and wait for user approval.
5. **Compounding Intelligence**: Every video updates both `_ledger.md` (what was used, to prevent repetition) and `_experience.md` (what worked, what failed, and how to do better next time).

---

## 2. Bootstrap Sequence (Autonomous Startup — Steps 1 to 5)

When starting a fresh session with this pack, execute Steps 1–5 **without stopping to ask questions**:

1. **Ingest Context**: Read in full:
   - `MASTER-PROMPT.md`, `CLAUDE.md`, `START-HERE.md`
   - All `.claude/skills/*/SKILL.md`
   - `02-videos/_ledger.md` (anti-template history)
   - `02-videos/_experience.md` (accumulated lessons & pitfalls)
2. **Setup Environment**: Run `bash 00-setup/setup.sh` from the pack root (or Windows equivalent if running natively on Windows — see Section 6). If any step fails, diagnose and fix autonomously until `SETUP OK`.
3. **Self-Verify**:
   - Visually inspect `99-exports/selftest.jpg` (verify fonts, desk texture, print border/pin, typewriter label, icons).
   - Read `ENV-REPORT.md` (CPU cores, GPU, `render_s_per_frame`).
   - Run one quick web search to confirm live research capability.
4. **Initialize State**: Create/update `02-videos/STATUS.md` with `current_stage: Stage 1`.
5. **Report & Launch Stage 1** in one concise message (in the user's language):
   - `✅ Fully ready` + 1-line summary each: installed stack, self-test visual check, render speed, 10-min render estimate, web search status, and any limitations found.
   - Immediately present **Stage 1 (10 numbered topic ideas)** checked against `_ledger.md`.
   - End with: `👉 Reply with a topic number (or write your own topic) and I will start the research.`

---

## 3. Production Pipeline Summary (Stages 1–8)

| Stage | Sub-Skill | Key Outputs (`02-videos/<slug>/`) | Gate Condition |
|---|---|---|---|
| **1. Topics** | `dossier-script` | 10 niche ideas (no repeats from `_ledger.md`) | User picks # or custom topic |
| **2. Research** | `dossier-script` | `research.md` (timeline + lon/lat, people, sourced numbers, disputed facts) | User approves |
| **3. Length** | `dossier-script` | Duration menu (2–20 min) + exact render-time estimate from `ENV-REPORT.md` | User picks duration |
| **4. Script** | `dossier-script` | `script.md` (~150 wpm, cold open ≤ 10s, visual hook every 20–30s) + `script_spoken.txt` | User approves |
| **5. Asset List** | `dossier-script` | `assets.md` split into **A** (AI builds), **B** (Web download + search queries), **C** (AI-gen atmosphere prompts), **D** (VO guide) | User approves |
| **6. Collect** | — | Unzip into `in/`, verify resolution (warn < 800 px), report ✅/❌ checklist | User writes **"start"** |
| **7. Build** | `dossier-pipeline`, `dossier-voice-sync`, `dossier-style`, `dossier-creative-toolkit` | `vo/words.json`, `plan.md`, Remotion `Chapter*.tsx`, `timeline.json`, `mix.wav`, QA stills/sheets, chunked MP4 in `99-exports/` | Deliver MP4 + trimmed VO + credits |
| **8. Revisions & Learn** | `vintage-dossier` | Targeted chunk re-render + **update `_ledger.md` and `_experience.md`** | User confirms final |

---

## 4. Visual, Motion & Audio Rules (Quick Reference)

- **Canvas**: 1920×1080, 30 fps, H.264 + AAC, duration = trimmed VO + 1.0 s tail.
- **Palette**: Desk `#15120f`, Paper `#e6dcc6`, Ink `#1d1914`, Tape `#0e0c0a` / `#efe6d2`, **Single Accent Red** `#b8262b`. Map nation tints: aggressor `168,44,40`, defender `58,108,168`, ally `64,138,84`, neutral `196,160,70`.
- **Hard Bans**: No hard-cut slideshows, no raw unframed photos, no neon/modern gradients, no emojis, no glitch transitions, no music beds, no subtitles/captions (only typewriter labels/dates), no cartoon people, no gore.
- **Timing & Motion**:
  - Print drop spring: `{ damping: 15, stiffness: 140, mass: 0.9 }`
  - Camera glide: `0.5–0.9 s`, `easeInOut (0.65, 0, 0.35, 1)`, mid-point pull-back `z 0.55–0.8`, roll `±1–2°`, continuous slow push `3–7 %/beat`.
  - No new element in the last `0.9 s` before camera leaves a spot.
  - Minimum `36 px` clearance between labels/elements; nothing clipped at frame edges.
- **Audio Mix**: Voice is loudest; final loudness `-16..-18 LUFS`, true peak `< -1 dBTP`. Projector bed `-27 dB`, keys `-17 dB`, paper `-14..-17 dB`, whip `-13..-19 dB`, pen/string `-15 dB`, stamp `-9..-14 dB`, boom `-8 dB`. Never claim to "hear" audio—verify by loudness/peak metrics and ask user to judge levels.

---

## 5. Self-Learning & Experience Accumulation Protocol

To ensure the AI **learns and compounds skill** across videos instead of repeating mistakes:

### A. Before Starting Any New Video (Read Phase)
1. Read `02-videos/_ledger.md` to avoid reusing recent topics, desk seeds, camera paths, or grammar sequences.
2. Read `02-videos/_experience.md` and actively apply every rule under **Active Best Practices** and **Known Pitfalls**.

### B. During Stage 7 QA & Stage 8 Revisions (Capture Phase)
Whenever any of the following occurs, log a concise entry in `02-videos/_experience.md`:
- **User Revision Request**: Why did the user ask for a change at `mm:ss`? (e.g., label too fast, camera glide too abrupt, SFX too loud, photo framing off). Convert it into a reusable rule.
- **QA Still / Contact Sheet Catch**: Overlaps, clipped edges, wrong country name in GeoJSON, empty desk > 0.5 s.
- **Technical / Pipeline Friction**: Alignment mismatches (`spoken.json` patterns), basemap naming quirks, OS-specific fixes, render speed optimizations.
- **What Worked Exceptionally Well**: High-impact composition combinations, camera arcs, or AI image prompt phrasing that matched the archival aesthetic seamlessly.

### C. Entry Format for `02-videos/_experience.md`
```markdown
- **[YYYY-MM-DD | <slug> | <category>]**
  - **Observation**: What happened (user feedback, QA catch, or win).
  - **Root Cause**: Why it happened.
  - **Rule for Future Videos**: Concrete, actionable adjustment to apply automatically next time.
```

### D. Periodic Distillation
Once `_experience.md` exceeds ~20 entries, distill repeated patterns into the **Golden Rules** section at the top of `_experience.md` so future sessions absorb the highest-leverage lessons immediately.

---

## 6. Cross-Platform & Multilingual Notes

- **Windows Native Environments**:
  - `align.py` uses `/tmp/_al16.wav` by default; on Windows use Python's `tempfile.gettempdir()` instead of `/tmp`.
  - Shell scripts (`.sh`) require Git Bash or WSL; otherwise run the underlying `python3` / `npx remotion` / `ffmpeg` commands directly.
- **Non-English Narration (e.g., Vietnamese, Urdu, Hindi)**:
  - `pocketsphinx` ships with `en-us` acoustic models and ASCII regex. For non-English voiceovers, either use a multilingual forced aligner (e.g., WhisperX / `faster-whisper` word timestamps) or fall back to silence-segment proportional alignment and notify the user.
  - Verify diacritic support in `@fontsource/courier-prime` and `@fontsource/libre-baskerville` before rendering non-ASCII typewriter labels.
