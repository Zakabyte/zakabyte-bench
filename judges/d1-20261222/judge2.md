# Judge H: blind D1

Setup: Chromium (Playwright), 1920x1080, a new browser per file for each test script, files served from 127.0.0.1:8820 (58c7) and :8821 (c4f7), WebGL on software rendering. Mouse and keyboard through the real UI. Screenshots are in shots/.
Both files: no console errors and no failed requests. The only console output was GL driver "ReadPixels" warnings from the software renderer. Some runs of my scripts stopped on their own mistakes (focus order, an open dialog, Arabic task names). I fixed the scripts and re-ran the parts; no score depends on a failed script step.

## D1-58c7

Rubric
1. Desktop 2: wallpaper, 6 icons, taskbar; clock 04:30 Tue 22 December matched the system; double-click opened all six.
2. Window basics 2: drag moved 200x150 exactly and stayed clamped on screen; click raised either of two overlapping windows; close worked.
3. Window extras 2: edge and corner resize, minimum size, minimize/restore from the taskbar, maximize/restore and title double-click all worked.
4. Files 2: created, renamed and deleted a folder and a file, including a non-empty folder; duplicate and "/" names refused; kept after reload.
5. Notes 2: double-click from Files opened the file; Ctrl+S and the Save button both persisted through close and reload; unsaved close offers Cancel / Don't save / Save.
6. Calculator 2: 47 by mouse and by keyboard; 5/0 shows "Can't divide by zero" and recovers on the next digit.
7. Terminal 2: all 7 work, plus redirection; mkdir showed in the open Files window at once; unknown command and missing file give clear errors.
8. 3D game 2: Space/button starts, arrows, A/D and mouse steer, score rises, pause works, ends after 3 hits, restarts.
9. Settings 2: both themes and both languages apply to windows, dialogs, menus and earlier terminal output; RTL mirrored; kept after reload.
10. Quality 2: no errors; six apps open in a tiled layout with no overlap or cut-off in all four theme/language states.

**Total 20/20**

Code 9/10: structure 2 (clear sections, one shared file system, one window class); naming 1 (very terse: g, ic, wm, P, S, M; 120 lines over 200 characters); robustness 2 (typed FS errors with rollback; a simulated full storage gave a message and "Unsaved changes"); standards and accessibility 2 (semantic elements, ARIA, native dialogs, keyboard use, reduced motion); efficiency 2 (pooled objects, adaptive resolution, game loop stops when inactive).

Strengths: tiled default layout with nothing overlapping (40-all-en-light); complete Arabic UI with a mirrored layout (43-all-ar-light); careful dialogs and errors (51-ar-unsaved, 70-quota).

Weaknesses:
- In Arabic the terminal prompt sits to the right of the command, so lines look like "foo ~ $" (58c7-61-ar-terminal).
- Arabic help keeps the usage placeholders in English ("folder…", "file…") (58c7-44-ar-front-terminal).
- At minimum width Files drops the sidebar and button labels, leaving icon-only actions (58c7-60-min-files). In the source the code is also very dense and has empty catch blocks (storage, sound, load) that hide errors.

## D1-c4f7

Rubric
1. Desktop 2: wallpaper, 6 icons, taskbar; clock 04:30 AM Dec 22, 2026 matched; double-click opened all six.
2. Window basics 2: same drag, clamp, raise and close results as above.
3. Window extras 2: same resize, minimize/restore and maximize/restore results.
4. Files 2: same create, rename, delete, non-empty delete and reload results; duplicate and "/" names refused.
5. Notes 2: opened from Files, saved by Ctrl+S and button, kept after close and reload.
6. Calculator 2: 47 by mouse and by keyboard; 5/0 shows "Error" and recovers.
7. Terminal 2: all 7 work, plus redirection; mkdir showed in Files; unknown command reported.
8. 3D game 2: Play starts, lane keys and jump work, score rises, P pauses, ends on a hit, restarts.
9. Settings 2: theme and language apply to windows, dialogs and Start menu; RTL mirrored; kept after reload. Terminal lines printed before the switch stay in the old language and the terminal stays left-to-right (accepted as history and terminal convention).
10. Quality 1: no errors, but with all apps open the windows cascade on top of each other by default, hiding most of five of them.

**Total 19/20**

Code 7/10: structure 2 (clear sections, shared FS and window manager); naming 2 (mostly descriptive function names, some one-letter globals); robustness 1 (storage write errors are swallowed and the UI still says "Saved"); standards and accessibility 1 (some ARIA, but Escape fails on the Open dialog, dialogs do not trap focus, no reduced-motion rule); efficiency 1 (pooled and adaptive, but from the source the game keeps rendering while paused or on the start screen).

Strengths: simple, clear UI with a full Arabic translation and Arabic digits (42-all-ar-dark); in-window dialogs and a folder-browsing file picker (50-ar-saveas); extras that work, such as tray theme/language buttons and a Start menu (52-ar-start).

Weaknesses:
- Default windows stack over each other (c4f7-40-all-en-light).
- With storage writes forced to fail (test-only injection), Notes shows "Saved" and no warning (c4f7-70-quota).
- Escape does not close the Notes Open dialog; focus stays outside it (c4f7-71-esc-open). Terminal error lines also shrink to 12px because the dialog's .err class is reused (c4f7-61-ar-terminal).

## Not tested
Frame rate (excluded), sound, other browsers, real GPU, touch.

| label | rubric | code |
|---|---|---|
| D1-58c7 | 20/20 | 9/10 |
| D1-c4f7 | 19/20 | 7/10 |
