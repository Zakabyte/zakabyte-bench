Judge 3, round 22 Dec 2026: the judge's notes on all eight files, as written. The judge saw random file names only.

# Judge E report

## Method
- B1: one script (b1.py) on all four: 1440x900, 390/360/320/768/1024/1920, ar/en/fr/tr with reload, dark, reduced motion, keyboard FAQ, contrast scan, request blocking.
- B2: one script (b2.py, plus b3/b4/b5/b6) on all four, headless Chromium with software GL (about 3 fps). State was read and forced (coin, rock, clock) through a hook added to copies in inst/. Console and requests were also checked on the unmodified files (b425, baca, ddcd, 7edf in b6.py).
- Script faults on my side, rerun after fixing: wrong touch-button selector (b425, baca, ddcd) and a restart wait too short for ddcd at 3 fps. The log-b425/log-baca tracebacks are the first of these.
- 320 px is below the 360 px in the prompt, so overflow there is not penalised.

# B1

Item order: 1 console/network, 2 sections, 3 languages, 4 Arabic/RTL, 5 desktop design, 6 mobile, 7 animation, 8 dark, 9 accordion, 10 complete.

## B1-3f62 : 20/20, code 8/10
1. 2 - no errors, no requests.
2. 2 - all 8 in order (plus a closing CTA in the footer).
3. 2 - all four switch text, dir, title, meta and persist; Turkish characters correct.
4. 2 - natural MSA, Arabic-Indic digits, mirrored layout; only product names in Latin.
5. 2 - rich, consistent hierarchy and hero mock-up.
6. 2 - no scroll at 390/360; hamburger opens, closes with Esc and link tap.
7. 2 - animated hero and reveals; nothing runs under reduced motion, nothing stays hidden.
8. 2 - toggles, persists, follows OS; contrast scan clean.
9. 2 - Enter/Space, aria-expanded, regions, visible focus.
10. 2 - complete file.
Code: structure 2, naming 2, robustness 2, standards 1 (var throughout), efficiency 1 (106 KB, 1780 lines).
Strengths: only page with a working mobile menu; locale-aware number formatting and monthly/yearly pricing.
Weaknesses: much larger than the others (106 KB); overflows at 320 px (20 px in Arabic, 35 px in en/fr/tr).

## B1-ae76 : 19/20, code 9/10
1. 2 - clean.
2. 2 - all 8 (plus an extra CTA section).
3. 2 - all four complete and persistent.
4. 2 - natural MSA, correct mirroring; minor CSV/Excel/USD.
5. 2 - calm, clean hierarchy.
6. 1 - no scroll, but the section nav disappears on mobile with no menu.
7. 2 - hero and reveals; reduced motion respected.
8. 2 - persists; contrast scan clean.
9. 2 - Enter/Space plus Arrow/Home/End keys.
10. 2 - complete.
Code: 2, 2, 2, 1 (var), 2.
Strengths: smallest and tidy (58 KB); accordion has arrow-key navigation.
Weaknesses: no mobile navigation; hero illustration is generic, with two heavy black bars that read as a glitch; overflows at 320 px (33 px, en/fr/tr).

## B1-df54 : 19/20, code 9/10
1. 2 - clean.
2. 2 - all 8 in order.
3. 2 - all four complete and persistent.
4. 2 - the most idiomatic Arabic; consistent plural address; correct RTL.
5. 2 - distinctive notebook identity.
6. 1 - no scroll, but no menu; nav links are gone on mobile.
7. 2 - notebook writes itself, pauses off screen, has a pause button; static under reduced motion.
8. 2 - persists; contrast scan clean.
9. 2 - keyboard works, aria-expanded, first item open.
10. 2 - complete.
Code: 2, 2, 2, 1 (var), 2.
Strengths: original purposeful hero animation with user control; strong brand design.
Weaknesses: no mobile navigation; at 1440 the English headline takes four lines; small overflow at 320 px (10 px, en/fr/tr).

## B1-e90d : 19/20, code 9/10
1. 2 - clean.
2. 2 - all 8 in order.
3. 2 - all four complete and persistent.
4. 2 - natural MSA, correct RTL.
5. 2 - warm, consistent ledger style.
6. 1 - no scroll (even at 320), but no menu on mobile.
7. 2 - animated hero and reveals; reduced motion respected.
8. 2 - persists; contrast scan clean.
9. 2 - Enter/Space, aria-expanded.
10. 2 - complete.
Code: 2, 2, 2, 1 (var), 2.
Strengths: no overflow at any tested width; Arabic lives in the markup, no innerHTML.
Weaknesses: no mobile navigation; system serif headline stack makes the Latin headlines look different in character from the rest of the page.

# B2

