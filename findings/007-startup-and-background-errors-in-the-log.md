# 007 — Recurring error lines at startup and in the background (noise, not failures)

- **Status:** observed in Puku's logs on the author's machine; cause of the 400 not identified
- **Severity:** cosmetic / log noise. Included so nobody mistakes them for real failures
- **Puku version:** 1.110.29

## What is logged
| Line | Where | Count | Notes |
|---|---|---|---|
| `PukuLoginRequired` with a 3-frame stack trace | renderer log, first launch, 15:55:26 | 5 within 0.8 s | First launch of the editor. The log does not show a sign-in event, so "before sign-in" is my inference. Logged as `[error]` with a stack trace, 5 repeats in 0.8 s |
| `Missing 'tunnelApplicationConfig' or 'tunnelApplicationName' in product.json. Remote tunneling is not available.` | remoteTunnelService.log | 3 (one per launch that logged it) | A feature that this build does not ship, reported as an error on each start |
| `Request Failed: 400 bad request: missing required Authorization header` | renderer log | 3 (23:31, 23:54, 00:31 local) | After sign-in was working (`[PukuTokenManager] Initialized` at 21:29). Which request lacked the header is not logged |

## Why it matters
- An unattended run is monitored by tailing logs; always-on `[error]` lines that are harmless train people to ignore the real ones
  (compare finding 006, where the real failures are the quiet `[tool] end FAIL` lines).
- The 400 is the only one that could be a real defect (a request sent without credentials). I could not tell which feature sent
  it, and the build kept working, so I do not call it a bug.

## Next step
Reproduce the 400 with network logging on, and see whether it coincides with a UI action. Not done.
