> Superseded on 22 Dec 2026: our recording tool stopped both runs before the model's last check. These scores no longer count; see blind-20261222.

# Blind round 2026-12-03 (Opus 5.5), same rubric and judges as blind-20261203
Key: ../blind-key-20261203-opus.json (B1-0626 = Opus B1 20261203-211601, B2-bf41 = Opus B2 20261203-215140). J1 = Sonnet (headless Chromium), J2 = Haiku (code reading).

| Run | Rubric /20 (J1, J2 → avg) | Code /10 | Waste /10 | Size | Time | Equiv. cost |
|---|---|---|---|---|---|---|
| Opus 5.5 B1 | 20, 19 → 19.5 | 7, 8 → 7.5 | 8, 6 → 7 | 99 KB, 1561 lines | 671 s | $2.157 |
| Opus 5.5 B2 | 20, 20 → 20 | 9, 7 → 8 | 9, 6 → 7.5 | 49.6 KB, 950 lines | 616 s | $1.750 |

Series table (all averages):
| Task | Ergo 1.0 | Claude Sonnet 5.5 | Claude Opus 5.5 |
|---|---|---|---|
| B1 rubric / code / waste | 0 (no file) / – / 1 | 19 / 8 / 8 | 19.5 / 7.5 / 7 |
| B2 rubric / code / waste | 19.5 / 8 / 5 | 19 / 8.5 / 7 | 20 / 8 / 7.5 |
| B1 time / cost | 395 s / $0.148 | 215 s / $0.434* | 671 s / $2.157* |
| B2 time / cost | 440 s / $0.267 | 406 s / $0.703* | 616 s / $1.750* |
* API-equivalent, run on a subscription. Opus is the only B1 page with a working mobile menu (J1: scrollWidth 390 at 390 px). Opus B2 weakness: oversized white wake blob (J1); dead card hover in B1 (J2).
