# CHANGELOG

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) rules.

## [unreleased]

## [[0.2.4](https://github.com/open-resource-discovery/overlay-editor/releases/tag/rel/0.2.4)] - 2026-12-03

### Added

- Added CI tests on Node.js 22.23.5, 24, and 26, plus an isolated packed-library installation and import check on the minimum supported Node.js version.

### Changed

- Declared Node.js 22.23.5 and npm 10.9.9 as the library's minimum supported versions and aligned Node.js type definitions with Node 22. Library builds and releases use the minimum Node version; website development and builds use Node 26.
- Pinned `@open-resource-discovery/ui-components` to 0.3.2 and updated `lucide-react` to 1.87.0, `react-resizable-panels` to 4.27.0, and `zustand` to 5.1.0.
- Updated development tooling: Vite 8.4.1, `@vitejs/plugin-react` 6.3.1, ESLint 10.16.0, `typescript-eslint` 8.74.0, jsdom 31.0.1, and Prettier 3.10.2.
- Moved website asset preparation into the explicit start and build commands so standalone assets are generated when lifecycle scripts are disabled.
- Added Renovate safeguards to preserve the declared runtime requirements, pinned maintainer npm, workflow Node versions, and Node 22 type definitions while continuing to update action digests.

### Security

- Hardened root and website dependency installation with npm 11.20.0, reproducible lockfiles, exact version saving, disabled lifecycle scripts, strict peer resolution, and a two-day minimum release age.
- Restricted CI credentials and permissions, limited release and deployment jobs to main, added review owners for workflow and dependency configuration, and updated the reviewed shared preview and release action pins. PR previews now run only for branches in the same repository.
- Resolved npm audit findings in root and website dependencies, including `cross-spawn`, Terser, `ws`, and webpack middleware. Added targeted `tinypool` 2.1.2 and `websocket-driver` 0.8.2 overrides for Docusaurus and SockJS; both dependency trees passed npm audit with zero vulnerabilities.

## [[0.2.3](https://github.com/open-resource-discovery/overlay-editor/releases/tag/rel/0.2.3)] - 2026-09-23

### Changed

- Bumped to `@open-resource-discovery/ui-components@^0.2.0`. The library now ships its own `.ord-ui`-scoped element reset and Tailwind preflight at specificity `(0,1,0)`, which beats Infima's unlayered `(0,0,1)` selectors outright. As a result, the consumer-side workarounds that were previously needed are removed:
  - The hand-rolled `.overlay-root`-scoped preflight in `src/lib/styles.css` is deleted — the overlay is rendered inside `.ord-ui`, so the library's reset covers it.
  - The Infima-bleed neutralization block in `website/src/css/custom.css` (the `:where(.ord-ui) p/h1…h6/ul/ol/…` margin and font-size resets) is deleted.
- Fixed the appearance of the left-pane overlay selector: corrected border, padding, and card title font-size by switching to Tailwind important-modifier utilities (`border-b!`, `border-border!`, `p-2!`, `text-sm!`) so the correct values take precedence over any inherited host styles.
- Tightened the standalone bundle's CSS scoping in `vite.standalone.config.ts`: `.ord-ui` is no longer treated as an already-scoped selector, so ui-components' own `.ord-ui`-scoped reset and token rules are further prefixed with `.overlay-card-view` in the standalone bundle. This prevents the globally-loaded bundle from re-applying the element reset to the Docusaurus chrome, which was zeroing `Input`/`Card` borders in the playground header.
- Fixed Vitest crashes when running tests against a symlinked (`file:`) ui-components dependency: added `resolve.dedupe` for React and inlined `@open-resource-discovery/ui-components` and `@base-ui/*` in `vitest.config.ts` to force a single React instance and avoid "Cannot read properties of null (reading 'useState')" hook errors.

## [[0.2.2](https://github.com/open-resource-discovery/overlay-editor/releases/tag/rel/0.2.2)] - 2026-09-08

### Added

- Added Neo Nephos footer (swizzled Docusaurus `Footer` component) with EU/NextGenerationEU funding notice, Linux Foundation Europe copyright, and theme-aware Neonephos logo, matching the `a2a-editor` site.
- Added `@easyops-cn/docusaurus-search-local` for full-text doc search in the navbar.
- Styled the navbar GitHub button and search bar to match the `a2a-editor` site (GitHub SVG icon pill, custom search box with icon and keyboard hint).
- Added a self-contained standalone bundle for embedding the overlay card view in host pages, with styles scoped so they resist host-framework (e.g. Docusaurus/Infima) CSS bleed without leaking out.
- Added a Tailwind build for the library so utility classes used by the overlay's own card-view components (e.g. `pb-2`) are generated and applied, not just those inherited from `ui-components`.
- ORD Overlay logo

