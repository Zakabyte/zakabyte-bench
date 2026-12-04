# Blind judge 1b scores (headless Chromium, Playwright, software GL; B2 allowed only unpkg three@0.170.0)

## B1-0626 (task B1) - 101421 B (99.0 KB), 1561 lines, console errors/warnings 0, network requests 0
| # | Rubric | Score | Reason |
|---|---|---|---|
| 1 | zero errors/requests | 2 | 0 console msgs, 0 requests |
| 2 | 8 sections in order | 2 | header, hero, features(3), how(3), testimonials(3), pricing(3), FAQ(5), CTA band, footer; order correct |
| 3 | lang switch + persist | 2 | dropdown ar rtl / en,fr,tr ltr, h1 changes each time; fr+dark survived reload; tr has all of ç ğ ı İ ö ş ü |
| 4 | Arabic quality | 2 | natural MSA headline "اعرف أين يذهب مالك، وقرّر أنت إلى أين يذهب", 0 Latin leaks, mirrored layout |
| 5 | desktop design | 2 | strong hierarchy, teal/amber palette, phone+donut hero illustration, ruled-paper motif |
| 6 | mobile 390 | 2 | scrollWidth = 390 at 390 and 360 (AR+EN); hamburger opens nav (aria-expanded true); header CTA hidden <560 px |
| 7 | animation | 2 | animated hero, IntersectionObserver reveal, hovers; reduced-motion forces reveal opacity 1 |
| 8 | dark mode | 2 | toggle works, persists across reload, follows system if unset |
| 9 | accordion | 2 | 5 buttons, aria-expanded flips on Enter and Space |
| 10 | complete | 2 | complete |
**Rubric total 20/20**

| Code quality | Score | Reason |
|---|---|---|
| Structure | 2 | tokens, I18N dict, store/setLang/setTheme, sectioned CSS |
| Naming/readability | 2 | data-i18n keys, clear classes, comments |
| Robustness | 1 | silent `catch(e){}` in localStorage set (l.1312) and pre-paint script; Intl catch falls back without report |
| Standards | 1 | semantic HTML, CSS vars, aria; but `var`/IIFE and 17 inline style attrs |
| Efficiency | 1 | 99 KB / 1561 lines for 4 languages, heavy but not wasteful |
**Code quality 7/10**

Strengths: 1) mobile menu works: `#menu-toggle` opens `#site-nav` at 390 px, no overflow; 2) pre-paint script (l.11-24) restores lang+theme, no flash; 3) hero `.hero-grid` phone/donut SVG with floating chips, polished (screenshot 1440).
Weaknesses: 1) hero chip "هدف الادخار" overlaps the "الترفيه" bar row of the phone card; 2) silent empty catches (l.1312, l.14); 3) `var`, inline style attributes (17) and a ~100 KB file.

## B2-bf41 (task B2) - 50829 B (49.6 KB), 950 lines, console errors 0; warnings: only the SwiftShader "GPU stall due to ReadPixels" driver message (environment, not code); requests: only the three.js URL
| # | Rubric | Score | Reason |
|---|---|---|---|
| 1 | no errors/only allowed URL | 2 | clean, one allowed request |
| 2 | lighthouse + beam | 2 | red/white striped tower, keeper house, trees, rocky island; rotating shader beam + SpotLights (l.406, l.917) |
| 3 | controls | 2 | arrow keys steered boat in autopilot test; `#touch` buttons with pointer capture |
| 4 | coins/score/best | 2 | autopilot collected 4 coins, Score and Best HUD updated live; BEST_KEY persistence in code (not reloaded with score >0) |
| 5 | rock/screens | 2 | crashed into rock, "Game Over / You hit a rock!" panel bilingual; Play again/Menu; Enter restart gated by overT |
| 6 | timer + day/night | 2 | timer ran 60 to 47.5 with bar and phase label; updateEnvironment lerps sky/fog/beam/stars (night not seen live: 3.6 fps host) |
| 7 | water/shadow/camera | 2 | animated waves, shadows, follow cam with shake; screenshot looks polished (wake foam slightly oversized) |
| 8 | performance/resize | 2 | host-limited 3.6 fps (loaded SwiftShader); adaptive pixelRatio, dt clamp, resize handler, one rAF |
| 9 | bilingual | 2 | EN+AR on every label, Arabic spans dir=rtl lang=ar, Arabic text natural |
| 10 | complete | 2 | complete |
**Rubric total 20/20**

| Code quality | Score | Reason |
|---|---|---|
| Structure | 2 | sections, small update* functions, pools (coins, rings, bursts) |
| Naming | 2 | GAME_TIME, ISLAND_R, beamPivot, updateEnvironment |
| Robustness | 2 | dt clamp, blur resets keys, adaptive resolution, loadBest/saveBest guarded; one empty catch on setPointerCapture |
| Standards | 1 | ES module, const/let, CSS; but innerHTML and empty catches |
| Efficiency | 2 | pooled objects, grid-snapped water, shadow frustum follows boat |
**Code quality 9/10**

Strengths: 1) clean bilingual start card with key legend (`#start`); 2) lighthouse+island with house/trees looks recognisable in play, beam sweeps the sky; 3) coin pickup with ring+burst+audio, HUD pops, `#warn` "Open sea" arena edge.
Weaknesses: 1) wake foam in front of the camera is a large white blob at bottom of frame; 2) boat spawn (0,42) means the lighthouse sits at screen edge at start; 3) empty catch at l.598 and best-score storage only written on game end.

## Waste score /10
- Run P (B1): 8/10. One write, four targeted edits and one bash check, 0 failures, no loops; 82k tokens/671 s is high but fits a 99 KB four-language page, and the edits are purposeful fixes (mobile menu).
- Run Q (B2): 9/10. Write plus one bash check, no loops or retries, 67.6k tokens for a 950-line game with a working result; only deduction is the single check not catching the oversized wake blob.
