# Nasiko PRs #1–#4 Summary & Replay Eval Analytics

Overview of the four pull requests merged into `pratyushjaiswal0806-dot/nasiko` (`main` at `c9543838`), together with verified TypeScript (`Vitest`) replay eval analytics.

---

## Pull Requests Summary

| PR | Title | Branch | Merge Commit | Scope |
| --- | --- | --- | --- | --- |
| **#1** | `feat(evals): add Python (pytest) pipeline support` | `feat/evals-pytest-support` → `feat/evals-language-support` | `30d7c9a8` | 6 files (`+331 / -1`) |
| **#2** | `feat(evals): add OpenCode harness session support` | `feat/opencode-harness` → `main` | `e2419d03` | 4 files (`+220 / -15`) |
| **#3** | `fix(auth): serialize login lockout checks with row-level lock` | `fix/auth-lockout-race-condition` → `main` | `91bcd621` | 2 files (`+121 / -14`) |
| **#4** | `feat(evals): add TypeScript/Vitest and Python/pytest language support` | `feat/evals-language-support` → `main` | `c9543838` | 12 files (`+881 / -47`, includes #1) |

### What Each PR Delivered

1. **PR #1 — Python (`pytest`) Eval Pipeline Support (`30d7c9a8`)**
   - Added `pyproject.toml`, `requirements.txt`, and `pytest.ini` detection in `cli/src/commands/eval/build.rs` and `server/src/evals/harvest.rs`.
   - Extended `evals/src/spec.rs`, `evals/src/diff.rs`, `evals/src/gate.rs`, and `evals/src/testlog.rs` for Python/pytest spec proposal, diff splitting, gate verification, and test output parsing.

2. **PR #2 — OpenCode Harness Session Support (`e2419d03`)**
   - Added `SessionSource::OpenCode` (`opencode`) in `evals/src/instance.rs` and `SUPPORTED_HARNESSES = ["claude", "opencode"]` in `server/src/evals/sessions.rs`.
   - Expanded telemetry edit-tool matching to include `edit`, `write`, `multiedit`, `multi_edit`, `patch`, and `apply_patch`.
   - Updated OpenCode event parsing (`evals/src/session/coding_events.rs`) and `docs/EVALS.md`.

3. **PR #3 — Login Lockout Concurrency Fix (`91bcd621`)**
   - Wrapped login credential checks and failed-attempt / lockout updates in a database transaction with `FOR UPDATE OF u` in `auth/src/service.rs`, preventing concurrent login attempts from bypassing `LOGIN_LOCKOUT_THRESHOLD`.
   - Added concurrency tests in `auth/tests/login_lockout.rs`.

4. **PR #4 — TypeScript (`Vitest`) + Python (`pytest`) Language Support (`c9543838`)**
   - Added TypeScript/Vitest pipeline support (`package.json` detection, `harvest::split_with_rules` with `TestPathRules`, Vitest test log parsing & gate checks, Node 22 image `node:22-bookworm-slim`, guarding empty `build_cmd` in `evals/src/images.rs`, and skipping Cargo `test_scope` for non-Rust repositories in `server/src/evals/build.rs` and `cli/src/commands/eval/build.rs`).
   - Included PR #1 (`30d7c9a8`), resolved `docs/EVALS.md` conflicts with `origin/main`, and documented verified TypeScript replay eval results in `README.md`.

---

## Replay Eval Analytics (TypeScript / Vitest)

- **Repository:** `pratyushjaiswal0806-dot/rangot`
- **Dataset:** `d9b0ca6a-5672-41f8-8482-fd89944d2462` (`claude`, 2 verified tasks; 2 additional tasks rejected during image build due to transient `npm ci` `ECONNRESET`)
- **Completed Run:** `6ac13f8a-105f-41f6-9675-d652d7d64e2e` (`opencode` `1.19.5`, `prompt_version` `2026-11-24.2`)

### Working Model Summary: `gemini` (`gemini/gemini-3.5-flash-lite`)

- **Attempts:** 2 (1 easy, 1 medium)
- **Resolved:** 0% (`0%–0%`), both `partial` (`tests_failed`)
- **Total Wall Time:** 180s (127s + 53s)
- **Total Cost:** $0.121131 (vs $0.014390 original `claude-haiku-5-5` session cost; `-742%` saving / `742%` higher cost)
- **Pricing Quality:** `Exact` (`unpriced_attempts: 0`)
- **Total F2P / P2P Passed:** 28/57 F2P (`49.1%`), 102/102 P2P (`100%`, zero regressions)
- **Total Tokens:** 124,298 input / 26,544 output / 582,582 cache read
- **Note:** `gemini` also rewrote/screened the tasks, so its scores are flagged optimistic (`*`).

### Per-Task Results (`gemini` / `gemini-3.5-flash-lite`)

| Task | Title | Difficulty | Score | F2P | P2P | Time | Cost (vs Orig) | Tokens (In / Out / Cache Read) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `dbfd1169` (`rangot__1781c4a2`) | Add ticket pricing calculator utility and tests | `<15 min fix` | 52 | 13/25 | 102/102 | 127s | $0.099086 ($0.006147) | 89,544 / 22,504 / 531,961 |
| `c2c5dc4c` (`rangot__664b4d58`) | Add festival countdown utility with unit tests | `15 min - 1 hour` | 46 | 15/32 | 0/0 | 53s | $0.022045 ($0.008243) | 34,754 / 4,040 / 50,621 |

### Free-Tier Quota Notes Observed During Testing
- **`gemini3.8-flash` (`gemini/gemini-3.8-flash`, run `6ac13f8a`):** Hit `503 UNAVAILABLE` and Google's 20 requests/day free-tier cap (`agent_crashed`, 0/57 F2P, $0.029710 total across 1542s + 1737s).
- **OpenRouter `:free` (`better` = `nvidia/nemotron-3-ultra-550b-a55b:free`, `worse` = `baidu/ernie-5.5-flash-preview:free`, run `e411a9e8`, cancelled):** `c2c5dc4c` / `better` completed in 96s with score 46 (`tests_failed`) before subsequent attempts hit OpenRouter's 50 requests/day free-tier limit (`openrouter_free_tier_daily`).
