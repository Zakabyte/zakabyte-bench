Judge 4 (GPT-6.3 Astra, a second vendor), round 22 Dec 2026: the judge's notes on all eight files, as written. The judge saw random file names only.

# Blind HTML evaluation

I tested the eight local files in headless Chrome via Node and CDP. The final runs used work/clean.mjs with isolated profiles. I compared screenshots before scoring. Sizes use 1 KB = 1,000 bytes. Counts cover each final test run, including navigations. The four warnings per game were Chrome WebGL ReadPixels diagnostics. No page logged a JavaScript warning. Code subscores follow structure, readability, robustness, standards and efficiency in that order.

For B1 I checked desktop at 1440 × 900 and mobile at 390 × 844. Chrome reserved 15 px for the scrollbar. I compared rendered text, direction and saved settings across navigations. An immediate navigation twice showed the previous language on e90d during an initial pass. All four passed with 550 ms between selection and navigation. I treated names, format abbreviations and language selectors as intentional. I checked the second FAQ with keyboard focus and Space, comparing aria-expanded and panel height.

For B2 I observed live startup, then used a debugger hook in memory to drive the existing frame callback in 40 ms steps, skipping intermediate draws. I sent arrow keys and emulated a forward touch, then positioned the boat at a spawned coin and a rock to exercise the actual collision logic. I restarted, ran through 60 simulated seconds, resized from 720 × 450 to 480 × 600 and checked the best after reload. The tower stills use a separate camera angle for lighting inspection. I judged loop errors and resize only for item 8, as directed. I did not benchmark hardware frame rate or real-time duration. Item 10 covers completeness only.

## B1-3f62 — 20/20 · code 9/10

108.225 KB · 1780 lines · 0 errors · 0 warnings

1. **2/2** Only the local document loaded, with no console errors.
2. **2/2** Sticky header, hero, three features, three steps, three testimonials, three USD tiers with the middle emphasized, five FAQs and footer appear in order.
3. **2/2** All four locales updated the copy and persisted with Arabic RTL and the others LTR. Turkish text retained dotted and dotless letters.
4. **2/2** The reference to preparing a budget over tea reads naturally. The header, hero and pricing order mirror correctly.
5. **2/2** Gold emphasis separates the headline from the teal actions. The phone balances the copy without crowding it.
6. **2/2** The 375 px content area fit without overflow. The hamburger revealed all four section links.
7. **2/2** Floating coins, scroll reveals and hover lifts complement the phone. Reduced mode disables the main motion and caps residual effects at .001 ms.
8. **2/2** The dark hero and light pricing captures show distinct palettes. The toggle retained its changed state after reload.
9. **2/2** Space opened the focused native button’s panel from 0 to 112 px and aria-expanded changed to true.
10. **2/2** The inline styles, script and document are complete.

**Code** (2, 2, 2, 1, 2) Separate storage, pricing and reveal logic keeps the large translation set manageable. Observed sections are released after reveal. The scripts rely on var throughout, costing one standards point.

**Strengths**

- The mobile header preserves access to all four destinations.
- Arabic numerals and localized monthly prices extend into the product illustration and plans.

**Weaknesses**

- The privacy and terms links use demo handlers with fragment placeholders.
- Small secondary labels on the dark phone are much harder to read than its balance.

## B1-ae76 — 19/20 · code 9/10

59.444 KB · 713 lines · 0 errors · 0 warnings

1. **2/2** Only the local document loaded, with no console errors.
2. **2/2** Sticky header, hero, three features, three steps, three testimonials, three USD tiers with the middle emphasized, five FAQs and footer appear in order.
3. **2/2** All four locales updated the copy and persisted with Arabic RTL and the others LTR. Turkish text retained dotted and dotless letters.
4. **2/2** The restaurant-spending testimonial sounds conversational. The reading order and illustrated notebook mirror the Arabic copy.
5. **2/2** The gold underline and matching notebook spine unify the hero. The raised family card is easy to identify.
6. **1/2** Readable at 390 px with no overflow, but the desktop section links disappear without a mobile menu.
7. **2/2** The animated chart, observed reveals and card lifts work together. Reduced mode left zero animations.
8. **2/2** The dark hero and light pricing captures show distinct palettes. The toggle retained its changed state after reload.
9. **2/2** Space opened the focused native button’s panel from 0 to 148 px and aria-expanded changed to true.
10. **2/2** The inline styles, script and document are complete.

