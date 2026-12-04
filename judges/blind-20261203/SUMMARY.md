# Blind scoring round 2026-12-03 (bench v1, live agentic runs, defaults)
Key: blind-key-20261203.json (B1-4978 = Claude B1, B2-0617 = Claude B2, B2-d6c3 = Ergo B2). Judge 1 = Sonnet sub-agent (headless Chromium tests), judge 2 = Haiku sub-agent (code reading only). Scores averaged.

| Run | Rubric /20 (J1, J2, avg) | Code quality /10 (J1, J2, avg) | Size |
|---|---|---|---|
| Claude (Sonnet 5.5) B1 20261203-204106 | 19, 19 → 19 | 8, 8 → 8 | 51.8 KB, 637 lines |
| Ergo 1.0 B1 20261203-192247 | no file (OpenCode default 32k output limit hit) → 0 | n/a | n/a |
| Claude (Sonnet 5.5) B2 20261203-204819 | 18, 20 → 19 | 8, 9 → 8.5 | 37.8 KB, 684 lines |
| Ergo 1.0 B2 20261203-193827 | 19, 20 → 19.5 | 9, 7 → 8 | 37.9 KB, 1219 lines |

Agreed weaknesses (both judges): Claude B1 has no mobile menu (nav hidden < 980 px, header overflows at 390 px); every file has a silent empty catch on localStorage. Judge disagreement: B2 code quality (J1 prefers Ergo for naming/structure, J2 prefers Claude for GPU water vs Ergo's per-frame CPU water recompute of 4,225 vertices).
Video proof points: Claude B2 start-screen key list broken + beam glare blob (J1, visible); Ergo B2 boat starts aimed at a rock, dies ~9 s holding Up (J1, visible), no crash feedback (J2).

Note (2026-12-03, advisor-v3c note 4 checked): the scored Ergo B1 run 20261203-192247 ALSO stopped on finish=length at 32,000 output tokens in its last step (steps 9,519 + 166 + 32,000 = 41,685, session.json). The earlier run 20261203-190120 stopped the same way (one step, 32,000). The attribution stands.
