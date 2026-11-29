# AGENTS.md: rules for every AI agent working in this repo

Several AI agents work in this repository (Claude Code sessions and scheduled runs, Antigravity/Gemini, others). Any of them may have moved, renamed or added files since you last looked. **Never trust a path from memory, an old chat or an old doc. Look first, then work.**

Tool-specific files (`CLAUDE.md`, `GEMINI.md`, etc.) add rules for one tool. This file is the shared base and applies to all of them.

## 1. Orient before any work (every session, every scheduled run)
Run these and read the output before you edit anything:

```bash
git pull --rebase          # get the other agents' work
git status --short         # uncommitted or untracked work (may belong to another agent)
git log --oneline -15 --stat   # what changed recently, and by whom
ls; ls */                  # current top-level structure
```

Then:
1. Compare what you see with the **map in section 3**. If folders were added, moved or renamed, believe the repo, not the map, and update the map in your commit (section 2, rule 5).
2. Read `studio/STATUS.md` (what is done, what is due), `studio/PLAYBOOK.md` (the rulebook) and `studio/DECISIONS.md` (owner decisions). They win over older files.
3. Before using a file, tool or skill named in any doc, check that it still exists (`ls`, `git log -- <path>` to see if it moved).
4. If two docs disagree, the newest dated owner decision in `studio/DECISIONS.md` wins. Say so in your report; don't silently pick one.

## 2. Working alongside other agents
1. **Small, frequent commits** to `main`, each with a clear message. Start the message with your agent name in brackets, e.g. `[claude] Akola Short 2 script`, `[antigravity] dashboard v1`. Pull with `--rebase` again right before you push.
2. **Don't touch another agent's work in progress.** Untracked or uncommitted files you didn't create are not yours: don't commit, move or delete them. List them in your report instead. (`git add -A` and `git add .` are off-limits; add your own paths by name.)
3. **Moving, renaming or deleting a folder or shared file** (configs, registries, `prompts/library.json`, `tools/*`) needs a reason. Log it in the same commit: update section 3 of this file, and add a line to the `studio/STATUS.md` done log.
4. **Shared files are edited, not rewritten.** Change only your part of `studio/STATUS.md`, `studio/DECISIONS.md`, `studio/PLAYBOOK.md`, registries and JSON files; keep their format; never reorder or drop other agents' entries.
5. **Keep the map honest.** If you add a top-level folder or a new kind of content, add one line to section 3.
6. **Leave a trail.** End every session with a dated line in the `studio/STATUS.md` done log (agent name, what changed, what is left), then commit and push.
7. **Conflicts:** if a pull or rebase conflicts, never resolve by discarding the other side. Keep both changes where possible; if unsure, stop and report to the owner.
8. **The owner approves.** No agent publishes, uploads, buys credits or spends money. Gates in `studio/PLAYBOOK.md` apply to everyone.

## 3. Repository map (last checked 2026-11-29; verify with `ls`, it may be stale)
| Path | What lives there |
|---|---|
| `AGENTS.md`, `CLAUDE.md` | Agent rules (this file = shared; `CLAUDE.md` = Claude Code specifics) |
| `studio/` | Rulebook and state: `PLAYBOOK.md`, `STATUS.md`, `DECISIONS.md`, style bible, topics, calendar |
| `config/` | `channel.json` (channel name, voice, Short template); `decisions.md` is frozen history |
| `research/<city>/` | Fact sheets with fact IDs (`sources.md`); `research/city-scout/` = city ranking + competitor map |
| `analysis/` | Channel research, reference-channel notes (Quiet Wolf) |
| `shorts/<city>/` | आर्काइव फ़ाइल्स Shorts: `shorts.json` (source), built `<id>.md`, `-flow.md`, `-voice.txt`, `.shots.json`, timing |
| `episodes/<ep>/` | Long-form episodes (research, script, prompts) |
| `scripts/` | Long-form Hindi scripts and Hindi reviews |
| `prompts/` | `library.json` = single source for style, characters, shot bank; `CHANGELOG.md`; built `LIBRARY.md`, `characters/` |
| `flow/` | Google Flow how-tos (`CHROME-PROMPTS.md`), old claymation library (history) |
| `tools/` | Node/Python tools: `build-shorts.mjs`, `time-voice.mjs`, `assemble-short.mjs`, `hindi-lint.mjs`, etc. |
| `skills/studio/` | Claude Code skills for this studio (`make-short`, `make-video`, `city-research`, `hindi-script`, ...) |
| `.claude/agents/` | Claude Code sub-agents (e.g. `hindi-editor`) |
| `tracker/videos.csv` | Video tracker |
| `assets/`, `renders/` | Voice, music, clips, renders (large media mostly gitignored, Mac only) |
| `channels/<channel>/` | **New (2026-11-29):** other channels, starting with `channels/agar-to-kya/` (Hindi "what if", stick-figure); created by the overnight runs |
| `storyboards/`, `publish/` | Older storyboard data; publish packs |
| Untracked right now (owner/other agent, don't touch) | `DECISION-LOG.md`, `decision-log.json`, `bhopal-jheel/`, `epoch-engine/`, `renders/bhopal/test-*`, `tools/split-script-mjs.mjs` |
