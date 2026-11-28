# Channel research: Indian city untold-story Shorts (reference: Quiet Wolf)

**Created:** 2026-11-28 from the owner's brief. **Labels:** OBSERVED = checked by Claude in this session (source given) · OWNER-OBSERVED = the owner saw it, Claude did not re-check · INFERRED = a reading of the evidence, not proven · UNVERIFIED = a claim nobody has checked yet.
Related: `analysis/quiet-wolf.md` (earlier reference analysis), `studio/TOPICS_ARCHIVE.md` (topic filter), `research/city-scout/` (city ranking, 2026-11-28).

## 1. Our channel
| Item | Value | Label |
|---|---|---|
| Handle / ID | @BhediyaFiles, channel ID `UCyF65YTJHp5qxEUO11FAX5Q` (same ID as decision 29 in `studio/DECISIONS.md`) | OBSERVED (yt-dlp channel search, 2026-11-28) |
| Display name | YouTube search shows **"Bhediya Files"**. Owner saw "Wolfy Files"; repo files say "Wolfy Files". It may have just been renamed, or the two pages are cached differently | OBSERVED + conflict, owner to confirm |
| Subscribers | 2 | OBSERVED (yt-dlp, 2026-11-28) |
| Uploads | 1 Short: "A Whole City Rented for £10 a Year?" (`ucmHUZtC2YA`), 14 views | OBSERVED (yt-dlp, 2026-11-28) |
| What that Short is | **फ़ाइल 001, Mumbai Short 1 "दहेज में मिला शहर"** (`shorts/mumbai/short1-dowry*`): Bombay as 1661 dowry, leased to the East India Company in 1668 for £10 a year | OBSERVED (repo) |
| Title mismatch | Uploaded title is English; the repo's planned titles were Hindi ("मुंबई दहेज में दी गई थी? 😳 …"). The publish copy in `shorts.json` also still says "असली सीन, एपिसोड 1", which decision 34 dropped | OBSERVED (repo vs YouTube) |
| Brand in repo | Epoch Archive Studios / spoken **आर्काइव फ़ाइल्स**, numbered files, wolf narrator SUTRADHAR, 2D noir, Viraj voice | OBSERVED (`studio/PLAYBOOK.md`) |

## 2. Format (owner brief, 2026-11-28)
- Short animated Hindi videos. **One little-known, documented story about one Indian city** (archives, artefacts, records). **Not** "how city X got its name". Shorts first, long episodes later.
- This matches the playbook niche and the topic filter in `studio/TOPICS_ARCHIVE.md` (document + today's link + surprise).

## 3. Reference: Quiet Wolf (@QuietWolfz)
OWNER-OBSERVED on 2026-11-28 (public tabs, a sample, not the full history):
- 245k subscribers, 54 uploads. About text: animated short documentaries about how everyday beliefs were made, real cases with sources in every description, plus original fables.
- Long-form numbered series "Lever" EP1-EP4 (7:31-11:45): 624k, 722k, 296k, 281k views; about one episode every 2 weeks.
- About 14 Shorts sampled, 107k-979k views each: marketing and history cases ("The Card Was Never the Product", 979k), debunks, motivational fables.

INFERRED (not verified): twist titles that name a concrete object or number; one repeatable series format; Shorts as the reach engine; one fixed character and art style; sources in every description.
UNKNOWN: their tools, workflow, scripts, transcripts, comments. Do not treat how they make videos as known.
Rule (decision 2): copy the format discipline, never their scripts, visuals, character or titles.

## 4. Niche findings (owner's one search session, small sample)
| Finding | Label |
|---|---|
| "How city X got its name" is crowded; many small Hindi Shorts get 18-1.5k views | OWNER-OBSERVED |
| Some big hits exist: ~3.1M (Pur/Bad/Garh/Ganj suffixes), ~3.9M (Old Delhi), ~4.2M (Mumbai's 7 islands), mostly English and visual | OWNER-OBSERVED |
| No Hindi animated city-history channel at scale was found | OWNER-OBSERVED; "untold city story" channels not yet searched → checked in `research/city-scout/competitors.md` |
| Odd Compass (330k+ subs): animated English ancient Indian history, not city-by-city | OWNER-OBSERVED |

## 5. Strategy rules (owner, 2026-11-28)
1. Hook in the first 3 s: a question or surprising fact **with a concrete number**; one clear one-line takeaway at the end.
2. Every fact verifiable: a source per claim, sources in the description, legends flagged as legends.
3. Neutral on communal and political topics; documented facts only.
4. One fixed character and art style, one voice, one editing template. Improve the process, not the tool count.
5. Weak points to fix: title and hook style, a consistent series format, visual and voice quality, editing pace.

These already match the playbook (§2 values, §3 format, §5 audio). New in this brief: the **number in the hook** and the **one-line takeaway**. Both are proposed as playbook updates (owner to approve).

## 6. Open questions for the owner
- Channel display name: "Bhediya Files" (what YouTube search shows now) or "Wolfy Files"? Then align banner, description and `config/channel.json`.
- Titles: English (as uploaded) or Hindi + English keywords (as `config/channel.json` says)?
