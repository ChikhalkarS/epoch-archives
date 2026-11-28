# City scout - Uttar Pradesh, Bihar, Jharkhand (10 cities)

Scouted 2026-11-28. Topic filter: a real document behind it, a link to viewers' lives today, a surprise. Not name origins.

**How to read this file**
- **OBSERVED** = what yt-dlp or a source actually returned. **INFERENCE** = my judgement.
- **YouTube** numbers are a **sample**, not a full count: the top 20 results of 3 searches per city (`<city> history`, `<city> ka itihas`, `<city> untold story`), run with yt-dlp on 2026-11-28 and de-duplicated by title. Three searches (Dhanbad ×2, Bhagalpur ×1) first came back without view counts, so I re-ran them and used the re-run. YouTube serves some videos twice, once with an English title and once with an auto-translated Hindi one, and title de-duplication misses these pairs. Counts can therefore be 1-3 too high (example: Adarsh Gupta's Kanpur video appears at 359,640 and at 359,631).
- "History results" = unique videos whose title is about the city's past (history, heritage, old photos, old riots, mills, forts, district-history GK). Left out: crime, current news, films (for example the *Aligarh* movie), Dhoni, horror, celebrity lists and travel "facts" videos. A few borderline "district profile" videos are counted.
- "Hindi" = the title is in Devanagari or says Hindi, or the channel is a known Hindi channel. Treat it as a **lower bound**: many Hindi videos have English titles. "Animated?" is judged from title and channel only. "Shorts" = videos of 60 s or less, counted over all unique results.
- **Population**: Census of India 2011 **Provisional** Population Totals, Paper 2: Table 2 (cities, 1 lakh and above) and Table 3 (urban agglomerations). The original censusindia.gov.in URLs now return 404. I read them through the Wayback Machine:
  - Cities: https://web.archive.org/web/2013id_/http://www.censusindia.gov.in/2011-prov-results/paper2/data_files/India2/Table_2_PR_Cities_1Lakh_and_Above.pdf
  - UAs: https://web.archive.org/web/2013id_/http://www.censusindia.gov.in/2011-prov-results/paper2/data_files/India2/Table_3_PR_UA_Citiees_1Lakh_and_Above.pdf
  - These are provisional figures, and the final Census 2011 figures differ slightly. No newer estimates are used.
- **Status**: VERIFIED = primary or reputable source found and linked. PARTLY VERIFIED = secondary sources only. UNVERIFIED = blogs or folklore only.
- **Gazetteers** read in full text on archive.org (Digital Library of India scans): Cawnpore 1909, Bareilly 1911, Moradabad 1911, Aligarh 1909, Gorakhpur 1909 and Saharanpur 1909 District Gazetteers of the United Provinces (all by H. R. Nevill). Page numbers below are the printed page numbers.

## Summary

| City | State | Pop 2011 (source) | History results found | Top views | Hindi videos | Animated? | Shorts | StoryScore | Best story (status) |
|---|---|---|---|---|---|---|---|---|---|
| Kanpur | UP | 2,767,031 M Corp; UA 2,920,067 (Census 2011 prov.) | 27 | 617,408 | 15 | None seen | 1 (57 s, 107 views) | 4 | Gazetteer: from 1863 one Govt Harness & Saddlery Factory made the harness for "the entire army in India" (VERIFIED) |
| Bareilly | UP | 898,167 M Corp; UA 979,933 | 29 | 269,767 | 16 | None seen | 0 | 4 | 16 Apr 1816: a house-tax revolt in Bareilly, Hindus and Muslims together; troops fired (VERIFIED, 1911 gazetteer) |
| Moradabad | UP | 889,810 M Corp (no separate UA) | 27 | 1,248,701 (1980 riot video) | 12 | None seen | 0 | 3 | 1911 gazetteer: "an immense quantity of gaudy rubbish" — the brass boom since 1870 (VERIFIED) |
| Aligarh | UP | 872,575 M Corp; UA 909,559 | 30 | 3,342,142 (Jama Masjid) | 13 | 1 AI-visuals video (Viswa Study, title says "Ai से देखिए") | 0 | 4 | Aligarh locks trace back to the 1842 Postal Workshops that built mail carts (VERIFIED, 1909 gazetteer) |
| Gorakhpur | UP | 671,048 M Corp; UA 692,519 | 27 | 4,008,491 (gang history) | 17 | 1 AI-visuals video (Viswa Study) | 1 (42 s, 313 views) | 4 | Chauri Chaura 1922: 172 death sentences, cut to 19 (VERIFIED: ThePrint + court record figures) |
| Saharanpur | UP | 703,345 M Corp (no separate UA) | 29 | 683,319 | 16 | None seen | 1 (14 s, 6,914 views) | 5 | Saharanpur's botanic garden: the cradle of north India's tea, "the most remunerative enterprise" (VERIFIED, 1909 gazetteer) |
| Bhagalpur | Bihar | 398,138 M Corp; UA 410,210 | 33 | 1,508,461 (1989 riot video) | 16 | None seen | 1 (not history) | 3 | 1980 blindings, which led to the Supreme Court's right to free legal aid (Khatri v Bihar) (VERIFIED; already covered, 628k views) |
| Muzaffarpur | Bihar | 351,838 M Corp; UA 393,724 | 29 | 1,054,921 | 15 | None seen | 0 | 4 | Lancet 2017: the litchi toxin plus a skipped dinner behind children's brain illness (VERIFIED) |
| Dhanbad | Jharkhand | 1,161,561 M Corp; UA 1,195,298 | 33 | 6,403,044 (Jharia fire) | 14 | Yes: 2 "2D animation/2D documentary" coal-mafia videos (Habit Docs 940, Ori Doc 774) | 1 (14 s teaser, not history) | 4 | Chasnala 1975: a mine flood that killed 375; Lok Sabha records (VERIFIED) |
| Ranchi | Jharkhand | 1,073,440 M Corp; UA 1,126,741 | 31 | 496,938 | 14 | None seen | 3 (1 history, 59 views; 2 Dhoni) | 4 | 17 May 1918: Ranchi's "European Lunatic Asylum", for Europeans only, today's CIP (VERIFIED: DGHS) |

**INFERENCE, cross-city:** These are long-form markets with almost no animated Hindi history Shorts (2 animated videos in all 10 cities, both Dhanbad coal-mafia). Big views go to riots, gangs and city-profile videos. Several strong documented hooks have **zero** videos in the sample: Kanpur harness factory, IIT-K's first computer, Aligarh postal workshops, Saharanpur tea, James Tod's canal survey, Gorakhpur Gurkha depot and CIP Ranchi (only a horror video, 1,892 views). Already covered: Bhagalpur blindings (4 videos, top 628,641), Jharia fire (top 6.4M) and Khudiram Bose (1 video, 143,392).

---

## 1. Kanpur (Uttar Pradesh)
**a) Population (OBSERVED):** 2,767,031 Kanpur M Corp; 2,920,067 Kanpur UA (Census 2011 provisional, Tables 2/3 above).

