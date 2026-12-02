# Task 6: Remove obsolete dependencies and audit exceptions

## Task ID
#6, part 3/3 of #3; stacks on #5. Branch agentgraph/6; base agentgraph/5.

## Problem Statement
The app already uses Kit, but obsolete direct SDK/Leather declarations and ESLint dependency ownership remain. Finish dependency pruning without changing captured behavior or formatting policy.

## Components Involved
Root package.json and pnpm-lock.yaml, ESLint dependency ownership, Jest migration leftovers, dependency/import-site inventories, part-1 boundary proofs and native Kit form behavior.

## Dependencies
Part-2 app migration and part-1 behavior vectors must pass before removal. Retain Connect, Explorer API/metadata clients and schemas, BNS resolution, and the Prettier policy exception.

## Implementation Checklist
- [x] Inventory requirements, exact examples and dependency/import ownership.
- [x] Run existing part-1 behavior vectors before pruning.
- [x] Remove unused SDK/Leather/eslint-config declarations and obsolete migration leftovers; explicitly own configured parser/plugins.
- [x] Review transactions override and document retained paths/versions.
- [x] Record pnpm why for every remaining @stacks/* package and audit source/tests/config/manifest/lockfile.
- [x] Verify clean frozen install, focused vectors, lint, full unit suite, standalone type checks and build; rerun e2e and record the maintainer-approved browser exception.
- [x] Review final diff against requirements, read news, complete workplan and propose one PR.

## Verification Steps
Run existing behavior suites before and after removal; no dependency-audit test exists to extend and no issue-specific failing input is supplied, so do not introduce a new test category. Run clean pnpm install --frozen-lockfile with lifecycle scripts enabled, pnpm lint, CI=1 pnpm run test:unit, pnpm build, and pnpm test:e2e. Record actual results and environment limitations.

## Decision Authority
Implementor makes minimal dependency/documentation changes; reviewer may return once; human merges. Engine commits/pushes/opens PR.

## Questions/Uncertainties
No implementation blockers. Browser coverage is unavailable because the sandbox has no browser/display and downloads return HTTP 403. On 2026-11-13, the maintainer explicitly authorized opening the PR with this limitation and a manual page checklist; unit tests, type checks and build must still pass. Font transport uses the invocation-only workaround from part 2.

## Acceptable Tradeoffs
Keep transitive SDKs only for retained functionality without a Kit replacement. Preserve the transactions pin if retained integrations require its existing resolution. Keep formatting policy unchanged; no frozen-test changes or unrelated formatting.

## Status
In Progress — S045 restored; inventory, lint, unit tests and standalone type checks pass. Production build verification needs a runner retry with adequate free memory.

## Notes

### Requirements and exact inputs/text
1. Remove unused direct @stacks/auth, common, network, transactions, connect-ui and all unused Leather declarations after part-1 vectors pass.
2. Remove unused @stacks/eslint-config; explicitly declare configured parser/plugins; retain @stacks/prettier-config as tooling with no Kit replacement.
3. Keep justified @stacks/connect, blockchain-api-client, token-metadata-api-client and stacks-blockchain-api-types. Review the transactions override; remove only if unnecessary, otherwise document Connect/BNS constraints without changing their versions.
4. Inventory every remaining @stacks/* package using pnpm why, including actual Connect/BNS dependency paths, common/network/transactions versions, profile and connect-ui. Audit source, tests, configuration, manifest, overrides and lockfile; historical provenance/changelog may remain.
5. Prove clean frozen install, part-1 behavior vectors, lint, unit, build and existing Explorer smoke e2e; record results and confirm the exception list satisfies #3.
6. No adapters/legacy API reconstruction, refactors, new dependencies except required lint ownership, formatting migration, frozen-test edits, vendored artifacts or extra manifest. Keep scope below about 120 files, each below 1 MiB. One PR from agentgraph/6 into agentgraph/5.
7. The issue supplies no exact failing runtime input, error or UI text. Existing vector inputs and expected bytes/outputs remain unchanged; no new regression test is applicable to manifest pruning.

### Ownership traced
Part-2 ownership/callers are recorded in docs/workplans/5-Migrate-Explorer-to-Kit.md. Full-tree import audit confirms no obsolete SDK/Leather imports in source/tests/config. Retained Connect serves useUser and sandbox wallet/deploy/transfer/call paths; API clients serve REST/WebSocket and metadata consumers; API types serve Explorer schemas. useSearchQuery calls bns-v2-sdk.getNameInfo. Existing supported deep imports are Connect types and generated API schemas, not legacy primitive APIs. No obsolete adapter or fixture generator is present.

### Verification evidence

- Before pruning: 11 existing focused behavior suites passed, 244 tests and 99 snapshots (Clarity parsing/display, ABI forms, wallet requests/post conditions, read-only/BNS, staking, networks, addresses and fees). No vectors or frozen tests were edited. No dependency-manifest regression test exists to extend.
- Initial scripts-disabled diagnostic: `CI=1 pnpm install --frozen-lockfile --ignore-scripts` exited 0 (1,638 packages). This alone did not verify the required default installation; the lifecycle-enabled clean install recorded in the review follow-up below supersedes it. No dependencies/build artifacts are committed.
- `pnpm lint` exited 0: six existing React hook warnings, zero errors, Prettier passed.
- `CI=1 pnpm run test:unit` exited 0: 123 suites, 1,454 passed / 2 skipped tests, all 104 snapshots passed.
- Generated the complete `pnpm why` inventory and checked alias resolution; see docs/migrations/stacks-kit-dependencies.md. Removing the transactions override changed no retained Stacks versions.
- Plain `pnpm build` (with one-worker/heap limits) failed solely fetching Inter and Instrument Sans from Google Fonts, as in part 2. The local-only font response uses existing Matter bytes; no font setting or asset is changed.
- Production build exited 0 with `CIRCLE_NODE_TOTAL=2 NODE_OPTIONS=--max-old-space-size=2816 NEXT_FONT_GOOGLE_MOCKED_RESPONSES=/scratch/6-google-fonts.cjs pnpm build`: compiled successfully, TypeScript passed, generated all 21 static pages and completed build tracing. Output is under /scratch through an ignored .next link.
- `pnpm test:e2e --workers=1 --max-failures=1 --output=/scratch/6-e2e-results` reran the existing 23-test Explorer suite with the documented network environment and local font response. It failed before navigation: `browserType.launch: Executable doesn't exist at /scratch/6-browsers/chromium-1234/chrome-linux/chrome`; 22 tests did not run. `pnpm exec playwright install chromium` attempted every mirror and failed with HTTP 403. The headed config also requires a display. Browser/desktop/mobile smoke coverage is unverified, not passed; a runner with Chromium and a display is required. No application failure was reached.
- Final self-review: five changed files; largest is pnpm-lock.yaml (598,222 bytes). Only declarations, lockfile pruning, obsolete Jest transforms and required documentation changed. No source, frozen tests, snapshots, vectors, formatting policy or retained Stacks versions changed. All 15 remaining Stacks package versions are covered by pnpm why and documented reasons/paths. The exception list meets #3's stated policy, including the explicit formatting-tool exception.


### Maintainer-approved browser verification exception (2026-11-13)

The maintainer authorized opening the PR with browser smoke checks explicitly unavailable and manual review pages listed. Browser tests did not reach application navigation; do not describe them as passing. No browser is installed, and Playwright mirrors return HTTP 403. Unit tests, standalone type checks and the production build remain mandatory.

Manual reviewer checklist (desktop and mobile; mainnet/testnet where supported):

- `/`: recent transactions, Pending tab and recent blocks.
- `/transactions`: open filters and toggle each transaction type.
- `/blocks` and `/block/<hash>`: lists and block transaction details.
- `/address/<principal>`: populated and empty addresses; balances and transaction lists.
- `/txid/<txid-or-contract>`: coinbase, transfer, contract call and deployed contract; arguments, results and post conditions. Use the existing e2e vector files for principal/hash/transaction examples.
- `/sandbox/contract-call`, `/sandbox/transfer` and `/sandbox/deploy`: wallet connect/disconnect and request forms; inspect requests without submitting transactions.
- `/tokens` and `/token/<tokenId>`: token metadata and balances; use BNS search to check retained resolution.

### Final verification for the authorized PR (2026-11-13)

- `pnpm lint`: exit 0; six existing hook warnings, Prettier passed.
- `CI=1 pnpm run test:unit`: exit 0; 123 suites, 1,454 passed / 2 skipped tests, all 104 snapshots passed.
- `CIRCLE_NODE_TOTAL=2 NODE_OPTIONS=--max-old-space-size=2816 NEXT_FONT_GOOGLE_MOCKED_RESPONSES=/scratch/6-google-fonts.cjs pnpm build`: exit 0, including TypeScript, all 21 static pages and standalone tracing. No source/font configuration changed.
- `NODE_OPTIONS=--max-old-space-size=2816 pnpm typecheck`: exit 0 (`tsc --noEmit`).
- Current `pnpm why` output still covers all 15 documented Stacks package versions. `git diff --check` passed; final scope is five files, each below 1 MiB. Source, tests and captured vectors remain unchanged.
- The lifecycle-enabled clean frozen install recorded below and documented unsuccessful browser-smoke attempts are the installation/e2e evidence. The maintainer-approved PR explicitly discloses that the sandbox has no browser and provides the manual page checklist above.
- Read /news/news.md before finalizing; no additional updates. Propose one PR from agentgraph/6 into agentgraph/5; human merges.

### Review follow-up: lifecycle-enabled clean installation

The review correctly identified that the earlier `--ignore-scripts` install does not establish the required default frozen installation. Run `pnpm install --frozen-lockfile` in an empty installation directory with the root manifest, lockfile, repository npm configuration and Git context; verify lifecycle execution and record the actual result in both documents. The browser exception does not waive installation checks. No new test category or frozen-test changes are needed for this verification.

Review verification: created `/scratch/6-clean-scripts` with no node_modules, copied the unchanged root package.json, pnpm-lock.yaml, .npmrc and .husky, and initialized a fresh Git repository so Husky could configure hooks. With ignore-scripts unset (config lookup returned `undefined`, no suppression environment variables), ran `CI=1 pnpm --dir /scratch/6-clean-scripts install --frozen-lockfile`. It exited 0 in 26.1 seconds under pnpm 10.33.0, installing 1,638 packages. `prepare` executed `husky install`, generated the hook shims and configured `core.hooksPath = .husky/_`. The existing Husky deprecation warning is non-fatal. Inspection of the installed pnpm CLI confirms it intentionally skips the exact `npx only-allow pnpm` preinstall guard; lifecycle execution was enabled.

pnpm reported its default unapproved dependency-build warning for @sentry/cli@2.58.6, @sentry/node-cpu-profiler@2.4.3, core-js-pure@3.50.0, core-js@3.50.0, esbuild@0.25.12 and unrs-resolver@1.12.2. No build approval policy was changed, and no ignore-scripts flag or override was used. `cmp` confirmed the installed manifest/lockfile are byte-identical to the reviewed files. No installation failure or code/dependency correction was needed. Both documents now record the actual default frozen-install result; the browser exception does not waive any install check.

Only verification documentation changed for this review follow-up; previous lint/unit/typecheck/build evidence remains applicable. `git diff --check` passed, and /news/news.md was read before finalizing.

### Merge follow-up: moved base and import-site audit

The checkout already contains base de092e9. Merge verification reports no stacks-kit-migration/inventory.json for 93 Kit import sites. Inventory all import sites and their behavior proofs, then run mandatory lint/unit/type/build checks. A separately reported staking deadline assertion issue is outside this dependency-cleanup scope; its test remains identical to the base revision. Browser coverage retains only the explicitly approved exception.

A TypeScript AST audit independently located exactly the reported 93 production import sites: 86 from Kit and seven from retained Connect (including NetworkString type imports). Its first-use locations match the reported examples exactly (TokenAssetListItem.tsx:48, useBnsNames.ts:46, NFTTable.tsx:56 and ListArgumentInput.tsx:16). The dependency-package inventory is separate from this import-site inventory. The new JSON records file, first-use line, source, local/imported symbol, import syntax, migration/retention status, sink categories and proof references. Shared test evidence, TypeScript contracts and browser-only gaps are explicitly distinguished.

Earlier verification on base de092e9: lint exited 0; `CI=1 pnpm run test:unit` exited 0 (123 suites, 1,469 passed / two skipped tests, 104 snapshots); the sequential production build exited 0 including TypeScript, 21 static pages and tracing with the same invocation-only local font response; standalone `pnpm typecheck` exited 0. `git diff --check` passed. These checks cover the unchanged executable source; the added import-site inventory is independently audited for coverage and proof-reference integrity. /news/news.md still has no updates.

### Complete import-site inventory

Added stacks-kit-migration/inventory.json containing all 93 unique production imports (86 Kit, seven retained Connect), with first-use lines matching the reported sites. A TypeScript AST audit verified every file/source/symbol/imported-name tuple against the checkout, with no missing or duplicate entries; all referenced test files exist. Records classify observable sinks and explain the exact scope of each proof: native serialization/display/RPC/fee vectors, compiler-checked ABI/network types, retained Connect lifecycle APIs and the already-approved manual browser gaps. No test or snapshot was added for the inventory itself, no production adapter/code changed, and no generated dependency/build artifact was added. This initial standalone audit was insufficient because its JSON shape did not match the checker. The format correction below restores and runs the original part-1 checker.

Final merge-follow-up verification: the submitted source passed `pnpm lint` (six existing warnings), `CI=1 pnpm run test:unit` (123 suites, 1,469 passed / two skipped tests, 104 snapshots), the sequential font-mocked production build (compilation, TypeScript, 21 static pages and tracing), and standalone `pnpm typecheck`, all with exit 0. The JSON audit confirms 93 unique matching imports, seven retained Connect entries, zero missing imports and zero invalid proof-file references. `git diff --check` passed. Total PR scope is seven files, each below 1 MiB; no production source or captured vector changed. /news/news.md was read before submission and contains no updates. Submit the follow-up to the existing agentgraph/6 PR rather than creating another PR.

### Inventory format correction

The merge checker correctly rejected the previous top-level `sites` structure: it reads `entries`, with per-entry `sites` and `proof` references naming a test or vector. Located the unchanged checker and baseline inventory in part-1 history (c4c2e874). Restore the checker unchanged, preserve the baseline entry IDs, attach current Kit symbols to their owning entries, and use named existing tests plus restored part-1 storage round-trip tests. The new context explicitly requires persisted wallet/network/query data round trips; those proofs must not be waived by the browser-only exception. Restored storage tests initially failed only because the provider test driver passed legacy numeric post-condition selectors; migrate those selectors/amount to native Kit strings/bigint and retain the exact captured request snapshot.

The part-1 history provides the actual schema and checker. Replaced the invalid top-level sites document with entries containing sites and named test/vector proofs. Preserved all 46 original IDs; Kit successor imports join their original behavior entries. The newer base gives the shared display helper its own S045 identity, restored in the follow-up below. Restored the original wrapper scope without narrowing exclusions, so the checker covers all 93 previously reported Kit/Connect imports plus three retained BNS calls. `node stacks-kit-migration/check-coverage.mjs --all` now exits 0: 96 tracked, zero missing sites, zero proof problems, zero removed entries. The checker file is byte-identical to c4c2e874.

Restored the part-1 wallet/session, network-cookie and query/search-cache tests, their provider/fixtures and original provider snapshot. Focused tests initially failed on old numeric post-condition selectors, then exposed only an optional 0x prefix difference at the actual Connect provider boundary. Updated the test driver to native Kit selectors/bigint and compare canonical argument hex, leaving all captured bytes/expected outputs untouched. Focused result: three suites, 24 tests and the original snapshot passed. The browser exception is not used for these storage proofs. No production code or dependency changed.

Restored the original address/NFT/BNS component vectors and their snapshots to provide direct boundary proofs. The existing base tokenId branch already preserves buffer prefixes in Gamma links, metadata URLs and cache keys. The extra buffer branch added to value was redundant and is removed in the review follow-up. NFTTable has no change relative to the base. The captured address outputs remain unchanged.

### Final resubmission verification

- `node stacks-kit-migration/check-coverage.mjs --all`: exit 0; 96 import sites/tracked, zero missing sites, zero proof problems and zero removed entries. Also passes with `AGENTGRAPH_BASE=c4c2e874`, verifying all 46 original IDs remain present. Scope was not narrowed.
- `pnpm lint`: exit 0; six existing warnings, Prettier passed.
- `CI=1 pnpm run test:unit`: exit 0; 127 suites, 1,521 passed / two skipped tests, all 128 snapshots passed.
- Sequential font-mocked `pnpm build`: exit 0, including compilation, TypeScript, all 21 static pages and standalone tracing. Standalone `pnpm typecheck`: exit 0. The invocation-only font workaround is unchanged.
- Restored checker, both restored snapshot files and all three restored JSON fixtures are byte-identical to part 1 (c4c2e874); no expected bytes/outputs were regenerated. Only the wallet test driver uses native Kit selectors/bigint and canonical optional-prefix hex.
- Final PR scope: 19 files, every file below 1 MiB. The additional files restore the required part-1 checker and live boundary/storage proofs absent from the moved base. The redundant NFT value branch and unrelated staking test changes from that checkpoint are removed in the review follow-up below; neither file remains in the PR diff.
- `git diff --check` passed. Read /news/news.md before resubmitting; it contains no updates. Resend the push and PR proposals with the browser limitation and manual page checklist.

### Merge follow-up: base 5539d1d behavior snapshots

Reproduced the exact full-suite failure: five suites, 46 tests and 60 snapshots fail. The updated base restores additional part-1 form vectors whose drivers still use numeric SDK selectors and compare prefixed hex as text. Migrate drivers to native Kit strings/bigint, compare canonical wire hex, and preserve expected bytes and displayed labels. Trace the number-to-text input regression through both primitive/tuple/list form trees: restore captured numeric widgets while storing raw input strings with Formik setFieldValue so uint128 values remain exact. Extend the existing real-form vector test with unsafe-integer/boundary inputs. Internal enum metadata may adopt native Kit strings; captured bytes and visible outputs must remain identical. Rerun coverage, focused/full tests, lint, type checks and build.

The restored part-1 selectors now call both builders with Kit post-condition types, comparators and bigint amounts, and all three modes use native names. Wire assertions normalize only the optional 0x prefix. Snapshot edits are restricted to SDK enum metadata and mode test names: an independent comparison confirmed all 84 post-condition byte vectors and all other 84 ABI/UI/wallet snapshot payloads are identical to the pre-change snapshots. No expected bytes, fixture inputs, displayed text, field attributes or snapshots of actual wallet payloads were regenerated.

Restored number inputs in primitive/tuple fields and post-condition amounts in both UI trees. Argument handlers now call Formik setFieldValue with the raw input string rather than Formik handleChange's parseFloat path. Existing amount handlers already convert the raw string directly to bigint. Extended the existing real-form vectors with six explicit unsafe-integer/128-bit boundary and nested tuple/list cases in each form. With the original handleChange wiring, all 12 new cases failed: 9007199254740993 rounded to 9007199254740992 and boundary values failed validation. With raw-string wiring, the focused five suites passed all 143 tests and 90 snapshots. No compatibility adapter was introduced.

Current checks on base 5539d1d: lint passed (six existing warnings, Prettier passed); the exact engine command CI=1 pnpm run test:unit passed all 132 suites, 1,639 tests and 234 snapshots (two skips). Seven additional captured snapshots now execute because the old selector exceptions no longer abort their tests. Coverage remains 96 tracked imports, zero missing sites/proof problems/removed entries. Manifest, lockfile and npm configuration are unchanged from the successful lifecycle-enabled clean installation. Production build and standalone type checking also exited 0.

Final verification on the updated base: the sequential production build exited 0 with the documented invocation-only font response, including compilation, TypeScript, all 21 static pages and tracing. Standalone pnpm typecheck exited 0. The final source audit found no obsolete SDK/Leather import in source or configuration; the dependency inventory and #3 exception list remain unchanged and fully justified. PR scope is 24 files after the review-requested reverts; the largest is pnpm-lock.yaml at 598,222 bytes, all below 1 MiB. git diff --check passed. The original ABI snapshot ordering is retained to avoid unrelated churn. Read /news/news.md before finalizing: no updates. All implementation and verification tasks are complete; browser smoke remains the explicitly approved limitation and manual checklist above.

### Review follow-up: remove redundant and unrelated changes

- [x] Restore NFTTable.tsx to the base: its existing tokenId buffer branch already retains the 0x prefix; no NFT runtime fix is needed or claimed.
- [x] Restore all of staking/__tests__/page-loaders.test.tsx to the base, including the original Date.now behavior, promise sequencing and exact deadline assertion. Any staking assertion correction belongs in a separate base-branch change.
- [x] Rerun address/staking proofs, coverage, lint, unit tests, build and standalone type checks; correct both documents and PR claims.

Both files are byte-identical to base 5539d1d (also identical to the corresponding agentgraph/5 files). The focused address/staking suites passed all 58 tests and 23 original snapshots after restoration. Coverage passes all 96 imports with zero missing sites, proof problems or removed entries.

Post-revert lint exited 0 (six existing warnings, Prettier passed). The exact engine unit command passed all 132 suites, 1,639 tests and 234 snapshots, with two skips. Both reverted files are absent from the PR diff against the base; the remaining PR scope is 24 files.

Post-revert production build exited 0 using the same documented invocation-only font response and resource limits; compilation, TypeScript, all 21 static pages and tracing completed. Standalone pnpm typecheck exited 0. Neither NFTTable nor the staking loader test differs from the base. The inventory document and proposed PR body no longer claim an NFT runtime fix or staking test correction. All checks are complete; git diff --check passed and /news/news.md contains no updates. Browser smoke remains the previously approved limitation with the manual page checklist.

### Merge follow-up: retain the base S045 identity

Reproduced the exact reported failure against agentgraph/5: all 96 imports were covered, but S045 (src/common/utils/clarity-display.ts) was removed without a reason under dropped. The configured local baseline 5539d1d predates S045 and cannot detect that loss.

Restored S045 unchanged from agentgraph/5, including its behavior and existing named test proofs. Removed the helper's duplicate ownership under S033. The scope and empty dropped list are unchanged: this behavior still exists, so it must retain its entry rather than receive a removal waiver. No runtime, dependency, test or repository build configuration changed. The existing inventory checker provides the regression check; no new test category was added.

- [x] Restore S045 and verify its exact base content and sole ownership of the three shared-display imports.
- [x] Check both configured and actual baselines: 96 tracked sites, zero missing imports, proof problems or removed entries.
- [x] Run lint, unit tests and standalone type checks; update the dependency inventory.
- [ ] Complete fresh production-build verification on a runner with adequate available memory.

Verification: lint passed with the six existing warnings and Prettier passed; CI=1 pnpm run test:unit passed all 132 suites, 1,639 tests and 234 snapshots (two skips); pnpm typecheck passed. These checks cover the unchanged saved inventory fix. git diff --check passes.

Build verification remains pending and is not waived. Smaller 1,536/2,048 MiB heaps exhausted V8 (exit 134); larger-heap attempts were kernel-OOM-killed (exit 137). Raising memory.max to 8 GiB did not resolve the kills. The measured peak on that first retry was 3.784 GiB. A later verification-only separate webpack worker, enabled through an external /scratch preload, was also kernel-OOM-killed (Next exit 1), with kernel-reported peak 2,815,778,816 bytes (2.622 GiB) and sampled peak 2.584 GiB. The leaf max/oom counters stayed zero while oom_kill incremented, suggesting host or ancestor memory pressure; kernel dmesg is inaccessible. No such resource option was added to repository configuration. Earlier successful builds remain historical evidence, not a passing fresh retry.

The ready inventory fix must reach the existing branch so the merge checker sees S045 on the commit. The production-build gate remains pending; the browser smoke exception remains the only approved exception. /input/news.md has no updates.
