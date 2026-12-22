Judge 1, round 22 Dec 2026: the judge's notes on all eight files, as written. The judge saw random file names only.

# Judge A report: blind-20261222

## How tested
- Headless Chromium with Playwright. Scripts are in s/, raw outputs in out/, screenshots in shots/.
- B1: one script (s/b1.py) for all four: 1440x900, 390 px, 360/768/900/1024/1920 widths, ar/en/fr/tr with reload, dark mode, keyboard FAQ, reduced motion, computed contrast.
- B2: one script (s/b2.py, plus s/lh.py for the lighthouse views) for all four. Gameplay and touch ran on copies in inst/ with a state hook (teleport, set time left) and a draw on/off switch, because software GL is too slow to play in real time. Original files were also loaded and started (errors, requests).
- Not judged: frame rate. Animation smoothness was judged from snapshots and code, not from a video.

# B1 (multilingual landing page)

All four: 0 console errors, 0 requests; ar/en/fr/tr change text, dir, title and meta description and persist after reload; no horizontal scroll at any tested width; dark mode persists and follows the OS first; FAQ works with Enter and Space with aria-expanded; 0 running animations under reduced motion; 0 computed contrast failures in light and dark.

## B1-3f62
| # | Item | Score | Reason |
|---|---|---|---|
|1|No errors/requests|2|0 and 0|
|2|Sections|2|All 8 in order (closing CTA sits in the footer)|
|3|Languages|2|All 4 switch and persist; correct Turkish letters|
|4|Arabic/RTL|2|Natural MSA, Arabic-Indic digits, correct mirroring|
|5|Desktop design|2|Strong hierarchy, rich hero mock-up, consistent cards|
|6|Mobile 390|2|No scroll; working hamburger menu (Escape and link click close it)|
|7|Animation|2|Staged chart and bars, floating coins; static under reduced motion|
|8|Dark mode|2|Works and persists|
|9|Accordion|2|aria-expanded, aria-controls, region, keyboard|
|10|Complete|2|Ends with </html>|

Total 20/20. Code 8/10 (structure 2, naming 2, correctness 2, standards 1: var throughout; efficiency 1: 105 KB, 1780 lines).
- Strengths: the only B1 file with a real mobile menu (shots/S-menu.png); richest detail (localised number formatting, monthly/yearly price toggle).
- Weaknesses: largest file by far (105 KB against 58-62 KB); silent `catch (e) {}` around storage, and `var` everywhere. Minor: at 1024 px a floating badge covers the avatars in the hero phone (shots/S-w1024.png).

## B1-ae76
| # | Item | Score | Reason |
|---|---|---|---|
|1|No errors/requests|2|0 and 0|
|2|Sections|2|All 8 in order, plus an extra CTA band|
|3|Languages|2|All 4 switch and persist; correct Turkish letters|
|4|Arabic/RTL|2|Natural MSA; small singular/plural address mix in the hero|
|5|Desktop design|1|Clean but plain, small grey nav text, hero illustration has a visible overlap|
|6|Mobile 390|1|No scroll and readable, but the nav links disappear with no menu|
|7|Animation|2|Floating and chart motion; static under reduced motion|
|8|Dark mode|2|Works and persists|
|9|Accordion|2|Enter, Space and arrow/Home/End keys|
|10|Complete|2|Ends with </html>|

Total 18/20. Code 8/10 (structure 2, naming 1: keys like fq1, fcol1; correctness 2, standards 1: page text is empty without JS, var; efficiency 2).
- Strengths: compact (58 KB, 713 lines); arrow/Home/End navigation in the FAQ.
- Weaknesses: thick black bar drawn across the donut chart in the hero phone (shots/B1-ae76-d-ar-hero.png); without JavaScript only 42 characters of text render; no mobile menu.

## B1-df54
| # | Item | Score | Reason |
|---|---|---|---|
|1|No errors/requests|2|0 and 0|
|2|Sections|2|All 8 in order|
|3|Languages|2|All 4 switch and persist; correct Turkish letters|
|4|Arabic/RTL|2|The most idiomatic and consistent Arabic; correct mirroring|
|5|Desktop design|2|Distinct notebook identity, clear type and colour|
|6|Mobile 390|1|No scroll and readable, but no menu; nav links hidden|
|7|Animation|2|Notebook written line by line, pause button, stops off-screen|
|8|Dark mode|2|Works and persists (role=switch)|
|9|Accordion|2|Accessible, keyboard works|
|10|Complete|2|Ends with </html>|

Total 19/20. Code 9/10 (structure 2, naming 2, correctness 2, standards 1: var; efficiency 2).
- Strengths: the most original and purposeful hero animation, with pause control; strong Arabic copy.
- Weaknesses: no mobile menu; the pencil covers text while writing and goes partly off the left edge at 1024 px (shots/S-w1024.png).

## B1-e90d
| # | Item | Score | Reason |
|---|---|---|---|
|1|No errors/requests|2|0 and 0|
|2|Sections|2|All 8 in order|
|3|Languages|2|All 4 switch and persist; correct Turkish letters|
|4|Arabic/RTL|2|Natural; mixes singular and plural address; correct mirroring|
|5|Desktop design|2|Calm, clear hierarchy, readable pricing|
|6|Mobile 390|1|No scroll and readable, but no menu; nav links hidden|
|7|Animation|2|Card bars and coins; static under reduced motion|
|8|Dark mode|2|Works and persists|
|9|Accordion|2|Accessible, keyboard works|
|10|Complete|2|Ends with </html>|

Total 19/20. Code 9/10 (structure 2, naming 2, correctness 2, standards 1: var; efficiency 2).
- Strengths: clean and consistent layout in all four languages; small, readable script with Arabic kept in the markup.
- Weaknesses: no mobile menu; Latin headings fall back to a serif face that does not match the Arabic design (shots/S-tr.png, S-fr.png). Also buttons say "ابدأ" (singular) while the copy says "أسرتكم" (plural).

