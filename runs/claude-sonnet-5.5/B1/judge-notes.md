# Judge notes: Claude Sonnet 5.5 (Claude Code) B1 (run 20261203-204106)

Blind id: B1-4978

### judge1-sonnet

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



### judge2-haiku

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



Full judge files and waste scores: ../../../judges/blind-20261203/