**b) YouTube (OBSERVED):** 37 unique results, 27 about history. Top 3: 617,408, Khabargaon, "Kanpur: The Tragic Fall of India's Manchester"; 359,640, Adarsh Gupta, "The Fall of Kanpur: India's Forgotten Powerhouse" (it appears again with a Hindi title); 133,990, History Connect, "Kanpur के इतिहास में महाभारत और रामायण…". Hindi ≥15. Animated: none seen. Shorts: 1 (57 s, 107 views). Lal Imli has 2 videos (102,449 and 12,285). The 1857 Satichaura and Bibighar killings have 1 video (37,235).

**c) Stories**
1. **"Every horse's harness in the army came from one Kanpur factory."** After 1857 the army stopped buying leather gear from England. In 1860 Capt. John Stewart started an experimental harness depot. In 1863 the Govt Harness & Saddlery Factory was built, and it moved to a larger factory in 1867. The gazetteer says it employed 2,200-2,800 men making "all the harness, saddlery and accoutrements for the entire army in India", and calls it "in some measure the parent" of Kanpur's private leather firms. Present day: the factory is Ordnance Equipment Factory Kanpur, and Kanpur is still a leather and saddlery export hub. **VERIFIED**: Cawnpore District Gazetteer 1909, pp. 77-78, https://archive.org/details/in.ernet.dli.2015.48028 ; OEF history page https://ddpdoo.gov.in/unit/pages/OEFC/history3 . Visual **4**: the tannery, saddles and a cavalry horse make a strong noir montage.
2. **"July 1963: a chartered plane lands in Kanpur carrying India's first college computer."** The IBM 1620 came to IIT Kanpur through the Kanpur Indo-American Programme, a 9-university US consortium. Courses began in August 1963, and by 1964 it ran 24 hours a day. Present day: India's IT and coding culture. **VERIFIED, from the institution's own account**: IIT-K Spark newsletter https://iitk.ac.in/dora/spark/issue-1/ ; Ross Bassett (Penn CASI) https://casi.sas.upenn.edu/sites/default/files/iit/Ross%20Bassett%20-%20Oct%202009.pdf . The "first in India" wording comes from IIT-K itself, so say "one of the first". Visual **5**: the plane at night, crates and blinking panels.
3. **"Elgin Mills (1862), the 'Purana Putlighar', parent of all Kanpur's mills."** The gazetteer names Muir Mills (1874) and Cawnpore Cotton Mills (1882), both founded by former Elgin men. Present day: the mills are shut, the "fall of Manchester of the East". **VERIFIED** for the founding (gazetteer p. 80, same link). The decline is already covered (617k video), so this is weaker as a surprise. Visual 3.

