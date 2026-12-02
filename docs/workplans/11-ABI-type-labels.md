# Task ID: 11

## Problem Statement
Result labels inferred from values show `(response bool )`, `(response  uint)` and `(optional none)` rather than complete ABI types.

## Components Involved
Function-called utilities and their existing unit tests; transaction summary caller (uses values only); argument tables (use ABI labels).

## Dependencies
Issue #7, already present in this checkout.

## Implementation Checklist
- [x] Trace result and argument label callers.
- [x] Reproduce the reported examples in the existing tests and observe failure.
- [x] Add a small ABI getTypeString shared by argument and result labels.
- [x] Verify touched tests and review the diff against the issue.

## Verification Steps
Run only the touched Jest test file. Review response ok/error, optional none, and existing argument labels. Browser e2e cannot run here; affected cases are contract-call transaction pages in e2e/page-txid.spec.ts.

## Decision Authority
Implement the issue within the existing UI and utility boundaries.

## Questions/Uncertainties
Blocking: none.
Non-blocking: pinned snapshots and the result Type column were removed before this task.

## Acceptable Tradeoffs
Leave result labels empty without an ABI, matching existing argument behavior. Preserve value rendering and decoding.

## Status
Completed

## Notes
The remaining production formatFunctionResult caller is ContractCallTxSummaryItems, which consumes values only and needs no ABI lookup. FunctionCalled uses prettyFunctionResult for result rendering. Follow the user's targeted-test instruction; the engine runs the full unit suite. Do not restore deleted snapshots or UI.

Verification: the existing utility test file passes all 29 tests. The three issue examples failed with their reported labels before the fix. Formatting checked with Prettier; diff reviewed. The removed snapshot file has no entries to update in this checkout; the two surviving inline expectations now use ABI-derived response labels.
