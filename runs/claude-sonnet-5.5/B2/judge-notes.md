# Judge notes: Claude Sonnet 5.5 (Claude Code) B2 (run 20261203-204819)

Blind id: B2-0617

### judge1-sonnet

## B2-0617 (task B2) — 38737 B (37.8 KB), 684 lines, console errors/warnings 0, requests: only the three.js URL
| # | Rubric | Score | Reason |
|---|---|---|---|
| 1 | no errors/only allowed URL | 2 | clean |
| 2 | lighthouse + beam | 2 | primitives, two rotating SpotLights + shader cone; beam rotates (by code and seen) |
| 3 | controls | 2 | arrows/WASD moved boat; #touch pointer buttons (shown if touch) |
| 4 | coins/score/best | 2 | score reached 1 in test, Best updated live; localStorage key lighthouseRushBest |
| 5 | rock/screens | 1 | start/over/restart exist, restart via Enter worked; but start screen layout broken (each key `.keys` rendered as a full-width stacked bar, panel overflows 720 px) |
| 6 | timer + day/night | 2 | 60 s countdown + progress bar; dusk/night environment by `applyEnv` |
| 7 | water/shadow/camera | 1 | animated waves, shadows, follow cam good; but giant white glare blob bottom-left when beam points at the camera |
| 8 | performance/resize | 2 | ~200 frames in 12 s on CPU rendering, resize handler + pixel ratio, single rAF |
| 9 | bilingual | 2 | every label EN + AR with lang/dir=rtl |
| 10 | complete | 2 | complete |
**Rubric total 18/20**

| Code quality | Score | Reason |
|---|---|---|
| Structure | 2 | commented sections, small functions |
| Naming | 1 | terse globals (W, T, tc, kb) |
| Robustness | 2 | WebGL fallback message, dt clamp, blur resets keys, storage try/catch |
| Standards | 1 | ES module + const/let, but inline style attrs, innerHTML, silent catch |
| Efficiency | 2 | pooled bursts, shadow frustum follows action, shader beam |
**Code quality 8/10**

Strengths: 1) rocks have wake rings and a shader beam cone (line 304-327); 2) pooled coin burst + audio tone() feedback; 3) shadow camera follows action (line ~653) and WebGL-missing fallback (line 135).
Weaknesses: 1) start screen: arrow/WASD keys stack as 8 full-width bars (`.keys` styling clash, lines 86-87); 2) white glare blob fills bottom-left when the beam sweeps toward the camera; 3) first-person framing starts facing away from the lighthouse so the hero object is not visible in play at t=1-5 s.



### judge2-haiku

## B2-0617.html (blind id 0617)
Size 37.8 KB (38737 B), 684 lines.

Rubric (/20)
1. 2. Only the two allowed three.js URLs (65); no console calls.
2. 2. Lighthouse from tapering primitives with alternating bands (284-301); beam rotates (650) and lights the scene (323, 535).
3. 2. Keyboard map (479), touch pad (109-112, 493-499).
4. 2. Coins spawn (386-404), collect (630-636), best persists (435, 467).
5. 2. Rock hit ends game (559-564, 612); start, over and restart screens (78-107, 491).
6. 2. 60 s timer (440, 613); day to night cycle (501-540, 646-648).
7. 2. GPU water shader with foam (224-235), shadows (140-141, 215-219), smooth follow camera (582-600).
8. 2. dt clamp (607), DPR cap (138), resize handler (668-675). No stutter evidence in code; judged by code only.
9. 2. Arabic spans with dir=rtl throughout (73-114).
10. 2. Complete, closes at line 684.
Total: 20/20

Code quality (/10)
1. Structure 2: sectioned helpers, one wave function shared by CPU and GPU (147-170).
2. Naming 2: clear and consistent.
3. Correctness 1: four silent catches (428, 435, 467, 496); renderer failure is rethrown (134-136), which is good.
4. Standards 2: const/let, ES module, CSS variables (8), no inline on* attributes.
5. Efficiency 2: waves on the GPU, pooled burst meshes (407-415), shared geometry and materials.
Total: 9/10

Strengths
- Wave math shared by CPU and shader (147-170, 228-230), so the boat's bob matches the water.
- Lighthouse plus two counter-rotating spot lights and an additive beam shader (304-327, 650); beam strength ramps at night (535).
- Game feel: crash sink, camera shake and red flash (460, 572, 596), synth audio (417-429), FOV kick (598).

Weaknesses
- Silent catches (428, 435, 467, 496).
- Hit radius ISLAND_R 7.2 (127, 560) vs base cylinder radius 8 at the bottom (262): the boat can visually clip the island edge.
- Viewport blocks pinch zoom (line 5, maximum-scale=1, user-scalable=no); HUD aria-live off (72), overlays have no focus management.



Full judge files and waste scores: ../../../judges/blind-20261203/
