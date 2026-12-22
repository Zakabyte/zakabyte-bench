# Judge 2, round 22 Dec 2026

One section per file, then the judge's notes as written.

## B1-ae76

- 1 console/network: 2
- 2 sections: 2
- 3 languages: 2
- 4 Arabic/RTL: 2
- 5 desktop design: 1
- 6 mobile 390: 1
- 7 animation: 2
- 8 dark mode: 2
- 9 FAQ: 2
- 10 complete: 2
- Total /20: 18
- Code /10: 8

- ae76: 4 natural, small extra "(USD)" in Arabic. 5 clean but the hero illustration has a black bar drawn across the donut chart. 6 no overflow, but the section links disappear with no menu. 7 gentle float and draw, static under reduced motion.
- ae76 strengths: compact, clear code; FAQ arrow/Home/End keys. Weaknesses: black bar over the donut in the hero (B1-ae76-hero.png); plan CTAs do nothing visible.

From the judge's shared notes:

- 2: header, hero, features, steps, testimonials, pricing, FAQ, footer in order (3f62 and ae76 add a closing CTA before the footer).
All use `var` (St=1) and swallow localStorage errors silently. 3f62 is about 1.7x the size of the others. ae76 plan buttons only jump to #top and give no feedback.

## B1-3f62

- 1 console/network: 2
- 2 sections: 2
- 3 languages: 2
- 4 Arabic/RTL: 2
- 5 desktop design: 2
- 6 mobile 390: 2
- 7 animation: 2
- 8 dark mode: 2
- 9 FAQ: 2
- 10 complete: 2
- Total /20: 20
- Code /10: 8

- 3f62: 4 natural MSA, mirrored, Arabic-Indic numbers. 5 strong hierarchy and rich phone illustration. 6 no overflow at 360/390, hamburger opens, closes on Escape and on link click. 7 floating chips and chart growth, static under reduced motion.
- 3f62 strengths: only working mobile menu; monthly/yearly toggle and locale-aware number formatting. Weaknesses: floating chips cover parts of the hero phone (avatars, school row); 108 KB.

From the judge's shared notes:

- 2: header, hero, features, steps, testimonials, pricing, FAQ, footer in order (3f62 and ae76 add a closing CTA before the footer).
All use `var` (St=1) and swallow localStorage errors silently. 3f62 is about 1.7x the size of the others. ae76 plan buttons only jump to #top and give no feedback.

## B2-b425

- 1 console/network: 2
- 2 lighthouse/beam: 2
- 3 controls: 2
- 4 coins/best: 2
- 5 rock/screens: 2
- 6 timer/day-night: 2
- 7 water/shadow/camera: 1
- 8 loop/resize: 2
- 9 bilingual: 1
- 10 complete: 2
- Total /20: 18
- Code /10: 6

- b425: 7 large white glare washes over the foreground water by day; night is nearly black. 9 the new-best line has no RTL wrapper, so "!" lands on the wrong side (crop.png).
- b425: terse names (bx, kb, tc), dead term `(1 + 2 * s * 0.0)`, empty catches, CPU water update of ~14.6k vertices per frame, div touch buttons.
- b425 strengths: in-game restart button and R key; bold bilingual cards. Weaknesses: white glare blob (b425-play.png) and near-black night (b425-day15.png); Arabic "!" misplaced.

From the judge's shared notes:

- Extra runs: b2d.py (ddcd logic rerun: the first pass put the boat on a random rock, a fault of my script), b2o.py (b425 game-over panel).

## B2-baca

- 1 console/network: 2
- 2 lighthouse/beam: 2
- 3 controls: 2
- 4 coins/best: 2
- 5 rock/screens: 2
- 6 timer/day-night: 2
- 7 water/shadow/camera: 1
- 8 loop/resize: 2
- 9 bilingual: 2
- 10 complete: 2
- Total /20: 19
- Code /10: 9

- baca: 7 shadows and camera work but water is flat with pale smears; night very dark. 9 correct RTL and both languages.
- baca: div touch buttons, no theme variables.
- baca strengths: smallest file with GPU water; tidy bilingual game-over panel with keyboard hint. Weaknesses: night almost black (baca-day15.png); touch pads stay visible behind the start and game-over screens on mobile.

