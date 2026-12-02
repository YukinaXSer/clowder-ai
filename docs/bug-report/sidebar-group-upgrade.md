# Classic sidebar group preference upgrade

Follow-up to [#2142](https://github.com/zts212653/clowder-ai/pull/2142) and its [post-merge upgrade report](https://github.com/zts212653/clowder-ai/pull/2142#issuecomment-7344032087), based on public `next` at `f6aaf995884525c7b66176941a4f5b581b9f9421`.

The PDL sidebar restored only `clowder-proto3:sidebar-group-mode`. A browser retaining the classic raw-string preference `cat-cafe:sidebar:active-tab=favorites` or `project` therefore opened Recent on its first PDL boot, in both default and v2.

`bindSidebar` now checks the existing valid PDL preference first. When it is absent or invalid, a recognized classic value initializes the selection and is saved through the existing PDL store. The classic key is retained. Invalid values and unavailable storage preserve the host's initial selection; failed migration writes do not prevent selecting another group. The supported groups, menu, locate targets and subsequent saving entry remain unchanged. No runtime configuration, dependency, storage expiry or remote user data changes are involved.

## Verification

- Before the production change, real Chromium reproduced all four default/v2 × favorites/project failures: the rendered group was Recent, the classic key remained, and the PDL key was absent. The runtime assertions also observed 14 migration failures. Initial v2 test setup additionally lacked account API fixtures; it was corrected to provide the existing account-read contract, without changing account production code.
- After the change, the selected runtime checks passed **50/50** (192 unrelated tests excluded), with no unhandled errors. They cover both themes, valid new-key priority including Recent, missing/malformed/invalid PDL values, invalid classic values, unavailable reads, failed migration writes and the existing locate/saving behavior.
- Chromium passed **5 tests / 5 pass / 0 fail / 0 cancelled / 0 skipped**: one parent and four theme/preference subtests. Each first boot restored the classic choice and saved the PDL value; choosing another group and reloading kept the new choice, while retaining the classic key. The fixture uses the production host, theme packages and an isolated synthetic conversation, without a live API or existing user profile.
- Web TypeScript, sidebar syntax, targeted Biome and diff checks passed. Biome retains informational/style warnings in the pre-existing test file.

The permanent regression cases live in `packages/web/src/pdl/__tests__/runtime.test.ts`. Reproduce their targeted run from the repository root:

```sh
node packages/web/scripts/run-with-node-env-test.mjs pnpm --filter @cat-cafe/web exec vitest run src/pdl/__tests__/runtime.test.ts -t 'console sidebar group preference|locates a conversation|locate|cafeOrgView'
pnpm --filter @cat-cafe/web exec tsc --noEmit --incremental false
```

Author-side raw logs, the unchanged pre-fix browser observations, browser replay and command receipts are retained in `/tmp/clowder-sidebar-group-upgrade/`. The production fix changes only the startup preference restoration path; independent review and upstream acceptance remain required.
