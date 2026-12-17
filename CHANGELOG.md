# Changelog

## 2026-12-17 (Package and starter patches)

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.17.5`
- [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.10.5`
- [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.10.5`
- [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.13.2`
- [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.13.5`
- [Audit Log](https://github.com/Kevinjohn/oss-adonisjs-audit-log) `v0.2.3`
- [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard) `v0.11.2`
- [Lucid Checked Columns](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns) `v0.7.5`
- [Lucid Soft Delete](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete) `v0.9.5`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.8.3`
- [SQLite Backup](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup) `v0.11.3`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.26.1`

## 2026-12-13 (Audit Log v0.2.2 & Starter Examples v0.26.0)

Tags baseline releases across both repositories: `@kevinjohn/adonisjs-audit-log` `v0.2.2` (updating the bundled `README.md` with dynamic `services/main` imports inside `config/*.ts` hooks and cookbook links) and `oss-adonisjs-starter-examples` `v0.26.0` (wiring Audit Log `v0.2.2` across all four runnable example apps with a sourced cookbook and PostgreSQL 16 + SQLite CI verification).

- [Audit Log](https://github.com/Kevinjohn/oss-adonisjs-audit-log) `v0.2.2`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.26.0`

## 2026-12-12 (Audit Log v0.2.1)

Publishes `@kevinjohn/adonisjs-audit-log` (`v0.1.0` -> `v0.2.0` -> `v0.2.1`) for explicit, transactional security and domain audit logging on AdonisJS 7 + Lucid (SQLite and PostgreSQL 16), including keyset `list({ order: 'asc' | 'desc' })`, bounded-memory `iterate()`, `audit-log:export` NDJSON CLI, `audit-log:prune`, zero-coupling structural suite adapters, and end-to-end integration in `oss-adonisjs-starter-examples` (`apps/api`).

- [Audit Log](https://github.com/Kevinjohn/oss-adonisjs-audit-log) `v0.2.1`

## 2026-12-09 (Starter Examples v0.24.0)

Starter Examples adds a Day-N adoption guide (`docs/cookbook/adopt-in-existing-app.md`) and a clean, production-safe `starters/inertia-react` template for `pnpm create adonisjs@latest my-app -K=github:Kevinjohn/oss-adonisjs-starter-examples/starters/inertia-react#v0.24.0`, verified end-to-end in CI.

- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.24.0`

## 2026-12-09

Account Kit adds the opt-in `@kevinjohn/adonisjs-account-kit/middleware/stale_browser_session` router middleware and teaches `account-kit:setup` to recognise `accountKitSessionGuard`, top-level `const` bindings and imported providers (such as Masquerade's). Companion packages bump their Account Kit peer pin to `0.17.3`, and Starter Examples updates to the new releases and switches its browser apps to the package middleware.

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.17.3`
  - [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.10.3`
  - [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.10.3`
  - [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.12.2`
  - [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.13.3`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.23.2`

## 2026-12-07

Align suite tooling and build scripts, add optional TypeScript peers where missing, and cover Origin Guard's exported config and middleware types with assertions. Lucid 22's independent host requirement remains Luxon `^3.4.4`; suite packages preserve their broader `^3.0.0` peer floor. Starter Examples updates repository tooling only; its sample applications do not pin these suite releases.

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.17.2`
  - [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.10.2`
  - [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.10.2`
  - [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.12.1`
  - [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.13.2`
- [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard) `v0.10.1`
- [Lucid Checked Columns](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns) `v0.7.2`
- [Lucid Soft Delete](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete) `v0.9.2`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.8.1`
- [SQLite Backup](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup) `v0.11.1`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.23.1` (repository tooling only)

## 2026-12-06

Account Kit moves one-time proof tokens out of URL paths (POST body + `#token=` fragments), adds confirm-only verification and passwordless signup, and updates all companion packages and Starter Examples to match.

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.17.0`
  - [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.10.0`
  - [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.10.0`
  - [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.12.0`
  - [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.13.0`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.23.0`

## 2026-12-05

Hardening and contract-tightening releases across the standalone packages (stricter validation, safer soft-delete and transaction boundaries, CORS-friendly origin guard ordering, and bundle-bound backup manifests).

- [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard) `v0.10.0`
- [Lucid Checked Columns](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns) `v0.7.1`
- [Lucid Soft Delete](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete) `v0.9.0`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.8.0`
- [SQLite Backup](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup) `v0.11.0`

## 2026-12-05 (baseline)

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.16.0`
- [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.9.1`
- [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.9.0`
- [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.11.1`
- [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.12.2`
- [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard) `v0.9.0`
- [Lucid Checked Columns](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns) `v0.7.0`
- [Lucid Soft Delete](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete) `v0.8.0`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.7.0`
- [SQLite Backup](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup) `v0.10.0`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.22.0`
- [Code Conventions](https://github.com/Kevinjohn/oss-adonisjs-code-conventions) `v0.1.0`
