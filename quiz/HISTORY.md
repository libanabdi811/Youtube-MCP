# Quiz Shorts history (newest last; never repeat a question set)

## 2026-11-27 — prototypes (made in chat, not posted)
- "GTA 6 QUIZ" multiple choice: Leonida / 19 Nov 2026 / 13 years after GTA 5.
- "Who am I?" GTA characters (example_who_am_i.json): Lucia, CJ, Trevor, Michael, Tommy Vercetti, Niko Bellic, Lester, Claude.
  The owner liked this one. It was not uploaded by the schedule; it can be posted as the first video if the owner asks.
- POSTED 2026-11-27 06:39 UK: "Only Real GTA Fans Can Name All 8 🤯 #GTA #Shorts" — the Who am I? set above (original beat),
  https://www.youtube.com/watch?v=aa9bZOmfP9I (v/2026-11-27_quiz_who_am_i.mp4). Do not reuse these 8 characters as a set.

## 2026-11-27 AM — "Name These 8 GTA Games From 3 Clues" (not posted yet, awaiting owner's yes)
- Topic: guess the GTA game from 3 clues (card "WHICH GAME?"). Config: quiz/2026-11-27_am_which_game.json, seed 42.
- Answers: GTA 6, GTA 5, San Andreas, Vice City, GTA 4, GTA 3, Chinatown Wars, London 1969.
- Engine: added `card` config key (card header text) and auto-shrink of long list answers so they never hit the clue card.