From the judge's shared notes:

- baca: div touch buttons, no theme variables. 7edf: no CSS variables. ddcd: very dense one-line code with short names.

## B1-df54

- 1 console/network: 2
- 2 sections: 2
- 3 languages: 2
- 4 Arabic/RTL: 2
- 5 desktop design: 2
- 6 mobile 390: 1
- 7 animation: 2
- 8 dark mode: 2
- 9 FAQ: 2
- 10 complete: 2
- Total /20: 19
- Code /10: 9

- df54: 4 very natural, consistent plural address. 5 distinctive notebook identity. 6 no overflow, no menu for section links. 7 notebook writes line by line with a pause button, static under reduced motion.
- df54 strengths: most original hero with a pause control; plan buttons give a localized toast. Weaknesses: no mobile menu; pencil and sticky note cover notebook rows on the way (m-anim.png).

## B1-e90d

- 1 console/network: 2
- 2 sections: 2
- 3 languages: 2
- 4 Arabic/RTL: 2
- 5 desktop design: 2
- 6 mobile 390: 1
- 7 animation: 2
- 8 dark mode: 2
- 9 FAQ: 2
- 10 complete: 2
- Total /20: 19
- Code /10: 9

- e90d: 4 natural, mixes singular CTAs with plural address. 5 calm, consistent layout. 6 no overflow, no menu. 7 small float/bob motion, static under reduced motion.
- e90d strengths: consistent visual system in light and dark; plan feedback and honest "fictional testimonials" note. Weaknesses: no mobile menu; mixed singular/plural Arabic ("ابدأ دفترك" next to "دخل أسرتكم").

## B2-ddcd

- 1 console/network: 2
- 2 lighthouse/beam: 2
- 3 controls: 2
- 4 coins/best: 2
- 5 rock/screens: 2
- 6 timer/day-night: 2
- 7 water/shadow/camera: 2
- 8 loop/resize: 2
- 9 bilingual: 2
- 10 complete: 2
- Total /20: 20
- Code /10: 9

- ddcd: 7 best water, foam, wake, sky and shadows of the set. 9 full parallel English/Arabic with dir=rtl.
- ddcd strengths: clearly the richest visuals; load-failure screen, adaptive quality, real buttons. Weaknesses: large start/result text covers much of the scene, especially on phones; title falls back to a plain serif here; largest file.

From the judge's shared notes:

- Extra runs: b2d.py (ddcd logic rerun: the first pass put the boat on a random rock, a fault of my script), b2o.py (b425 game-over panel).
- 1: clean console; ddcd also loads BufferGeometryUtils from the allowed addons path.
- baca: div touch buttons, no theme variables. 7edf: no CSS variables. ddcd: very dense one-line code with short names.

## B2-7edf

- 1 console/network: 2
- 2 lighthouse/beam: 2
- 3 controls: 2
- 4 coins/best: 2
- 5 rock/screens: 2
- 6 timer/day-night: 2
- 7 water/shadow/camera: 2
- 8 loop/resize: 2
- 9 bilingual: 2
- 10 complete: 2
- Total /20: 20
- Code /10: 9

- 7edf: 7 textured water, foam, shadows, chase camera, clear dusk. 9 both languages everywhere, Arabic isolated RTL (only a dangling "·" after "New best score!").
- 7edf strengths: clear dusk-to-night with readable rocks; labelled bilingual touch buttons. Weaknesses: wake is a stack of flat polygons; dense rock field and plain HUD look basic.

From the judge's shared notes:

- baca: div touch buttons, no theme variables. 7edf: no CSS variables. ddcd: very dense one-line code with short names.

# Judge B report (blind, 8 files)

## Method and limits
- Headless Chromium with Playwright, software GL (SwiftShader) for B2. Same script for all four files of a task (b1.py, b1b.py, b2.py, b2t.py).
- B2 game state was read and set through a small hook injected into a served in-memory copy; files on disk were not changed. Coin, rock and timer checks teleport the boat or set the time. Console, request and resize checks on the untouched file (b2.py p_orig), plus console and requests in the hooked runs.
- Extra runs: b2d.py (ddcd logic rerun: the first pass put the boat on a random rock, a fault of my script), b2o.py (b425 game-over panel).
- No script errors left unexplained. Not tested: frame rate and stutter, real phones, screen readers, night brightness on a real GPU.
- Every B1 file: 0 console errors or warnings, 0 requests. Every B2 file: 0 console errors or warnings, only unpkg three@0.170.0 URLs.