**e) Risks:** low for stories 1 and 2. Avoid the 1857 Bibighar and Satichaura killings and the 1913 Machli Bazar mosque episode, which carry communal risk.

**StoryScore 4.**

## 2. Bareilly (Uttar Pradesh)
**a) Population (OBSERVED):** 898,167 M Corp; 979,933 UA (Census 2011 provisional).

**b) YouTube (OBSERVED):** 38 unique, 29 history. Top 3: 269,767, Digital Today, "Bareilly City… History Of Bareilly District"; 116,478, The Lallantop, "History of Bareilly: महाभारत के पांचाल से जेल में हुई शादी तक"; 67,100, SECRET GYAN TV, "History of Bareilly". Hindi ≥16. Animated: none. Shorts: 0. One UPSC video (62 s, 1,940 views) mentions the "Rising at Bareilly (1816)".

**c) Stories**
1. **"A tax on your house: Bareilly said no in 1816."** House tax was imposed under Regulation XVI of 1814. Shops shut and crowds petitioned the court. Magistrate Dumbleton gave the assessment to a hated kotwal. On 16 April 1816 "mobs of both Musalmans and Hindus" clashed with troops, and Mufti Muhammad Ewaz gathered about 5,000 armed men. Present day: everyone pays house or property tax. **VERIFIED**: Bareilly District Gazetteer 1911, pp. 167-168, https://archive.org/details/dli.csl.3084 . Visual **4**: shuttered bazaar, a petition and the crowd. Risk: the gazetteer describes a green flag being raised, so tell it as a tax revolt and keep the wording neutral.
2. **"The Bareilly lab that helped wipe out a cattle plague."** The Imperial Bacteriological Laboratory started in 1889 and moved to Mukteswar in 1893. A plains sub-station opened at Izatnagar in 1913 for mass-producing sera and vaccines, and it became IVRI HQ. India was declared rinderpest-free in 2006, one of only two diseases ever eradicated. **VERIFIED**: IVRI https://ivri.nic.in/about/ . Visual 3: lab glassware and cattle work, but it is a science-heavy story.
3. **"Clutterbuckganj (CB Ganj): a Bareilly area named after a forest officer, home of a turpentine factory."** Indian Turpentine & Rosin Co. dates from 1926 and shut in April 1998. **PARTLY VERIFIED**: Wikipedia only, https://en.wikipedia.org/wiki/C.B._Ganj . Needs the Indian Forester or a UP gazetteer. Visual 3.
- Backup: the 1774 Rohilla War, in which Company troops helped Awadh defeat Hafiz Rahmat Khan (whose tomb is in Bareilly). It became a charge in Warren Hastings's impeachment. **VERIFIED**: Britannica https://www.britannica.com/event/Rohilla-War . Visual 4.

