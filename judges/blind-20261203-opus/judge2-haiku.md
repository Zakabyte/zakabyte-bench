# Blind judge scores, round B (judge 2b)

Method: static reading and grep only. Nothing was rendered or run, so every "no console error" or "no stutter" point is a code-level judgement, not a measured one.

## File B1-0626.html (task B1, landing page)

Size: 101,421 bytes (99.1 KB), 1561 lines (wc).

### Rubric (/20)
1. 2. Only external URL is the favicon data URI and an inline svg xmlns; no console calls; no fonts or images.
2. 2. Order is header, hero (L657), features (L735), how (L763), testimonials (L791), pricing (L837), FAQ (L918), footer (L965). An extra CTA band sits before the footer (L951); it is not a violation.
3. 2. I18N covers ar/en/fr/tr (L1016-1294) with fallbacks (L1343-1348); lang saved (L1401) and restored (L1557); tr uses ı İ ç ğ ş ü ö.
4. 2. Natural MSA copy, no English leaks in ar strings; dir flips in applyLang (L1383).
5. 2. Clear type scale, warm palette with dark-mode tokens (L28-101), spacing system, hero illustration.
6. 2. Static only: overflow-x clip (L105, L109), menu toggle under 879px (L237-249). Not rendered.
7. 1. Reveal, morph, float and draw animations are good and reduced-motion is handled (L565-573). But the card hover lift is dead: `.js .reveal.is-visible{transform:none}` (L561, specificity 0,3,0) overrides `.card:hover{transform}` (L407, 0,2,0). Cards on features, testimonials, steps and plans do not lift on hover.
8. 2. Theme tokens (L69-101), toggle (L1414-1416), persisted (L1415, L1412), system-pref fallback (L1417-1425).
9. 2. Native buttons with aria-expanded and aria-controls (L927-936), region role, toggle logic (L1515-1522).
10. 2. Complete file, closes at L1561.

Total: 19/20

### Code quality (/10)
1. Structure: 2. Commented sections in CSS (L27-L575) and JS; functions per concern (L1315-1557).
2. Naming: 2. Clear names (applyLang, renderPrices, parseAttrMap); helpful comments (L1013-1014, L1320).
3. Correctness and robustness: 1. Silent catch blocks (L14, L1312) against the repo rule; dead card hover (L407 vs L561).
4. Standards: 1. Semantic HTML and no inline handlers (both good) and CSS variables for theme (good); but 41 uses of `var` in the script (L1009-1558) instead of const/let.
5. Efficiency: 2. Scroll handler is rAF-throttled (L1527-1534) and uses one IntersectionObserver with unobserve (L1543-1550). The 99 KB size is mostly the four-language copy (L1016-1294).

Total: 8/10. Size 99.1 KB, 1561 lines, console statements 0 in code (not run).

### Strengths
1. Arabic copy is the source of truth, harvested from the markup (L1320-1331), and the language switch rewrites every `data-i18n` node and attribute (L1385-1388).
2. Reduced-motion is handled in CSS (L565-573), in JS for reveal (L1318, L1540-1541), and for price animation (L1369).
3. Hero illustration is CSS and SVG only: morphing blob (L304-309, L381), donut draw (L330-337), rising coins (L370-373, L388), with no external assets.

### Weaknesses
1. Card hover lift is overridden by the reveal class (L407 vs L561), so the card micro-interaction the brief asked for does not fire on feature, testimonial, step or plan cards.
2. Storage errors are swallowed silently (L14, L1312, L1357 path is a fallback), which breaks the repo's no-silent-except rule.
3. Script is legacy `var` style throughout (L1009-1558), and the 99 KB single file is largely duplicated copy across four languages (L1016-1294).

## File B2-bf41.html (task B2, three.js game)

Size: 50,829 bytes (49.6 KB), 950 lines (wc).

