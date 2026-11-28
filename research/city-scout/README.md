# City scout: under-covered Indian cities with documented untold stories (2026-11-28)

**Goal:** cities with a big audience, little existing YouTube content on their history, and strong verifiable stories, for आर्काइव फ़ाइल्स Shorts.
**Files:** `maharashtra.md`, `mp-cg-rajasthan.md`, `up-bihar-jharkhand.md`, `west-north-east-south.md` (full city notes, sources, risks), `competitors.md` (channel map + Mumbai/Delhi/Bhopal/Kolkata baseline). Channel context: `analysis/channel-research.md`.
**Labels:** OBSERVED = checked with a tool or source on 2026-11-28 · ESTIMATE = a rule-of-thumb score · VERIFIED / PARTLY VERIFIED / UNVERIFIED = story status (see each city file). Nothing goes into a script until its fact is in `research/<city>/sources.md`.

## Scoring method (all three scores are estimates built from observed inputs)
| Score | Input (observed) | Rule (estimate) |
|---|---|---|
| **A** audience 1-5 | Census 2011 city population | ≥1M = 5, 600k-1M = 4, 400-600k = 3, 250-400k = 2, <250k = 1; × Hindi reach: Hindi belt 1.0, Maharashtra / Gujarat / Punjab 0.8, Odisha / Karnataka / Telangana 0.6 (the language weight is an **inference**, not audience data) |
| **G** content gap 1-5 | Highest view count among on-topic results in a top-20 YouTube search sample (3 queries per city, yt-dlp) | <100k = 5, 100-300k = 4, 300-700k = 3, 0.7-1.5M = 2, >1.5M = 1. No Hindi animated city-history video was seen for any city, so this does not change the ranking |
| **S** story 1-5 | The scouting agent's rating of the best 2 stories (strength × verifiability) | Counts double: **Total = A + G + 2×S** (max 25) |

Weak spots: populations are 2011 (no newer census); search results are personalised and partial; the "top view" can be a crime, riot or industry video rather than history (Dhanbad, Jamnagar, Gorakhpur, Belagavi), which lowers G even if the untold story itself is uncovered.

