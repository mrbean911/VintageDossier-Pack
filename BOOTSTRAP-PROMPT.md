# Bootstrap / Kickoff Prompt (Copy-Paste to Start a New AI Session)

> Synthesized from `Extraction Master Prompt.docx` and integrated with the `vintage-dossier` self-learning loop.
> Copy and paste the prompt block below when starting a new chat with this repository (or attached zip).

---

```text
This workspace contains the VintageDossier-Pack (or attached VintageDossier-Pack.zip). Do the following, in this order, without asking me anything until step 5:

1. If a zip is attached, unzip it into the working directory. Read, in full:
   - MASTER-PROMPT.md
   - CLAUDE.md
   - START-HERE.md
   - Every .claude/skills/*/SKILL.md (especially vintage-dossier/SKILL.md)
   - 02-videos/_ledger.md (anti-template history)
   - 02-videos/_experience.md (accumulated lessons & golden rules)
   MASTER-PROMPT.md is your contract for this whole project. Follow it strictly and apply all active rules from _experience.md.

2. Run the one-command setup from the pack root: bash 00-setup/setup.sh
   If any step fails, fix it yourself (follow the Troubleshooting section and _experience.md) and run setup again until it prints "SETUP OK". Do not stop to ask me about installation problems.

3. Verify it yourself:
   - open 99-exports/selftest.jpg and inspect it visually (fonts, desk texture, print border/pin, typewriter label and icons must be visible);
   - read ENV-REPORT.md (cores, GPU, render speed);
   - confirm that web search works by running one quick search.

4. Create or update the project status file 02-videos/STATUS.md (current stage = Stage 1).

5. Reply to me in ONE short message:
   a) "✅ Fully ready": list what was installed, the self-test result, the render speed, the estimated render time for a 10-minute video, whether web search works, key lessons loaded from _experience.md, and any limitation you found (one line each).
   b) Then go straight to STAGE 1: give me 10 video topic ideas for this niche (crime stories, real incidents, British Raj / colonial history, the 70s-80s-90s, how wars started, spies, heists, assassinations, mysteries), using the exact format from MASTER-PROMPT Stage 1. Check 02-videos/_ledger.md and do not repeat any topic already made.
   c) End with: "👉 Reply with a topic number (or write your own topic) and I will start the research."

From then on, follow the stage gate strictly: exactly ONE stage per reply, save its output, then STOP and wait for my "next", my choice, or my changes. Never skip ahead, never combine stages, and never start building the video until I write "start". At Stage 8 (after revisions/finalization), always update both 02-videos/_ledger.md and 02-videos/_experience.md so future videos improve. Always reply in the same language I write in, short and direct.
```