### Changed

- Replaced the broad `webpack-dev-server` version override with a targeted `uuid` override, remediating the transitive advisory without forcing a major bump of the dev server.
- The documentation playground now renders the card view via the standalone bundle (loaded as a static asset) instead of importing the library through the site bundler, so ORD styles win over the host framework without affecting other pages.
- The website now depends on the published `@open-resource-discovery/ui-components` rather than a local build, and example-list card padding was tightened.

### Fixed

- Fixed a crash when a patch declares an unrecognized `action` (or a non-string action) in the overlay document; the affected patch now shows a warning callout and still renders its payload instead of blanking the whole overlay view.
- Isolated render failures to a single patch via a per-patch error boundary, so one malformed patch degrades to a fallback message while the rest of the overlay renders normally.
- Updated ORD Overlay spec link on the home page hero to point directly to the overlay interface spec (`/spec-v1/interfaces/OrdOverlay`).
- Fixed the navbar "Home" item staying highlighted on the Documentation and Playground pages; it is now active only on the home page.
- Silenced the spurious "ResizeObserver loop completed with undelivered notifications" dev-server error overlay that appeared when navigating to or from the Playground — a benign browser notice, not a real error, so all other runtime errors still surface.
- Fixed host-page (Docusaurus/Infima) styles bleeding into the playground: oversized paragraph and heading margins and heading font-sizes are neutralized within the ORD-scoped card view, and card/code-block borders no longer render black — while the home and documentation pages stay Infima-styled.
- Fixed the underlined hover effect on the landing page

## [[0.2.1](https://github.com/open-resource-discovery/overlay-editor/releases/tag/rel/0.2.1)] - 2026-08-26

### Fixed

- Added a `default` export condition alongside `import` in the package `exports`, so bundlers and server-side renderers that resolve under `require`/`module`/`node` conditions (e.g. Docusaurus/webpack) can load the package.
- Restored `@monaco-editor/react` as a dev dependency so the library's unit tests (which render `OverlayCardView` → `ui-components`) can resolve it.
- Scoped the Vitest `exclude` to `**/node_modules/**` so test collection no longer descends into `website/node_modules`.
- Reset the playground's card renderer error boundary when the overlay content changes, so a render error no longer persists after selecting or fixing another overlay.

### Changed

- Migrated the documentation and demo site from Next.js to [Docusaurus](https://docusaurus.io/). The site now lives in `website/` and consumes the library via a `file:..` dependency, matching the structure of the sibling `a2a-editor` and `metadata-renderer` projects. The 3-pane playground (example selector + Monaco JSON editor + live `OverlayCardView`), home page, and new documentation pages (overview, getting started, API reference) were ported over; the library API is unchanged.
- Improved the overlay card layout across embedded and narrow containers by aligning the sidebar search row with the toolbar, sizing the desktop sidebar to its host, and keeping the narrow-screen toolbar and footer visible.
- Replaced the custom shiki highlighter in `PatchData` with `CodeBlock`'s built-in highlight.js default. The `highlighter.ts` singleton, the `useHighlighter` hook, and the `highlighter`/`lightTheme`/`darkTheme` props passed to `<CodeBlock>` have been removed. `shiki` is no longer a runtime dependency (16 packages removed).

## [[0.2.0](https://github.com/open-resource-discovery/overlay-editor/releases/tag/rel/0.2.0)] - 2026-08-17

### Added

- Initial open-source release.
- `OverlayCardView` — read-only React component that renders an ORD Overlay 0.1 document (overview, target, patch list with merge/replace/remove payloads, deep links).
- `useOverlayStore` — Zustand store the host pushes raw JSON into.
- `useTheme` — module-level dark/light hook with `localStorage` persistence.
- Public types: `OverlayCardViewProps`, `OverlayState`, `Theme`, `ResolvedTheme`, `OrdOverlay`, `OverlayAction`, `OverlayPatch`, `OverlayPerspective`, `OverlaySelector`, `OverlayTarget`, `OverlayVisibility`.
- Bundled example overlays (OpenAPI, A2A, MCP) for the live demo playground.
- GitHub Pages demo at <https://open-resource-discovery.github.io/overlay-editor/>.
- PR preview
