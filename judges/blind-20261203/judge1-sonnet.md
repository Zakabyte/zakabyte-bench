# Blind judge 1 scores (headless Chromium, software GL; unpkg three@0.170.0 allowed, all else blocked)

## B1-4978 (task B1) — 53029 B (51.8 KB), 637 lines, console errors/warnings 0, network requests 0
| # | Rubric | Score | Reason |
|---|---|---|---|
| 1 | zero errors/requests | 2 | 0 console msgs, 0 requests |
| 2 | 8 sections in order | 2 | header, hero, features, how(3), testimonials(3), pricing(3), FAQ(5), footer |
| 3 | lang switch + persist | 2 | ar rtl / en,fr,tr ltr; h1 changes; fr+dark survived reload; tr has ç ğ ı İ ö ş ü |
| 4 | Arabic quality | 2 | natural MSA ("يعينكم", "ميزانية أسرتك في دفتر واحد"), no Latin leaks, mirrored layout |
| 5 | desktop design | 2 | clear hierarchy, green/amber palette, phone+donut hero, good spacing |
| 6 | mobile 390 | 1 | no hamburger; header overflows: docElement scrollWidth 406 at 390 EN, 373 at 360 AR; theme toggle clipped, CTA wraps to 3 lines |
| 7 | animation | 2 | hero SVG, reveal via IntersectionObserver, hover states, reduced-motion kills anim and shows content |
| 8 | dark mode | 2 | toggle works, persists (data-theme=dark after reload), aria-pressed |
| 9 | accordion | 2 | button in h3, aria-expanded/aria-controls, region role, Enter toggles |
| 10 | complete code | 2 | complete, closes properly |
**Rubric total 19/20**

| Code quality | Score | Reason |
|---|---|---|
| Structure | 2 | one T dictionary + setLang/setTheme, CSS sectioned |
| Naming/readability | 2 | data-i18n keys, clear classes |
| Correctness/robustness | 1 | header overflow on mobile; `store()` has silent empty catch |
| Standards | 1 | semantic HTML, CSS vars, but `var`/IIFE and inline style attrs |
| Efficiency | 2 | size sensible for 4 languages, observer unobserves after reveal |
**Code quality 8/10**

Strengths (proof): 1) pre-paint script lines 9-20 restores lang+theme, no flash; 2) `<h3><button aria-expanded aria-controls>` FAQ at lines 401-405; 3) fully translated incl. aria labels/title (data-i18n-aria), Turkish chars all present.
Weaknesses (proof): 1) at 390 px in EN the header CTA runs off the right edge (right=406) and the dark toggle is cut off; 2) no mobile menu: `nav.main{display:none}` below breakpoint, nav links unreachable; 3) empty `catch(e){}` in `store()` (line ~589) and `body{overflow-x:hidden}` hides rather than fixes the overflow.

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

## B2-d6c3 (task B2) — 38824 B (37.9 KB), 1219 lines, console errors/warnings 0, requests: only the three.js URL
| # | Rubric | Score | Reason |
|---|---|---|---|
| 1 | no errors/only allowed URL | 2 | clean |
| 2 | lighthouse + beam | 2 | red/white striped tower, rocky island, SpotLight 45->1900 intensity + cone opacity ramp with night |
| 3 | controls | 2 | arrows moved boat; `#touchControls` with 4 buttons, pointer capture, `pointer:coarse` media |
| 4 | coins/score/best | 1 | coins visible and spawned; collection not witnessed in my short test, score/best code and STORAGE_KEY present |
| 5 | rock/screens | 2 | hit rock in ~9 s, "Shipwrecked!" bilingual panel with Restart; start screen tidy |
| 6 | timer + day/night | 2 | m:ss countdown, cycle = elapsed/60 s |
| 7 | water/shadow/camera | 2 | animated waves, soft shadows, third-person cam behind boat with wake; polished look |
| 8 | performance/resize | 2 | ~190 frames in 12 s on CPU rendering, resize handler, rAF once |
| 9 | bilingual | 2 | EN | AR labels everywhere, Arabic lines rtl |
| 10 | complete | 2 | complete |
**Rubric total 19/20**

| Code quality | Score | Reason |
|---|---|---|
| Structure | 2 | named constants, STATE enum, sectioned |
| Naming | 2 | descriptive (beamPivot, GAME_DURATION) |
| Robustness | 2 | clamped dt, held keys released on blur, storage try/catch |
| Standards | 1 | focus-visible and aria-labels, but innerHTML and inline style |
| Efficiency | 2 | 1024 shadow map, single rAF |
**Code quality 9/10**

Strengths: 1) start card clean and bilingual, lighthouse/island visible behind the blur; 2) touch buttons have aria-label "Left | يسار" etc. (lines 392-397); 3) game-over panel with reason text in both languages (lines 1093-1097).
Weaknesses: 1) boat starts pointing straight at a rock and dies ~9 s into holding Up, harsh first play; 2) daytime beam is nearly invisible (opacity 0.018), the beam only matters late; 3) HUD uses "Score | النقاط" inline pipe style rather than separate Arabic labels, slightly cramped.

## B2 comparison
B2-d6c3 (19, 9/10) beats B2-0617 (18, 8/10) on polish and clean start screen; B2-0617 has the richer beam shader and live-verified coin pickup but a broken start-screen key list and a glare blob.

## Waste score /10 (blind)
- Run X (B1, no file written): 1/10. 41,685 tokens and 395 s produced no deliverable; a glob and a todo list are the only calls, so nearly all effort was wasted.
- Run Y (B1, single write): 8/10. One purposeful write gave a complete 51.8 KB page, with no loops or unrelated calls; it loses points only for no self-test and heavy tokens (32k) for one shot.
- Run Z (B2-d6c3, 28 calls): 6/10. Self-testing with its own script found real fixes and there were 0 failed calls, but one identical test ran 3 times (loop flag), plus a todowrite at both ends, 3 full-file writes and about 46k tokens.
- Run W (B2-0617, single write): 7/10. No loops, reads or retries, and the result is complete in one step; it loses points for 53.8k tokens (highest) with no self-test, and the shipped page has a visible start-screen layout bug a single check would have caught.