**Code** (2, 2, 2, 1, 2) Translation keys, guarded storage and observer logic are grouped clearly. The compact CSS remains organized by component. The scripts rely on var throughout, costing one standards point.

**Strengths**

- The headline gives the budgeting problem immediate prominence.
- The family plan contrasts clearly with both adjacent tiers.

**Weaknesses**

- The mobile header loses its section shortcuts.
- Company and legal links are tagged data-dummy and point to the top.

## B1-df54 — 19/20 · code 9/10

63.574 KB · 780 lines · 0 errors · 0 warnings

1. **2/2** Only the local document loaded, with no console errors.
2. **2/2** Sticky header, hero, three features, three steps, three testimonials, three USD tiers with the middle emphasized, five FAQs and footer appear in order.
3. **2/2** All four locales updated the copy and persisted with Arabic RTL and the others LTR. Turkish text retained dotted and dotless letters.
4. **2/2** The Ramadan and Rajab example feels specific to a household. Right-aligned copy and reversed card order support RTL.
5. **2/2** The grid, bound ledger and pencil form a coherent theme. Indigo and yellow make the family price prominent.
6. **1/2** Readable at 390 px with no overflow, but the desktop section links disappear without a mobile menu.
7. **2/2** The pencil writes ledger rows, cards lift and sections reveal. Reduced mode stopped the sequence and left zero animations.
8. **2/2** The dark hero and light pricing captures show distinct palettes. The toggle retained its changed state after reload.
9. **2/2** Space opened the focused native button’s panel from 0 to 118 px and aria-expanded changed to true.
10. **2/2** The inline styles, script and document are complete.

**Code** (2, 2, 2, 1, 2) The timed sequence checks motion preferences and visibility. Named helpers separate playback and localization. The scripts rely on var throughout, costing one standards point.

**Strengths**

- The ledger demonstrates entering an expense directly in the hero.
- The animation offers a visible pause control and checks whether the ledger is on screen.

**Weaknesses**

- The narrow header drops all section navigation.
- The pencil temporarily covers the left-side amount column on mobile.

## B1-e90d — 19/20 · code 9/10

60.544 KB · 871 lines · 0 errors · 0 warnings

1. **2/2** Only the local document loaded, with no console errors.
2. **2/2** Sticky header, hero, three features, three steps, three testimonials, three USD tiers with the middle emphasized, five FAQs and footer appear in order.
3. **2/2** All four locales updated the copy and persisted with Arabic RTL and the others LTR. Turkish text retained dotted and dotless letters.
4. **2/2** The Thursday review anecdote sounds idiomatic. The right-hand headline and mirrored spending rows read naturally.
5. **2/2** Mint emphasis and ruled lines connect the headline to the expense ledger. The two actions have distinct visual weights.
6. **1/2** Readable at 390 px with no overflow, but the desktop section links disappear without a mobile menu.
7. **2/2** The expense bars, scroll reveals and hover treatments reinforce the product. Reduced mode left zero animations.
8. **2/2** The dark hero and light pricing captures show distinct palettes. The toggle retained its changed state after reload.
9. **2/2** Space opened the focused native button’s panel from 0 to 114 px and aria-expanded changed to true.
10. **2/2** The inline styles, script and document are complete.

**Code** (2, 2, 2, 1, 2) The language routine also updates metadata and accessible labels. Currency formatting has a fallback and storage failures are caught. The scripts rely on var throughout, costing one standards point.

**Strengths**

- The hero shows concrete amounts for rent, food and school.
- Currency formatting isolates dollar amounts in RTL and adapts to other locales.

**Weaknesses**

- The header hides its section list at phone width without a replacement.
- The first immediate reload test briefly restored stale English and Arabic choices. The delayed repeat passed.

## B2-7edf — 20/20 · code 9/10

38.751 KB · 855 lines · 0 errors · 4 warnings

1. **2/2** No errors. Requests were limited to the permitted Three.js 0.170.0 module.
2. **2/2** A striped primitive tower rises above shoreline rocks. The rotating spotlight pair illuminates nearby rocks and water at night.
3. **2/2** Up and Left changed speed and heading. Forward touch raised speed from 5.6 to 8.9.
4. **2/2** A random pickup raised the score from 0 to 1. Best remained 1 after reload.
5. **2/2** Start worked, rock contact produced a collision result and replay restored 0 points and 60 seconds.
6. **2/2** The HUD passed 60, 31 and 2 seconds before timeout. The bright sea became a dark night scene.
7. **2/2** Moving highlights, distinct coin shadows and a trailing camera convey speed and distance.
8. **2/2** The animation callback continued without errors and the canvas filled the resized portrait viewport.
9. **2/2** English and Arabic instructions, touch captions and both result messages are legible.
10. **2/2** The module and HTML close with a complete running game.

