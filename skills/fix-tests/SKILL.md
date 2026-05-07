---
name: fix-tests
description: Find and fix failing Go tests by updating test files to match current source code logic. Use when tests are failing after code changes.
disable-model-invocation: true
user-invocable: true
argument-hint: "[optional package path, e.g. ./pkg/utils/]"
---

Find and fix all failing Go tests in the project. The source code is the truth — update tests to match it.

## Steps

1. **Run all tests** to identify failures:
   - If `$ARGUMENTS` specifies a package path, run `go test $ARGUMENTS -count=1 -timeout 5m -v 2>&1`
   - Otherwise, run `go test ./... -count=1 -timeout 5m -v 2>&1`
   - Parse the output to collect every failing test: package path, test name, and error message

2. **If all tests pass**, report "All tests pass" and stop.

3. **For each failing package** (process all failing packages):
   a. **Read the source code** file(s) in the failing package to understand the current logic — function signatures, return types, struct fields, behavior. The source code is always correct.
   b. **Read the test file** to find the failing test function(s) and understand what assertions are outdated.
   c. **Diagnose** the failure by comparing the test's expectations against the actual source code behavior:
      - Compilation errors: function renamed, signature changed, type changed, field added/removed
      - Assertion failures: expected values no longer match the new logic
      - Missing dependencies: new required setup (env vars, mocks, config) not present in test
   d. **Fix the test file** to align with the current source code. Common fixes:
      - Update function calls to match new signatures
      - Update expected values to match new behavior
      - Add missing setup (env vars via `t.Setenv`, new struct fields, etc.)
      - Remove tests for deleted functionality
      - Add tests for new code paths if existing test structure makes it natural

4. **Re-run tests** after all fixes: run the same test command from step 1.
   - If failures remain, go back to step 3 with the new error output.
   - Maximum 3 fix-and-rerun iterations to avoid infinite loops.

5. **Final report**: Print a summary of what was fixed:
   - Which test files were modified
   - What changes were made (updated assertions, fixed signatures, added setup, etc.)
   - Final test status (all pass / remaining failures)

## Rules

- NEVER modify source code files — only modify `*_test.go` files
- Always read the source code BEFORE modifying any test — understand the current behavior first
- Do not delete tests unless the functionality they tested has been completely removed
- Prefer updating assertions over deleting test cases
- If a test needs new environment variables or setup, add it using `t.Setenv()` or test helpers
- Preserve the existing test style and patterns in the project (table-driven tests, assertion libraries, etc.)
- If a failure cannot be fixed (e.g. depends on external service), note it in the final report and move on

## Output

Print only the final summary — no intermediate explanations during the fix process.
