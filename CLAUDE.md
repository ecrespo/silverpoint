# silverpoint — context for agents

Before proposing or writing any code in this repository, read
[`specs/constitution.md`](specs/constitution.md). Its nine articles are binding and every
proposal is validated against them.

## The three most often broken by inattention

1. **Art. 1** — the geometry of the encoding channel is exact. Hand inking touches only
   strokes that carry no data, and always with `preserveVertices: true`.
2. **Art. 2** — no maths in the adapters. If you are computing a scale or an arc outside
   `@silverpoint/core`, you are in the wrong place.
3. **Art. 4** — no `Math.random()` and no `Date.now()` on the render path. The seed is
   public and stable.

## Settled decisions — do not rediscover them

- Area fills use a **tile per tonal level** (`hatchFill: 'tile'`), not per-shape hatching.
  Measured: per-shape is 913 KB for a 12-card dashboard.
- The parity gate **parses and compares trees**; it never normalises strings. Each adapter is
  compared against the fixture's **canonical render**, never against a sibling adapter.
- **Nuxt is not** a validated integration: Vue SSR parity is verified with
  `@vue/server-renderer` directly.
- Typeface: **EB Garamond**, three cuts, self-hosted. **No monospace.**
- Coordinates carry **2 decimals**.
- The palette is **computed, not chosen by eye**: changing a colour requires recomputing
  contrast, and CI enforces it.
- Every white heightening carries an **ink outline** (REQ-031); without it, it fails contrast.
- **Frameworks: React, Angular and Vue.** Those three, and only those three, get an adapter
  package — they are the ones contributing a component layer.
- **Integrations: Vite, Next.js, Angular CLI.** A build tool is not a framework. Vite + React
  is React, Vite + Vue is Vue, and the Angular CLI runs on Vite. All three are validated with requirements of
  their own (REQ-033, REQ-034, REQ-103), not as demos.
- Specs are written in **English**, and so is everything else in this repository.

## Methodology

Spec-Driven Design, *spec-anchored*: `specs/` is the standing truth, `changes/` holds
active proposals. Work of medium-feature size or larger needs an approved spec before
implementation (Art. 9). Every MUST carries a `REQ-NNN`; every task and every test cites
the requirement it implements or verifies.

## Releasing the next version

The ten packages (`core`, `grounds`, `react`, `vue`, `angular`, `fonts`, `tailwind`, `mcp`, `marp`, `embed`) share **one
version** (Changesets `fixed` group) and are published **only by CI**, never by hand.

1. **Every change that touches `packages/` adds a changeset** on its branch (CI refuses a PR
   into `develop` without one):
   ```sh
   pnpm --filter @silverpoint/release exec changeset          # patch / minor / major + summary
   pnpm --filter @silverpoint/release exec changeset --empty  # nothing to release
   ```
   A change to the normalised SVG output is **never a patch**.
2. **Release commit, on `develop`.** It consumes the changesets, bumps all ten and writes the
   changelogs; then the agent catalog is regenerated (`check` fails until it is):
   ```sh
   pnpm --filter @silverpoint/release run version-packages   # NOT `exec changeset version`
   pnpm --filter @silverpoint/agent-catalog generate         # catalog, skill, plugin take the version
   git add -A packages .changeset skills .claude-plugin docs/site/generated && git commit -m "chore(release): version packages X.Y.Z"
   git push origin develop                                   # directly, not as a PR
   ```
   Push it directly: as a PR, the changeset check would refuse it, because it deletes the
   changesets. Wait for `ci` on `develop` to be green.
3. **Publish:** `git push origin develop:main` (fast-forward). `release.yml` runs every CI gate,
   then `tools/release/publish.mjs` publishes the versions npm does not have yet, in dependency
   order, through npm Trusted Publishing with provenance (no token). It then tags `vX.Y.Z` and
   creates the GitHub release from `packages/core/CHANGELOG.md`. A push that bumps nothing
   publishes nothing, and re-running a failed release is safe.
4. **Verify** against the registry, not with `npm view`: the local `.npmrc` sets
   `minimum-release-age`, which hides fresh versions, and the registry index lags a few minutes.
   ```sh
   curl -s https://registry.npmjs.org/@silverpoint%2Freact/X.Y.Z -o /dev/null -w "%{http_code}\n"
   ```