## Ranked table (39 cities)
| # | City | State | Pop 2011 | A | Top on-topic views | G | S | **Total** | Best story (status) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Jabalpur | MP | 1,055,525 | 5 | 206,047 | 4 | 5 | **19** | India's first named dinosaur, *Titanosaurus indicus*, from a Jabalpur army hill (VERIFIED) |
| 2 | Saharanpur | UP | 703,345 | 4 | 683,319 | 3 | 5 | **17** | Saharanpur botanic garden started north India's tea (VERIFIED, 1909 gazetteer) |
| 3 | Latur | MH | 382,940 | 2 | 91,006 | 5 | 5 | **17** | 1993 quake hit land the code rated lowest-risk; that zone was then deleted (VERIFIED) |
| 4 | Kanpur | UP | 2,767,031 | 5 | 617,408 | 3 | 4 | **16** | One factory made the harness for "the entire army in India" (VERIFIED, 1909 gazetteer) |
| 5 | Ranchi | JH | 1,073,440 | 5 | 496,938 | 3 | 4 | **16** | Ranchi's famous hospital opened in 1918 for Europeans only (VERIFIED, DGHS) |
| 6 | Bareilly | UP | 898,167 | 4 | 269,767 | 4 | 4 | **16** | 1816 house-tax revolt by Hindus and Muslims together (VERIFIED, 1911 gazetteer) |
| 7 | Rajkot | GJ | 1,286,678 | 4 | 511,328 | 3 | 4 | **15** | Chief Justice of India arbitrates Gandhi's Rajkot fast; Gandhi gives the win back (VERIFIED) |
| 8 | Solapur | MH | 951,558 | 3 | 230,203 | 4 | 4 | **15** | May 1930 "3 days of freedom", martial law, 4 men hanged (VERIFIED, Hansard) |
| 9 | Hisar | HR | 301,383 | 2 | 89,749 | 5 | 4 | **15** | An Irish sailor ruled Hansi-Hisar as a "raja", 1798-1801 (VERIFIED) |
| 10 | Kolhapur | MH | 549,236 | 2 | 1,244,490 | 2 | 5 | **14** | A Roman bronze Poseidon dug up at Brahmapuri, 1945-46 (VERIFIED, Met Museum) |
| 11 | Rewa | MP | 235,654 | 1 | 665,404 | 3 | 5 | 14 | Rewa solar powers the Delhi Metro; white tiger Mohan (VERIFIED) |
| 12 | Dhanbad | JH | 1,161,561 | 5 | 6,403,044 | 1 | 4 | 14 | Chasnala 1975 mine flood, 375 dead (VERIFIED, Lok Sabha) |
| 13 | Ludhiana | PB | 1,618,879 | 4 | 743,000 | 2 | 4 | 14 | The Afghan king who gave up the Koh-i-Noor lived on a pension in Ludhiana (VERIFIED, secondary) |
| 14 | Amravati | MH | 647,057 | 3 | 337,262 | 3 | 4 | 14 | An Amravati gym club performed at the 1936 Berlin Olympics (PARTLY VERIFIED) |
| 15 | Akola | MH | 425,817 | 2 | 151,655 | 4 | 4 | 14 | Battle of Argaon 1803: Wellington fought in Akola district (VERIFIED) |
| 16 | Jamnagar | GJ | 479,920 | 2 | 7,230,000 | 1 | 5 | 13 | ~600-1,000 Polish refugee children at Balachadi, 1942-46 (VERIFIED) |
| 17 | Bikaner | RJ | 644,406 | 4 | 1,734,452 | 1 | 4 | 13 | Bikaner camel corps at the Suez Canal, 1915 (PARTLY VERIFIED) |
| 18 | Aligarh | UP | 872,575 | 4 | 3,342,142 | 1 | 4 | 13 | Aligarh locks trace to the 1842 postal workshops (VERIFIED, 1909 gazetteer) |
| 19 | Gorakhpur | UP | 671,048 | 4 | 4,008,491 | 1 | 4 | 13 | Chauri Chaura 1922: 172 death sentences cut to 19 (VERIFIED) |
| 20 | Chandrapur | MH | 320,379 | 2 | 684,076 | 3 | 4 | 13 | 4th most polluted industrial cluster (CEPI 83.88) (VERIFIED) |
| 21 | Cuttack | OD | 610,189 | 2 | 662,000 | 3 | 4 | 13 | 1866 famine commission sat in Cuttack; Utkal Dipika born that year (VERIFIED) |
| 22 | Warangal | TS | 615,998 | 2 | 668,000 | 3 | 4 | 13 | Marco Polo on the diamond kingdom of a widowed queen (VERIFIED) |
| 23 | Kota | RJ | 1,001,694 | 5 | 1,498,853 | 2 | 3 | 13 | Kota Doria: Mysore weavers, GI no. 12 (VERIFIED GI; origin PARTLY) |
| 24 | Jalgaon | MH | 460,228 | 2 | 88,867 | 5 | 3 | 13 | Faizpur 1936: first Congress session in a village (PARTLY VERIFIED) |
| 25 | Dhule | MH | 375,559 | 2 | 86,640 | 5 | 3 | 13 | Rajwade's ~3,500 manuscripts in a fire-proof building since 1932 (VERIFIED) |
| 26 | Satna | MP | 280,222 | 2 | 763,699 | 2 | 4 | 12 | Bharhut: a garden "bought by covering it in coins" (VERIFIED) |
| 27 | Muzaffarpur | BR | 351,838 | 2 | 1,054,921 | 2 | 4 | 12 | Lancet 2017: litchi toxin + skipped dinner behind child brain illness (VERIFIED) |
| 28 | Hubballi-Dharwad | KA | 943,788 | 2 | 828,000 | 2 | 4 | 12 | Dharwad pedha started by a family from Unnao, UP (VERIFIED, GI record) |
| 29 | Raipur | CG | 1,010,433 | 5 | 1,563,736 | 1 | 3 | 12 | Veer Narayan Singh's 1857 execution order found (PARTLY VERIFIED) |
| 30 | Moradabad | UP | 889,810 | 4 | 1,248,701 | 2 | 3 | 12 | 1911 gazetteer calls the brass boom "gaudy rubbish" (VERIFIED) |
| 31 | Sagar | MP | 273,296 | 2 | 122,531 | 4 | 3 | 12 | 1857: British shut in Saugor fort ~8 months (PARTLY VERIFIED) |
| 32 | Bhavnagar | GJ | 593,368 | 2 | 1,660,000 | 1 | 4 | 11 | Alang: Supreme Court turns back the carrier Clemenceau, 2006 (VERIFIED) |
| 33 | Belagavi | KA | 488,157 | 2 | 4,930,000 | 1 | 4 | 11 | 1924: the only Congress session Gandhi presided over; its well still used (VERIFIED) |
| 34 | Jalandhar | PB | 862,886 | 3 | 913,000 | 2 | 3 | 11 | Harivallabh music festival held since 1875 (VERIFIED) |
| 35 | Nanded | MH | 550,439 | 2 | 661,583 | 3 | 3 | 11 | Hazur Sahib built 1832-37 by Ranjit Singh (PARTLY VERIFIED; high religious risk) |
| 36 | Burhanpur | MP | 210,886 | 1 | 1,710,094 | 1 | 4 | 10 | Kundi Bhandara, a 1615 underground water system (VERIFIED) |
| 37 | Bilaspur | CG | 331,030 | 2 | 1,580,952* | 1 | 3 | 9 | Tala "Rudra Shiva", found 1988 (PARTLY VERIFIED) |
| 38 | Bhagalpur | BR | 398,138 | 2 | 1,508,461 | 1 | 3 | 9 | 1980 blindings → Supreme Court free-legal-aid ruling (VERIFIED; already covered) |
| 39 | Ratlam | MP | 264,914 | 2 | 982,961 | 2 | 2 | 8 | Raja of Ratlam on the Western Front, 1915 (PARTLY VERIFIED) |

