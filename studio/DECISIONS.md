# Owner decisions log
Newest at the bottom. The file named in each row has the detail. Claude reads this before any new stage.

| # | Date | Decision | Detail in |
|---|---|---|---|
| 1 | 2026-11-27 | Remove Remotion completely. No local render engine | `studio/REMOTION_REMOVAL.md` |
| 2 | 2026-11-27 | Reference channel: Quiet Wolf. Copy the format, not their scripts, characters or titles | `analysis/quiet-wolf.md` |
| 3 | 2026-11-27 | Google Flow makes everything: picture + Hindi voice + SFX. Owner stitches in Flow Scenebuilder. No ffmpeg assembly | `studio/WORKFLOW.md` |
| 4 | 2026-11-27 | Flow model: **Veo 3.1 Lite**, 8 s, x1 (10 credits/clip). Owner has Google AI Pro | `studio/FLOW_CREDITS.md` |
| 5 | 2026-11-27 | YPP goal: the new rule from Feb 1, 2027 (1,000 subs + 8,000 watch hours or 20M Shorts views). Pre-Feb entry is a stretch | `studio/MONETIZATION.md` |
| 6 | 2026-11-27 | Cadence: 4 Shorts/week + 1 long every 2 weeks. **Current focus: perfect one Short first** | `studio/FORMAT.md`, `studio/CALENDAR.md` |
| 7 | 2026-11-27 | Art style: Quiet Wolf style family, a **2D noir graphic-novel cartoon** (not claymation) | `studio/STYLE_BIBLE.md` §1 |
| 8 | 2026-11-27 | **Main character for every video: Sutradhar, an Indian Bengal fox** (kurta, red Nehru waistcoat, spectacles, satchel). Supporting animals change per video | `studio/STYLE_BIBLE.md` §3, `episodes/<ep>/cast.md` |
| 9 | 2026-11-27 | No single-finger gestures (AI renders a middle finger). Open paws or point with a prop | `studio/STYLE_BIBLE.md` §7b |
| 10 | 2026-11-27 | Voice: Flow's own voice (edge-tts Madhur rejected). **Heavy, soft, calm, brisk (~3 words/s)** | `config/channel.json` → voice |
| 11 | 2026-11-27 | Lines fill 6–7 s of each 8 s clip (14–18 words). Shorts 45–55 s and conclusive: no gap in the cause → effect chain | `skills/studio/hindi-script/SKILL.md` |
| 12 | 2026-11-27 | Scope: **world history in Hindi** (cities → wars → leaders/strategy → data → empires), not only India | `studio/VISION.md` |
| 13 | 2026-11-27 | Brand: channel **Epoch Archive**, spoken as **आर्काइव फ़ाइल्स**. Format **असली सीन**. Continuous numbering **फ़ाइल 001…**. Playlists instead of separate series | `studio/VISION.md` |
| 14 | 2026-11-27 | Tone: **Gen Z, casual तुम-form Hindi**, light Hinglish. Fixed lines: welcome, "पर असली सीन तो अब शुरू होता है!", end "अगली फ़ाइल किसकी खुलेगी, देखना है? तो फ़ॉलो करना मत भूलना!" (reusable clip) | `studio/VISION.md` |
| 15 | 2026-11-27 | फ़ाइल 001 = Bhopal Short "भोपाल की गुम झील का असली सीन" (Hoshang Shah story → विवादित) | `episodes/ep01-bhopal-jheel/shorts/sh01-30-saal/` |
| 16 | 2026-11-27 | Play safe for फ़ाइल 001: one shot per clip as written. Multi-shot timestamped prompts (2–3 cuts per 8 s clip) to be tried later | this log |
| 17 | 2026-11-27 | Main character changed from fox to **Sutradhar, an Indian grey wolf with attitude** (smug know-it-all smirk, peers over low brass spectacles; maroon bandhgala, cream kurta, indigo angavastram, satchel; no Western attire). Kept visually distinct from Quiet Wolf's mascot | `studio/STYLE_BIBLE.md` §3, `studio/ref/README.md` |
| 18 | 2026-11-27 | Keep Flow's native voice for now despite clip-to-clip drift. Fallback later: separate fixed TTS voice + join step (Gemini TTS first to test) | this log |
| 19 | 2026-11-27 | Sultan close-up approved. Wolf: attitude approved; add WOLF BUILD line so he reads as a wolf, not a fox | `studio/ref/README.md` |
| 20 | 2026-11-27 | **Prompt checklist (enforced by `tools/flowpack/validate.py`, run before handing prompts to the owner):** current STYLE (2D noir), CONSTRAINTS (no text, no music, no cuts, never 3D), VOICE (heavy, soft, calm, brisk) in every speaking clip; SUTRADHAR wolf block + role line whenever he appears; Sultan role line on Sultan clips; 9:16 framing line on Shorts; lines ≤ 20 words; no fox, clay, single-finger gestures, grin or wink for Sutradhar, Western attire, "एपिसोड", polite आप-form, or old catchphrase. Shorts must have the welcome, असली सीन, verdict and end lines | `tools/flowpack/validate.py` |
| 21 | 2026-11-27 | Old EP1-pack Shorts removed. Every Short is a standalone file in `episodes/<ep>/shorts/` | this log |
| 22 | 2026-11-27 | Fix duplicate glasses: glasses are described only once (the SUTRADHAR block says "exactly one pair"), never in ACTION lines; the CONSTRAINTS block says accessories are never duplicated. The validator checks this | `studio/STYLE_BIBLE.md` |
| 23 | 2026-11-27 | Scripts must feel human: write the whole story as one continuous narration first, then cut it into clips. Every cause leads to its effect; hedges used once where they matter | `skills/studio/sutradhar-voice/SKILL.md` |
| 24 | 2026-11-27 | **Always open with a suspicious or curious tone**, and keep that tone in the dialogue throughout (a suspicious/curious beat every 2–3 lines). New dialogue-writer skill `sutradhar-voice` | `skills/studio/sutradhar-voice/SKILL.md` |
| 25 | 2026-11-27 | Testing an ElevenLabs voice for फ़ाइल 001 (free plan = test only; a paid plan is needed to publish, so ask first). When a separate voice is used, the finishing step is `tools/finish_short.mjs` on the owner's Mac (ffmpeg + Node): clips (muted) + voice split at its pauses + music (owner's royalty-free file or a self-synthesised pad) + burned captions from `lines.txt` → `final-short.mp4` | `tools/finish_short.mjs` |
| 26 | 2026-11-27 | Progress tracking: `studio/STATUS.md` holds dated progress + target dates; every new session starts by reading it and summarising, and ends by updating it. Plans: Google AI Pro (Flow), ElevenLabs free tier | `studio/STATUS.md` |
| 27 | 2026-11-27 | Topic filter for every file: a **real document** behind it + a **link to the viewer's life today** + a **surprise**. Shortlist of 12 archive-backed city files | `studio/TOPICS_ARCHIVE.md` |
| 28 | 2026-11-27 | Create the YouTube channel now on the owner's new email. Handle **@epoch.archives**. Setup pack in `studio/CHANNEL_SETUP.md`. Goal: try for monetisation before 2027-01-31 (old rules), knowing it's a stretch | `studio/CHANNEL_SETUP.md` |
| 29 | 2026-11-27 | **YouTube channel created:** name "Wolfy Files", handle **@BhediyaFiles** (channel ID UCyF65YTJHp5qxEUO11FAX5Q). English channel description set. Replaces the earlier @epoch.archives plan (#28) | `config/channel.json` |

| 30 | 2026-11-28 | All branches merged into `main`. **Direction:** 2D noir graphic-novel look + wolf narrator SUTRADHAR; voice **ElevenLabs "Viraj"**; Hindi **casual तुम-form** with light Hinglish. Older claymation / human-Sutradhar / edge-tts / आप-form material is superseded. |
| 31 | 2026-11-28 | **Push to `main` at the end of every session**; no feature branches or PRs unless asked. |
| 32 | 2026-11-28 | Hindi quality gate: every script passes `tools/hindi-lint.mjs` (0 errors) and the `hindi-editor` agent before Gate 1. |
| 33 | 2026-11-28 | Akola (Vidarbha) added: research done (39 facts); Short 1 = queen legend approved (text). Main hook: "क्या आपको पता है, कैसे अमेरिका की लड़ाई ने अकोला की क़िस्मत बदल दी?". Short 1 must be redone in 2D noir + wolf + तुम-form before production. |

| 34 | 2026-11-28 | Drop "असली सीन". Shorts are आर्काइव फ़ाइल्स files: फ़ाइल 001 = Mumbai Short 1 (the only upload so far), फ़ाइल 002 = Akola Short 1 (next), Mumbai Shorts 2-3 = 003-004. |

| 35 | 2026-11-28 | `studio/PLAYBOOK.md` is the single living rulebook (brand, values, video/audio formats, language, gates); updated with every decision. Published Shorts are frozen (Mumbai Short 1 = फ़ाइल 001, unchanged). `config/decisions.md` frozen as history. |

| 36 | 2026-11-28 | Outro switched to तुम-form: "ऐसी ही अनसुनी कहानियों के लिए, फ़ॉलो करो।" + "और कमेंट में बताओ, अगली कहानी किस शहर की हो?". Gate 1 APPROVED for Akola Short 1 (फ़ाइल 002). |

| 37 | 2026-11-28 | Voice speed: every ElevenLabs take is sped up 1.2x (pitch kept) before timing and assembly. Akola फ़ाइल 002: 75.3 s → 62.8 s. |

| 38 | 2026-11-28 | Adopted five process ideas from an outside "product-truth" master prompt (its characters, set, topic and sign-off are NOT used): (1) block-safe Flow wording + refusal-fix routine, (2) one evidence close-up per Short, (3) story arc + one quotable takeaway line + a number in the hook, (4) dates/numbers as their own short beats, (5) captions 1-5 words. Build checks added; Akola फ़ाइल 002 exempt (approved and voiced before this rule) | `studio/PLAYBOOK.md` §3-5, `prompts/library.json` v10 |

| 39 | 2026-11-29 | Claude may use the Antigravity CLI (`agy`) as a helper agent for bulky work (research scans, source hunting, first drafts) to save Claude usage. **Claude always reviews agy's work** (numbers re-run, sources opened, Hindi rewritten) and does all commits. Shared rules for all agents: `AGENTS.md` | `CLAUDE.md`, `AGENTS.md` |

## Open (waiting for the owner)
- **One brand name everywhere** (channel name, description, banner, spoken welcome): Wolfy Files or Bhediya Files.
- Gate 1 approval of the Bhopal long-video script (`episodes/ep01-bhopal-jheel/script_hi.md`).
- Season 1 order: Indian cities only, or alternate India and world.
- Captions for Shorts: YouTube SRT upload, or burned-in captions.
- Which archive-backed topic becomes the launch file (recommended: Mumbai's clocks or Kolkata's court verdict); the Bhopal lake moves to a later file.
- Voice for publishing: ElevenLabs (paid plan needed) or Flow's voice.