**The line stays on 0.x** (user decision, 2026-09-25): after `0.3.0` (2026-10-01) the second catalog
ships as **`0.6.0`**, its three waves together (user decision, 2026-10-10: `0.4.0` and `0.5.0` are
never published; `version-packages` proposes `0.4.0`, so the seven versions and changelog headings are
set to `0.6.0` by hand in the release commit). Do not propose cutting `1.0.0` — it puts the API Spec in force, and
its changeset stays parked in `changes/release-1.0.0-changeset.md` until the user asks for it (then
move it back into `.changeset/`).
If a new package is added, it needs a trusted publisher on npmjs.com (GitHub Actions,
`ecrespo/silverpoint`, `release.yml`, environment `npm`) before its first CI release.
A new trusted publisher stays **"Pending validation" for about 48 hours** and **expires** unless a CI release publishes
the package in that window (`mcp`'s, set 2026-10-21, had expired by 0.9.0 and npm answered `E404` on the PUT).
Set it right before the release, and if a publish 404s, check the package's Settings page: delete and re-create
an expired one, then `gh run rerun <id> --failed` (the publish step skips versions npm already has).

## Status

| Artifact | Status |
|---|---|
| Constitution | ✅ v1.12 — scope names `@silverpoint/embed` and host integrations outside it, Art. 2 binds the embed and every host, Art. 3 holds the embed's client to the adapters' gate, a "Host targets" stack row (feature-007, folded 2026-11-21); v1.11 — scope names `@silverpoint/marp`, Art. 2 binds it to the core and the grounds (feature-006, folded 2026-10-31); v1.10 — scope names `@silverpoint/mcp` and the `silverpoint` skill, Art. 2 binds the server to the core and the grounds (feature-005, folded 2026-10-20); v1.9 — preamble names the third inventory source (`reflex-silverpoint-react` 0.7), Art. 3 covers a third-party widget behind an optional peer, Art. 6 adds the current page and the active option of an open list (feature-004, folded 2026-10-20); v1.8 — stack row: the TD allowlist and correctly rounded derived geometry (2026-10-10) |
| PRD (EARS criteria) | ✅ v1.19 approved (feature-007: §6.16 host embedding, REQ-629..668; delta-014: REQ-547 drops its `SpButton` example; delta-018: REQ-669..672) — 413 requirements (386 MUST), REQ-001..REQ-672; v1.18 approved (delta-017: REQ-556 warns for a Reflex pin one release line behind); v1.17 approved (delta-016: REQ-009 hidden containers, REQ-212 and REQ-462 the dashboard's root under the provider; delta-015: REQ-556 compares release lines, REQ-621 Reflex `sp_deck`) — 369 requirements (343 MUST), REQ-001..REQ-628 (§6.15 slide decks, REQ-570..628; §6.14 agent access, REQ-530..569; §6.10 Dashboard; §6.11 UI components, REQ-300..334; §6.4.2 second catalog, REQ-400..426; §6.12 derived geometry, REQ-430..450; §6.13 palettes, composed components, overlays and the timeline, REQ-460..523) |
| API Spec | ✅ v1.16 approved — feature-007: `@silverpoint/embed` (§1.5, §3.7, §10.5, §15: the spec, the DOM-free render, the client, the standalone files, the host catalog, `specFromTable`, the conformance kit), `SP030`/`SP031` (31 codes), `hosts` and `generate_code { framework: 'html' }` (§14); delta-014: §8.1 `SpButton` forwards the trigger contract; v1.15 — delta-016: `@silverpoint/react/provider`, `@silverpoint/grounds/styles-text`, `standaloneSVG`, `PaletteName`, the dashboard's root under the provider (§7.1); v1.14 — §14.2/§14.3 the deck's Reflex `sp_deck` (delta-015); v1.13 — §1.4, §3.6, §7.5 the deck (`@silverpoint/marp` and its `cli`/`demo` entries, `SpDeck` on `deck` subpaths ×3, directives, the fence, the controller; `SP026`–`SP029`); §14 agent access (`@silverpoint/mcp`: the agent catalog, thirteen tools, resources, prompts, the skill and plugin layout, the endpoint's limits); 60 charts (§7, §7.3 the second catalog on `@silverpoint/core/catalog`) + the Dashboard composition (§7.1), the UI catalog (§7.2, §7.4: 38 components, 21 composed and overlays added in feature-004), `palette` on every chart, component and provider (§3.4, palettes on `@silverpoint/core/palettes`), `SpTimeline` on `/timeline` with `@knight-lab/timelinejs` as optional peer (§1.3), two built-in grounds (§6), 25 diagnostic codes, `onRootChange` (§9), `@silverpoint/tailwind` (§1, §10.4) |
| Technical Design | ✅ v1.16 approved — DD-061..DD-072 (feature-007: the embed owns spec → picture, the standalone file and its budgets, nodes not markup, the ported binder, the fourth comparison, the host catalog, `specFromTable`, hosts as separate repositories, Python, the element, host themes, Databricks out); 72 decisions; v1.15 — DD-049 amended by delta-017 (the wrapper follows the library); v1.14 — DD-037 amended by delta-016 (the dashboard's root reads the provider through the core's `dashboardSection`; React's `DashboardRoot`); v1.13 — DD-049 amended by delta-015 (the Reflex pin is the wrapper's own export); v1.12 — 60 decisions, DD-001..DD-060 (DD-051..060: the deck — PoC `svg-transform` scaling, the engine seam, the fence, backdrops, the theme, hydration, budgets, agent access; DD-044..050: the MCP package, the generated catalog, the recommender table, the render and validation paths, the Reflex pin, skills and hosting; DD-019: the `weight` tonal mechanism; DD-020: the Tailwind preset; DD-021..027: the UI layer; DD-028..036: the second catalog, owned algorithms; DD-037..043: palettes, native overlays, composed components, the TimelineJS skin, the palette gate) |
| Data Model | ✅ v1.14 approved — §2.38..§2.44 (`ChartSpec`, `SpecError`, `HostCatalog`, `HostChart` with `demo.options`, `Table`, `HostEntry`, `Conformance`), embed fixtures, I-53..I-60 (feature-007); v1.13 — I-40 amended by delta-017; v1.12 approved — `PaletteName` (§2.26, delta-016); v1.11 — I-40 compares major.minor (delta-015); v1.10 — the deck shapes §2.32..§2.37, deck fixtures, invariants I-43..I-52; v1.9 — the agent catalog, chart metadata, Reflex catalog and recommender rules §2.28..§2.31, 42 invariants (I-37..I-42 feature-005); verified palettes (`silverpoint` §3, `cyanotype` §3.7), `ui` tokens §3.8 (optional `backdrop`/`rowTone`, declared by neither built-in ground), palette presets and pairs §2.26/§3.9, 36 invariants (I-31..I-36 feature-004), dashboard layout §2.13, component value contracts §2.14/§2.27, second-catalog shapes §2.15..§2.24, derived items and `HitArea.moves` §2.25 |
| Implementation Plan | ✅ v1.15 — Phase 12 done (2026-11-28: the eight host repositories published); v1.14 — Phase 11 (feature-007, `0.11.0`, steps 11a..11h) and Phase 12 (the eight host repositories) noted; v1.13 — delta-016 noted after Phase 10 (`0.10.0`); v1.12 — delta-015 noted in Phase 10; v1.11 — Phase 10 (feature-006, `0.9.0`, steps 10a..10h); Phase 9 (feature-005, `0.8.0`, steps 9a..9g); Phases 0–4 by shared engine, Phase 5 (dashboard, `0.2.0`), Phase 6 (UI components, `0.3.0`, steps 6a..6f), Phase 7 (second catalog, steps 7a..7e, three waves) and Phase 8 (feature-004, `0.7.0`, steps 8a..8h) |
| Deltas | ✅ `changes/delta-001..011` folded 2026-09-25; `delta-012` (everything in `0.2.0`: `cyanotype`, REQ-220 per adapter, Angular SSR) and `delta-013` (`@silverpoint/tailwind`) folded and implemented 2026-09-26 |
| Feature-002 UI components | ✅ SDD gates 0..4 approved 2026-09-28 and **folded into `specs/` 2026-09-29**; **implemented** (steps 6a..6f, ledger in `changes/feature-002-ui-components/plan-and-tasks.md`, T-135..T-163): 17 `Sp`-prefixed components under `ui/` subpaths × 3 adapters, `@silverpoint/core/ui` and `/ui-demos`, `@silverpoint/grounds/ui.css`, 510 UI fixtures (180 PR), `/ui` page in the four example apps (e2e: keyboard, forms, motion, RTL, axe), docs-site UI section. Add a batch to the gates by adding it to `GATED_BATCHES` (tools) and `UI_GATED_BATCHES` (harness). **Open:** the manual NVDA/VoiceOver pass of T-159 (`a11y-audit.md`, section 2) needs Windows/macOS. Released in `0.3.0` (2026-10-01). Decisions and concept corrections in `changes/feature-002-ui-components/analyze.md` |
| Feature-003 chart catalog | ✅ SDD gates 0..4 approved 2026-10-09; **waves 1, 2 and 3 implemented** and **folded into `specs/` 2026-10-10** (T-164..T-199, ledger in `changes/feature-003-chart-catalog-expansion/plan-and-tasks.md`): 27 charts × 3 adapters, recipes on `@silverpoint/core/catalog`, REQ-444 no-growth gate against `tools/bundle-budget/one-chart-0.3.0.json` (uncompressed minified bytes within 0.25 KB, user decision 2026-10-09: gzip moves when the bundler only reorders modules; the allowance holds the tree keyboard's `moves` branch). The treemap and the sunburst drill through `rootId` + `onRootChange` (`rootChangeOf`); catalog rows may carry `states`, state fixtures suffixed `--<state>` (`root`, and the network's `placed`). Wave 3 owns its engines (`shared/field.ts`, `delaunay.ts` with exact `BigInt` predicates, `network.ts`); run the core's tests from the root (`pnpm exec vitest run --project core`). Released together as `0.6.0` (user decision 2026-10-10; `0.4.0` and `0.5.0` skipped) |
| Feature-004 composed components | ✅ SDD gates 0..4 approved 2026-10-18; **implemented** (Phase 8, steps 8a..8h, T-200..T-224, ledger in `changes/feature-004-composed-components/plan-and-tasks.md`) and **folded into `specs/` 2026-10-20** (T-225): the port of `reflex-silverpoint-react` 0.7 — six palettes (`@silverpoint/core/palettes`), 12 composed components and 7 overlays + toaster on the platform's `<dialog>` and Popover API (21 rows, 38 UI components in all), `SpTimeline` over TimelineJS 3.9.13 (optional peer, `@silverpoint/grounds/timeline.css`), `/composed` `/palettes` `/timeline` pages in the four apps and the docs site. 860 UI matrix fixtures (320 PR) + 10 timeline surface + 36 palette fixtures. REQ-444 re-baselined to `one-chart-0.6.0.json` with a 2 KB allowance. Released as `0.7.0` (2026-10-20) |
| Feature-005 agent access | ✅ Gates 0..4 approved 2026-10-20; **implemented in this repo** (steps 9a, 9c..9g, ledger in `changes/feature-005-agent-access/plan-and-tasks.md`) and **folded into `specs/` 2026-10-20** (T-251) on `feat/silverpoint-0.8`: the agent catalog generated from the types (`tools/agent-catalog`, `generate` writes and `check` diffs the catalog, the skill, the plugin manifests, the server's generated assets, the README tool table and `docs/site/generated/agent-tools.json`), `@silverpoint/mcp` (eighth package of the `fixed` group; stdio bin + `./http` stateless handler; `apps/mcp-vercel`, deployed by the user's Vercel project `silverpoint-mcp`, production `https://silverpoint-mcp.vercel.app/mcp` from `main`), the `silverpoint` skill (`skills/silverpoint/`, examples compiled in the example apps) and the Claude plugin (`.claude-plugin/`), the docs site's `/#/ai` page. REQ-544 (PNG) deferred and REQ-561 (rate limit) not implemented, both SHOULD; REQ-564 (`/llms.txt`) deferred to `silverpoint_web`. **REQ-556 option (b)** (user decision 2026-10-20): the Reflex pin is derived from the wrapper's sources (`derived` set) until it exports its own catalog, and a stale derived pin only warns in `check --release`. **Open outside this repo:** `reflex-silverpoint-react` (T-230 catalog export, T-246 skill, its halves of T-247/T-248) and `silverpoint_web` (T-243 `/agent-catalog.json` and `llms` files — its `/mcp` rewrite is live since 2026-10-21; T-244 AI page, `/docs/ai`, still 404). Released as `0.8.0` (2026-10-21) |
| Feature-006 slide decks | ✅ Gates 0..4 approved 2026-10-31; **implemented** (Phase 10, T-252..T-289, ledger in `changes/feature-006-deck/plan-and-tasks.md`) on `feat/silverpoint-0.9` (PR #6, fast-forwarded into `develop`) and **folded into `specs/` 2026-10-31** (T-289): `@silverpoint/marp` (ninth package: Marpit engine, `silverpoint` theme + `theme.css` for Marp CLI/VS Code, `ground`/`substrate`/`mode` directives, the `silverpoint` chart fence, controller, `./cli` engine, `DECK_DEMO` on `./demo`), `SpDeck` on `deck` subpaths ×3 with SSR + hydration, `/deck` page in the four apps and `#/deck` on the docs site, deck tree/pixel gates, three-engine e2e (CI job `browser-deck`), MCP `validate_deck`/`render_deck`/`generate_code {deck}`, skill `references/deck.md`. Angular's `pageChange` carries `{ page, total }`: bind `[page]` + `(pageChange)`, never `[(page)]`. Released as `0.9.0` (2026-11-01) |
| Delta-015 | ✅ **Folded 2026-11-01** (`changes/delta-015-reflex-deck-catalog.md`, issue #10): the Reflex pin is `reflex-silverpoint-react` 0.9.1's own export (no longer interim, so REQ-556 is strict), staleness compares major.minor (user decision 2026-11-01), the deck joins `sp_deck` and `generate_code { deck }` supports `reflex`; released in `0.9.2` |
| Delta-016 | ✅ **Folded 2026-11-14** (`changes/delta-016-tutorial-issues.md`), implemented on `fix/issues-12-22` (PR #23, fast-forwarded into `develop`), **released in `0.10.0`** (2026-11-15): the tutorial issues #12, #14, #17..#22 — `SpTable` cell alignment (the empty row stays centred), `standaloneSVG` + `@silverpoint/grounds/styles-text`, Angular hosts drop a literal `title`, `PaletteName`, `@silverpoint/react/provider`, no `SP003` for a `display: none` container, and the dashboard's root reads the provider (#17, user decision 2026-11-14: the core's `dashboardSection`; React's `section` is the client component `DashboardRoot` in the `dashboard-link` module, `server/dashboard` reads no provider). **A minor, `0.10.0`** (user decision 2026-11-14), released with the Reflex pin one line behind (delta-017). #13 is `reflex-silverpoint-react#44`; #15 and #16 belong to `silverpoint_web` |
| Delta-017 | ✅ **Folded 2026-11-15** (`changes/delta-017-reflex-pin-follows.md`, user decision 2026-11-15): the two repositories depend on each other in a circle when the library opens a line, so `check --release` warns (not fails) when the Reflex pin is exactly one release line behind in the same major (`followsLine`); two lines behind or another major still fails. Order of a minor: library `X.Y.0` → wrapper on that line → library patch `X.Y.1` pinning the wrapper's export |
| Feature-007 BI hosts | ✅ Gates 0..4 approved 2026-11-20; **implemented** (Phase 11, T-290..T-329, ledger in `changes/feature-007-bi-hosts/plan-and-tasks.md`) on `feat/silverpoint-0.11` and **folded into `specs/` 2026-11-21** (T-329), **released in `0.11.0`** (2026-11-21): `@silverpoint/embed` (tenth package of the `fixed` group: `validateSpec`, `renderToSVG`, `renderToHTML`, the client and `<silverpoint-chart>`, four standalone files + `integrity.json`, `host-catalog.json` and `specFromTable`, the conformance kit), generated by `tools/agent-catalog` (`embed.ts`, `hosts.ts`, `hosts.meta.ts`, `conformance.ts`); the MCP's `render_chart` and `validate_props` through the embed, `hosts` in the agent catalog, `generate_code { framework: 'html' }`, skill `references/hosts.md`; `examples/embed-html`, `e2e/embed.spec.ts` (CI job `browser-embed`, three engines) and `e2e/embed-gate.spec.ts` (the embed's tree and pixel column on the vite-react bench's `embed.html`); docs `#/embed`. Deviations 1–9 accepted by the user 2026-11-21: entry budgets **34 / 11 kB** (main / client own code; the main entry carries EB Garamond 400 for `embedFonts`), 56 bindable charts (`treemap-chart` unbound), `demo.options`, the script builds mount `[data-sp-embed]` on load, no `HOST_CATALOG` in the standalone files. Released as `0.11.0`; `@silverpoint/embed` was reserved by a hand-published `0.0.1` (npm also created `0.0.0-stage`; both deprecated 2026-11-21) and its trusted publisher was validated by the CI release. Phase 12: eight host repositories, created locally on `develop` and not pushed, opened in waves after `0.11.0` (`repositories/README.md`, §7 has what the built API means for them). PyPI `silverpoint` is taken by the Python package's first real upload |
| Delta-014 | ✅ **Approved 2026-11-21** (user decision), implemented on `feat/silverpoint-0.11` and folded with feature-007 (`changes/delta-014-button-as-trigger.md`): React's and Vue's `SpButton` forward `aria-haspopup`, `aria-expanded`, `aria-controls`, `aria-describedby` and `pointerdown` (Vue had the defect too; Angular's `spButton` never did); ships in `0.11.0` |
| Delta-018 | ✅ **Approved and implemented 2026-11-21** (user decision: fix before `0.11.0`; `changes/delta-018-issues-25-27-29.md`), folded into PRD v1.19 / API v1.16: #29 the chart's name is a `<desc id="{id}-title">`, not an SVG `<title>` (no native tooltip; every canonical regenerated, element name only), #28 `styles.css` scopes the tabular alternative to `table.sp-table` (SpTable no longer depends on stylesheet order), #27 React's `DashboardRoot` re-provides `SilverpointContext` (charts follow a provider change made while hidden; reproduced with Next.js `cacheComponents`, production only), #25 `ChartHandle.toStandaloneSVGString(extraCss?)` ×3, `styles-text` by dynamic import and ignored by the budgets. **REQ-444 re-baselined at `0.11.0`** (`tools/bundle-budget/one-chart-0.11.0.json`, 2 KB allowance, user decision 2026-11-21). Released in `0.11.0` (2026-11-21) |
| Feature-001 Dashboard | ✅ SDD approved and folded 2026-09-25; **implemented 2026-09-26** (T-106..T-122, ledger in `changes/feature-001-dashboard/plan-and-tasks.md`) |
| Implementation | ✅ Phases 0–11 implemented here (Phase 11: `@silverpoint/embed`, released in `0.11.0`) — 60 charts × 3 adapters, the Dashboard composition, the 38 UI components, palettes and the timeline; ledgers in `changes/`. the agent catalog, `@silverpoint/mcp` and the skill. Phases 0–6 released in `0.3.0`, Phase 7 in `0.6.0`, Phase 8 in `0.7.0`, Phase 9 in `0.8.0`; Phase 10 in `0.9.0` |
| Traceability | ✅ 385 of 386 MUST cited, 1 deferred (REQ-564, **delegated to `silverpoint_web`**, user decision 2026-11-21: `/llms.txt` and `/llms-full.txt` are live there), 0 blocking (`reports/traceability.md`) |
| Release | ✅ **0.11.2** on npm (2026-11-28), all ten packages from CI with provenance (release run 46153924489, PR #32 fast-forwarded into `develop`, `main` at `acab6210`): Phase 12 done, the twelve `hosts` entries `released`. Before it, **0.11.1** on npm (2026-11-22), all ten packages from CI with provenance (release run 44965524419, PR #31 fast-forwarded into `develop`, `main` at `6747dc4d`): the agent catalog pins reflex-silverpoint-react 0.11.0's own catalog (`stale: false`), closing the order delta-017 set. Before it, **0.11.0** on npm (2026-11-21), all ten packages from CI with provenance (release run 44934570551, PR #30 fast-forwarded into `develop`, `main` at `627cee59`): feature-007 (`@silverpoint/embed`), delta-014 and delta-018 (issues #25, #27, #28, #29, closed); the hosts kit zip is attached to the GitHub release; released with the Reflex pin one line behind (`stale`, delta-017). Before it, **0.10.1** on npm (2026-11-15), all nine packages from CI with provenance (release run 43756937010, PR #26 fast-forwarded into `develop`): the agent catalog pins reflex-silverpoint-react 0.10.0's own catalog (`stale: false`), closing the order delta-017 set. Before it, **0.10.0** on npm (2026-11-15), all nine packages from CI with provenance (release run 43724129527, PRs #23 and #24 fast-forwarded into `develop`): delta-016 (issues #12, #14, #17..#22) and delta-017, released with the Reflex pin one line behind (`stale`). Before it, **0.9.2** on npm (2026-11-01), all nine packages from CI with provenance (release run 41358653857, PR #11 fast-forwarded into `develop`): delta-015, issue #10 — the agent catalog pins reflex-silverpoint-react 0.9.1's own catalog (`stale: false`), `generate_code { deck }` writes Reflex `sp_deck`; the hosted `/mcp` serves 0.9.2. Before it, **0.9.1** on npm (2026-11-01), all nine packages from CI with provenance (release run 41331653483, PR #9 fast-forwarded into `develop`): React `SpDeck` works under `<StrictMode>` and delivers the first `onReady` (issues #7, #8). Before it, **0.9.0** (2026-11-01), all nine packages from CI with provenance (release run 41274256495, PR #6 fast-forwarded into `develop`; `@silverpoint/marp` reserved first by a hand-published placeholder `0.0.1` — npm 11.19 also created `0.0.0-stage`, both deprecated; the first attempt stopped at `mcp`, whose trusted publisher had expired, and the rerun of the failed job published the rest). Before it, **0.8.0** (2026-10-21), all eight packages (release run 39617638545, PR #5 fast-forwarded into `develop`). Seven from CI with provenance; `@silverpoint/mcp@0.8.0` by hand, without provenance: the package had no trusted publisher, set afterwards (2026-10-21) with `npx -y npm@12.2.1 trust github … --allow-publish` (npm ≤ 11.14.1 sends no permission flag and the registry answers a bare 400). Previous: 0.7.0 (2026-10-20), 0.6.0 (2026-10-10), 0.3.0 (2026-10-01), 0.2.0 (2026-09-26); 0.4.0 and 0.5.0 were never published |

Where things stand:

- **Published:** `@silverpoint/*@0.11.2`, tag `v0.11.2` (2026-11-28): the eight host repositories are published (Phase 12 done), so every `hosts` entry is `released`; released from `main` at `acab6210` through PR #32, fast-forwarded. Before it, `@silverpoint/*@0.11.1`, tag `v0.11.1` (2026-11-22): the Reflex pin is `reflex-silverpoint-react` 0.11.0's own export (its GitHub release asset `reflex-catalog.json`, copied verbatim), so no Reflex entry is `stale`; released from `main` at `6747dc4d` through PR #31, fast-forwarded. Before it, `@silverpoint/*@0.11.0`, tag `v0.11.0` (2026-11-21): feature-007, delta-014, delta-018, released from `main` at `627cee59`. Before it, `@silverpoint/*@0.10.1`, tag `v0.10.1` (2026-11-15): the Reflex pin is `reflex-silverpoint-react`
  0.10.0's own export, so no Reflex entry is `stale`; released from `main` at `711fe5be`, `fix/reflex-catalog-0.10.0`
  reached `develop` through PR #26, fast-forwarded. The pin test reads the pinned file, so a new pin needs no test
  edit. Before it, `@silverpoint/*@0.10.0`, tag `v0.10.0` (2026-11-15): delta-016 (the tutorial issues #12, #14, #17..#22:
  `SpTable` alignment, `standaloneSVG`, `PaletteName`, `@silverpoint/react/provider`, the dashboard's root under the
  provider) and delta-017, released from `main` at `42ff2acc`; `fix/issues-12-22` and `fix/req-556-trailing-line`
  reached `develop` through PRs #23 and #24, fast-forwarded. Before it,
  `@silverpoint/*@0.9.2`, tag `v0.9.2` (2026-11-01): delta-015 (issue #10, the Reflex catalog's own
  export and `sp_deck`), released from `main` at `1ea2da50`; `fix/reflex-catalog-0.9.1-deck` reached `develop` through
  PR #11, fast-forwarded. A Reflex catalog is stale only across release lines (major.minor): when silverpoint
  cuts a new minor, the wrapper follows it (delta-017): `check --release` warns for a pin one line behind,
  the Reflex entries are served `stale`, and the wrapper's export on the new line is pinned in a patch. Before it, `@silverpoint/*@0.9.1`, tag `v0.9.1` (2026-11-01): a patch to React `SpDeck` (issues #7, #8:
  no `controller.destroy()` in its cleanup, which StrictMode replayed on the same instance; the adapter delivers the
  first `ready` when its effect runs after the controller's microtask), released from `main` at `96a792fa`;
  `fix/react-deck-strictmode-ready` reached `develop` through PR #9, fast-forwarded. Before it, `@silverpoint/*@0.9.0`, tag `v0.9.0` (2026-11-01): feature-006 (slide decks: `@silverpoint/marp`,
  `SpDeck` ×3, the deck MCP tools), released from `main` at `dd2979b`; `feat/silverpoint-0.9` reached `develop`
  through PR #6, fast-forwarded. Before it, `@silverpoint/*@0.8.0`, tag `v0.8.0` (2026-10-21): feature-005 (agent access:
  `@silverpoint/mcp`, the agent catalog, the `silverpoint` skill and the Claude plugin), released from `main`
  at `dacc8c4`; `feat/silverpoint-0.8` reached `develop` through PR #5, fast-forwarded. The public MCP endpoint
  `https://silverpointweb.vercel.app/mcp` (the site's `vercel.json` rewrite to `silverpoint-mcp.vercel.app/mcp`)
  passes `tools/mcp-smoke` against production. Before it,
  `@silverpoint/*@0.7.0`, tag `v0.7.0` (2026-10-20): feature-004 (palettes, composed
  components, overlays and the timeline), released from `main` at `b23ce77`; `feat/silverpoint-0.7` reached
  `develop` through PR #4, fast-forwarded. Before it, `@silverpoint/*@0.6.0`, tag `v0.6.0` (2026-10-10): feature-003 (the second catalog, 27
  charts, three waves in one release), released from `main` at `0ee4888` through PR #3 (merged as a
  fast-forward push, so `main` stays an ancestor of `develop`). Before it, `0.3.0`, tag `v0.3.0` (2026-10-01): feature-002 (UI components),
  released from `main` at `2d2b51b`. Before it, `0.2.0` (2026-09-26, `bae8132`): delta-011,
  feature-001, delta-012 and delta-013. Every published package, `mcp` and `marp` included, has its npm
  trusted publisher, validated by the `0.9.0` release.
  The `nightly` workflow is disabled (user decision 2026-10-21: `bench` and `pnpm audit` had failed for days);
  `gh workflow enable nightly` turns it back on.
  `1.0.0` stays parked.
- **Dashboard decisions to know.**
  - React hands a cell's context to its chart as a prop (`cloneElement`), because a React context
    would need a client boundary; Vue uses `provide`/`inject`; Angular uses the `SP_DASHBOARD_CELL`
    and `SP_DASHBOARD_LINK` tokens.
  - `DASHBOARD_DEMOS` live on `@silverpoint/core/dashboard-demos`, which keeps the core's full
    bundle under 45 kB.
  - Dashboard fixtures are `fixtures/dashboard/*.dashboard.json`, compared as trees by
    `tools/visual-gate/dashboard-gate.ts` (DD-017 rules) and by the pixel gate at 375, 800 and
    1280 px.
  - The Angular example app is server-rendered with `@angular/ssr` (`outputMode: 'server'`, one
    `'**'` route per request, `node dist/server/server.mjs`, `allowedHosts` localhost).
  - REQ-220 allows 2 KB over the one-chart build for React's server entry and Vue, 2.25 KB for
    React's client entry (its root is a client component that reads the provider; delta-016, user
    decision 2026-11-15), 3 KB for Angular (its APF carries template and input metadata); CI
    measures the increment itself. The margins are tens of bytes: Vue 1,987 B, Angular's dashboard
    build exactly at REQ-444's 2,000 B minified.
- **Ground decisions to know.** `cyanotype` (Data Model §3.7, DD-019) has one substrate,
  `prussian`, painted from the ground-wide CSS rule whatever `substrate` says. Its `WeightInker`
  sets the internal `Stroke.tonalWeight`, written as `data-weight`. `Stroke.weight` is a different,
  older field (BulletChart's target tick), so do not reuse it: doing so changes 48 canonicals. The
  fixture matrix is 1,782 nightly and 330 on PR, and the dashboard fixtures are 30.
- **Folded** (2026-09-25/26): deltas 001..012, feature-001 and the Art. 3 amendment are in `specs/`;
  feature-002 on 2026-09-29 and feature-003 on 2026-10-10 (what the implementation changed is folded
  as built, marked "amended in implementation").
  When a Phase 5 requirement gets its test, remove it from the Deferred table of `specs/tasks.md`.
  `specs/` was read-only until 2026-09-26, when the user made it writable and chose to keep it so;
  edit it only for an approved change (Art. 9).
- The deferred minors from the phase reviews are closed or ruled (see the Phase 4 ledger).
  Nothing is deferred. `REQ-047` is `@silverpoint/tailwind` (delta-013, DD-020): a preset of names,
  with no dependencies and no peers, in the `fixed` group. **Its first version is published by hand**
  (`npm publish --provenance=false` from `packages/tailwind`, after `npm login`), only so that
  npm knows the name. The user then adds its trusted publisher, and CI publishes every later version.

Working rules:

- **Test-first** for every change. Cite the REQ it verifies, and mutation-check any test
  written after the code.
- `specs/` and the root `package.json` are **read-only** unless the user says otherwise. Put
  new dev tooling in a private `tools/*` workspace package.
- Before any claim of "done", run the CI steps from `.github/workflows/ci.yml`, in order. The
  `browser` job (gates, e2e, pixel gate) runs in the pinned Playwright image. Don't run the
  docker pixel gate and the local e2e at the same time.
