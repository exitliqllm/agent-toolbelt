---
name: verify-cli-exit-codes
description: Check one command's exit status, stdout and stderr when a script branches on success or consumes its output. Use this to verify an existing CLI contract before relying on it in automation.
---

# Verify CLI exit codes and output streams

## Steps

1. Find the invocation in the calling script. Note its working directory, flags, stdin and what it does with the result. Read the command's help, docs or tests for the expected status and contents of **each** stream. Record gaps rather than assuming every nonzero status means failure.
2. In a disposable directory, prepare three cases for that same command:
   - **Success:** a small valid input with a known result.
   - **Bad usage:** omit a required argument or pass an unsupported flag.
   - **Runtime failure:** keep the arguments valid but point to a missing input. Check that the command reached the operation, not just the usage check.
3. Run the command directly, before any pipe, `2>&1` or `|| true` in the caller. For example, in a fresh shell with a private temporary directory for the captures:

   ```sh
   captures=$(mktemp -d) || exit 1
   probe() {
     label=$1
     shift
     if "$@" >"$captures/$label.out" 2>"$captures/$label.err"; then
       status=0
     else
       status=$?
     fi
     printf '%s: exit %s\n' "$label" "$status"
   }
   probe success report --input valid.csv
   probe usage report --input
   probe runtime report --input missing.csv
   ```

   Substitute the real invocation and fixtures. The `if` preserves expected failures under `set -e`. Inspect both files for each label, including files expected to be empty. Parse stdout as the caller does; a warning before otherwise valid JSON can break the script.
4. Compare all three results with the recorded expectations. Check the caller's next branch for each mismatch. If a fix is made, rerun the same cases. Remove the temporary captures when done.

## Example

`report --input missing.csv` leaves stdout empty and writes `missing.csv: not found` to stderr, but exits **0** instead of the documented **1**. In `report --input missing.csv >result && publish result`, the script would publish an empty file. Checking just the error message would miss the bug.

## Output

Give the caller location and contract source, then one row per case:

`Case | Invocation | Expected vs actual status | stdout | stderr | Verdict and caller impact`

Show expected and observed content for both streams, marking empty streams explicitly. Redact sensitive values. Mark untested cases and undocumented expectations rather than claiming a pass.
