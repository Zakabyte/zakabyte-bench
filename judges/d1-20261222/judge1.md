# Judge G report

Setup: Chromium (Playwright, SwiftShader), 1920x1080, fresh profile per run, http.server on 127.0.0.1:8810/8811.
Same scripts for both files (common.py, t1-t7.py). Screenshots are in shots/ (z*.png are in this folder).
Machine load was about 28, so some screenshots were slow. Page time zone was UTC.

## D1-58c7

| # | Item | Score | What I did and what happened |
|---|---|---|---|
| 1 | Desktop | 2 | Wallpaper, 6 icons, taskbar. Clock 04:30 matched the system. Single click selects, double-click opens each app. |
| 2 | Window basics | 2 | Dragged Notes over Files; clicking Files brought it to the front; close works for all 6. |
| 3 | Window extras | 2 | Resized from e, se, s, w, n, nw with a 480px minimum; minimize and restore from taskbar; maximize and restore returned the same rect; title double-click maximizes. |
| 4 | Files | 2 | Created, renamed, deleted a folder; state was identical after reload. A duplicate name is refused with a message. |
| 5 | Notes | 2 | Opened from Files, Ctrl+S, reopened, reloaded: text kept. Save / Don't save / Cancel prompt; Save As with folder choice. |
| 6 | Calculator | 2 | 47 by mouse and by keyboard. 8/0 gives "Can't divide by zero", then recovers. |
| 7 | Terminal | 2 | All 7 commands work, also > and >>. mkdir folders showed in Files. Wrong command gives a clear message. |
| 8 | 3D game | 2 | Start, left/right steering (seen in screenshots), P pause, score rises, game over at 1006, restart works, pauses on focus loss. |
| 9 | Settings | 2 | Light/dark and en/ar applied to windows, dialogs, menus, terminal messages and game; RTL mirrors layout; kept after reload. |
| 10 | Quality | 2 | No console errors or failed requests in any run. All 6 apps open in 4 combos tile with no overlap or clipping. |

Total: **20/20**

Code: **9/10** (structure 2, naming 1: very terse names P, S, q, g, t in very long lines; robustness 2: rollback on failed save and storage-full message, though a corrupt store is silently reseeded; standards/accessibility 2: aria roles, native dialog, reduced motion; efficiency 2: pooled objects, loop stops when the game is not active).

Strengths
- All apps open at once without overlapping, in both directions (shots/A-t5-all-ar-light.png).
- Thorough Arabic and RTL, including game, terminal help and errors (z-A-term.png, z-A-game.png).
- Careful extras: Save/Don't save prompt, right-click menu in Files (shots/A-t2-unsaved.png, shots/A-t3-context.png).

Weaknesses
- In Arabic the terminal command lines are mirrored ("help ~ $"), odd for a shell (z-A-term.png).
- Because of the tiling, default windows are small; the game opens at only 772x493 (shots/A-t4-ready.png).
- Arabic file names with .txt display reordered as "txt.name" in the list (shots/A-t3-context.png).

## D1-c4f7

| # | Item | Score | What I did and what happened |
|---|---|---|---|
| 1 | Desktop | 2 | Wallpaper, 6 icons, taskbar. Clock 04:30 AM matched the system. Double-click opens each app. |
| 2 | Window basics | 2 | Same drag / bring-to-front / close test passed. |
| 3 | Window extras | 2 | Resize from the same 6 handles (520px minimum), minimize/restore, maximize/restore, title double-click all work. |
| 4 | Files | 2 | Create, rename, delete survive reload. Duplicate name refused. |
| 5 | Notes | 2 | Opened from Files, saved, reopened, reloaded: text kept. Unsaved prompt offers only Discard or Cancel. |
| 6 | Calculator | 2 | 47 by mouse and by keyboard. 8/0 gives "Error", then recovers. |
| 7 | Terminal | 2 | All 7 commands work, also > and >>. mkdir folders showed in Files. Wrong command reported. |
| 8 | 3D game | 2 | Start, lane change (seen in screenshots), P pause, score rises, game over, restart, pauses on focus loss. |
| 9 | Settings | 1 | Theme and language apply and persist, but the game and terminal are forced LTR (computed direction "ltr"), so Arabic punctuation and the key help are misplaced. |
| 10 | Quality | 1 | No console errors. All apps open cascade on top of each other, burying most windows; Settings needs a scroll at its default size (664 of 640px). |

Total: **18/20**

Code: **7/10** (structure 2, naming 2, robustness 1: storage write failures and close errors are swallowed, so "Saved" can be shown when nothing was stored; standards/accessibility 1: div modals without focus handling, Escape fails in the file picker, LTR Arabic; efficiency 1: the game keeps rendering while paused or unfocused unless minimized).

Strengths
- Every required feature worked in the tests, with no console errors (shots/B-t2-term.png).
- Clear, readable game with a jump/lane design and a full game-over state (shots/B-t4-right.png, shots/B-t4-over.png).
- Extras such as wallpaper choice and restore default files (shots/B-t5-all-en-light.png).

Weaknesses
- Arabic text in the game and terminal is laid out left-to-right (shots/B-t7-ar-over.png, z-B-term.png).
- Six open apps stack in a cascade (shots/B-t5-all-en-light.png).
- The Notes Open dialog ignores Escape right after it opens (shots/B-t3-picker.png).
- Minor: typing 5*-2 gives 5-2 = 3 (the minus replaces the times sign).

## Not tested
Frame rate (excluded), sound, mouse-hold steering in D1-58c7, jump key in D1-c4f7, touch, other browsers, other time zones.

| label | rubric | code |
|---|---|---|
| D1-58c7 | 20/20 | 9/10 |
| D1-c4f7 | 18/20 | 7/10 |
