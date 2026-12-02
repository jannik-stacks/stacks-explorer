# Task ID
19

## Problem Statement
Contract-log buffer `0x00ff80` displays as `\u0000` followed by two replacement characters, losing invalid UTF-8 bytes. Decode strictly and fall back to `0x` hex.

## Components Involved
- `src/common/utils/transaction-utils.ts`: `handleContractLogHex`
- `src/common/utils/__tests__/transaction-utils.test.ts`
- Transaction events table expanded print rows (the helper's only caller)

## Dependencies
Issue #7; the helper exists in this checkout, but its pinned test is absent.

## Implementation Checklist
- [x] Trace buffer decoding and its callers
- [x] Reproduce `0x00ff80` in the existing utility test file and observe failure
- [x] Use fatal UTF-8 decoding with the existing Clarity formatting fallback
- [x] Run the touched test file and review the diff against #19

## Verification Steps
- Run `pnpm exec jest src/common/utils/__tests__/transaction-utils.test.ts --runInBand` before and after the fix.
- Check valid UTF-8 decoding and non-buffer Clarity formatting in the same file.
- Browser cases: transaction Events tab with invalid UTF-8 buffer `0x00ff80`, valid UTF-8 text/JSON buffers, and non-buffer print values. Browser e2e cannot run in the sandbox.
- Only touched test files are run locally, per task instructions; the engine runs the full unit suite. Lint and build are not run locally.

## Decision Authority
Implement the explicit fix in #19 with no unrelated changes.

## Questions/Uncertainties
Blocking: none. Non-blocking: the pinned #7 test is absent, so extend the existing utility test file.

## Acceptable Tradeoffs
Keep the existing Clarity formatting fallback and caller behavior.

## Status
Completed

## Notes
The events table attempts JSON formatting after decoding and otherwise renders the helper's output directly.
The regression failed with received output `\u0000��` before the fix; all 30 tests in the touched file pass after it. The utility tests use the repository's Node environment convention to exercise the real TextDecoder. Targeted Prettier verification and `git diff --check` pass. The events table is shared by contract-call, smart-contract, and token-transfer transaction pages. No new comments were present in `/input/news.md` at final review.