### Rubric (/20)
1. 2. Importmap is exact (L155); no other network URL; no console calls in code. Not executed.
2. 2. Island from primitives (L346-374), striped tower, cap, rail and lantern (L375-403). Beam is a rotating pivot (L923) with spot and point lights (L424-436, L702-703).
3. 2. Keys in keyMap (L579-580); touch pad with pointer events (L143-152, L594-603), shown when body.touch.playing (L69).
4. 2. Coins spawn (L529-539), pick up with score++ (L814-816), best stored (L173-175, L633).
5. 2. Rock collision (L722-725, L747-755); start (L104), game-over and restart (L125-138, L645-646), menu (L644, L647).
6. 2. 60 s timer (L171, L897-898); day-night from timeLeft (L902, L676-719).
7. 2. Water shader displacement and crest (L274-293); shadows (L243-246, L429-431); smooth follow camera (L834-857).
8. 2. rAF loop (L877-878), dt clamp (L881), adaptive pixel ratio (L884-892), resize with fov switch (L860-869). Not measured live.
9. 2. Arabic spans carry dir and lang with unicode-bidi isolate (L13, L97, L107, L136).
10. 2. Complete, closes at L950.

Total: 20/20 (static; nothing was run)

### Code quality (/10)
1. Structure: 2. Section headers (L159, L181, L251, L268, L298, L343, L405, L453, L531, L605, L665, L721, L831, L859, L871).
2. Naming: 1. Several short or cryptic names (hs, hb, hl, hr at L762-766; k, lh, tmpV); dense one-liners (L166-168, L332).
3. Correctness and robustness: 1. Empty catch blocks (L175, L556, L598) break the repo rule; a per-frame DOM toggle (L744).
4. Standards: 1. Module script, const/let and no inline handlers (good) and aria labels on touch buttons (good); but no CSS variables and no semantic landmarks. Zoom is blocked by the viewport meta (L5, user-scalable=no).
5. Efficiency: 2. Pooled coins (L521-528), rings (L543-546) and wake (InstancedMesh, L480-485), with no per-frame allocation; adaptive pixel ratio (L884-892).

Total: 7/10. Size 49.6 KB, 950 lines, console statements 0 in code (not run).

### Strengths
1. Water is a shader-displaced plane with crest tint (L274-293), and the JS waveH (L166-169) mirrors the GLSL so the boat floats on the same surface.
2. Allocation-free game objects: pooled coins (L521-528), instanced wake (L480-485) and ring pool (L543-551).
3. Frame loop is well built: rAF first (L877-878), dt clamp against tab switches (L881), adaptive DPR with a floor (L884-892).

### Weaknesses
1. Empty catch blocks swallow errors (L175, L556, L598).
2. Per-frame DOM writes: `ui.warn` class toggle (L744) and timer bar style string (L656).
3. Viewport blocks pinch zoom (L5: maximum-scale=1, user-scalable=no), an accessibility regression; and short or dense names (L762-766, L166-168) hurt readability.

## Waste score (blind, judge 2b)

Run P (task B1): 6 tool calls (write 1, edit 4, bash 1), 81,740 output tokens, 671 s, no failed calls or loops.
- Tokens per KB of final code: 81,740 / 99.1 = about 825.
- Four edits after the write show a draft that needed rework. No undo was visible, and the dead card hover (B1 weakness 1) was not fixed.
- Reasoning share is not in the brief, so it is not scored.
- Waste score: 6/10 (lean call count; rework and heavy output for the size).

Run Q (task B2): 2 tool calls (write 1, bash 1), 67,568 output tokens, 616 s, no failed calls or loops.
- Tokens per KB of final code: 67,568 / 49.6 = about 1,362.
- One clean write with no rework, but output is well above what the file itself needs, which suggests long reasoning before the write.
- Reasoning share is not in the brief, so it is not scored.
- Waste score: 6/10 (lean tool use, heavy token burn per KB).

## Summary
| File | Task | Rubric /20 | Code quality /10 | Size | Waste /10 |
|---|---|---|---|---|---|
| B1-0626.html | B1 | 19 | 8 | 99.1 KB, 1561 lines | 6 (run P) |
| B2-bf41.html | B2 | 20 | 7 | 49.6 KB, 950 lines | 6 (run Q) |

Caveat: all points are from reading the code. Runtime checks (console, network, mobile scroll, frame stutter) still need a live run.
