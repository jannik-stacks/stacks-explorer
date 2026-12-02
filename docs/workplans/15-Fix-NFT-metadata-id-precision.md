# Task ID: 15

## Problem Statement
NFT metadata requests round IDs above 2^53 through parseInt. For
u340282366920938463463374607431768211455, send the URL ID
340282366920938463463374607431768211455 rather than 3.402823669209385e%2B38.

## Components Involved
TokenAssetListItem decodes holdings to bigint; NftAvatar converts it to a decimal
string; useNftMetadata constructs the request and cache key.

## Dependencies
Issue #7; the bigint decoding and string conversion are present in this checkout.

## Implementation Checklist
- [x] Trace the request and its callers.
- [x] Reproduce the reported ID in the existing hook test and observe failure.
- [x] Preserve the decimal string in the metadata request.
- [x] Run the touched test file and review the diff against the issue.

## Verification Steps
Run src/common/queries/__tests__/useNftMetadata.test.tsx before and after the fix.
Check small and large IDs, disabled requests, and the unchanged cache key.
List affected browser cases in the PR; browser tests cannot run in the sandbox.
Per task instructions, run only touched test files; the engine runs the unit suite.

## Decision Authority
Implement the scoped fix for #15; the human reviewer merges.

## Questions/Uncertainties
Blocking: none.
Non-blocking: the pinned sdk-boundaries.test.tsx is absent; extend the existing
useNftMetadata.test.tsx instead. The SDK declares token_id as number, requiring a
local type assertion to preserve the string at runtime.

## Acceptable Tradeoffs
Keep the SDK dependency and its generated types unchanged.

## Status
Completed

## Notes
The cache key and bigint decode already preserve precision. No changes are needed
to those paths. Lint/build and the full suite are not run locally under the task's
targeted-verification instruction.
The regression failed with token_id 3.402823669209385e+38 before the fix;
all five tests in the touched file passed after the fix.
