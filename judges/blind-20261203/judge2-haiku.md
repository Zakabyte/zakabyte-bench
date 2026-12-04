# Blind judge scores (judge 2, read-only, by code reading; no browser run)

Method: rubric and code-quality items were judged from the source only. Console, network, stutter and visual items are inferred from code, not from a headless capture. Grep checks: no `console.*` calls in any file; external URLs only the two allowed three.js URLs in both B2 files; B1 has only the SVG xmlns string and CSS `data:` masks (not requests).

## B1-4978.html
Size 51.8 KB (53029 B), 637 lines.

Rubric (/20)
1. 2. No external URLs, no console calls; CSS data: masks are not requests.
2. 2. Header, hero, features, how, testimonials, pricing, FAQ, footer in order (extra CTA band at lines 410-416, harmless).
3. 2. 95 keys in each of ar/en/fr/tr, none missing (checked); dir set in setLang (593); persisted (599); TR chars present (e.g. 571, 578).
4. 2. Natural MSA copy (449-477); RTL mirroring CSS (81-82, 89, 155).
5. 2. Clear hierarchy: clamp type scale (93, 122), hero illustration, card system (126), raised middle plan (203).
6. 1. Nav is hidden below 980px (60, 208-210) with no menu toggle; body overflow-x:hidden (43) hides overflow rather than fixing it.
7. 2. Reveal (193-194, 625-630), float/bob/draw animations (103-116), reduced-motion kills all (214-218).
8. 2. prefers-color-scheme fallback (16), toggle with persist (603-605, 611), full dark tokens (32-40).
9. 2. Native buttons with aria-expanded and aria-controls (401, 615-620).
10. 2. Complete, closes at line 637.
Total: 19/20

Code quality (/10)
1. Structure 2: clear sections and CSS blocks; one big i18n object (442-586) is fine as data.
2. Naming 2: meaningful, consistent.
3. Correctness 1: silent catches on storage (13, 589).
4. Standards 1: ES5 `var` in head and IIFE, many inline style attributes (256, 333, 401); CSS vars and semantic HTML are good; no inline on* attributes.
5. Efficiency 2: no per-frame JS; setLang touches DOM only on switch.
Total: 8/10

Strengths
- Head script restores lang and theme before first paint (9-19): no flash.
- Complete i18n dictionary with dir switching and persistence (442-599).
- Reduced-motion handled in CSS (214-218) and in JS with reveal fallback (625, 630).

Weaknesses
- No mobile navigation: nav.main hidden below 980px (60, 208-210), no menu toggle; on 390 px only lang and theme remain.
- Silent catches (13, 589) and body overflow-x:hidden (43) masks overflow instead of fixing it.
- Inline style attributes for delays and layout (256, 333, 401) and ES5 var style in JS.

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

## B2-d6c3.html (blind id d6c3)
Size 37.9 KB (38824 B), 1219 lines (2-space indent).

Rubric (/20)
1. 2. Only the two allowed three.js URLs (328); no console calls.
2. 2. Tapered red and white tower (567-578), lantern, cap and rail (586-638); beam rotates (902) and lights the scene (666-669, 904).
3. 2. Keyboard map (1105-1114, 1116-1137); touch buttons (389-398, 1144-1161).
4. 2. Coin spawn (794-813), collect (997-1009), best persists (422, 1081-1085).
5. 2. Rock and island collision (1018-1033); overlays (368-386); restart via button, Enter, R (1122-1128, 1164).
6. 2. M:SS timer (1035-1041, 342); day-night from cycle (871-926).
7. 2. CPU-displaced water (912-919), shadows (469-495), camera follow (972-994), boat wake (751-761).
8. 2. No stutter evidence in code; resize handler (1166-1171). Per-frame vertex loop is a cost, not a stutter.
9. 2. Arabic spans with dir=rtl (350, 354, 364, 1093-1097).
10. 2. Complete, closes at line 1220.
Total: 20/20

Code quality (/10)
1. Structure 2: small helpers (makeMesh 502-509, updateEnvironment 871-926) and clear sections.
2. Naming 2: clear and consistent.
3. Correctness 1: empty catch blocks (449-451, 457-458); spawnCoin falls back to the last invalid candidate after 80 tries (797-803).
4. Standards 1: hard-coded colours with no CSS variables (27, 116, 167); innerHTML with inline style (1094, 1097); otherwise semantic and module-based.
5. Efficiency 1: every frame it displaces 4225 water vertices and recomputes normals (912-919), where 0617 does this on the GPU.
Total: 7/10

Strengths
- makeMesh helper (502-509) and one updateEnvironment function (871-926) keep the scene code tidy.
- Hazards avoid the start zone and each other (690-700); collision radius consistent between placement and hit test (685, 1027).
- Good UI state handling: hidden attributes, canvas aria-label (474), R restart (1126), input cleared on blur and hidden tab (1139-1142).

Weaknesses
- Per-frame CPU water: 4225 vertices and computeVertexNormals every frame (912-919).
- Silent catches (449-451, 457-458) and fallback to an invalid coin position (797-803).
- No CSS variables or theme tokens (27, 116, 167); no crash feedback, the run ends instantly (1074-1103).

## B2 comparison
B2-0617 and B2-d6c3 both score 20/20 on the rubric, but 0617 leads on code quality (9/10 vs 7/10) and on visual feel (GPU water and beam shaders, crash sink, shake and flash); d6c3 is tidier to read but does more work per frame on the CPU.

## Waste score (blind, judge 2; 10 = lean and purposeful, 0 = mostly wasted effort)

- Run X (B1): 1/10. Two calls, then 41,685 output tokens with no file written, stopped at the 32,000-token per-step limit; all effort wasted.
- Run Y (B1): 8/10. One write of the 51.8 KB page, no repeats or loops; deducted because nothing was self-tested.
- Run Z (B2, file B2-d6c3): 4/10. 28 calls with 0 failures, but most bash calls run a self-written test script and the identical test command ran 3 times (loop); 46,685 output tokens.
- Run W (B2, file B2-0617): 7/10. One write, no loops or repeats, but 53.8k output tokens for a 37.8 KB file and no self-test.
