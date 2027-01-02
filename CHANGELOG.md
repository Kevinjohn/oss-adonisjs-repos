# Changelog

## 2027-01-02 — Patch releases for the minimatch and glob advisories

Every package and the Starter Examples have a patch release. The packages now build and test with `minimatch` 11.0.33 and `glob` 15.0.21, which clears the advisories published on 30 and 31 December 2026. Applications never installed either one through these packages, and the published code is unchanged.

Upgrade Account Kit to `v0.19.1` together with Access Control, Account Admission and Confirm Action with Password. Masquerade requires the same Account Kit version when its optional integration is installed.

**Releases**

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.19.1`
- [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.12.1`
- [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.13.1`
- [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.14.1`
- [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.15.4`
- [Audit Log](https://github.com/Kevinjohn/oss-adonisjs-audit-log) `v0.2.8`
- [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard) `v0.12.1`
- [Lucid Checked Columns](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns) `v0.8.2`
- [Lucid Scoped Models](https://github.com/Kevinjohn/oss-adonisjs-lucid-scoped-models) `v0.1.5`
- [Lucid Soft Delete](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete) `v0.9.10`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.10.1`
- [Simple Spreadsheet](https://github.com/Kevinjohn/oss-adonisjs-simple-spreadsheet) `v0.2.5`
- [SQLite Backup](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup) `v0.11.8`
- [Upload Guard](https://github.com/Kevinjohn/oss-adonisjs-upload-guard) `v0.1.5`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.28.1`

## 2027-01-02 — Starter Examples v0.28.0

[Starter Examples v0.28.0](https://github.com/Kevinjohn/oss-adonisjs-starter-examples/releases/tag/v0.28.0)
lets the framework name every controller route in the example apps. If you copied one, its
[changelog](https://github.com/Kevinjohn/oss-adonisjs-starter-examples/blob/v0.28.0/CHANGELOG.md#v0280)
lists the renamed routes and the two settings that must change with them. Package versions are
unchanged.

## 2027-01-01 — One error format, batch lookups and manual invitation links

Upgrade Account Kit to `v0.19.0` together with Access Control, Account Admission and Confirm Action with Password. Masquerade requires the same Account Kit version when its optional integration is installed.

- **Breaking:** Account Admission, Confirm Action with Password, Origin Guard and Request Deduplication answer refusals with `{ errors: [{ code, message }] }` and `Cache-Control: no-store`. They no longer use the application's status pages. Update clients that read Origin Guard's old `error` field.
- **Account Kit** reads several accounts at once with `users.findByIds`, and returns an invitation link instead of emailing it with `{ deliver: 'manual' }`.
- **Access Control** reads the memberships of several users at once with `memberships.listForUsers`.
- **Account Admission** decides several users at once with `evaluateUsers`, and runs application work in the gate's transaction with `withAdmitted`.
- **Starter Examples** split their routes by area.

**Releases**

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.19.0`
- [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.12.0`
- [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.13.0`
- [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.14.0`
- [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.15.3`
- [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard) `v0.12.0`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.10.0`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.27.0`

## 2027-01-01 — Simple Spreadsheet v0.2.4

[Simple Spreadsheet v0.2.4](https://github.com/Kevinjohn/oss-adonisjs-simple-spreadsheet/releases/tag/v0.2.4)
adds two optional CSV importer settings: `rejectExtraCells` refuses rows wider than the header, and
`skipQuotedBlankRows` skips blank rows whose cells are quoted.

## 2027-01-01 — Lucid Scoped Models v0.1.4

[Lucid Scoped Models v0.1.4](https://github.com/Kevinjohn/oss-adonisjs-lucid-scoped-models/releases/tag/v0.1.4)
binds the persisted scope once on instance updates and deletes while retaining filters for inner scope columns.

## 2026-12-31 — Account Kit and companion package patches

Upgrade Account Kit to `v0.18.3` together with Access Control, Account Admission and Confirm Action with Password. Masquerade requires the same Account Kit version when its optional integration is installed.

- **Lucid Scoped Models** preserves query grouping when more conditions follow SQL inspection.
- **Masquerade** keeps bar exports inside the application and refuses to replace linked files.
- **Simple Spreadsheet** preserves header selection after rejected rows and respects the configured header row and worksheet in templates.
- **Upload Guard** keeps live previews available when cleanup overlaps staging or confirmation.
- The package guides and user stories reflect the current setup, verification and integration paths.

**Releases**

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.18.3`
- [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.11.3`
- [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.12.2`
- [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.13.7`
- [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.15.2`
- [Audit Log](https://github.com/Kevinjohn/oss-adonisjs-audit-log) `v0.2.7`
- [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard) `v0.11.6`
- [Lucid Checked Columns](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns) `v0.8.1`
- [Lucid Scoped Models](https://github.com/Kevinjohn/oss-adonisjs-lucid-scoped-models) `v0.1.3`
- [Lucid Soft Delete](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete) `v0.9.9`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.9.1`
- [Simple Spreadsheet](https://github.com/Kevinjohn/oss-adonisjs-simple-spreadsheet) `v0.2.3`
- [SQLite Backup](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup) `v0.11.7`
- [Upload Guard](https://github.com/Kevinjohn/oss-adonisjs-upload-guard) `v0.1.4`

## 2026-12-29 — Account Kit and companion package patches

Upgrade Account Kit to `v0.18.2` alongside Access Control, Account Admission and Confirm Action with Password. Masquerade also requires this exact version when its Account Kit integration is installed.

- **Packages** remove unused example code and development dependencies. Simple Spreadsheet tests now exercise the existing VineJS dependency floor.
- **Starter Examples** demonstrates automatic and custom Masquerade bars in Hypermedia. The API example tests both authentication strategies separately.

**Releases**

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.18.2`
- [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.11.2`
- [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.12.1`
- [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.13.6`
- [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.15.1`
- [Lucid Soft Delete](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete) `v0.9.8`
- [Simple Spreadsheet](https://github.com/Kevinjohn/oss-adonisjs-simple-spreadsheet) `v0.2.2`
- [SQLite Backup](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup) `v0.11.6`
- [Upload Guard](https://github.com/Kevinjohn/oss-adonisjs-upload-guard) `v0.1.3`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.26.7`

## 2026-12-28 — Checked booleans, pruning from code and proxy trust settings

No changes to peer requirements. Masquerade still requires Account Kit `v0.18.1` when used with it. An application with its own `MasqueradeRuntime` subclass must add a `prune` method.

- **Lucid Checked Columns:** `booleanColumn` keeps a nullable boolean the same on SQLite and PostgreSQL, and refuses any other value.
- **Masquerade:** `runtime.prune()` runs the `masquerade:prune` housekeeping pass from application code.
- **Origin Guard:** `parseProxyTrust` and `createTrustProxy` turn an operator's setting into AdonisJS's `trustProxy` option.
- **Starter Examples:** Use the new releases.

**Releases**

- [Lucid Checked Columns](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns) `v0.8.0`
- [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.15.0`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.9.0`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.26.6`

## 2026-12-28 — Every package released with its new documentation site

No upgrade steps. The published package code is unchanged.

- **Eight packages:** Patch releases that include the move of the guides and API reference to Astro Starlight.
- **Starter Examples:** Use the new patch releases.

**Releases**

- [Audit Log](https://github.com/Kevinjohn/oss-adonisjs-audit-log) `v0.2.6`
- [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard) `v0.11.5`
- [Lucid Checked Columns](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns) `v0.7.7`
- [Lucid Scoped Models](https://github.com/Kevinjohn/oss-adonisjs-lucid-scoped-models) `v0.1.2`
- [Lucid Soft Delete](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete) `v0.9.7`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.8.6`
- [SQLite Backup](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup) `v0.11.5`
- [Upload Guard](https://github.com/Kevinjohn/oss-adonisjs-upload-guard) `v0.1.2`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.26.5`

## 2026-12-27 — Approval callbacks, a masquerade bar and safer invitations

No changes to third-party peer floors. Account Admission, Access Control and Confirm Action with Password require Account Kit `v0.18.1` exactly, and Masquerade requires it when used with Account Kit. Upgrade them together.

- **Account Kit:** Accepting an invitation no longer deadlocks on PostgreSQL or MySQL with its inviter's other actions, apart from someone who first invites the address while the acceptance runs. A social sign-in is refused when its identity is linked or unlinked while it is running.
- **Account Admission:** `approve` accepts `onApprovedTransaction`, which writes application rows, such as a company membership, in the approval's transaction.
- **Masquerade:** A masquerade bar appears by default on signed-in HTML pages while someone is masquerading. Applications that already render their own banner should set `bar: false`.
- **Access Control and Confirm Action with Password:** Move to the new Account Kit without other changes to the package code.

**Releases**

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.18.1`
  - [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.11.1`
  - [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.12.0`
  - [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.13.5`
  - [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.14.0`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.26.4`

## 2026-12-27 — Excel workbooks in Simple Spreadsheet

- **Simple Spreadsheet:** Reads, writes and imports `.xlsx` workbooks as well as CSV. Existing importers now accept `.xlsx` files too; set `formats: ['csv']` to keep refusing them.

**Releases**

- [Simple Spreadsheet](https://github.com/Kevinjohn/oss-adonisjs-simple-spreadsheet) `v0.2.1`

## 2026-12-26 — First releases of three packages

Lucid Scoped Models, Simple Spreadsheet and Upload Guard can now be installed from GitHub releases. The index listed them at `v0.1.0`, which was never published, so their first release is `v0.1.1`. None of them depends on another package in the suite.

- **Lucid Scoped Models:** Lucid models, raw queries and database triggers that refuse to run without an explicit tenant or workspace scope.
- **Simple Spreadsheet:** Streaming CSV reading, writing and importing with formula-injection protection. The importer rejects rows whose values have shifted out of their columns, and files that contain NUL bytes.
- **Upload Guard:** Bounded, content-checked multipart uploads with optional single-use staging on SQLite or PostgreSQL.

**Releases**

- [Lucid Scoped Models](https://github.com/Kevinjohn/oss-adonisjs-lucid-scoped-models) `v0.1.1`
- [Simple Spreadsheet](https://github.com/Kevinjohn/oss-adonisjs-simple-spreadsheet) `v0.1.1`
- [Upload Guard](https://github.com/Kevinjohn/oss-adonisjs-upload-guard) `v0.1.1`

## 2026-12-26 — Scoped invitations, admissions and membership lookup

No changes to third-party peer floors. Account Admission, Access Control and Confirm Action with Password require Account Kit `v0.18.0` exactly, and Masquerade requires it when used with Account Kit. Upgrade them together.

- **Account Kit:** `invitations.inspect` returns the invitation's `scope`, and `invitations.resend` and `invitations.revoke` accept an optional `scope` the invitation must belong to. The wider inspect result can affect test doubles and strict generated clients.
- **Account Admission:** Decisions and listing accept an optional `scope` that reaches the approval policy, and `authorize.filterList` filters each listed batch.
- **Access Control:** `memberships.listScopesForUser` returns the scopes a user belongs to, with optional status, role and permission filters.
- **Tests:** Audit Log, Request Deduplication and Origin Guard ship unchanged code with wider test coverage. Confirm Action with Password, Masquerade and the starters also gain tests.

**Releases**

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.18.0`
  - [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.11.0`
  - [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.11.0`
  - [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.13.4`
  - [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.13.7`
- [Audit Log](https://github.com/Kevinjohn/oss-adonisjs-audit-log) `v0.2.5`
- [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard) `v0.11.4`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.8.5`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.26.3`

## 2026-12-25 — Lucid Scoped Models initial release

- **Lucid Scoped Models:** Added `@kevinjohn/adonisjs-lucid-scoped-models` for fail-closed tenant and workspace scope isolation on AdonisJS 7 Lucid models, hardened raw Lucid query builders, and idempotent SQLite / PostgreSQL schema constraints.

**Releases**

- [Lucid Scoped Models](https://github.com/Kevinjohn/oss-adonisjs-lucid-scoped-models) `v0.1.0`

## 2026-12-25 — Simple Spreadsheet and Upload Guard initial releases

- **Simple Spreadsheet:** Added `@kevinjohn/adonisjs-simple-spreadsheet` for streaming, bounded, formula-safe CSV reading, pull-driven HTTP download writing, and declarative dry-run importing on AdonisJS 7.
- **Upload Guard:** Added `@kevinjohn/adonisjs-upload-guard` for post-auth bounded multipart intake, magic-byte and full-stream UTF-8 verification, Slowloris protection, private temp-file cleanup, and optional transaction-safe single-use staging on AdonisJS 7 (SQLite and PostgreSQL 16).

**Releases**

- [Simple Spreadsheet](https://github.com/Kevinjohn/oss-adonisjs-simple-spreadsheet) `v0.1.0`
- [Upload Guard](https://github.com/Kevinjohn/oss-adonisjs-upload-guard) `v0.1.0`

## 2026-12-24 — Node.js 24.11.1 floor

No new features and no public API changes. Third-party peer floors are unchanged.

- **Node.js floor:** All 11 packages and the starters now require Node.js 24.11.1 or later.
- **Starters:** The example apps and the Inertia React starter use the new package versions, and the React and Vue apps move to Inertia 3.11 and the Tuyau 1.3 helpers.

**Releases**

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.17.6`
  - [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.10.6`
  - [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.10.6`
  - [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.13.3`
  - [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.13.6`
- [Audit Log](https://github.com/Kevinjohn/oss-adonisjs-audit-log) `v0.2.4`
- [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard) `v0.11.3`
- [Lucid Checked Columns](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns) `v0.7.6`
- [Lucid Soft Delete](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete) `v0.9.6`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.8.4`
- [SQLite Backup](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup) `v0.11.4`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.26.2`

## 2026-12-17 — Package and starter patches

No new features, no public API changes, and no consumer peer-floor bumps.

- **Cleaner builds:** Scoped `.d.ts` output to package sources across all 11 packages so test and example declarations stay out of tarballs.
- **Runtime cleanups:** Lazy-loaded Account Kit's common-password table, deferred Masquerade's CLI logger lookup, and shared request validation in Confirm Action with Password.
- **Docs, tests & tooling:** Refreshed guides and story catalogues, added PostgreSQL cutoff tests in Request Deduplication, tested Account Kit with `@adonisjs/mail` `10.4.1`, and aligned `pnpm` `11.29.1` and dev tooling.

**Releases**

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

## 2026-12-13 — Audit Log and Starter Examples

- **Audit Log:** Updated README hook examples to dynamically import `services/main` inside `config/*.ts` to avoid boot deadlocks.
- **Audit Log cookbook:** Added a cookbook and wired Audit Log across all four example apps.

**Releases**

- [Audit Log](https://github.com/Kevinjohn/oss-adonisjs-audit-log) `v0.2.2`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.26.0`

## 2026-12-12 — Audit Log initial release

- **New package:** Published `@kevinjohn/adonisjs-audit-log` for explicit, transactional security and domain audit logging on AdonisJS 7 and Lucid, supporting SQLite and PostgreSQL 16.
- **Core API & CLI:** Includes keyset pagination in ascending or descending order, bounded-memory `iterate()`, `audit-log:export` NDJSON streaming, `audit-log:prune`, and zero-coupling adapters for the other suite packages.

**Releases**

- [Audit Log](https://github.com/Kevinjohn/oss-adonisjs-audit-log) `v0.2.1`

## 2026-12-12 — PostgreSQL 16 support and docs sites

- **PostgreSQL 16:** Added PostgreSQL 16 support to Request Deduplication and expanded PostgreSQL 16 and packed-consumer testing across the suite.
- **Docs sites:** Published VitePress docs and TypeDoc API references on GitHub Pages.
- **Type declarations:** Fixed SQLite Backup's `./commands` types so consumers compile with `skipLibCheck` disabled.

**Releases**

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.17.4`
  - [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.10.4`
  - [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.10.4`
  - [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.13.1`
  - [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.13.4`
- [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard) `v0.11.1`
- [Lucid Checked Columns](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns) `v0.7.4`
- [Lucid Soft Delete](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete) `v0.9.3`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.8.2`
- [SQLite Backup](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup) `v0.11.2`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.25.0`

## 2026-12-09 — Inertia React starter

- **New starter template:** Added a clean, production-safe `starters/inertia-react` template for `pnpm create adonisjs@latest` with end-to-end CI verification.
- **Adoption guide:** Added a Day-N cookbook guide for adopting the suite in an existing AdonisJS app.

**Releases**

- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.24.0`

## 2026-12-09 — Stale session middleware and tiered roles

- **Account Kit:** Added opt-in `stale_browser_session` router middleware and taught `account-kit:setup` to recognise `accountKitSessionGuard`, top-level `const` bindings, and imported providers.
- **Access Control:** Added tiered role maps for peer roles and `{ only: [...] }` permission grants alongside existing tuple configs.

**Releases**

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.17.3`
  - [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.10.3`
  - [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.10.3`
  - [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.12.2`
  - [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.13.3`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.23.2`

## 2026-12-07 — Tooling and peer alignment

- **Suite tooling:** Aligned build scripts and dev dependencies across all packages and added optional TypeScript peers where missing.
- **Type coverage & peers:** Added type assertions for Origin Guard's exported config and middleware types, and kept the suite's Luxon `^3.0.0` peer floor.

**Releases**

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
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.23.1`

## 2026-12-06 — Safer proof tokens and passwordless signup

- **Proof token security:** Moved Account Kit one-time proof tokens out of URL paths into POST bodies and `#token=` fragments.
- **New auth flows:** Added confirm-only email verification and passwordless email-first signup in Account Kit.

**Releases**

- [Account Kit](https://github.com/Kevinjohn/oss-adonisjs-account-kit) `v0.17.0`
  - [Access Control](https://github.com/Kevinjohn/oss-adonisjs-access-control) `v0.10.0`
  - [Account Admission](https://github.com/Kevinjohn/oss-adonisjs-account-admission) `v0.10.0`
  - [Confirm Action with Password](https://github.com/Kevinjohn/oss-adonisjs-confirm-action-with-password) `v0.12.0`
  - [Masquerade](https://github.com/Kevinjohn/oss-adonisjs-masquerade) `v0.13.0`
- [Starter Examples](https://github.com/Kevinjohn/oss-adonisjs-starter-examples) `v0.23.0`

## 2026-12-05 — Standalone package hardening

- **Validation & transactions:** Tightened input validation and nested transaction handling in Request Deduplication and Lucid Checked Columns.
- **Soft deletes:** Blocked ambiguous sub-query modes, unsupported bulk joins, and re-entrant force-deletes in Lucid Soft Delete.
- **Security & backups:** Improved Origin Guard middleware ordering for CORS-readable rejections and bound signed SQLite Backup manifests to their bundle names.

**Releases**

- [Request Deduplication](https://github.com/Kevinjohn/oss-adonisjs-duplicate-request-guard) `v0.10.0`
- [Lucid Checked Columns](https://github.com/Kevinjohn/oss-adonisjs-lucid-checked-columns) `v0.7.1`
- [Lucid Soft Delete](https://github.com/Kevinjohn/oss-adonisjs-lucid-soft-delete) `v0.9.0`
- [Origin Guard](https://github.com/Kevinjohn/oss-adonisjs-origin-guard) `v0.8.0`
- [SQLite Backup](https://github.com/Kevinjohn/oss-adonisjs-sqlite-backup) `v0.11.0`

## 2026-12-05 — Baseline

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