**e) Risks:** the 1816 story has religious imagery, and 1857 Bareilly (Khan Bahadur Khan) is sensitive. The turpentine story has thin sources.

**StoryScore 4.**

## 3. Moradabad (Uttar Pradesh)
**a) Population (OBSERVED):** 889,810 M Corp. Table 3 lists it as a city with no separate UA.

**b) YouTube (OBSERVED):** 34 unique, 27 history. Top 3: 1,248,701, Uncut, "Moradabad Massacre 1980…"; 1,023,894, EXPLORE YRS, "Moradabad City | Brass hub of India"; 337,776, Digital Today, "…HISTORY OF MORADABAD CITY". Hindi ≥12. Animated: none. Shorts: 0. Brass history: History Connect 67,980 and BHARAT HISTORY HUB 450. The 1980 riot appears in at least 6 videos.

**c) Stories**
1. **"In 1911 the official gazetteer called Moradabad's brass 'gaudy rubbish'."** The gazetteer describes the craft's stages: Qalaigars tin the vessel, the tin is engraved to show the brass underneath, then lac is filled into the cuts (bidri, marori and charakwari styles). "Since 1870 the development of the trade has been extraordinary… an immense quantity of gaudy rubbish is produced." Present day: Moradabad supplies about 40-50% of India's metal-craft exports. **VERIFIED**: Moradabad District Gazetteer 1911, pp. 61-62, https://archive.org/details/in.ernet.dli.2015.181620 ; ISID working paper (export share) https://isid.org.in/wp-content/uploads/2025/06/WP281.pdf . Visual **5**: engraving close-ups and a black-and-white design, a natural fit for noir.
2. **"UP's police learned their trade in Moradabad from 1901."** The Police Training College, Moradabad was set up in 1901 for traffic and investigation training, and it is now Dr B. R. Ambedkar Police Academy. **VERIFIED** for the date: UP Police https://uppolice.gov.in/article/en/about-us-training-directorate . The "oldest academy" claim is unverified. The academy's 1893 date in the same listing conflicts with this. Visual 3.

**e) Risks:** the 1980 Eidgah firing and riots are high communal and political risk, so do not use them. The brass story is low risk.

**StoryScore 3** (one strong story, a weak second).

## 4. Aligarh (Uttar Pradesh)
**a) Population (OBSERVED):** 872,575 M Corp; 909,559 UA (Census 2011 provisional).

**b) YouTube (OBSERVED):** 42 unique, 30 history. Top 3: 3,342,142, Indian Muslims, "सोने से बनी है भारत की ये मस्जिद… Aligarh Jama Masjid"; 687,968, SECRET GYAN TV, "History of Aligarh"; 513,700, BBC News Hindi, "Sir Syed Ahmad Khan ने कैसे की थी Aligarh Muslim University की स्थापना?". Hindi ≥13. Animated: Viswa Study "Ai से देखिए अलीगढ़ का पूरा इतिहास" (914 views, AI visuals). Shorts: 0. Lock history: Lallantop 10,640 and NPPRO 2,724. The *Aligarh* film fills 6 results.

**c) Stories**
1. **"Aligarh's locks were born in a post-office workshop."** Around 1842, Postmaster-General Dr Paton set up the Aligarh Postal Workshops to build mail carts when wheeled carriages replaced runners. The shops employed 2,000 men after 1857 and made letter-boxes, locks, scales, stamps and seals. The gazetteer says: "To these workshops may be traced the origin of the metal industry of Aligarh." It counted 27 lockworks in 1907 (Johnson & Co.'s Pioneer Lockworks among them), about 500,000 locks a year worth Rs 2,76,000. Present day: the lock on your door. **VERIFIED**: Aligarh District Gazetteer 1909, pp. 61-62, https://archive.org/details/in.ernet.dli.2015.13275 . Visual **5**: mail carts, a red letter-box and a giant padlock.
2. **"1803: Lake storms Aligarh fort and the Doab changes hands."** British rule in the district dates from this capture, which ended Perron's control of Aligarh, as the gazetteer records. **VERIFIED** that the gazetteer covers it (same link). I have not yet pulled the battle passage. Visual 4: siege and gate.
3. **"A provisional government of India, set up in Kabul in 1915 by a Raja with Aligarh roots."** Raja Mahendra Pratap was president and Barkatullah prime minister. Present day: the state university named after him in 2021. **PARTLY VERIFIED**: Wikipedia https://en.wikipedia.org/wiki/Provisional_Government_of_India and VIF https://vifindia.org/category-articles/10405 . The date has "citation needed" tags. Visual 4.

**e) Risks:** AMU and Jama Masjid topics are politically and communally charged, so avoid them. Story 3 touches the AMU land controversy. Story 1 is low risk.

