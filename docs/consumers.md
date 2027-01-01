# Fixed-commit consumers

Canonical repository: `https://github.com/covel-ai/covel-catalog`, path `packages/catalog-kit`. No npm publication is required.

Keep a thin CLI in each consumer:

```js
import { fileURLToPath } from 'node:url';
import { kitCli } from '../vendor/catalog-kit/tools/sync.mjs';
await kitCli(process.argv.slice(2), fileURLToPath(new URL('../', import.meta.url)));
```

```sh
node scripts/catalog-kit.mjs sync --commit FULL_40_HEX_SHA
node scripts/catalog-kit.mjs check
```

For local review add `--source /path/to/covel-catalog`. The tool reads committed Git blobs, never uncommitted working files. Commit pins must be independently reviewed: a file hash manifest detects drift; it is not a signature or a trust certification.

The one-time migration from the old Plugins canonical uses the new canonical tool directly, with `--migrate-from-plugins`. That flag validates the old vendor manifest against its old repository before replacing it; normal checks accept only the new repository. A new consumer needs no migration flag. Once synchronized, use the vendor tool above.

Install `@covel/catalog-kit` from `file:vendor/catalog-kit` (site packages use the corresponding relative path). Run dependency installation from the consumer workspace, never inside vendor. npm consumers use `install-links=true` and a clean `npm ci`; pnpm consumers use file dependencies that install copies. After changing a pin, refresh lockfiles and verify installed package bytes match the new source; a same-version directory dependency can otherwise retain old bytes. Release kit versions for source changes.

Both consumers run the shared tests, their adapter/collector fixtures, workflow instantiation check and browser acceptance tests. The canonical repository runs the shared contracts, adapter fixtures, synchronization and real SQLite backup/restore tests, plus a container smoke test. The collector workflows remain instantiated from the pinned template. A kit upgrade must be applied to both sites before claiming rollout complete.

## Shared default theme and first paint (0.3.1)

Both sites default to dark regardless of the system theme. Only the saved value `covel-theme=light` selects light; missing, invalid or inaccessible storage selects dark. An existing explicit light preference is retained. Theme and locale storage failures must not prevent the UI from rendering or switching in the current tab. Mounting does not write either preference; only an explicit user toggle does.

Keep `<html class="dark">` and insert the exact output of the shared generator into each site's `<head>`, after charset/viewport and before external styles or scripts:

```sh
node vendor/catalog-kit/tools/theme-bootstrap.mjs
```

The exported `themeBootstrap()` from `@covel/catalog-kit/tools/theme-bootstrap` produces the same text, delimited by `<!-- covel-theme:start -->` and `<!-- covel-theme:end -->`. Consumer checks can compare that block with the function output. Replace any old handwritten theme bootstrap and conflicting fixed light `theme-color` metadata; do not include two initializers. This is a synchronous inline script, not `type="module"`, so it applies a saved light preference before CSS/React arrives. Its fallback colors match the current frame palette; the main CSS variables take over once loaded. The initializer and React import the same preference functions, and both update `color-scheme` with the root class.

Browser acceptance should cover missing/invalid storage, explicit light and dark, throwing storage getters and writes, theme toggle plus reload, and first paint with external JS/CSS blocked under a light OS preference. Theme storage is origin-specific: the two hostnames share behavior, not browser storage. This release changes theme initialization only; it does not change download modes or installation guidance.

## Project and publishing entry points (0.3.2)

Both directory shells explain their relationship to Covel and use the same labeled resource navigation in the sidebar, mobile menu and page footer. `CatalogConfig` requires these project links:

| Field | Destination |
| --- | --- |
| `projectUrl` | `https://covel.cc/` |
| `demoUrl` | `https://demo.covel.cc/` — the public demo requires the visitor's own API key |
| `docsUrl` | `https://covel.cc/docs/en/` |
| `projectRepository` | `https://github.com/ackness/covel` |

Keep `repository` pointing to the current directory's source and `guideUrl` to its publishing guide. They are distinct from the Covel application source and user documentation. These links do not change `siteUrl`/`siblingUrl` or the consumer's deployment overrides.

The contribution section and listing dialog share the same three steps: publish a public repository with valid package files; add either singular or plural Topic for the directory kind; wait for collection and metadata checks. Incomplete metadata remains pending. Each package in a multi-package repository has its own listing. Registration does not require a directory PR. This release changes discovery guidance and project navigation, not package installation or download protocols.

## Legacy manifest contract (0.3.3 — superseded by 0.4.0)

