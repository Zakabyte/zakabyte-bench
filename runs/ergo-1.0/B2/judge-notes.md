# Judge notes: Ergo 1.0 (OpenCode, default 32k step limit) B2 (run 20261203-193827)

Blind id: B2-d6c3

### judge1-sonnet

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



### judge2-haiku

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



Full judge files and waste scores: ../../../judges/blind-20261203/