## B1 rubric

| Item | 3f62 | ae76 | df54 | e90d |
|---|---|---|---|---|
| 1 console/network | 2 | 2 | 2 | 2 |
| 2 sections | 2 | 2 | 2 | 2 |
| 3 languages | 2 | 2 | 2 | 2 |
| 4 Arabic/RTL | 2 | 2 | 2 | 2 |
| 5 desktop design | 2 | 1 | 2 | 2 |
| 6 mobile 390 | 2 | 1 | 1 | 1 |
| 7 animation | 2 | 2 | 2 | 2 |
| 8 dark mode | 2 | 2 | 2 | 2 |
| 9 FAQ | 2 | 2 | 2 | 2 |
| 10 complete | 2 | 2 | 2 | 2 |
| Total /20 | 20 | 18 | 19 | 19 |

Reasons shared by all four (items 1-3, 8-10)
- 1: no errors, no requests.
- 2: header, hero, features, steps, testimonials, pricing, FAQ, footer in order (3f62 and ae76 add a closing CTA before the footer).
- 3: ar/en/fr/tr switch text, dir, lang and title, persist after reload, Turkish characters correct; only the language labels stay in their own script.
- 8: toggle changes the palette, survives reload, no contrast failure found on solid backgrounds.
- 9: Enter and Space toggle aria-expanded, closed panels are hidden, 3px focus ring.
- 10: file is complete.

Items 4-7 per file
- 3f62: 4 natural MSA, mirrored, Arabic-Indic numbers. 5 strong hierarchy and rich phone illustration. 6 no overflow at 360/390, hamburger opens, closes on Escape and on link click. 7 floating chips and chart growth, static under reduced motion.
- ae76: 4 natural, small extra "(USD)" in Arabic. 5 clean but the hero illustration has a black bar drawn across the donut chart. 6 no overflow, but the section links disappear with no menu. 7 gentle float and draw, static under reduced motion.
- df54: 4 very natural, consistent plural address. 5 distinctive notebook identity. 6 no overflow, no menu for section links. 7 notebook writes line by line with a pause button, static under reduced motion.
- e90d: 4 natural, mixes singular CTAs with plural address. 5 calm, consistent layout. 6 no overflow, no menu. 7 small float/bob motion, static under reduced motion.

### B1 code (/10: structure, naming, robustness, standards, efficiency)
| Label | S | N | R | St | E | /10 | KB / lines | console |
|---|---|---|---|---|---|---|---|---|
| 3f62 | 2 | 2 | 2 | 1 | 1 | 8 | 108 / 1780 | 0 |
| ae76 | 2 | 2 | 1 | 1 | 2 | 8 | 59 / 713 | 0 |
| df54 | 2 | 2 | 2 | 1 | 2 | 9 | 64 / 780 | 0 |
| e90d | 2 | 2 | 2 | 1 | 2 | 9 | 61 / 871 | 0 |
All use `var` (St=1) and swallow localStorage errors silently. 3f62 is about 1.7x the size of the others. ae76 plan buttons only jump to #top and give no feedback.

### B1 strengths and weaknesses
- 3f62 strengths: only working mobile menu; monthly/yearly toggle and locale-aware number formatting. Weaknesses: floating chips cover parts of the hero phone (avatars, school row); 108 KB.
- ae76 strengths: compact, clear code; FAQ arrow/Home/End keys. Weaknesses: black bar over the donut in the hero (B1-ae76-hero.png); plan CTAs do nothing visible.
- df54 strengths: most original hero with a pause control; plan buttons give a localized toast. Weaknesses: no mobile menu; pencil and sticky note cover notebook rows on the way (m-anim.png).
- e90d strengths: consistent visual system in light and dark; plan feedback and honest "fictional testimonials" note. Weaknesses: no mobile menu; mixed singular/plural Arabic ("ابدأ دفترك" next to "دخل أسرتكم").

## B2 rubric

