# Zakabyte Bench (اختبار ذكابايت)

Fixed tasks, one attempt per run, blind scoring by two to four judges per round. Everything is open: prompts, produced files, run records and judge notes.
Site: https://zakabyte.github.io/zakabyte-bench/  |  Video (Claude 5.6 round): https://youtu.be/cFZXkP2886M  |  Earlier video: https://youtu.be/1wDk7WpC8V8

- Prompts, verbatim as sent to every model (agentic delivery line included): [prompts/B1.md](prompts/B1.md) (multilingual landing page "Daftar"), [prompts/B2.md](prompts/B2.md) (three.js lighthouse boat game), [prompts/D1.md](prompts/D1.md) (harder task, Opus 5.5 and 5.6 only: a small desktop in the browser).
- `runs/<model>/<task>/`: the produced `index.html` (open it in a browser), a scrubbed `manifest.json` (time, tokens, cost, stop reason, output limit) and `judge-notes.md`.
- `judges/`: the judges' notes per scoring batch (22 Dec 2026: one batch of 8 files for B1/B2, one of 2 files for D1), the summaries, and the blind keys (published after scoring).
- Setup note: OpenCode caps every step at min(the model's output limit, 32,000) unless `OPENCODE_EXPERIMENTAL_OUTPUT_TOKEN_MAX` is set. Ergo's first B1 run stopped at that default (no file). It is listed as is, and re-run with the model's own 131,072 limit (config written and read back before the run).
- B2 pages load three.js 0.170.0 from unpkg because the prompt requires it. The D1 pages load three.js from cdnjs or jsDelivr; the Google Fonts link of the Opus 5.6 D1 page was removed. The site itself has no trackers.

Caveats: every row is a single run, scores and costs are not comparable across rounds, separate recordings, judges are AI models, most of them Claude (22 Dec: Claude Sonnet 5.6, one of the tested models, and one GPT-6.3 Astra judge, shown separately), a gap under 2 points of 20 is a tie, Claude costs are API-equivalent (subscription runs).
Licence: MIT.
