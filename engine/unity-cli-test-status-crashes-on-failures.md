# Unity CLI: "test status" gives "Unknown error" exactly when a test failed

**Context:** running Unity tests in an open Editor from a script, with the `unity` CLI (1.0.1) and
`com.unity.pipeline` (1.2.0): `unity command test run --async-tests true`, then polling `unity command test status`.

**The insight:** polling works while everything passes. As soon as one test fails, `test status` answers only
"Command execution failed: Unknown error", at every detail level. A script that retries on errors then waits until its
timeout, so a plain test failure looks like a hanging Editor. The run itself is fine and its result is on disk.

**Fix / pattern:** don't ask the command. Read the file it reports from:
1. Note the time, then start the run.
2. Poll `<project>/Temp/pipeline_test_status.json` until it is newer than that time and `status` is `completed`,
   `failed` or `interrupted`.
3. Use `summary.passed` / `summary.failed`, and print `fullName`, `message` and `stackTrace` of every entry in `results`
   with `status` = `Failed`. Treat zero passed tests as a failure too.

Also handy: `unity command console get` shows "Run finished: 10 total, 9 passed, 1 failed", which tells a failed run from
a hanging one in seconds.

**Common mistake:** raising the timeout or restarting the Editor. Check the script with a test that fails on purpose, not
only with passing ones.
