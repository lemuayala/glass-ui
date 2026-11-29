# Changelog

All notable changes to Glass UI — the site, `@lemuayala/glass-ui-core` and `@lemuayala/glass-ui-mcp` — are
documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [Semantic Versioning](https://semver.org/). Every version bump needs an entry: CI checks it, and the
release workflow publishes the section as the GitHub Release notes.

## [Unreleased]

## [0.7.1] - 2026-11-30

### Changed

- MCP: moved to the split MCP SDK v2 (`@modelcontextprotocol/server`). The 1.x SDK shipped HTTP servers (express,
  hono, cors and friends) that a stdio server never uses; installing `@lemuayala/glass-ui-mcp` now pulls 3 packages
  instead of 95. Same tools, resources and prompt, nothing to change in your MCP client config.
- Site: lucide-react 1.x, TypeScript 6.0.3, sonner 2 and minor dependency updates.

## [0.7.0] - 2026-11-26

### Security

- Site: Next.js 16.2.4 → 16.4.6. The older version is affected by several unauthenticated remote code execution
  advisories (image optimization, `next/og`, `use cache`). This affected the website only, not the npm packages.
- MCP: `componentPath` is now validated (a relative folder with path-safe characters, no `..`). Before, a crafted
  value could inject code into the usage snippet's `import` and GLASS.md, or point `filePath` outside the project.
- MCP: moved to zod 4 and the latest MCP SDK (zod <4.6.6 could exhaust memory on oversized inputs).
- Site: baseline security headers on every route (`nosniff`, referrer policy, no framing, `Permissions-Policy`).
- Tooling: vitest 5, sharp, postcss and patched transitive packages; `pnpm audit` goes from 54 advisories to 3,
  all dev-only inside `eslint-config-next`. CI's token is declared read-only.

### Added

- Landing: Apple-style scroll scenes. A pinned "glass zoom" (a full-screen window pulls back and its card turns
  into frosted glass with a live blur readout and token chips), a statement whose words light up as you scroll,
  and a hero that recedes. Built on a new `ScrollScene` primitive (scroll progress as `--p`, CSS does the motion).
- Landing: a word band whose two rows slide opposite ways with the scroll, one key word per statement sentence that light up in
  the accent gradient, masked word entrances in headings and the hero, and a parallax on the showcase phone.
- Landing: the AI agents (MCP) section now leads, before GLASS.md, with a demo of the round trip: what you ask,
  the `generate_component` call the agent makes and the glass card you get.
- Playground: on mid-width screens (1024–1279 px) the preview sits next to one side panel with a Properties /
  Code switch, instead of three squeezed columns.

### Changed

- Landing animations rebuilt on the Iron Fit pattern: a shared `<Reveal>` (one IntersectionObserver + CSS
  transitions) on every section, words rising in headings, and CSS keyframes for the hero. The anime.js scene
  engine (`lib/landing-motion.ts`) is gone from the landing; the playground keeps anime.js.
- Landing counters come from `@lemuayala/glass-ui-core` (primitives, presets, code variants, registry items).

### Fixed

- Landing sections could stay blank after a fast scroll or an anchor jump (up to 15 s), and counters could stay at 0.
- Poor scrolling on phones: hero particles no longer run on mobile or off-screen, scroll work is batched into one
  listener per frame, entrances skip `filter` on phones, large decorative blurs are desktop-only, and the zoom card
  only applies its backdrop blur once the window stops scaling.
- The glass zoom looked cramped on small or short screens (truncated card text).
- The zoom card's text showed before the glass frosted, over the sharp "GLASS" word; it now arrives with the blur.
  Scroll scenes are shorter, so they move faster.
- Spanish copy said "vidrio" for glass in three landing lines; it now uses "glass", like the rest of the app.
- CLI: `--glass-md` overwrote an existing `GLASS-<primitive>.md` without `--force`; it now keeps it.

## [0.6.1] - 2026-11-25

### Fixed

- `GlassInput` failed strict type-checking (TS2320): its `size` variant clashed with the native `<input size>`
  attribute. Affected the CLI, the MCP server and the shadcn registry, which share the template.
- The `GlassSwitch` usage example referenced an undeclared `setOn`; it is now a complete component.
- Console errors on the landing (GitHub 403 rate limit, npm downloads 404): stars and npm stats now come from a
  server-cached `/api/stats` instead of the browser calling GitHub and npm.

### Changed

- New minimalist logo (a color orb behind a frosted pane) for the app icon, favicon and social preview image.

### Added

- Test that fully type-checks every generated web component and usage snippet against React, cva, clsx and
  tailwind-merge.

## [0.6.0] - 2026-11-25

### Added

- shadcn-compatible registry at `/r/registry.json` and `/r/<item>.json`, generated from
  `@lemuayala/glass-ui-core`: every primitive × preset × platform, plus `glass-ui` for all web primitives.
  `npx shadcn@latest add https://glass-ui-play.vercel.app/r/glass-card.json`
- Core API: `buildRegistry`, `getRegistryItem`, `shadcnAddCommand`, `getComponentDependencies`.
- MCP: `generate_component` returns `registry.shadcnCommand` when the result matches a registry item.
- Landing: "Using shadcn/ui?" card in the AI agents section.
- Release: post-publish smoke test that installs both packages from npm (`pnpm smoke:published`).

## [0.5.2] - 2026-11-25

### Added

- MCP server sends agent instructions on connect and exposes the `glass_component` prompt.
- Landing: "For AI agents" section (Claude Code, Cursor / Windsurf / Antigravity, CLI), npm pill in the
  header, install command and npm links in the hero and final CTA.

### Fixed

- Animated landing titles stayed in English after switching to Spanish.
- MCP Registry description over the 100-character limit; registry publish now retries independently of npm.

## [0.5.1] - 2026-11-25

### Changed

- Packages published under the `@lemuayala` npm scope: `@lemuayala/glass-ui-core`, `@lemuayala/glass-ui-mcp`.

## [0.5.0] - 2026-11-25

### Added

- `@lemuayala/glass-ui-core` workspace package with the zero-config CLI installer
  (`npx @lemuayala/glass-ui-core add card`).
- `@lemuayala/glass-ui-mcp` Model Context Protocol server.
- Real native blur with `expo-blur` `<BlurView>` alongside pure NativeWind classes.
- Release workflow: npm Trusted Publishing (OIDC) and MCP Registry entry when code lands on `main`.

## [0.4.1] - 2026-11-25

### Added

- Automated quality suite: TSX compilation checks, coverage, RTL integration and Playwright E2E in CI.

### Fixed

- JSX escaping in generated code, URL state validation and strict TypeScript in the Next build.

## [0.4.0] - 2026-05-24

### Added

- GLASS.md integration prompts (full and quick) and target project profile.
- Landing at `/`, playground at `/play`, shareable URLs.
- `GlassSwitch` and `GlassNavigationBar` (7 primitives), EN / ES.

[Unreleased]: https://github.com/lemuayala/glass-ui/compare/v0.7.1...HEAD
[0.7.1]: https://github.com/lemuayala/glass-ui/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/lemuayala/glass-ui/releases/tag/v0.7.0
[0.6.1]: https://github.com/lemuayala/glass-ui/releases/tag/v0.6.1
[0.6.0]: https://github.com/lemuayala/glass-ui/releases/tag/v0.6.0
[0.5.2]: https://github.com/lemuayala/glass-ui/releases/tag/v0.5.2
[0.5.1]: https://github.com/lemuayala/glass-ui/releases/tag/v0.5.1
[0.5.0]: https://github.com/lemuayala/glass-ui/releases/tag/v0.5.0
[0.4.1]: https://github.com/lemuayala/glass-ui/releases/tag/v0.4.1
[0.4.0]: https://github.com/lemuayala/glass-ui/releases/tag/v0.4.0
