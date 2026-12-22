# Judge notes: Claude Opus 5.5, rerun (Claude Code) B1 (run 20261222-015725)

Blind id: B1-3f62

### judge1

## B1-3f62
| # | Item | Score | Reason |
|---|---|---|---|
|1|No errors/requests|2|0 and 0|
|2|Sections|2|All 8 in order (closing CTA sits in the footer)|
|3|Languages|2|All 4 switch and persist; correct Turkish letters|
|4|Arabic/RTL|2|Natural MSA, Arabic-Indic digits, correct mirroring|
|5|Desktop design|2|Strong hierarchy, rich hero mock-up, consistent cards|
|6|Mobile 390|2|No scroll; working hamburger menu (Escape and link click close it)|
|7|Animation|2|Staged chart and bars, floating coins; static under reduced motion|
|8|Dark mode|2|Works and persists|
|9|Accordion|2|aria-expanded, aria-controls, region, keyboard|
|10|Complete|2|Ends with </html>|

Total 20/20. Code 8/10 (structure 2, naming 2, correctness 2, standards 1: var throughout; efficiency 1: 105 KB, 1780 lines).
- Strengths: the only B1 file with a real mobile menu (shots/S-menu.png); richest detail (localised number formatting, monthly/yearly price toggle).
- Weaknesses: largest file by far (105 KB against 58-62 KB); silent `catch (e) {}` around storage, and `var` everywhere. Minor: at 1024 px a floating badge covers the avatars in the hero phone (shots/S-w1024.png).



### judge2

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



### judge3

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



### judge4-gpt-6.3-astra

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



Judge files: ../../../judges/blind-20261222/
