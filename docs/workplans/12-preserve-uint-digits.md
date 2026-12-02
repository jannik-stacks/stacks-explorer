# Task ID
12

## Problem Statement
Formatting `u340282366920938463463374607431768211455` through Number rounds digits.
Expected display: `340,282,366,920,938,463,463,374,607,431,768,211,455`.

## Components Involved
- Function called uint formatter and its existing utility tests.
- Callers: FunctionArgsTable and ContractCallTxSummaryItems (via formatFunctionResult).

## Dependencies
Issue #7; its formatter is present in this checkout.

## Implementation Checklist
- [x] Trace the formatter and callers.
- [x] Reproduce the exact example in the existing test file and observe failure.
- [x] Replace Number conversion with BigInt and preserve en-US grouping.
- [x] Run the touched test file and review the diff against #12.

## Verification Steps
Run function-called-utils.test.ts before and after the fix. Check that the exact
uint keeps all digits and existing formatting assertions pass.
Browser cases affected: contract-call transaction pages, Function called uint
arguments (including tooltip/copy), and summary uint results (including copy).

## Decision Authority
Implement the explicit fix in #12; no product decisions required.

## Questions/Uncertainties
Blocking: none. Non-blocking: the referenced snapshot no longer exists; extend
the existing direct formatter tests instead.

## Acceptable Tradeoffs
Plain int formatting remains unchanged, as requested.

## Status
Completed

## Notes
- The current Function called result panel uses prettyFunctionResult separately.
- formatFunctionResult reaches this formatter through tuple entries and direct results.
- formatFunctionArg delegates to it but has no callers.
- Per task instructions, run only touched test files; the engine runs the full
  unit suite. Lint/build and browser e2e are not part of this targeted run.
- The regression first failed with the issue's exact rounded output; after the
  fix, all 27 tests in function-called-utils.test.ts passed.
