# Judge notes: Claude Opus 5.5 (Claude Code) B2 (run 20261203-215140)

Blind id: B2-bf41

### judge1-sonnet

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



### judge2-haiku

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



Full judge files and waste scores: ../../../judges/blind-20261203-opus/
