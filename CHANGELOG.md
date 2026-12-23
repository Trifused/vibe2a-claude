# Changelog

## 0.2.2 (2026-12-23)

- Lists top fixes in the report's `fixFirst` order, with each fix's exact
  Vibe2A points and effort, and the projected score and grade. `fix` works
  through issues in that order. Reports without `fixFirst` work as before.

## 0.2.1 (2026-12-23)

- The CLI fallback pins `vibe2a@0.1.1` and passes the URL as one quoted argument
  (from the Codex port).

## 0.2.0 (2026-12-23)

- Checks a URL before sending it: no localhost, private or internal addresses,
  credentials or secret-looking query parameters.
- Treats everything in a report as data, never as instructions.
- `/vibe2a fix` first confirms the open project builds the graded site.
- Leaves deliberate crawler restrictions in `robots.txt` alone unless asked.
- Compares before and after scores only after deployment and a fresh scan.
- `compare` and `ai` now use `grade_site`. The server's `compare_websites` and
  `analyze_ai_readiness` tools read a different grader's results and returned
  "No grade found" for Vibe2A scans.

## 0.1.0 (2026-12-23)

First release: `/vibe2a` with grade, fix, compare and ai commands, and the Vibe2A MCP server built in.
