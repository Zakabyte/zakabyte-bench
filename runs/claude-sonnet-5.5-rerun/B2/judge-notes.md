# Judge notes: Claude Sonnet 5.5, rerun (Claude Code) B2 (run 20261222-024332)

Blind id: B2-b425

### judge1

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



### judge2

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



### judge3

## B2-b425 : 19/20, code 6/10
1. 2. 2. 2 - plain but clear lighthouse, two beams. 3. 2. 4. 2. 5. 2 - R also restarts mid-game. 6. 2 - sky is constant until about 30 s, then sunset and night. 7. 1 - water looks flat, with large white glare patches; night is nearly black. 8. 2. 9. 2. 10. 2.
Code: structure 2, naming 1 (dense multi-statement lines, short names), robustness 1 (dead code such as `(1 + 2*s*0.0)` and `0.42 / 1`), standards 1 (no semantic elements), efficiency 1 (CPU water vertex update every frame plus normals every other frame).
Strengths: in-game restart and sound effects; bright boat light and beams at night.
Weaknesses: at 48-57 s rocks are barely visible (shots t48, t57, face52); flat water (play, t30).



### judge4-gpt-6.3-astra

## B2-b425 — 19/20 · code 7/10

35.523 KB · 684 lines · 0 errors · 4 warnings

1. **2/2** No errors. Requests were limited to the permitted Three.js 0.170.0 module.
2. **2/2** The primitive tower and rocky base are distinct. Opposing rotating spotlights produce broad cones and reflected light.
3. **2/2** Up and Left changed speed and heading. Forward touch raised speed from 6.8 to 11.7.
4. **2/2** A random pickup raised the score from 0 to 1. Best remained 1 after reload.
5. **2/2** Start worked, rock contact produced a collision result and replay restored 0 points and 60 seconds.
6. **2/2** The HUD passed 60, 31 and 2 seconds before timeout. The bright sea became a dark night scene.
7. **1/2** Camera tracking and shadows work, but the animated sea looks nearly flat by day and loses much of its surface detail at night.
8. **2/2** The animation callback continued without errors and the canvas filled the resized portrait viewport.
9. **2/2** Both languages cover steering, scores, rock impact, timeout and replay.
10. **2/2** The module and HTML close with a complete running game.

**Code** (2, 2, 1, 1, 1) Named gameplay functions and reusable vectors help readability. Negative best values pass parsing, touch arrows use divs and the CPU water pass is expensive.

**Strengths**

- A separate restart control stays within reach during play.
- The opposing cones make the sweep direction easy to see.

**Weaknesses**

- At night the island foam looks like a solid gray disc and dark rocks blend into the sea.
- The water update rewrites every vertex each frame and rebuilds normals every second frame.



Judge files: ../../../judges/blind-20261222/