**StoryScore 4.**

## 5. Gorakhpur (Uttar Pradesh)
**a) Population (OBSERVED):** 671,048 M Corp; 692,519 UA (Census 2011 provisional).

**b) YouTube (OBSERVED):** 44 unique, 27 history. Top 3: 4,008,491, Shyam Meera Singh, "Gangs of Uttar Pradesh | History of Gorakhpur"; 240,248, Medialand Network, "Gorakhpur Ramgarh Taal History…"; 104,220, Khan Sir Uncut, "जानिए गोरखपुर की अनसुनी हकीकत". Hindi ≥17. Animated: Viswa Study (AI visuals, 186 views). Shorts: 1 (42 s, 313 views). Many results are politics, crime or encephalitis.

**c) Stories**
1. **"One court sentenced 172 people to death in one go."** On 4 Feb 1922 at Chauri Chaura, police fired and killed 3 protesters, and the crowd burned the police station, killing 23 policemen. Gandhi called off Non-Cooperation. The Gorakhpur sessions court sentenced 172 to death. The Allahabad High Court upheld 19 death sentences and gave 110 life terms. Madan Mohan Malaviya argued the defence. Present day: the Chauri Chaura memorial and the 2021-22 centenary. **VERIFIED**: ThePrint https://theprint.in/india/100th-year-of-chauri-chaura-event-that-led-to-gandhi-calling-off-non-cooperation-movement/598152 ; Wikipedia https://en.wikipedia.org/wiki/Chauri_Chaura_incident (sources differ, 170 vs 172). Visual **4**: fire, the courtroom and a wall of 172 names.
2. **"The Nepali soldiers of three armies are still recruited in Gorakhpur."** The 1909 gazetteer notes that the old cantonment "still serves during the cold weather as a recruiting depot for Gurkhas". The press dates the Gorkha Recruiting Depot (Kunraghat) to 1886, and it still recruits. **VERIFIED** for the depot (Gorakhpur Gazetteer 1909, p. 139, https://archive.org/details/in.ernet.dli.2015.94287 ); **PARTLY** for 1886 (ThePrint https://theprint.in/india/british-forces-could-not-face-gorkha-soldiers-were-forced-into-treaty-adityanath/2736369 ). Visual 4: khukri, recruits and a border road.

**e) Risks:** Chauri Chaura is a political memory, so keep the neutral "violence on both sides" framing. Avoid Gita Press, Gorakhnath politics, the gangs and the 2017 hospital deaths.

**StoryScore 4.**

## 6. Saharanpur (Uttar Pradesh)
**a) Population (OBSERVED):** 703,345 M Corp. Table 3 lists it as a city with no separate UA.

**b) YouTube (OBSERVED):** 36 unique, 29 history. The top result, "Salangpur Hanumanji" (1,303,208), is a wrong-place match and is excluded. Top 3: 683,319, EXPLORE YRS, "Saharanpur City | Famous District…" (a profile); 282,465, SECRET GYAN TV, "History Of Saharanpur…"; 134,345, Azad UPPSC Academy, "Saharanpur का क्यों हुआ 3 बार विभाजन?". Hindi ≥16. Animated: none. Shorts: 1 (14 s, 6,914 views, clock tower). No video on tea or the canal.