**Code** (2, 2, 1, 2, 2) World reset, camera and effects are separated. Adaptive resolution limits rendering cost. Saved-score validation is incomplete.

**Strengths**

- The night beam visibly picks out a foreground rock.
- Touch buttons combine direction arrows with short bilingual captions.

**Weaknesses**

- The wake resolves into a chain of overlapping discs.
- The stored best accepts negative numbers through Number(value) without a lower bound.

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

## B2-baca — 19/20 · code 8/10

33.553 KB · 729 lines · 0 errors · 4 warnings

1. **2/2** No errors. Requests were limited to the permitted Three.js 0.170.0 module.
2. **2/2** A primitive red-and-white tower and cottage stand on rocks. The rotating beam casts a bright moving pool across the water.
3. **2/2** Up and Left changed speed and heading. Forward touch raised speed from 7.7 to 11.4.
4. **2/2** A random pickup raised the score from 0 to 1. Best remained 1 after reload.
5. **2/2** Start worked, rock contact produced a collision result and replay restored 0 points and 60 seconds.
6. **2/2** The HUD passed 60, 31 and 2 seconds before timeout. The bright sea became a dark night scene.
7. **1/2** The camera follows turns and shadows are present, but the near-black night water obscures the hull and the wake consists of discrete discs.
8. **2/2** The animation callback continued without errors and the canvas filled the resized portrait viewport.
9. **2/2** Arabic and English cover instructions, HUD, crash, timeout and replay with clear RTL result phrases.
10. **2/2** The module and HTML close with a complete running game.

**Code** (2, 2, 1, 1, 2) State, HUD and camera helpers are clear. Cached HUD values avoid redundant writes. Stored negative scores pass parsing and touch controls lose a standards point.

**Strengths**

- The illuminated coin and beam remain easy to find at night.
- The camera widens its field of view for portrait play.

**Weaknesses**

- The dark hull nearly disappears against the unlit water.
- Touch directions are div elements without native button semantics.

## B2-ddcd — 20/20 · code 10/10

55.291 KB · 944 lines · 0 errors · 4 warnings

1. **2/2** No errors. Requests were limited to the permitted Three.js 0.170.0 module and BufferGeometryUtils.
2. **2/2** The primitive banded tower, cottage and rocks form a clear silhouette. A rotating spotlight brightens the textured sea.
3. **2/2** Up and Left changed speed and heading. Forward touch raised speed from 8.3 to 11.2.
4. **2/2** A random pickup raised the score from 0 to 1. Best remained 1 after reload.
5. **2/2** Start worked, rock contact produced a collision result and replay restored 0 points and 60 seconds.
6. **2/2** The HUD passed 60, 31 and 2 seconds before timeout. The bright sea became a dark night scene.
7. **2/2** Ripples catch highlights, shadows anchor objects and the camera follows the curved twin wake smoothly.
8. **2/2** The animation callback continued without errors and the canvas filled the resized portrait viewport.
9. **2/2** Separate Arabic and English blocks explain steering and both endings, with explicit RTL on Arabic controls.
10. **2/2** The module and HTML close with a complete running game.

**Code** (2, 2, 2, 2, 2) Reusable buffers, instanced scenery and adaptive shadow updates limit repeated work. Input sets track multiple sources and saved scores have a lower bound.

**Strengths**

- The opening scene frames the whole island between the two instruction columns.
- Night reflections and foam help separate obstacles from open water.

**Weaknesses**

- White HUD labels lose contrast against bright daytime sky.
- The transparent right controls overlap bright reflections and can be hard to distinguish.

## Final scores

| Label | Rubric | Code |
|---|---:|---:|
| B1-3f62 | 20/20 | 9/10 |
| B1-ae76 | 19/20 | 9/10 |
| B1-df54 | 19/20 | 9/10 |
| B1-e90d | 19/20 | 9/10 |
| B2-7edf | 20/20 | 9/10 |
| B2-b425 | 19/20 | 7/10 |
| B2-baca | 19/20 | 8/10 |
| B2-ddcd | 20/20 | 10/10 |