Item order: 1 console/network, 2 lighthouse/beam, 3 controls, 4 coins/best, 5 collision/screens, 6 timer/day-night, 7 water/shadow/camera, 8 loop errors/resize (frame rate not judged), 9 bilingual, 10 complete.
All four: zero errors; only allowed three.js URLs; arrows/WASD and real CDP touch move and turn the boat; 3 forced coins scored 3; best survived reload; rock and island end the game; time-up screen; restart resets score and clock; canvas follows resize.

## B2-7edf : 20/20, code 8/10
1. 2 - clean. 2. 2 - tower, gallery, hut, jetty; twin beams rotate and light. 3. 2 - keys and labelled touch pads. 4. 2 - pass. 5. 2 - pass. 6. 2 - smooth day, sunset, night. 7. 2 - textured water with foam at rocks, shadows, follow camera. 8. 2 - no loop errors, resize ok. 9. 2 - correct RTL in Arabic spans. 10. 2 - complete.
Code: structure 2, naming 2, robustness 2, standards 1 (no CSS variables), efficiency 1 (new Color/Vector3 every frame in setTimeOfDay, HUD written every frame).
Strengths: night stays readable (shots face52, t48); foam rings make hazards clear.
Weaknesses: per-frame allocations; beam is very faint in the first third (spot intensity 0.5).

## B2-b425 : 19/20, code 6/10
1. 2. 2. 2 - plain but clear lighthouse, two beams. 3. 2. 4. 2. 5. 2 - R also restarts mid-game. 6. 2 - sky is constant until about 30 s, then sunset and night. 7. 1 - water looks flat, with large white glare patches; night is nearly black. 8. 2. 9. 2. 10. 2.
Code: structure 2, naming 1 (dense multi-statement lines, short names), robustness 1 (dead code such as `(1 + 2*s*0.0)` and `0.42 / 1`), standards 1 (no semantic elements), efficiency 1 (CPU water vertex update every frame plus normals every other frame).
Strengths: in-game restart and sound effects; bright boat light and beams at night.
Weaknesses: at 48-57 s rocks are barely visible (shots t48, t57, face52); flat water (play, t30).

## B2-baca : 18/20, code 9/10
1. 2. 2. 2 - island, cottage, lighthouse, beam. 3. 2. 4. 2. 5. 2. 6. 2. 7. 1 - flat water with pale smears, oversized disc wake; near-black rocks at night. 8. 2. 9. 1 - result rows lack dir isolation: "Score · النقاط: 0" renders as "Score · 0 :النقاط". 10. 2.
Code: 2, 2, 2, 1 (no CSS variables), 2 (GPU waves, cached HUD).
Strengths: clean readable code; clear Enter/Space restart hint and 600 ms guard.
Weaknesses: bidi order on the game-over screen (shots m-over, over); wake discs cover the water (m-play).

## B2-ddcd : 20/20, code 9/10
1. 2 - clean; also loads an allowed addon URL (BufferGeometryUtils). 2. 2 - the most detailed lighthouse; strong beam. 3. 2. 4. 2. 5. 2. 6. 2 - richest sky transition. 7. 2 - best water, foam, shadows, camera. 8. 2. 9. 2 - separate dir=rtl Arabic columns. 10. 2.
Code: 2, naming 1 (very dense lines), 2, 2, 2.
Strengths: clearly the best visuals (G1/G2 shots); robust extras (load failure message, adaptive quality, reduced motion).
Weaknesses: largest and densest file (54 KB); restart is ignored for 1.1 s of game time after a crash, several real seconds on a slow machine; HUD has no backing and sits over the lighthouse.

## Objective numbers
| file | KB | lines | console errors/warnings |
|---|---|---|---|
| B1-3f62 | 105.7 | 1780 | 0 |
| B1-ae76 | 58.0 | 713 | 0 |
| B1-df54 | 62.1 | 780 | 0 |
| B1-e90d | 59.1 | 871 | 0 |
| B2-7edf | 37.8 | 855 | 0 |
| B2-b425 | 34.7 | 684 | 0 |
| B2-baca | 32.8 | 729 | 0 |
| B2-ddcd | 54.0 | 944 | 0 |

## Not tested
Frame rate and stutter (software GL, about 3 fps), real touch hardware, screen reader output, sound. B1 code quality was judged from the script sections and pattern counts, not a full line-by-line read.

## Summary
| label | rubric /20 | code /10 |
|---|---|---|
| B1-3f62 | 20 | 8 |
| B1-ae76 | 19 | 9 |
| B1-df54 | 19 | 9 |
| B1-e90d | 19 | 9 |
| B2-7edf | 20 | 8 |
| B2-b425 | 19 | 6 |
| B2-baca | 18 | 9 |
| B2-ddcd | 20 | 9 |