**c) Stories**
1. **"Your chai's north-Indian story starts in a Saharanpur garden."** Royle first suggested tea for northern India in 1828 and Falconer ran small trials. Dr Jameson, superintendent of the garden 1842-1876, gets the credit: "during that period were started most of the tea gardens in northern India". A report of 1876-77 (the scan's OCR reads "1870-77"; check the page image) called it "the most remunerative enterprise carried out in India under the British Government". Present day: Kangra and Dehradun tea, and India's chai. **VERIFIED**: Saharanpur District Gazetteer 1909, pp. 50-56, https://archive.org/details/in.ernet.dli.2015.181640 ; King's College London exhibit https://kingscollections.org/exhibitions/specialcollections/fruits-of-the-earth-plants-in-the-service-of-mankind/the-botanical-garden/the-garden-at-saharanpur . Visual **5**: seedlings, a botanist's ledger and steam from a cup.
2. **"A Mughal canal, dead for decades, surveyed in 1809 by James Tod, later the famous historian of Rajasthan."** The Eastern Jumna canal is credited to Ali Mardan Khan, abandoned under Ahmad Shah, and surveyed by Tod (1809-10) and Hodgson (1811). Capt. Robert Smith rebuilt it from 1823 at an estimate of Rs 2,03,033. Present day: it still irrigates the Doab. **VERIFIED**: same gazetteer, about p. 57. Visual 4: old maps and water returning.
3. **Saharanpur woodcarving** is in the gazetteer ("a more celebrated industry"). It is a well-known craft, so the surprise is low. Visual 3.

**e) Risks:** low for stories 1 and 2. Avoid Deoband, the 2017 caste clashes and the 1947 Partition story.

**StoryScore 5.**

## 7. Bhagalpur (Bihar)
**a) Population (OBSERVED):** 398,138 M Corp; 410,210 UA (Census 2011 provisional).

**b) YouTube (OBSERVED):** 41 unique, 33 history. Top 3: 1,508,461, The Lallantop, "1989 Bhagalpur Riots में क्या-क्या हुआ था"; 1,206,306, District Prisha, "BHAGALPUR CITY FACTS | HISTORY OF BHAGALPUR"; 864,710, The Lallantop, "Bhagalpur Riots 1989…". Hindi ≥16. Animated: none. Shorts: 1 (31 s, not history). At least 12 riot videos. The blindings already have 4 videos: Khabargaon 628,641, CrimeBook 183,099, India Today 96,306 and Crime Connect 43,247.

**c) Stories**
1. **"Police blinded under-trial prisoners, and the Supreme Court gave every poor accused a free lawyer."** In 1979-80, Bhagalpur police blinded under-trials with acid (the case behind the film *Gangaajal*). In *Khatri v State of Bihar* (19 Dec 1980; (1981) 1 SCC 627) the Court held that free legal aid is part of Article 21, and that magistrates must tell the accused about it. Present day: legal aid at every court. **VERIFIED**: Supreme Court report https://digiscr.sci.gov.in/admin/judgement_file/judgement_pdf/1981/volume%202/Part%20I/khatri%20and%20others_state%20of%20bihar%20&%20ors._1698995482.pdf ; Indian Kanoon https://indiankanoon.org/doc/1122133/ . Visual 3: hard to animate safely and very dark. INFERENCE: the blinding itself is covered, but the legal-aid angle is the fresh part.
2. **"A 25-year-old British collector who won the hills without a war, and two monuments."** Augustus Cleveland became Collector of Bhagalpur in 1779, raised the Paharia "Hill Rangers" and died at 29 in 1784. Warren Hastings had one monument built, and his Indian staff built another, in Bhagalpur. **PARTLY VERIFIED**: Wikipedia https://en.wikipedia.org/wiki/Augustus_Clevland and FIBIS https://fibis.ourarchives.online/bin/aps_detail.php?id=747792 . Visual 4. Risk: a colonial "benevolent officer" framing; tribal angle.
3. **"Vikramshila: dug 1960-82, 208 monk cells, and digging restarted after about 42 years."** The ASI excavated a cruciform stupa and a library. **VERIFIED**: ASI Patna https://asiexbrpatna.bih.nic.in/antichak.htm . Visual 4. Risk: low, but coverage is moderate.

