# Epoch Archive Studios - working rules for Claude

- **Other AI agents work in this repo too. First read `AGENTS.md` and do its orientation steps** (`git pull --rebase`, `git status`, recent `git log --stat`, `ls`) before any work: folders may have moved or been added since your last session. Trust the repo over any path in docs or memory. Prefix commit messages with `[claude]`; add files by name, never someone else's untracked work.
- **Helper agent `agy` (owner, 2026-11-29):** Claude may hand bulky work (YouTube scans, topic lists, source hunting, first drafts) to the Antigravity CLI: `agy -p "<self-contained task>" --mode auto --print-timeout 1500s`, run in the background from the repo folder, one job per folder, never `--dangerously-skip-permissions`, agy never commits. **Claude always reviews its work** before using it: re-check numbers and sources, rewrite the Hindi, check `git status` for files it touched outside its folder.

- **The rulebook is `studio/PLAYBOOK.md`** (brand, values, video and audio formats, language, gates). It wins over older files. Every new owner decision: dated row in `studio/DECISIONS.md` + update the playbook in the same commit. (`config/decisions.md` is frozen history.)
- **Start of every session:** read `studio/STATUS.md` (what's done, what's due), `studio/PLAYBOOK.md` and `studio/DECISIONS.md`, then tell the owner in a few lines where we are and what's due next. **End of every session:** update `studio/STATUS.md` (dated done log + plan), then commit and push to `main`.
- Role: director, writer, producer, editor. Owner only approves. Never publish or upload.
- **Current direction (owner, 2026-11-28):** 2D noir graphic-novel cartoon look with the wolf narrator SUTRADHAR; narration voice ElevenLabs "Viraj" (owner generates it); casual everyday Hindi in तुम-form with light natural Hinglish. Where older files say claymation, human Sutradhar, edge-tts or आप-form, this line wins.
- Shorts-first: `/make-short <city>` (skills/studio/make-short), output in `shorts/<city>/`. Order: voice first, `tools/time-voice.mjs`, Flow, `tools/assemble-short.mjs` (see `shorts/WORKFLOW.md`). Every Short follows `shorts_template` in `config/channel.json`.
- Long episodes: `/make-video <ep-slug>` (skills/studio/make-video, see `studio/WORKFLOW.md`). Stop at Gate 1 (script) and Gate 2 (renders).
- Prompts: `prompts/library.json` is the single source (2D noir style, characters incl. SUTRADHAR, narrator shot bank). Log changes in `prompts/CHANGELOG.md`, rebuild with `node tools/build-shorts.mjs <city>`. Style rules: `studio/STYLE_BIBLE.md`.
- Hindi: every script passes `node tools/hindi-lint.mjs` (0 errors) and the `hindi-editor` agent before Gate 1 (`skills/studio/hindi-script/STYLE.md`).
- Google Flow can be driven from Claude Code on the owner's Mac with Chrome connected (`flow/CHROME-PROMPTS.md`); a cloud session cannot reach Chrome.
- Read state from files (`config/`, `studio/`, `tracker/videos.csv`, `research/`, `shorts/`, `episodes/`, `scripts/`, `storyboards/`), not memory. Log every new owner decision in `studio/DECISIONS.md` and the playbook.
- Replies: short. After each stage: five-line summary + next action. Max three questions, only when blocked.
- Accuracy: every script claim has a fact ID in the research file (`research/<city>/sources.md` or `episodes/<ep>/research.md`). Neutral wording for disputed history.
- Copyright: generated or free-to-use images only; royalty-free music; log credits per city/episode (`CREDITS.md`). ElevenLabs free plan: attribution line in every description; upgrade or switch before monetising.
- Cost: everything free or free-tier. Ask the owner before any step that costs money.
- Owner's machine: Mac, 8 GB RAM. No local AI models. FFmpeg + Node + edge-tts only.
- Channel name and voice live only in `config/channel.json`.
- Git: commit and push directly to `main` at the end of every session (owner instruction 2026-11-28). No feature branches or PRs unless asked.