## 2026-11-27 AM (scheduled run) — "Can You Name All 8 GTA Characters? 🤯 #GTA #Shorts" — POSTED
- Topic: Who am I? part 2 (card "WHO AM I?"), v2 timing (speed 1.25, think 0.9, reveal 1.0), 49.9 s. Config: quiz/2026-11-27_am_who_am_i_2.json, seed 7319.
- Answers: Franklin, Jason, Big Smoke, Roman, Lance Vance, Catalina, Ken Rosenberg, Toni Cipriani.
- Jason facts (GTA 6 lead, ex-Army, Lucia's partner) checked with WebSearch.
- POSTED 2026-11-27 ~11:20 UK: https://www.youtube.com/watch?v=TSJXgGXX63E (video ID TSJXgGXX63E, v/2026-11-27_quiz_am_who_am_i_2.mp4).

## 2026-11-27 PM — "Can You Name These 8 GTA Games? 🎮 #GTA #Shorts" (re-cut of the AM which-game quiz with v2 timing, 54 s)
- Config quiz/2026-11-27_pm_which_game_v2.json (shorter clues). POSTED (scheduled public at 18:00 UK): https://www.youtube.com/watch?v=PtSGW_AYH6M (video ID PtSGW_AYH6M, v/2026-11-27_quiz_which_game_v2.mp4).
  Not a new question set: same 8 games as the AM which-game draft, which will not be posted separately.

## 2026-11-27 PM (scheduled run) — "Can You Name These 8 GTA Characters? 🤯 #GTA #Shorts" — POSTED
- Topic: Who am I? part 3 (card "WHO AM I?"), v2 timing, 50.8 s, background bg/neon_ocean_drive.jpg (rotated off vice_sunset). Config: quiz/2026-11-27_pm_who_am_i_3.json, seed 9184, bpm 116.
- Answers: Lamar, Sweet, Brucie, Johnny Klebitz, Boobie Ike, Victor Vance, Huang Lee, Zero.
- Improvements tried: back to the characters format (best vph); harder 6–8 (VCS, Chinatown Wars, SA side character Zero) so fewer get 8/8;
  one GTA 6 side character (Boobie Ike, checked with WebSearch); outro asks for answers ("Comment your answers!"); new background.
- Reviewer agent: PASS first time.
- POSTED 2026-11-27 ~19:50 UK: https://www.youtube.com/watch?v=yULEZZz_Y-g (video ID yULEZZz_Y-g, v/2026-11-27_quiz_pm_who_am_i_3.mp4).

## Performance
- 2026-11-27 09:52 UK, aa9bZOmfP9I (68 s Who am I?): 431 views, 7 likes, 0 dislikes ~3 h after posting (~140 views/h, 1.6 likes per 100 views).
- 2026-11-27 10:50 UK: performance check could not run (returnyoutubedislikeapi.com fetch blocked by a permission prompt nobody answered). Used last numbers: characters format = best so far, so repeated it with a new set.
- 2026-11-27 17:00 UK (vidIQ): aa9bZOmfP9I 650 views / 7 likes / 0 comments / 65 vph (68 s); TSJXgGXX63E 540 views / 10 likes / 1 comment / 270 vph (50 s, v2). v2 wins clearly.
- 2026-11-27 19:45 UK (vidIQ): aa9bZOmfP9I 650 views / 7 likes / 0 comments / 50 vph (13 h); TSJXgGXX63E 923 views / 16 likes / 2 comments / 185 vph (5.7 h, 1.7 likes/100);
  PtSGW_AYH6M (which-game, 55 s) 20 views / 0 likes / 0 comments / 20 vph (1.7 h) — weak start. Characters format with 50 s wins; game-guess format paused.
- 2026-11-28 08:44 UK (vidIQ): TSJXgGXX63E 1,022 views / 16 likes / 2 comments; aa9bZOmfP9I 683 / 8 / 0; PtSGW_AYH6M (games) 288 / 9 / 0 (3.1% engagement, best like rate);
  yULEZZz_Y-g (characters part 3) 3 views / 0 likes in 13 h = stuck. Likely: 4 uploads in 13 h, posted <2 h after PtSGW, near-duplicate title/look of TSJXgGXX63E.
  Owner decided the v4 rules in QUIZ_RUNBOOK.md (8 h spacing, new title angle, new look, rotate topic type, leave stuck videos up, never repost).
- 2026-11-28 10:45 UK (vidIQ): TSJXgGXX63E 1,027 views / 16 likes / 2 comments / 51 vph now (1.7% eng); aa9bZOmfP9I 683 / 8 / 0 / 24 vph;
  PtSGW_AYH6M (games) 288 / 9 / 0 / 18 vph (3.1% eng, best like rate); yULEZZz_Y-g 3 / 0 / 0 after ~15 h = still stuck (left up, owner told to check Studio Restrictions).
  Improvements for this run: new topic type (vehicles, not characters), new title pattern ("Guess the ... From 3 Clues"), new look (orange, motel bg, WHICH RIDE? card), 15 h gap since last upload.

## 2026-11-28 AM (scheduled run) — "Guess the GTA Ride From 3 Clues 🚗 #GTA #Shorts" — POSTED
- Topic type: vehicles (guess the vehicle). Card "WHICH RIDE?", accent [245,120,20] / card_bg [30,15,5] (orange), background bg/neon_motel_red_car.jpg.
  Config quiz/2026-11-28_am_which_ride.json, seed 5527, bpm 112, 49.7 s.
- Answers: Rhino, Faggio, Oppressor Mk II, Hydra, Infernus, Airboat (GTA 6, checked with WebSearch), Kuruma, Skimmer.
- Reviewer agent: PASS first time (notes: "Pegassi" clue used twice; Airboat maybe easy for #6).
- POSTED 2026-11-28 10:48 UK: https://www.youtube.com/watch?v=tqyXakns88Q (video ID tqyXakns88Q, v/2026-11-28_quiz_am_which_ride.mp4).
- 2026-11-28 19:45 UK (vidIQ): tqyXakns88Q (rides) 131 views / 1 like / 0 comments / 16 vph in 9 h (0.8% eng) — weaker than characters;
  TSJXgGXX63E 1,023 / 16 / 2 (35 vph, still best); aa9bZOmfP9I 701 / 8 / 0; PtSGW_AYH6M (games) 311 / 10 / 1 (3.5% eng, best like rate);
  yULEZZz_Y-g 4 / 0 / 0 = still stuck (left up).
  Improvements for this run: villains (people-based topic like the best-vph characters format, but a new type); hook and title both
  point at "#8" (curiosity gap); new title pattern; purple look + beach background; 9 h gap since last upload.

## 2026-11-28 PM (scheduled run) — "Only GTA Legends Know Villain #8 😈 #GTA #Shorts" — POSTED
- Topic type: villains (guess the villain). Card "WHICH VILLAIN?", accent [150,60,230] / card_bg [20,8,35] (purple), background bg/beach_strip_police.jpg.
  Config quiz/2026-11-28_pm_villains.json, seed 8642, bpm 120, 51.0 s. Hook: "8 GTA villains. Bet you can't name number 8."
- Answers: Tenpenny, Devin Weston, Ricardo Diaz, Dimitri, Stretch, Sonny Forelli, Darko Brevic, Jerry Martinez.
- Reviewer agent: PASS first time (note: Sonny Forelli maybe easier than Stretch).
- POSTED 2026-11-28 19:48 UK: https://www.youtube.com/watch?v=eTwoGhdJIfQ (video ID eTwoGhdJIfQ, v/2026-11-28_quiz_pm_villains.mp4).
- 2026-11-29 10:45 UK (vidIQ, 8 credits left after): eTwoGhdJIfQ (villains, "#8" hook) 1,028 views / 13 likes / 0 comments / 73 vph in 15 h (1.3% eng, outlier 2.2x) — best start since TSJXgGXX63E;
  tqyXakns88Q (rides) 181 / 1 / 0 / 8 vph (weak); TSJXgGXX63E 1,277 / 27 / 2 / 29 vph (2.3% eng); aa9bZOmfP9I 736 / 9 / 0; PtSGW_AYH6M (games) 361 / 13 / 2 (4.2% eng, best like rate);
  yULEZZz_Y-g 5 / 0 / 0 = still stuck (left up).
  Lesson: people/groups beat objects (villains 73 vph vs rides 8 vph). Improvements for this run: gangs (people-based, new type);
  every clue checked so none spells out its answer (Reviewer caught "Little Haiti"); description no longer names answers; honest question hook
  instead of "nobody gets #8"; green look + vice sunset background; 15 h gap since last upload.

## 2026-11-29 AM (scheduled run) — "GTA Gang Quiz: How Many Can You Get? 💀 #GTA #Shorts" — POSTED
- Topic type: gangs (guess the gang). Card "WHICH GANG?", accent [30,190,90] / card_bg [8,25,15] (green), background bg/vice_sunset_classic_car.png.
  Config quiz/2026-11-29_am_gangs.json, seed 3371, bpm 108, 49.9 s. Hook: "8 GTA gangs. How many can you name?"
- Answers: Grove Street, Ballas, The Lost MC, Triads, Aztecas, Haitians, Yardies, Da Nang Boys.
- Reviewer agent: FAIL first (Little Haiti clue gave away Haitians; description spoiled answers; title reused "#8" angle; hook "Nobody gets #8" was a fake claim) → all 4 fixed → PASS.
- POSTED 2026-11-29 10:49 UK: https://www.youtube.com/watch?v=ycvr3aji6kA (video ID ycvr3aji6kA, v/2026-11-29_quiz_am_gangs.mp4).
- 2026-11-29 19:45 UK: performance check could not run — vidIQ had 8 credits (< 10) and the free returnyoutubedislikeapi.com fetch was blocked by an unanswered permission prompt. Used the 10:45 numbers: villains (people) 73 vph best, rides (objects) 8 vph weakest.
  Improvements for this run: places (new type, tied to the GTA 6 map/Leonida which matches the channel name); 3 GTA 6 places for timeliness; title new pattern ("Know Your GTA Map?");
  clues trimmed to 1–3 words to keep 51 s; blue look + ocean drive background; ~9 h gap since last upload.

## 2026-11-29 PM (scheduled run) — "Know Your GTA Map? Name All 8 Places 🗺️ #GTA #Shorts" — POSTED
- Topic type: places (guess the location). Card "WHERE AM I?", accent [20,150,240] / card_bg [8,18,40] (blue), background bg/neon_ocean_drive.jpg.
  Config quiz/2026-11-29_pm_places.json, seed 6158, bpm 118, think 0.8, 51.2 s. Hook: "8 GTA places. Where am I? Go!"
- Answers: Los Santos, Vice City, Liberty City, Las Venturas, San Fierro, Grassrivers, Port Gellhorn, Anywhere City.
- Reviewer agent: PASS first time.
- POSTED 2026-11-29 19:57 UK: https://www.youtube.com/watch?v=G3d378cKmig (video ID G3d378cKmig, v/2026-11-29_quiz_pm_places.mp4).
- 2026-11-30 10:45 UK: performance check could not run — vidIQ 8 credits (< 10) and the free returnyoutubedislikeapi.com fetch was again blocked by an unanswered WebFetch permission prompt. Used the 29 Nov 10:45 numbers (people topics best).
  Improvements for this run: timely GTA 6 cast topic (people-based, the best format; game out 11 days); new title pattern ("Who's Who in GTA 6? Test Yourself");
  new yellow look + motel background + "WHO IS IT?" card; 15 h gap since last upload.

## 2026-11-30 AM (scheduled run) — "Who's Who in GTA 6? Test Yourself 🌴 #GTA #Shorts" — NOT POSTED (Reviewer did not PASS within 2 rounds)
- Topic type: GTA 6 characters (cast from Rockstar's May 2025 bios). Card "WHO IS IT?", title pill "GTA 6 QUIZ", accent [245,185,20] / card_bg [32,22,4] (yellow),
  background bg/neon_motel_red_car.jpg. Config quiz/2026-11-30_am_gta6_cast.json, seed 4729, bpm 110, 50.0 s.
- Answers: Lucia, Jason, Cal, Boobie Ike, Real Dimez, Raul Bautista, Brian Heder, Dre'Quan. All facts confirmed by Reviewer (rockstargames.com/VI/*).
- Reviewer: round 1 FAIL (Q8 card text cut off) → fixed; round 2 FAIL (Q4 Boobie Ike card cut off, missed in round 1) → fixed in a 3rd render and checked by the Lead (all 8 cards fit),
  but per the rules not published. Ready file: videos branch v/2026-11-30_quiz_am_gta6_cast.mp4. Do NOT reuse this set in a later run unless the owner says to post it.
- Lesson: 3 clues that each wrap to 2 lines overflow the card. Keep at most 4 wrapped lines per card (clues ~13 characters or less fit on one line).
  Reviewer should check a still from EVERY question card.
- 2026-11-30 19:45 UK: performance check could not run for the 3rd run in a row — vidIQ 8 credits (< 10) and the free returnyoutubedislikeapi.com WebFetch was blocked by an unanswered permission prompt. Used the 29 Nov 10:45 numbers.
  Improvements for this run: heists (new topic type, a big fan favourite across GTA 5/Online/4); clues kept to ≤4 card lines (checked a still of every card, per the AM lesson);
  new title pattern ("Spot the GTA Heist From 3 Tiny Clues"); red look + beach strip background; no GTA 6 claims to get wrong; ~24 h gap since last upload.

## 2026-11-30 PM (scheduled run) — "Spot the GTA Heist From 3 Tiny Clues 💰 #GTA #Shorts" — POSTED
- Topic type: heists (guess the heist). Card "WHICH HEIST?", accent [225,35,35] / card_bg [35,8,8] (red), background bg/beach_strip_police.jpg.
  Config quiz/2026-11-30_pm_heists.json, seed 7713, bpm 114, think 0.8, 48.9 s. Hook: "8 GTA heists. Can you name them all?"
- Answers: Cayo Perico, Casino Heist, Jewel Store Job, The Big Score, Fleeca Job, Paleto Score, Doomsday Heist, 3 Leaf Clover (GTA 4 "Three Leaf Clover").
- Reviewer agent: FAIL first (title "Pulled Every GTA Heist? Prove It" copied the question+dare pattern of the last titles) → title changed → PASS. All facts, all 8 card stills OK.
- POSTED 2026-11-30 19:53 UK: https://www.youtube.com/watch?v=-HCcaBUYnMg (video ID -HCcaBUYnMg, v/2026-11-30_quiz_pm_heists.mp4).
- NEXT RUN PLAN (01 Dec AM, from viral-hooks-and-titles): which-game topic with a new set and title "From GTA 2 to GTA 6: Name All 8 Games 🎮 #GTA #Shorts" — details in TOPICS.md. Check each clue as usual. Only a suggestion: the Analyst's changes win (its 1 Dec dry run found people topics beat objects like games, so a people topic is likely better).
- 2026-12-01 05:18 UK (Analyst dry run, quiz/TEAM.md test): vidIQ 8 credits; free API reachable but had no records yet for ycvr3aji6kA,
  G3d378cKmig, -HCcaBUYnMg (returned 0 = NO DATA; records now created, should fill in) and a stale 169 for eTwoGhdJIfQ. tqyXakns88Q 185 views / 1 like (LOW).
- 2026-12-01 10:45 UK (Analyst): NO DATA, the 4th run in a row. vidIQ has 8 credits (< 10; it renews 18 Dec). Every free returnyoutubedislikeapi.com WebFetch (all 7 IDs) was blocked
  because a permission prompt was not answered. The numbers below are the last trusted ones in HISTORY.md, not measured now.
  | ID | topic | h since post | views | vph | likes | comments | label |
  | eTwoGhdJIfQ | villains (people) | 62.9 | NO DATA (last 1,028 @15 h) | last 73 | last 13 | last 0 | NO DATA (was STRONG) |
  | ycvr3aji6kA | gangs (people) | 47.9 | NO DATA (never measured) | – | – | – | NO DATA |
  | G3d378cKmig | places (objects) | 38.8 | NO DATA (never measured) | – | – | – | NO DATA |
  | -HCcaBUYnMg | heists (objects/events) | 14.8 | NO DATA (never measured) | – | – | – | NO DATA |
  | tqyXakns88Q | rides (objects) | 71.9 | NO DATA (last 185 @66.5 h) | last 2.8 | last 1 | last 0 | NO DATA (was LOW) |
  | yULEZZz_Y-g | characters pt 3 (people) | ~86.9 | NO DATA (last 5 @39 h) | last ~0.1 | last 0 | last 0 | NO DATA (was STUCK; leave up, check Studio > Content > Restrictions) |
  | TSJXgGXX63E | characters pt 2 (people), best | ~95.4 | NO DATA (last 1,277 @47 h) | last 29 (peak 270) | last 27 | last 2 | NO DATA (best ever) |
  Diagnosis (suspected, not measured): for -HCcaBUYnMg (heists, latest), the topic type is objects/events. Every measured object topic trailed the people topics
  (rides 8 vph vs villains 73, characters 270 peak). The title "Spot the GTA Heist From 3 Tiny Clues" uses the same "...From 3 Clues" pattern as rides (tqyXakns88Q, LOW).
  For tqyXakns88Q (LOW): objects topic + "Guess the ... From 3 Clues" title. The AM slot is not the cause (TSJXgGXX63E was AM). yULEZZz_Y-g STUCK: cause unchanged (spacing/duplicate title+look).
  KEEP/DROP for last run's improvements (heists; ≤4 card lines; "Spot the ... From 3 Tiny Clues" title; red + beach strip; ~24 h gap): all UNCLEAR (no data).
  The ≤4-card-lines rule stays as a hard rule anyway (it is a fit fix, not a growth bet).
  Writer must, this run: (1) pick a people topic (e.g. mission givers or "who said it?"). It must not be objects/events, and it must not repeat any character set already used or the unposted GTA 6 cast set.
  (2) Make the title a "#8" curiosity title like villains eTwoGhdJIfQ (73 vph, last measured best; not in the last 3 titles) with a new noun. No "From 3 Clues" and no "Name All 8".
  (3) Write an honest spoken hook under 3 s that names number 8 and matches the title (like "Bet you can't name number 8"). No "nobody gets it" claims.
  Fix for data: the owner should allow returnyoutubedislikeapi.com in WebFetch permissions (records already exist since 05:18) or add ≥2 vidIQ credits.

## 2026-12-01 AM (scheduled run, team: Analyst → Writer → Producer → Reviewer → Lead publish) — "GTA Mission Boss #8 Is a Deep Cut 💼 #GTA #Shorts" — POSTED
- Topic type: mission givers (people, "who hired you?"). Card "WHO HIRED YOU?", accent [20,200,190] / card_bg [4,28,30] (teal), background bg/vice_sunset_classic_car.png.
  Config quiz/2026-12-01_am_mission_givers.json, seed 2958, bpm 104, speed 1.25, think 0.85, reveal 1.05, 49.4 s. Hook: "8 GTA mission bosses. Number 8 is a deep cut."
- Answers: Simeon, Madrazo, Ryder, Little Jacob, Avery, Mike Toreno, Ray Machowski, Marty Chonks.
- Analyst changes applied: people topic (after heists); "#8" curiosity title with a new noun (like villains eTwoGhdJIfQ, best measured recent 73 vph); honest hook naming #8 (~3 s).
- Reviewer agent: PASS first time (notes: Toreno maybe easier than Avery; hook ends ~3.5 s).
- POSTED 2026-12-01 10:57 UK: https://www.youtube.com/watch?v=g0dKgFVxbaQ (video ID g0dKgFVxbaQ, v/2026-12-01_quiz_am_mission_givers.mp4).
- Data problem: 4th run with NO DATA (vidIQ 8 credits < 10; returnyoutubedislikeapi.com WebFetch blocked by unanswered permission prompt). Owner asked to allow that domain or top up vidIQ credits.
- 2026-12-01 19:41 UK (Analyst): NO DATA, the 5th run in a row. vidIQ has 8 credits (< 10; it renews 18 Dec). The free returnyoutubedislikeapi.com WebFetch was blocked again
  because a permission prompt was not answered. The numbers below are the last trusted ones in HISTORY.md, not measured now. The table covers the last 72 h plus the STUCK video.
  | ID | topic | h since post | views | vph | likes | comments | label |
  | g0dKgFVxbaQ | mission givers (people), latest | 8.7 | NO DATA (never measured) | – | – | – | NO DATA |
  | -HCcaBUYnMg | heists (objects/events) | 23.8 | NO DATA (never measured) | – | – | – | NO DATA |
  | G3d378cKmig | places (objects) | 47.7 | NO DATA (never measured) | – | – | – | NO DATA |
  | ycvr3aji6kA | gangs (people) | 56.9 | NO DATA (never measured) | – | – | – | NO DATA |
  | eTwoGhdJIfQ | villains (people) | 71.9 | NO DATA (last 1,028 @15 h) | last 73 | last 13 | last 0 | NO DATA (was STRONG) |
  | yULEZZz_Y-g | characters pt 3 (people) | ~95.9 | NO DATA (last 5 @39 h) | last ~0.1 | last 0 | last 0 | NO DATA (was STUCK; leave up, check Studio > Content > Restrictions) |
  Reference, older than 72 h: TSJXgGXX63E (characters, "Can You Name All 8 GTA Characters?", AM) is the best ever, 270 vph peak; tqyXakns88Q (rides) was LOW at 185 views.
  Diagnosis for g0dKgFVxbaQ (suspected, not measured): it already matches the best videos on topic type (people), length (49 s), look rotation and upload gap (15 h). AM vs PM is not a cause (TSJXgGXX63E was AM).
  The 2 variables most likely to hold it back: (a) the noun. "Mission Boss" is a niche term a casual scroller won't recognise at once, unlike "Villain" or "Characters", and 2 answers are very deep cuts (Ray Machowski, Marty Chonks).
  (b) The hook ended about 3.5 s in, over the 3 s target. Same NO DATA caveat for heists/places: objects topics trailed people topics whenever they were measured.
  KEEP/DROP for last run's improvements (people topic; "#8 Is a Deep Cut" curiosity title; honest hook naming #8): all UNCLEAR (no data). People topics stay the default because they are the last measured winners (villains 73, characters 270 vs rides 8).
  Writer must, this run: (1) Pick a people topic with an everyday noun that differs from mission givers: protagonists' families and partners (e.g. Amanda, Jimmy, Tracey, Kate McReary, Kendl, Mallorie). Card e.g. "WHOSE FAMILY?". Use no character from earlier sets (Roman, Lamar, Sweet, etc.).
  Make answers 1–3 household names. "Who said it?" quotes are allowed only if every quote is verified word for word and fits the 13-character clue limit.
  (2) Title in the question form of the best video TSJXgGXX63E, but with a new verb and no "#8 Is", "From 3 Clues" or "Name All 8". Example: "Can You Match These 8 GTA Families? 👨‍👩‍👧 #GTA #Shorts" (≤55 chars).
  (3) The spoken hook must end before 3.0 s and say the topic noun first, e.g. "8 GTA families. How many can you match?". Keep it honest, with no "nobody gets it" claims.
  Fix for data: the owner should allow returnyoutubedislikeapi.com in WebFetch permissions (records exist since 05:18) or add ≥2 vidIQ credits.

## 2026-12-01 PM (scheduled run, team: Analyst → Writer → Producer → Reviewer → Lead publish) — "Can You Match These 8 GTA Families? 👪 #GTA #Shorts" — POSTED
- Topic type: families & partners (people, "who's related?"). Card "WHO'S RELATED?", accent [235,60,170] / card_bg [35,6,28] (magenta), background bg/neon_ocean_drive.jpg.
  Config quiz/2026-12-01_pm_families.json, seed 6421, bpm 122, speed 1.25, think 0.85, reveal 1.05, 47.6 s. Hook: "GTA families! How many can you match?" (~3.0 s).
- Answers: Amanda, Jimmy, Tracey, Kendl, Mallorie, Kate McReary, Mrs. Philips, Beverly Johnson.
- Analyst changes applied: people topic with an everyday noun ("families" instead of niche "mission boss"); question-form title like TSJXgGXX63E with a new verb ("Match"); hook says the noun first and ends by ~3 s.
- Reviewer agent: FAIL first (Q8 Mrs. Philips too easy via "Trevor's mom") → swapped Q7/Q8 so Beverly Johnson is HOPELESS → PASS.
- POSTED 2026-12-01 19:59 UK: https://www.youtube.com/watch?v=dpVkSalThqE (video ID dpVkSalThqE, v/2026-12-01_quiz_pm_families.mp4).
- Data problem: 5th run with NO DATA (vidIQ 8 credits; returnyoutubedislikeapi.com WebFetch blocked by unanswered permission prompt; the Publisher's tracking fetch was skipped for the same reason).

## 2026-12-02 ~00:30 UK (owner asked in chat for a full video to watch) — radio stations quiz — POSTED on the owner's request
- Topic type: radio stations (objects). Card "WHICH STATION?", accent [150,210,30] / card_bg [20,28,4] (lime), background bg/neon_motel_red_car.jpg. Config quiz/2026-12-02_preview_radio.json, seed 8113, 49.2 s.
- Answers: Non-Stop-Pop, Flash FM, V-Rock, K-DST, Emotion 98.3, Radio X, Liberty Rock, Head Radio. Also a version with an 8 s free promo intro in front (57 s, too long for the quiz format).
- Owner then asked to upload it NOW (00:2x UK, only ~4.5 h after the 19:59 post; owner chose this over the 8 h rule) and chose the 57 s version with the promo intro (over the 45–52 s rule).
- Title (viral-hooks-and-titles, ranked by hand, vidIQ 8 credits): "Before GTA 6: Name These 8 GTA Radio Stations 📻 #Shorts" (formula: time-anchor + list challenge). Backups: "GTA 6 Fans, Remember These Radio Stations? 📻", "POV: You Grew Up on GTA Radio Before GTA 6 📻".
- Reviewer agent: PASS first time (all facts confirmed; note "Pop hits" shares "Pop" with Non-Stop-Pop on an EASY question).
- POSTED 2026-12-02 00:27 UK: https://www.youtube.com/watch?v=JLaR-yrph_w (video ID JLaR-yrph_w, v/2026-12-02_quiz_radio_promo.mp4). Do not reuse this set.
- Watch next runs: this tests (a) a 4.5 h gap (stuck risk, like yULEZZz_Y-g) and (b) a promo intro before the hook. Compare its vph with dpVkSalThqE.
- 2026-12-02 10:45 UK (Analyst): NO DATA, the 6th run in a row. vidIQ has 8 credits (< 10; it renews 18 Dec). Every free returnyoutubedislikeapi.com WebFetch (all 8 IDs) was blocked
  because a permission prompt was not answered. The numbers below are the last trusted ones in HISTORY.md, not measured now. The table covers the last 72 h, the STUCK video and eTwoGhdJIfQ as reference.
  | ID | topic | h since post | views | vph | likes | comments | label |
  | JLaR-yrph_w | radio stations (objects), latest, 57 s with 8 s promo intro, 4.5 h gap | 10.3 | NO DATA (never measured) | – | – | – | NO DATA |
  | dpVkSalThqE | families (people) | 14.8 | NO DATA (never measured) | – | – | – | NO DATA |
  | g0dKgFVxbaQ | mission givers (people) | 23.8 | NO DATA (never measured) | – | – | – | NO DATA |
  | -HCcaBUYnMg | heists (objects/events) | 38.9 | NO DATA (never measured) | – | – | – | NO DATA |
  | G3d378cKmig | places (objects) | 62.8 | NO DATA (never measured) | – | – | – | NO DATA |
  | ycvr3aji6kA | gangs (people), reference | 71.9 | NO DATA (never measured) | – | – | – | NO DATA |
  | eTwoGhdJIfQ | villains (people), reference | 87.0 | NO DATA (last 1,028 @15 h) | last 73 | last 13 | last 0 | NO DATA (was STRONG, best measured recent) |
  | yULEZZz_Y-g | characters pt 3 (people) | ~110.9 | NO DATA (last 5 @39 h) | last ~0.1 | last 0 | last 0 | NO DATA (was STUCK; leave up, check Studio > Content > Restrictions) |
  Diagnosis for JLaR-yrph_w (latest; suspected, not measured): compared with the best measured videos (TSJXgGXX63E 270 vph peak, eTwoGhdJIfQ 73 vph: people topics, 49–51 s, hook in the first ~3 s, 9–15 h gaps),
  it differs on 4 variables: objects topic, 57 s length, an 8 s promo intro before the hook, and a 4.5 h upload gap. The 2 most likely to hurt it:
  (a) the 4.5 h gap right after dpVkSalThqE. This is the same setup that left yULEZZz_Y-g STUCK (posted <2 h after the previous video), and it can also take reach from dpVkSalThqE.
  (b) the 8 s promo intro. The hook starts at ~8 s instead of 0 s, so scrollers leave before question 1, and 57 s breaks the 45–52 s band that gave v2 4x the vph.
  Objects topic is a third suspect (rides 8 vph vs villains 73 when measured). The PM slot is not a cause.
  KEEP/DROP for the last runs' changes: families run (everyday people noun; question title "Can You Match"; hook ≤3 s) = UNCLEAR (no data). Radio run (time-anchor title "Before GTA 6:";
  promo intro; 4.5 h gap; 57 s) = UNCLEAR (no data), but go back to the rules by default: promo intro and short gap DROP until numbers show they help, because both break the runbook (8 h, 45–52 s) and match the only STUCK case.
  Writer must, this run: (1) A people topic (after radio/objects) with an everyday noun, e.g. GTA girlfriends/partners (Denise, Michelle, Millie, Helena...) or verified "who said it?" quotes ≤13 chars per clue.
  Use no character from any earlier set (including families, mission givers, villains and the unposted GTA 6 cast).
  (2) No promo intro, nothing before the hook: the hook says the topic noun first and ends by 3.0 s; total 45–52 s.
  (3) Title in the villains pattern (eTwoGhdJIfQ, 73 vph, best measured recent): "Only GTA ___ Know ___ #8" with a new noun. Do not use "Before GTA 6:", "Can You Match", "#8 Is a Deep Cut" or "Name These 8" (the stuck yULEZZz_Y-g pattern). ≤55 chars, has GTA.
  Spacing: last post 00:27, so a 10:41 post is ~10.2 h later (OK, ≥8 h). Next posts must not go under 8 h again.
  Fix for data: the owner should allow returnyoutubedislikeapi.com in WebFetch permissions (or answer the prompt) or add ≥2 vidIQ credits; until then every Analyst run is NO DATA.

## 2026-12-02 AM (scheduled run, team: Analyst → Writer → Producer → Reviewer → Lead publish) — "Only GTA Veterans Know Girlfriend #8 💘 #GTA #Shorts" — POSTED
- Topic type: girlfriends / love interests (people). Card "WHO'S HIS DATE?", accent [255,105,97] / card_bg [38,12,14] (coral), background bg/beach_strip_police.jpg.
  Config quiz/2026-12-02_am_girlfriends.json, seed 7349, bpm 112, speed 1.25, think 0.85, reveal 1.05, 47.5 s. Hook: "GTA girlfriends! Can you get number 8?" (~3.3 s).
- Answers: Denise, Millie, Tanisha, Michelle, Kiki, Carmen, Helena, Barbara.
- Analyst changes applied: people topic after radio (objects); no promo intro, hook first; villains-pattern "#8" title with a new noun.
- Reviewer agent: PASS first time (notes: hook ~3.3 s, aim shorter; coral is close to the 30 Nov heists red, pick a clearly new hue next).
- POSTED 2026-12-02 10:56 UK: https://www.youtube.com/watch?v=I0W-GV7qBBs (video ID I0W-GV7qBBs, v/2026-12-02_quiz_am_girlfriends.mp4). ~10.6 h after the previous post.
- Data problem: 6th run with NO DATA (vidIQ 8 credits; returnyoutubedislikeapi.com WebFetch blocked by unanswered permission prompt).
