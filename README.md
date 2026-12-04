# Zakabyte Bench (اختبار ذكابايت)

Fixed tasks, one attempt per AI model, blind scoring by two judges. Everything is open: prompts, produced files, run records and judge notes.
Site: https://zakabyte.github.io/zakabyte-bench/  |  Video: https://youtu.be/D86tJpQS1Mo

- Prompts, verbatim as sent to every model (agentic delivery line included): [prompts/B1.md](prompts/B1.md) (multilingual landing page "Daftar"), [prompts/B2.md](prompts/B2.md) (three.js lighthouse boat game).
- `runs/<model>/<task>/`: the produced `index.html` (open it in a browser), a scrubbed `manifest.json` (time, tokens, cost, stop reason, output limit) and `judge-notes.md`.
- `judges/`: both judges' full notes per scoring round, the summaries, and the blind keys (published after scoring).
- Setup note: OpenCode caps every step at min(the model's output limit, 32,000) unless `OPENCODE_EXPERIMENTAL_OUTPUT_TOKEN_MAX` is set. Ergo's first B1 run stopped at that default (no file). It is listed as is, and re-run with the model's own 131,072 limit (config written and read back before the run).
- B2 pages load three.js 0.170.0 from unpkg because the prompt requires it. No trackers anywhere.

Caveats: single run per model and task, separate recordings, judges are Claude models, Claude costs are API-equivalent (subscription runs).
Licence: MIT.
