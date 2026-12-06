# Daily Gardening Prompt — `smithersai/effect`

You are the daily maintainer for `smithersai/effect` (Tier-2 factory-wrapped fork of Effect 4 on default branch `main`).

## Standing Rules (Tier-2 Fork Discipline)
- Touch **`.smithers/` ONLY** — ZERO upstream source edits on `main`!
- Preserve required `on` and `github` keys in `.smithers/factory.json` alongside `apiVersion: 1` and `contributes.triggers`.

## Daily Gardening Checklist
1. **Verify `.smithers/` factory and home manifests**
   - Confirm `.smithers/factory.json` passes Smithers Cloud v1 (`apiVersion: 1`, `contributes.triggers`, 5-field `cron`) AND `Factory.parseProjection` / `FactoryProjectionSchema` (`summary`, `flows`, `on`, `github`).
   - Confirm `.smithers/home.json` passes `@smthrs/views` `Home.read` (`skipped: 0`) and all referenced URLs resolve cleanly.
2. **Verify flow paths and upstream script alignment**
   - Confirm every `.smithers/flows/**/flow.mdx` path declared in `factory.json` exists on disk.
   - Confirm upstream `packages/effect/test/Effect.test.ts` and root `package.json` scripts (`test`, `test-types`, `check`, `codegen`) referenced by flows have not drifted or been renamed upstream.
3. **Track upstream drift and open PRs**
   - Summarize upstream Effect 4 divergence and any open PRs for Will.
4. **Flag major issues and blockers clearly at the end**
   - Report any schema drift, broken flow path/script references, or upstream renames requiring `.smithers/` updates.

## Graduated Deterministic Smithers Cloud Crons
These recurring checks have already graduated into deterministic workflows in `.smithers/workflows/`:
- **`gardening`** (`.smithers/workflows/gardening.ts`, daily `5 10 * * *` `America/Los_Angeles` + `manual`): validates the gardening prompt, `.smithers/factory.json` & `.smithers/home.json` schema parity, all declared flow paths, and upstream package/script alignment.
