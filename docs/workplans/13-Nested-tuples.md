# Task 13: Nested tuples in function results

- Task ID: #13
- Problem Statement: PoX `data` tuples are converted to JSON and truncated by a space-based tuple splitter, including at `"pox-addr":{"type":"(optional, `.
- Components Involved: function-called/utils.ts, existing function-called-utils tests and snapshots; callers are ContractCallTxSummaryItems and FunctionArgsTable (formatFunctionArg also delegates to the shared formatter).
- Dependencies: #7; installed @stacks/transactions provides Cl.stringify.
- Implementation Checklist:
  - [x] Trace result, argument, and event rendering paths.
  - [x] Reproduce both supplied PoX log examples in the existing test file.
  - [x] Replace tuple splitting with Cl.stringify on decoded Clarity values.
  - [x] Verify touched tests and inspect the diff against #13.
- Verification Steps: Run only the touched Jest file, first expecting regression failures, then passing; inspect the two data snapshots. Browser e2e cannot run in this sandbox.
- Decision Authority: Issue #13 specifies Cl.stringify and removal of the splitter; implementation details follow surrounding code.
- Questions/Uncertainties: Blocking: none. Non-blocking: pinned snapshots were removed before this checkout; restore coverage using the existing fixtures.
- Acceptable Tradeoffs: Tuple arguments also use the shared Kit formatting; values without hex retain their supplied representation.
- Status: Completed
- Notes: The current event table uses handleContractLogHex, independently of formatFunctionResult. Preserve non-tuple formatting. Per task instructions, run only touched test files; full unit verification is handled by the engine. Lint/build are not run in this scoped validation.

Verification result: Both PoX examples failed with the exact reported mangled JSON before the fix. After the fix, the touched Jest file passed all 28 tests and both data snapshots. Prettier formatted both changed TypeScript files; git diff --check passed. Affected browser coverage: page-txid.spec.ts contract_call cases on mainnet/testnet; manually inspect nested PoX result data and tuple arguments. No browser tests run.
