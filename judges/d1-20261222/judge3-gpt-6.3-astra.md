# Blind desktop evaluation

I tested both pages in separate fresh headless Chrome profiles over loopback at 1920×1080 with software WebGL. I used mouse and keyboard input, inspected the rendered UI and screenshots, and monitored console errors, exceptions and failed requests. I scored after comparing both runs. Screenshots are in `work/`. I counted default overlap against quality, excluded deliberate overlap during focus tests, and treated filenames and command syntax as data. I did not grade frame rate.

## D1-58c7

| Item | Points | Observation |
|---|---:|---|
| 1 Desktop | 2 | The lighthouse wallpaper, icons and taskbar rendered. The clock matched 04:53 UTC and double-clicks opened all six apps. |
| 2 Window basics | 2 | I dragged Notes over Files, clicked Files to raise it, then closed Notes from its exposed title bar. |
| 3 Window extras | 2 | Edge and corner drags grew Files from 772×493 to 842×493 to 902×563. Taskbar restore and maximize/restore returned it to the resized bounds. |
| 4 Files | 2 | I created Alpha and test.txt, renamed them Beta and proof.txt, then deleted Beta. Only proof.txt of the pair remained after reload. |
| 5 Notes | 2 | I opened proof.txt from Files, typed Verified and pressed Ctrl+S. The text survived close, reopen and reload (0persist.jpg). |
| 6 Calculator | 2 | Button clicks and keystrokes each gave 47 for 12.5×4−3. Dividing 5 by 0 gave a specific warning. |
| 7 Terminal | 2 | Help and ls listed commands and files, cat returned Verified, mkdir updated Files (0check.jpg), rm -r removed the folder, echo printed hello and clear emptied history. An unknown command suggested help. |
| 8 3D game | 2 | Set sail started the 3D course. Left steering moved the boat, the score reached 25, the boat sank and Sail again restarted at a low score with best 25. |
| 9 Settings | 1 | Arabic mirrored the desktop, windows, menus and dialogs. Light and Arabic survived reload. The terminal pane kept its dark palette in light mode. |
| 10 Quality | 2 | No observed console errors or failed requests. All six windows tiled without overlap or clipping in all four theme and language combinations. |

**Rubric 19/20 · Code 9/10**

Structure 2 for shared window and file services with separate app logic. Naming 1 for dense abbreviations such as P, S, q and M. Robustness 2 for guarded storage and file rollback. Standards and accessibility 2 for native dialogs, labelled controls and live feedback. Efficiency 2 for conditional animation, adaptive rendering and resource disposal.

**Strengths**

- The six-window layout mirrors cleanly in Arabic (0dark.jpg, 0night.jpg).
- Notes and Terminal read the same saved content (0reopen.jpg, 0term.jpg).
- Closing a dirty note offers a direct Save action (0discard.jpg).

**Weaknesses**

- Light mode leaves a large dark terminal surface (0light.jpg).
- Rename and Delete use icons alone beside labelled creation actions, making them harder to identify at a glance (0make.jpg).
- The Notes picker flattens nested folders into a single path list, which makes folder browsing harder (0open.jpg).

## D1-c4f7

| Item | Points | Observation |
|---|---:|---|
| 1 Desktop | 2 | The gradient wallpaper, icons and taskbar rendered. The clock matched 04:53 AM UTC and double-clicks opened all six apps. |
| 2 Window basics | 2 | I dragged Notes, raised Files by clicking its exposed header and closed Notes successfully. |
| 3 Window extras | 2 | Edge and corner drags grew Files from 820×540 to 890×540 to 950×610. Taskbar restore and maximize/restore preserved the resized bounds. |
| 4 Files | 2 | I created Alpha and test.txt, renamed them Beta and proof.txt, then deleted Beta. Reload retained proof.txt and the deletion. |
| 5 Notes | 2 | I opened proof.txt from Files and saved Verified with Ctrl+S. Reopening before and after reload showed the same text (1persist.jpg). |
| 6 Calculator | 2 | Mouse and keyboard each produced 47 for 12.5×4−3. Dividing 5 by 0 displayed Error. |
| 7 Terminal | 2 | Help and ls listed commands and files, cat returned Verified, mkdir created probe in Files (1shared.jpg), rm -r removed it, echo printed hello and clear emptied history. The wrong command was rejected. |
| 8 3D game | 2 | Play started the 3D runner. Arrow keys moved the cube left and back to center. Game over showed 57 and Play again restarted scoring with best 57. |
| 9 Settings | 1 | Arabic and light mode persisted and translated controls, menus and dialogs. The terminal stayed dark and its Arabic help remained left aligned. |
| 10 Quality | 1 | No observed console errors or failed requests. In all four combinations the default cascade covered earlier apps, including most of Calculator. |

**Rubric 18/20 · Code 9/10**

Structure 2 for distinct app factories and shared window helpers. Naming 2 for descriptive functions such as fitRect and pickFile. Robustness 1 because the storage setter silently catches write failures. Standards and accessibility 2 for semantic controls, labelled inputs and pressed states. Efficiency 2 for pooled game objects, adaptive rendering and renderer disposal.

**Strengths**

- Files labels all four creation and editing actions (1make.jpg).
- The runner visibly responds to lane changes while the score advances (1left.jpg, 1right.jpg).
- Arabic file dialogs retain folder navigation and translated actions (1save.jpg).

**Weaknesses**

- Default stacking obscures several apps while leaving substantial desktop space unused (1dark.jpg, 1kept.jpg).
- Terminal retains a dark pane in light mode and left-aligns Arabic help (1terminal.jpg, 1arhelp.jpg).
- Division by zero gives only a generic Error message (1zero.jpg).

## Final scores

| label | rubric | code |
|---|---:|---:|
| D1-58c7 | 19/20 | 9/10 |
| D1-c4f7 | 18/20 | 9/10 |