**e) Risks:** the 1989 riots are very high risk, so avoid them. The blindings are police violence and dark for Shorts.

**StoryScore 3.**

## 8. Muzaffarpur (Bihar)
**a) Population (OBSERVED):** 351,838 M Corp; 393,724 UA (Census 2011 provisional).

**b) YouTube (OBSERVED):** 36 unique, 29 history. Top 3: 1,054,921, EXPLORE YRS, "Muzaffarpur City | Which is famous for its litchi"; 315,255, Tour with anjali, "मुजफ्फरपुर बिहार की यह बातें… history of mujjafarpur"; 143,392, EDU TERIA IAS, "Muzaffarpur Bomb Case | Khudiram Bose & Prafulla Chaki". Hindi ≥15. Animated: none. Shorts: 0. Results include the shelter-home case and crime.

**c) Stories**
1. **"The fruit, the empty stomach and the toxin: Lancet 2017."** In 2014, 390 children were admitted and 122 died. Litchi eating plus a skipped evening meal was linked to illness (odds ratio 9.6). Hypoglycin A and MCPG metabolites were found in 66% of case urine samples and in none of the controls. The advice: limit litchi, eat dinner, correct glucose fast. Present day: a public-health message every summer. **VERIFIED**: Shrivastava et al., *Lancet Global Health* 2017, https://pubmed.ncbi.nlm.nih.gov/28153514/ . Visual 4: a litchi orchard at dusk and a plate of dinner. Risk: child deaths, so it needs a careful, non-sensational tone.
2. **"An 18-year-old's bomb hit the wrong carriage."** On 30 Apr 1908, Khudiram Bose and Prafulla Chaki bombed a carriage they thought was Judge Kingsford's. It killed Mrs and Miss Kennedy. Khudiram was hanged at Muzaffarpur jail on 11 Aug 1908, and tributes are still held there each year. **VERIFIED**: All India Radio https://newsonair.gov.in/nation-pays-homage-to-revolutionary-freedom-fighter-khudiram-bose-on-119th-martyrdom-day/ ; Wikipedia https://en.wikipedia.org/wiki/Khudiram_Bose . Visual 5: a night road, the carriage and the bomb. INFERENCE: partly covered (143k video).

**e) Risks:** the AES story is medical and sad. Story 2 has two civilian victims, so do not glorify it. Avoid the shelter-home case.

**StoryScore 4.**

## 9. Dhanbad (Jharkhand)
**a) Population (OBSERVED):** 1,161,561 M Corp; 1,195,298 UA (Census 2011 provisional).

**b) YouTube (OBSERVED, after re-run):** 39 unique, 33 history. Top 3: 6,403,044, KK Create, "Reality of India's DEADLY BURNING city!" (the Jharia fire); 1,504,234, District Prisha, "DHANBAD | HISTORY OF DHANBAD"; 503,225, SHAIKHU ZONE, "Dhanbad Railway Station History". Hindi ≥14. **Animated: yes, 2**, both by title: Habit Docs "Dhanbad Coal Mafia… | 2D Animation" (940) and Ori Doc "The Black Diamond… | 2D Documentary" (774). Shorts: 1 (14 s teaser). Coal mafia and Wasseypur dominate.