Covel 0.0.52 dropped manifest fields that only repeated a default. The adapters and the download validator now derive them as Covel does instead of rejecting packages that leave them out:

| Field | Derived when not written |
| --- | --- |
| plugin `id` | package directory name; a root package uses the repository name; then the `package.json` name without scope and one `plugin-` prefix |
| plugin `kind` | `plugin` (a written `core` or other kind is still rejected) |
| plugin `entry` | `server/index.js` when the package has it |
| runtime `type` | function runtime when a `function` block exists, otherwise agent; a written `type` is ignored |
| `function.handler` | `./handler.js` beside the runtime manifest; the download validator rejects a missing file |
| `package.json` | optional; when present it must declare `"type": "module"` and no runtime dependencies. Its `name` and `version` are not required, so `version-mismatch` is no longer reported |
| world `id` | world directory name (the repository name for a root world) |
| world `schemaVersion`, `supportedLocales` | not read; editions come from `world.<locale>.yaml` / `WORLD.<locale>.md` beside `world.yaml` plus `defaultLocale` |
| world plugin preset | first `pack:` reference of `plugins`, else the legacy `pluginPolicy.presetId` |

Plugin and world IDs now follow Covel's pattern (start with a lowercase letter, `framework` reserved, at most 64 characters); a written ID that starts with a digit is now an invalid manifest. A plugin ID written next to a differently named directory stays pending with `directory-id-mismatch`.

Consumer actions:

- Sync the pin and reinstall cleanly as usual, then verify installed bytes.
- Fixtures that assert `version-mismatch`, a required `package.json`, world `supportedLocales` or `schemaVersion: "1.0"` must be updated. Fixtures may keep old manifests; they are still accepted.
- Run `collect:local` (or the local collection test) to confirm packages written to the current contract are indexed. No API, storage, schema or migration change is involved; snapshots and D1 data do not need rebuilding. A world entry's `locales` and `pluginPreset` can change at the next collection when its files and the old fields disagree.

## Shared UI typography and layout alignment (0.3.4)

The shared directory UI adds CJK sans-serif and monospace fallback stacks, aligns header and sidebar rails onto a shared 24px grid, cleans up duplicate `.sidebar-bottom` styles and `.brand-mark` vertical centering, fixes mobile `.package-row` / `.row-open` alignment, and left-aligns dialog headers with looser title line-height.

Consumer actions:

- Sync the pin, refresh lockfiles, reinstall cleanly, and verify installed bytes.
- Rebuild each site and run its browser acceptance suite (`test:site` / `test:ui`). No API, schema, manifest, or storage changes are involved.

## Restoring downloads after unarchiving (0.3.5)

Pin the kit in the Worker and both directory sites, refresh their lockfiles and
verify the installed files. In the Worker, use `revisionStatus(revision, current)`
from `@covel/catalog-kit/core` for version history and for the entry sent to the
packager. Keep the archived-repository, conflict and policy checks in place.
The Node service and shared update selector already apply this rule. No ledger
migration or client protocol change is needed.

## Covel 0.1+ pack contract cutover (0.4.0)

Adapters and download validators now target the Covel 0.1+ pack contract exclusively (`plugin.json` + `index.ts` QuickJS plugins, `world.json` worlds/extensions, optional paired `theme.json` + `theme.css`). Legacy `PLUGIN.md` and `world.yaml` / `WORLD.md` manifests are no longer indexed or packaged.

- `entrySchema` adds optional `github` and `ref` fields (emitted on every `indexed` entry alongside `path`) so Covel's built-in pack installer (`cli/pack.ts install <catalog-url> --entry <id|key>` and **Settings → Packs**) can consume `/v1/catalog` or static `/catalog.json` directly.
- Download limits match Covel `0.1+` (`500` files, `10 MiB` per file, `25 MiB` unpacked, `20 MiB` compressed ZIP, and `1,000,000` bytes combined for QuickJS plugin code and `texts/`). Download validators check every root manifest present (`world.json`, `plugin.json`, `theme.json` + `theme.css`) so mixed demo packs remain allowed while broken companion manifests are rejected.
- `PACKAGER_VERSION` bumps to `covel-zip-v2` and world ZIP downloads use stable `<world-id>.zip` filenames so extensions referencing `extends: "<world-id>"` resolve cleanly after ZIP import.
- Collector checkpoints bump to `protocol: 2` so in-flight pre-0.4.0 collection and release checkpoints invalidate automatically on upgrade.
- Short locale keys (`en`, `zh`) in `plugin.json` / `world.json` normalize to `en-US` / `zh-CN` for directory UI filtering and localized display.