| Item | 7edf | b425 | baca | ddcd |
|---|---|---|---|---|
| 1 console/network | 2 | 2 | 2 | 2 |
| 2 lighthouse/beam | 2 | 2 | 2 | 2 |
| 3 controls | 2 | 2 | 2 | 2 |
| 4 coins/best | 2 | 2 | 2 | 2 |
| 5 rock/screens | 2 | 2 | 2 | 2 |
| 6 timer/day-night | 2 | 2 | 2 | 2 |
| 7 water/shadow/camera | 2 | 1 | 1 | 2 |
| 8 loop/resize | 2 | 2 | 2 | 2 |
| 9 bilingual | 2 | 1 | 2 | 2 |
| 10 complete | 2 | 2 | 2 | 2 |
| Total /20 | 20 | 18 | 19 | 20 |

Reasons shared by all four (items 1-6, 8, 10)
- 1: clean console; ddcd also loads BufferGeometryUtils from the allowed addons path.
- 2: striped tower on a rock island, rotating SpotLight and visible beam.
- 3: arrows and WASD move/turn; all four touch pads work with real touch events, including two at once.
- 4: collecting a coin adds 1, new coins appear, best is stored and shown after reload.
- 5: rock and island hits end the game; start, game over and restart (button and Enter) work.
- 6: countdown ends with "time's up"; day to night visible in shots at 60/40/30/15/3 s.
- 8: no loop errors; canvas follows 800x900, 1600x700, 1280x720. Frame rate not judged.
- 10: complete.

Items 7 and 9 per file
- 7edf: 7 textured water, foam, shadows, chase camera, clear dusk. 9 both languages everywhere, Arabic isolated RTL (only a dangling "·" after "New best score!").
- b425: 7 large white glare washes over the foreground water by day; night is nearly black. 9 the new-best line has no RTL wrapper, so "!" lands on the wrong side (crop.png).
- baca: 7 shadows and camera work but water is flat with pale smears; night very dark. 9 correct RTL and both languages.
- ddcd: 7 best water, foam, wake, sky and shadows of the set. 9 full parallel English/Arabic with dir=rtl.

### B2 code (/10)
| Label | S | N | R | St | E | /10 | KB / lines | console |
|---|---|---|---|---|---|---|---|---|
| 7edf | 2 | 2 | 2 | 1 | 2 | 9 | 39 / 855 | 0 |
| b425 | 2 | 1 | 1 | 1 | 1 | 6 | 36 / 684 | 0 |
| baca | 2 | 2 | 2 | 1 | 2 | 9 | 34 / 729 | 0 |
| ddcd | 2 | 1 | 2 | 2 | 2 | 9 | 55 / 944 | 0 |
- b425: terse names (bx, kb, tc), dead term `(1 + 2 * s * 0.0)`, empty catches, CPU water update of ~14.6k vertices per frame, div touch buttons.
- baca: div touch buttons, no theme variables. 7edf: no CSS variables. ddcd: very dense one-line code with short names.

### B2 strengths and weaknesses
- 7edf strengths: clear dusk-to-night with readable rocks; labelled bilingual touch buttons. Weaknesses: wake is a stack of flat polygons; dense rock field and plain HUD look basic.
- b425 strengths: in-game restart button and R key; bold bilingual cards. Weaknesses: white glare blob (b425-play.png) and near-black night (b425-day15.png); Arabic "!" misplaced.
- baca strengths: smallest file with GPU water; tidy bilingual game-over panel with keyboard hint. Weaknesses: night almost black (baca-day15.png); touch pads stay visible behind the start and game-over screens on mobile.
- ddcd strengths: clearly the richest visuals; load-failure screen, adaptive quality, real buttons. Weaknesses: large start/result text covers much of the scene, especially on phones; title falls back to a plain serif here; largest file.

## Summary

| Label | Rubric /20 | Code /10 |
|---|---|---|
| B1-3f62 | 20 | 8 |
| B1-ae76 | 18 | 8 |
| B1-df54 | 19 | 9 |
| B1-e90d | 19 | 9 |
| B2-7edf | 20 | 9 |
| B2-b425 | 18 | 6 |
| B2-baca | 19 | 9 |
| B2-ddcd | 20 | 9 |
