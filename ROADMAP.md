# Roadmap

A lightweight, fortnightly signpost for the `oss-adonisjs-*` suite starting w/c 4 January 2027,
including deferred work. Not a schedule or commitment — just a working order of priorities that can
shift as needed.

All 14 AdonisJS 7 packages are currently published on `0.x` (`pnpm@11.29.1`, SQLite + PostgreSQL 16
coverage where applicable, TypeDoc API references, and automated fleet / release-readiness
checks). Packages not named in a milestone below move with the suite.

## Documentation sites

Move the 14 package sites to Astro Starlight with local search, page feedback and downloadable
HTML. Keep the existing GitHub Pages addresses and generated TypeDoc references. This replaces
the VitePress 2 upgrade in [#27](https://github.com/Kevinjohn/oss-adonisjs-repos/issues/27).
Starter Examples publishes its cookbook as repository Markdown.

## w/c 4 January 2027 · Cross-package hardening and starter tidy-up

- Deliver the practical test-hardening work in
  [#6](https://github.com/Kevinjohn/oss-adonisjs-repos/issues/6): cross-package integration and
  contract tests across `masquerade`, `confirm-action-with-password`, `access-control`,
  `account-admission`, `account-kit`, `duplicate-request-guard`, `origin-guard`, and `audit-log`,
  deterministic SQLite/PostgreSQL concurrency harnesses, fixed-seed state-transition invariant
  tests, and a test-assertion quality audit ahead of `v1.0.0`.
- Split large `apps/*/start/routes.ts` files into `start/routes/<area>.ts` in
  [`oss-adonisjs-starter-examples`](https://github.com/Kevinjohn/oss-adonisjs-starter-examples)
  (`RTE-10`, [#119](https://github.com/Kevinjohn/oss-adonisjs-starter-examples/issues/119)).

## w/c 18 January 2027 · Standalone Account Kit CLI

- Scope, build, and ship `@kevinjohn/adonisjs-account-kit-cli`
  ([#7](https://github.com/Kevinjohn/oss-adonisjs-repos/issues/7),
  [`oss-adonisjs-account-kit-cli`](https://github.com/Kevinjohn/oss-adonisjs-account-kit-cli)):
  cross-package `init` (frontend and package selection, provider and middleware ordering) and
  cross-package `doctor`.
- Verify SQLite/PostgreSQL consumer journeys, publish docs, and add the CLI to the suite index.

## w/c 1 February 2027 · Toolchain baseline and `v1.0.0`

- Trial the ready baseline upgrades in
  [#27](https://github.com/Kevinjohn/oss-adonisjs-repos/issues/27) (`pnpm 12`, TypeScript 6 in
  package `devDependencies` keeping `^5.9.3 || ^6.0.3`, Node 26 CI leg keeping
  `engines.node >= 24.11.1`) and retire `#11` workarounds if upstream `typedoc` / `test-exclude`
  support has landed ([#11](https://github.com/Kevinjohn/oss-adonisjs-repos/issues/11)).
- Verify first-party peer ranges (`PKG-7`,
  [#29](https://github.com/Kevinjohn/oss-adonisjs-repos/issues/29)) across `Access Control`,
  `Account Admission`, `Confirm Action with Password`, and `Masquerade`, run full release-readiness
  evidence, and cut `v1.0.0`.

## w/c 15 February 2027 · Unified ecosystem docs portal

- Deliver [#8](https://github.com/Kevinjohn/oss-adonisjs-repos/issues/8): bring all 14 package
  guides, cookbooks, generated API references, and Starter Examples into one version-synchronised
  portal with shared search.
- Ship the interactive stack configurator (`api`, `hypermedia`, `inertia-vue`, `inertia-react`) and
  cross-package trust-boundary diagrams.

## w/c 1 March 2027 · Deferred package work and upstream check-in

- _Deferred:_ Re-evaluate `OperatorDatabase` scope and Knex/Tarn pool coupling in
  [`oss-adonisjs-sqlite-backup`](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup)
  ([#156](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup/issues/156)).
- _Deferred:_ Review hash chaining and verification in
  [`oss-adonisjs-audit-log`](https://github.com/Kevinjohn/oss-adonisjs-audit-log) (Decision 6 in
  `DECISIONS.md`).
- _Deferred:_ Evaluate reporting Account Kit operations to the `adonisjs-server-stats` debug
  toolbar ([#1118](https://github.com/Kevinjohn/oss-adonisjs-account-kit/issues/1118)).
- _Upstream-gated:_ Check readiness for TypeScript 7 (`tsgo`) and retire any remaining
  `minimatch 11` workarounds
  ([#27](https://github.com/Kevinjohn/oss-adonisjs-repos/issues/27),
  [#11](https://github.com/Kevinjohn/oss-adonisjs-repos/issues/11)).

## Parked

- **MFA and passkeys** ([#7](https://github.com/Kevinjohn/oss-adonisjs-repos/issues/7)) — Left to
  AdonisJS Plus rather than duplicating it in this suite.