Consumer actions:

- Sync the pin, refresh lockfiles, reinstall cleanly, and verify installed bytes.
- Migrate official plugins/examples to `plugin.json` + `index.ts` (QuickJS sandbox, no Node/HTTP APIs) and official worlds to `world.json` + referenced local files, validating every pack against Covel's `node cli/pack.ts check`.
- Update consumer adapter tests, runner fixtures, and authoring docs/skills to use `plugin.json` and `world.json`. No SQLite or D1 schema migration is required.

## Large-blob packaging, resumable reconciliation, bundled world plugins and revision revalidation (0.4.1)

Reliability and validation fixes across the shared packager, collector, ledger core, adapters and UI:

- **Large Git blobs**: `packager.mjs` replaces its backtracking Base64 regular expression with a linear non-backtracking alphabet, padding and canonical decoding check, fixing `RangeError: Maximum call stack size exceeded` on valid 4–10 MiB blobs while preserving byte-size and Git SHA-1/SHA-256 object verification.
- **Pending revision revalidation**: `revisionStatus(revision, current)` in `core.mjs` extends revalidation projection from `archived` to eligible non-conflicted `pending` revisions when the current snapshot indexes the exact same revision ID (for example, adding a repository `LICENSE` without touching a subpackage tree), keeping immutable source commits and release evidence intact.
- **Resumable final reconciliation**: `collectCatalog` checkpoints membership reconciliation progress inside the existing round checkpoint with explicit wall-clock freshness bounds (`reconcileMaxAgeMs`, default 6 hours), rechecks freshness immediately before publication, persists reconciliation invalidation before calling `onComplete` (aborting publication if invalidation cannot be persisted), and bumps collector checkpoints to `protocol: 3` so pre-0.4.1 round and release checkpoints invalidate automatically.
- **Independent bundled world plugins & packager v3**: `adapters/worlds.mjs` (`partitionWorldPlugins`) and `validateWorldPackage` partition root companion plugins and immediate `plugins/<dir>/` child plugins so each child is validated independently for required files (`plugin.json`, `index.ts`), unique IDs, standalone-only `scope: "host"` enforcement, and its own 1,000,000-byte QuickJS sandbox budget. `PACKAGER_VERSION` bumps from `covel-zip-v2` to `covel-zip-v3` so pre-0.4.1 cached ZIP mappings bypass stale caches and re-run the corrected validator while short-lived in-flight download tickets continue redeeming against their recorded `packager_version`.
- **Bounded version history & UI**: `CatalogStore.versions` guarantees the active `current.revisionId` is included within the 200-item bounded response even after 201+ revisions and a branch revert to an older revision, adds the `observations_revision` index matching D1, and `ui/catalog-app.tsx` guards selection and download state against missing or reverted current revisions.
- **Adapter cleanup & unused dependency removal**: Shared locale normalization and localized-map parsing move to `adapters/locale.mjs` (preserving all adapter exports) and the unused `yaml` dependency is removed from `@covel/catalog-kit`.

Consumer actions:

- **`covel-catalog-cloudflare`**:
  - Sync the `0.4.1` pin, refresh `package-lock.json` (`npm install --package-lock-only` / `npm ci --ignore-scripts`), and verify installed bytes match `vendor/catalog-kit`.
  - Update `src/store.mjs` `versions()` to guarantee the active `current.revisionId` is included within its 200-item bounded result (and project `license ?? current.license` for revalidated current revisions) so Workers/D1 matches `CatalogStore`. `revision()` and `versions()` already call `revisionStatus(revision, current)` and pick up pending-revision revalidation automatically.
  - No D1 migration is required (`observations_revision` already exists in `0001_catalog.sql`). Run `npm run check:vendor`, `npm run test:kit`, `npm run build` and `npm test`.
- **`covel-plugins`**:
  - Sync the `0.4.1` pin, refresh `pnpm-lock.yaml` with a clean `pnpm install`, and verify installed bytes.
  - Rebuild the site and run `pnpm check`, `pnpm test`, `pnpm test:catalog`, `pnpm build:site` and `pnpm test:site`.
- **`covel-worlds`**:
  - Sync the `0.4.1` pin, refresh `package-lock.json` and reinstall cleanly (`npm ci`), and verify installed bytes.
  - Confirm bundled world plugins under `worlds/*/plugins/*/` pass both `validateWorldPackage` and `extractWorlds`, then run `npm test`, `npm run build` and `npm run test:ui`.
