# Vintage Dossier — Experience & Self-Learning Log

> **Purpose**: Persistent memory for AI agents producing Vintage Dossier videos.
> Read this file at **Stage 0 (Startup)** before planning any video, and append new lessons at **Stage 8 (Revisions & Finalization)** whenever a revision, QA catch, technical quirk, or standout creative win occurs.
> When a category exceeds ~20 entries, distill recurring insights into **Golden Rules** below.

---

## 1. Golden Rules (Distilled Active Best Practices)

### Visual & Camera
- **Always use `MapBase` + `make_map.py`** for new videos (do not hardcode map projections like `_example-ww2/World.tsx` did before `MapBase` existed).
- **Keep ≥ 600 px separation** between photo print clusters and map sheets in world space so camera glides feel like physical travel across the desk.
- **Shrink-aside anticipation**: Start shrinking and sliding the current `WPrint` ~0.8–1.0 s *before* the next print drops in, paired with a slight camera pull-back (`z ~ 0.8`).
- **No late arrivals**: Never spawn a new visual element within the last `0.9 s` before the camera leaves a location.
- **Hooks before early return**: In every Remotion React component, call `useSec()` / `useProg()` / `useCurrentFrame()` *before* any `if (...) return null;` to avoid React Error #310.

### Audio & Sync
- **Single source of truth**: Put all `type`, `roll`, `draw`, `hit`, `drop`, `icon`, `focus`, and `sfx` timestamps in `timeline.json` (seconds) so both Remotion and `mix.py` stay locked to the exact same frame.
- **Pre-roll motion SFX**: Trigger `whip` and `paper` SFX `0.03–0.08 s` *before* the visual glide/drop starts so motion feels snappy.
- **Never claim to hear audio**: Always inspect loudness via `ffmpeg -af loudnorm=print_format=summary` (target `-16..-18 LUFS`, peak `< -1 dBTP`) and explicitly ask the user to judge SFX balance by ear.

### Technical & Cross-Platform
- **Windows compatibility (`align.py`)**: `00-setup/tools/voice/align.py` writes a temporary 16 kHz WAV to `/tmp/_al16.wav`. On native Windows (outside WSL), replace `/tmp/_al16.wav` with `os.path.join(tempfile.gettempdir(), '_al16.wav')`.
- **Non-English voiceovers**: `pocketsphinx` in `align.py` uses `en-us` models and an ASCII regex `[A-Za-z0-9]`. For Vietnamese/Urdu/other languages, use a multilingual aligner (e.g., WhisperX / `faster-whisper`) or the silence-segment proportional fallback, and warn the user if sync is approximate.
- **Verify GeoJSON country names**: Historical basemap `NAME` fields reflect the chosen era (e.g., `"USSR"`, `"British Raj"`, `"Czecho-Slovakia"`). Always read the stdout of `make_map.py` before wiring `CountryFocus`.

---

## 2. Experience Entries (Chronological Log)

Format:
```markdown
- **[YYYY-MM-DD | <slug> | <category: Visual|Camera|Sync|Audio|Script|Assets|Pipeline>]**
  - **Observation**: What happened (user feedback, QA catch, or creative win).
  - **Root Cause**: Why it happened.
  - **Rule for Future Videos**: Concrete adjustment to apply automatically.
```

### Baseline Calibration Entries (from `_example-ww2` & Pack Audit)
- **[2026-11-30 | _example-ww2 | Camera]**
  - **Observation**: Arcing the camera out (`z: 0.55`, `r: -2°`) while moving from desk prints onto the 1938 map sheet creates strong spatial continuity without needing a hard cut.
  - **Root Cause**: Combining pull-back + subtle roll + velocity-based motion blur (`WorldCam`) mimics a real overhead rostrum camera.
  - **Rule for Future Videos**: Use a 3-keyframe arc `(leave, z≈1) -> (midpoint, z 0.55–0.7, roll ±1–2°) -> (target, z 1.4–1.7)` whenever transitioning from prints to a map.

- **[2026-11-30 | _example-ww2 | Audio]**
  - **Observation**: Deriving typewriter key clicks and counter roll ticks directly from `timeline.json` in `mix.py` eliminates manual SFX drift.
  - **Root Cause**: `mix.py` iterates `ev` keys (`kind: "type"` and `kind: "roll"`) with subtle timing/gain jitter (`±6 ms`, `±2 dB`).
  - **Rule for Future Videos**: Always define every typewriter label and rolling number as an event in `timeline.json` rather than hardcoding text/times only in TSX.

- **[2026-11-30 | pack-audit | Pipeline]**
  - **Observation**: Running `setup.sh` or `align.py` on native Windows fails on Linux-only paths/commands (`/tmp/_al16.wav`, `nproc`, `free -m`, `/opt/pw-browsers`).
  - **Root Cause**: Scripts were authored for Linux cloud containers.
  - **Rule for Future Videos**: On Windows, run bash scripts via Git Bash/WSL or run `python` + `npx remotion` directly, and patch `/tmp` paths to `tempfile.gettempdir()`.

---

## 3. High-Performing Creative Recipes & Prompt Patterns

*(Append winning AI image prompts, composition pairings, and pacing notes here after each completed video.)*

- **1930s–40s Archival Print Prompt**:
  `Authentic 1930s black-and-white press photograph of [scene], grainy film stock, soft focus, light scratches and dust, documentary realism, natural light, muted contrast, no text, no watermark, no modern objects, 3:2 aspect ratio`
- **1970s–90s Faded Colour Prompt**:
  `Authentic 1980s 35mm colour press photograph of [scene], slightly faded Kodachrome palette, natural film grain, candid documentary framing, no text, no watermark, 3:2 aspect ratio`