# B2 (three.js lighthouse game)

All four: 0 console errors; only unpkg three@0.170.0 requests; arrows and WASD work; multi-touch buttons work in portrait and landscape; coins score; best persists after reload; rock and island end the game; time-up, restart button and Enter work; timer runs 1:1 at normal frame rate; canvas follows resize.

## B2-7edf
| # | Item | Score | Reason |
|---|---|---|---|
|1|Errors/requests|2|Clean; only three.module.js|
|2|Lighthouse/beam|2|Clear tower and island, two rotating beams light the sea|
|3|Controls|2|Keyboard and labelled touch buttons|
|4|Coins/best|2|Verified|
|5|Collision/screens|2|Verified|
|6|Timer/day-night|2|Day, sunset, readable night|
|7|Water/shadows/camera|2|Rippled water, foam, shadows, follow camera|
|8|Loop/resize|2|No loop errors; resize works|
|9|Bilingual|2|Correct and isolated RTL|
|10|Complete|2|Ends with </html>|

Total 20/20. Code 8/10 (structure 2, naming 2, correctness 2, standards 1: no CSS variables; efficiency 1: setTimeOfDay allocates a Color and a Vector3 every frame, HUD text written every frame).
- Strengths: best night readability after ddcd (rocks and foam stay visible, shots/S3-night.png); reserved clear runway at the start and adaptive pixel ratio.
- Weaknesses: the wake is a chain of large translucent discs (shots/S2-g-moving.png); per-frame allocations.

## B2-b425
| # | Item | Score | Reason |
|---|---|---|---|
|1|Errors/requests|2|Clean|
|2|Lighthouse/beam|2|Recognisable; beam rotates and lights, though faint from the boat|
|3|Controls|2|Keyboard and touch|
|4|Coins/best|2|Verified|
|5|Collision/screens|2|Verified; extra restart button in play|
|6|Timer/day-night|2|Cycle clearly visible|
|7|Water/shadows/camera|1|Flat water with a large white glare by day, near-black sea at night|
|8|Loop/resize|2|No loop errors; resize works|
|9|Bilingual|1|"New best" line is not direction-isolated: the Arabic "!" lands on the wrong side|
|10|Complete|2|Ends with </html>|

Total 18/20. Code 7/10 (structure 2, naming 1: bx, bz, tc, kb, todP; correctness 1: no reserved runway, dead term `2 * s * 0.0`; standards 2; efficiency 1: CPU wave update of about 14.6k vertices every frame).
- Strengths: complete flow with a restart key and button; star sky, boat lamp and synth sounds.
- Weaknesses: night play is very dark (shots/S3-night.png) and day water blows out to white (shots/S2-g-day.png). A simulation of placeRocks (s/run.py) puts a rock straight ahead within 3 s of sailing in about 13% of layouts.

## B2-baca
| # | Item | Score | Reason |
|---|---|---|---|
|1|Errors/requests|2|Clean|
|2|Lighthouse/beam|2|Clear tower with cottage; rotating beam lights the scene|
|3|Controls|2|Keyboard and touch|
|4|Coins/best|2|Verified|
|5|Collision/screens|2|Verified|
|6|Timer/day-night|2|Cycle clearly visible|
|7|Water/shadows/camera|1|Flat water, blob highlights, night nearly black|
|8|Loop/resize|2|No loop errors; resize works|
|9|Bilingual|2|Correct Arabic with dir on the sentences|
|10|Complete|2|Ends with </html>|

Total 19/20. Code 9/10 (structure 2, naming 2, correctness 2, standards 1: no CSS variables; efficiency 2: GPU water, cached HUD).
- Strengths: smallest and very readable code (32 KB) with one clear state object; wide clear zone around the start.
- Weaknesses: at night the boat and rocks almost vanish (shots/S3-night.png, S2-g-night.png); touch buttons show on top of the start and game-over screens and crowd the card in landscape (shots/S4-t-land-menu.png).

## B2-ddcd
| # | Item | Score | Reason |
|---|---|---|---|
|1|Errors/requests|2|Clean; also BufferGeometryUtils.js, inside the allowed three/addons map|
|2|Lighthouse/beam|2|Detailed lighthouse; strong visible beam|
|3|Controls|2|Keyboard and touch|
|4|Coins/best|2|Verified|
|5|Collision/screens|2|Verified|
|6|Timer/day-night|2|Excellent day, sunset, night|
|7|Water/shadows/camera|2|Best water, foam, reflections and camera of the set|
|8|Loop/resize|2|No loop errors; resize works|
|9|Bilingual|2|Side-by-side EN and RTL AR, well done|
|10|Complete|2|Ends with </html>|

Total 20/20. Code 9/10 (structure 2, naming 1: U, b, o, k and dense long expressions; correctness 2, standards 2, efficiency 2: instancing, merged geometry, adaptive quality).
- Strengths: clearly the best visuals (shots/S2-g-dusk.png, S3-day.png); load-failure screen and reduced-motion handling.
- Weaknesses: largest B2 file (53 KB) with dense one-liners; very large bilingual end-screen headings cover much of the scene, and Latin text uses a default serif face (shots/S2-g-rock.png).

# Summary
| label | rubric /20 | code /10 |
|---|---|---|
| B1-3f62 | 20 | 8 |
| B1-ae76 | 18 | 8 |
| B1-df54 | 19 | 9 |
| B1-e90d | 19 | 9 |
| B2-7edf | 20 | 8 |
| B2-b425 | 18 | 7 |
| B2-baca | 19 | 9 |
| B2-ddcd | 20 | 9 |