**c) Stories**
1. **"Dhanbad: the 375 miners who drowned at Chasnala, 27 Dec 1975."** Water from an adjoining working broke through. The Court of Inquiry blamed an incorrect survey plan and law violations, and in 2012 two former officials got 1 year in jail each. The disaster inspired *Kaala Patthar* (1979), a link widely reported but not checked here. Present day: mine-safety rules. **VERIFIED**: Lok Sabha debates, Jan 1976, https://eparlib.nic.in/bitstream/123456789/856628/1/05_XV_12-01-1976_p107_p140_PII.pdf and the Court of Inquiry statement https://eparlib.sansad.in/bitstream/123456789/854231/1/05_XVI_07-04-1976_p60_p66_PII.pdf . Visual 4: water and lamps underground.
2. **"A fire burning since 1916."** The first Jharia fire was detected in 1916 at Bhowrah. The 2009 Master Plan (Rs 7,112 crore) covered about 98,314 houses, and was revised in 2025 to Rs 5,940 crore. **VERIFIED**: CAG Report 12 of 2019, ch. 8, https://cag.gov.in/uploads/download_audit_report/2019/Chapter_8_Rehabilitation_and_Resettlement_for_Mine_Fire_of_Report_No_12_of_2019_Assessment_of_Environmental_Impact_due_to_Mining_Activities_and_its_Mitigation_in_Coal_India_Limited_.pdf ; Down To Earth https://www.downtoearth.org.in/mining/reign-of-fire . Visual 5, but this is the **most covered** topic (6.4M views).
3. **"Netaji's Great Escape boarded a train at Gomoh, Jan 1941. The station now carries his name."** The official name is Netaji Subhas Chandra Bose Gomoh Jn (ECR map). Accounts of the train and date vary (Kalka Mail, 17 or 18 Jan). **PARTLY VERIFIED**: Wikipedia https://en.wikipedia.org/wiki/Netaji_Subhas_Chandra_Bose_Gomoh_railway_station and the ECR division map. Visual 5: a disguised man on a night platform.

**e) Risks:** the coal mafia and political families are high risk, so avoid them. Chasnala has living relatives, so keep a neutral tone.

**StoryScore 4.**

## 10. Ranchi (Jharkhand)
**a) Population (OBSERVED):** 1,073,440 M Corp; 1,126,741 UA (Census 2011 provisional).

**b) YouTube (OBSERVED):** 48 unique, 31 history. Top 3: 496,938, District Prisha, "RANCHI CITY FACTS…"; 162,966, Gyan Ki KIRAN, "HISTORY OF RANCHI"; 64,404, Onkar Jharkhand, "Ranchi के सबसे पुराने GEL Church की कहानी, 1845…". Hindi ≥14. Animated: none. Shorts: 3 (1 history, 36 s, 59 views; 2 Dhoni). At least 10 results are Dhoni or horror. Kanke mental hospital appears only as a horror story (1,892 views). HEC displacement: Air Now 52,947.

**c) Stories**
1. **"Ranchi's famous hospital opened in 1918 for Europeans only."** The Ranchi European Lunatic Asylum opened on 17 May 1918 at Kanke for European and Anglo-Indian patients moved from crowded Bengal asylums. Berkeley-Hill became superintendent in 1919 and pushed the 1920 renaming from "lunatic asylum" to "mental hospital". It became the Central Institute of Psychiatry in 1977. INFERENCE: the hook is the everyday phrase "रांची भेज देंगे", which I have not sourced. **VERIFIED**: DGHS https://dghs.mohfw.gov.in/cip-ranchi.php (founding date and name). The rest comes from Wikipedia https://en.wikipedia.org/wiki/Central_Institute_of_Psychiatry . Visual 4. Risk: mental-health stigma, so frame it as history, not a joke.
2. **"The factory 'mother of industries', built with Soviet and Czech help."** HEC was incorporated on 31 Dec 1958. Its heavy machine plant was Soviet-assisted, and its foundry-forge and machine tools plants were Czech-assisted. In 1959, 246 workers were sent to the USSR and Czechoslovakia for training. Adivasi villages were displaced. **VERIFIED**: Lok Sabha 1966 https://eparlib.nic.in/bitstream/123456789/1017202/1/03_XV_02-09-1966_p14_p17_s812.pdf and the COPU 1967 report https://eparlib.nic.in/bitstream/123456789/56741/1/copu_04_14_1967.pdf . The village count is disputed (23 vs 36). Visual 4.
3. **"Birsa Munda died in Ranchi jail, 9 June 1900, officially of cholera."** The jail is now a memorial museum. **PARTLY VERIFIED**: Wikipedia https://en.wikipedia.org/wiki/Birsa_Munda . The cause of death is disputed. Visual 4. Risk: tribal and political sensitivity, so use neutral wording.

**e) Risks:** mental-health stigma, Adivasi displacement and the disputed Birsa death.

**StoryScore 4.**