\* Bilaspur's search mixes in Bilaspur (Himachal); the top view may not be the Chhattisgarh city.

## Top 10: two stories each
1. **Jabalpur (19).** (a) *Titanosaurus indicus*: bones collected in 1828 near the cantonment, named in 1877 by Lydekker, "lost" and found again in Kolkata in 2012 (VERIFIED; visual 5). (b) Raja Shankar Shah and his son, arrested in 1857 after a poem was found, executed 18 Sep 1857; the day is marked every year (VERIFIED core event; do not quote the poem; neutral wording). *Risk: low / political use of (b).*
2. **Saharanpur (17).** (a) North India's tea began in the Saharanpur botanic garden; an 1876-77 report called it "the most remunerative enterprise" (VERIFIED, gazetteer pp. 50-56; check the year on the page image). (b) A dead Mughal canal surveyed in 1809 by James Tod and rebuilt from 1823 for Rs 2,03,033; it still irrigates the Doab (VERIFIED). *Risk: low; avoid Deoband, 2017 clashes, Partition.*
3. **Latur (17).** (a) The 1993 Killari quake hit Zone I, the "safest" zone in IS:1893-1984; the 2002 code deleted Zone I (VERIFIED, IIT Kanpur NICEE + Rajya Sabha). (b) The 2016 water train "Jaldoot": 111 trips, ~2.79 crore litres, then a ₹4 crore bill (VERIFIED, PTI). *Risk: sombre tone for the quake; drought politics.*
4. **Kanpur (16).** (a) After 1857 one Kanpur factory made all harness and saddlery for the army in India, the parent of the leather trade (VERIFIED, 1909 gazetteer pp. 77-78). (b) July 1963: an IBM 1620 arrives for IIT Kanpur, one of India's first college computers (VERIFIED by the institute; say "one of the first"). *Risk: low; avoid 1857 killings.*
5. **Ranchi (16).** (a) The famous Kanke hospital opened 17 May 1918 as the "Ranchi European Lunatic Asylum", for Europeans only (VERIFIED, DGHS). (b) HEC, "mother of industries", built with Soviet and Czech help; 246 workers trained abroad in 1959 (VERIFIED, Lok Sabha 1966). *Risk: mental-health stigma (tell it as history, never a joke); Adivasi displacement numbers disputed.*
6. **Bareilly (16).** (a) 16 Apr 1816: a house-tax revolt, Hindus and Muslims together (VERIFIED, 1911 gazetteer). (b) The vet lab that helped wipe out rinderpest (India free in 2006) (VERIFIED, IVRI). *Risk: religious imagery in (a); keep it a tax story.*
7. **Rajkot (15).** (a) 1939: the Chief Justice of India rules on a king's promise to Gandhi; Gandhi wins, then gives the award back (VERIFIED, Hansard + Spectator). (b) Gandhi's school closed in 2017 after 164 years and became his museum (VERIFIED, press). *Risk: Gandhi draws strong opinions; leave out the community mobilisation detail or handle it neutrally.*
8. **Solapur (15).** (a) May 1930: crowds held the city for three days, martial law followed, four men hanged in 1931 (VERIFIED, UK Hansard). (b) Solapuri chaddar, one of India's early GI tags (PARTLY VERIFIED: the first mill's year conflicts). *Risk: riot details incl. police deaths; keep it neutral.*
9. **Hisar (15).** (a) George Thomas, an Irish sailor, ruled Hansi-Hisar 1798-1801 (VERIFIED). (b) Asia's largest livestock farm began as a camel stud in 1809 (PARTLY VERIFIED: needs the gazetteer page). *Risk: low; avoid clan and Partition topics.*
10. **Kolhapur (14).** (a) A Roman bronze Poseidon found in 1945-46 at Brahmapuri, now in the Town Hall Museum (VERIFIED, Met Museum). (b) 26 July 1902: Shahu Maharaj's order reserving 50% of posts (PARTLY VERIFIED: gazette text not seen). *Risk: (b) is live caste politics; quote the order's own wording.*

Close calls: Rewa (14, two VERIFIED stories but a small city) and Jamnagar (13, very strong Polish-children story, low gap only because of a 7.2M refinery video).

## Competitors (detail in `competitors.md`)
- OBSERVED: no channel in the sample combines **Hindi + animation + Shorts-first + one city per video + visible sources**.
- Closest: History Connect (835k, Hindi long-form city episodes, no source lists seen), City Express (310k, "मैं भोपाल बोल रहा हूँ" format, slow), Shehar Nama (47k, multi-part Shorts, views fall from part 1 to later parts), Kissa City Ka (255 subs, right format, no traction).
- Hindi 2D animation works at scale on other topics (AniDoc 176k, median 223k views: crime and spies).
- Baseline: Mumbai, Delhi, Bhopal and Kolkata each have 1M+ Hindi long videos, but only 5 of 160 sampled results were Shorts and almost none were animated.
