# Global Project Inventory

This document is the source of truth for all projects in the `/devs/projects/` workspace.

| Project | Domain | Tech Stack | Status | Health | Repository |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `project-hub` | AI / Tooling | Python 3.12, FastMCP, Gradio, Docker | **Active** | 🟢 Green | `git@github.com:fedefailla18/project-hub.git` |
| `wealthtrack` | Finance | Next.js 16, React 19, Tailwind 4, Prisma, pnpm, Docker | **Active** | 🟢 Green | `https://github.com/fedefailla18/wealthtrack.git` |
| `investracker-ui` | Finance | React 18, Redux Toolkit, MUI 5, pnpm, Docker | **Active** | 🟢 Green | `git@github.com:fedefailla18/investracker-ui.git` (renamed from `importer-porfolio` 2026-12-09) |
| `cv-generator` | Career / Calibration | React 18, Vite, TS, Tailwind CSS, pnpm | **Active** | 🟢 Green | `git@github.com:fedefailla18/cv-gen.git` |
| `healthVault` | Health | Markdown, CSV, Python (planned) | **Active** | 🟢 Green | - |
| `investracker` | Finance | Java 11, Spring Boot 2.7, PostgreSQL, Redis, Docker | **Stable** | 🟡 Yellow | `git@github.com:fedefailla18/investracker.git` (renamed from `file-importer` 2026-09-12) |
| `agents` | AI Education | Python 3.12, CrewAI, AutoGen, LangGraph | **Research** | 🟡 Stale (Behind Remote) | - |
| `java-servlets` | Legacy | Java (legacy) | **Legacy** | 🟢 Green | - |

## Last Update (per project)

One row per project, showing only the **most recent** iteration — overwrite the row (don't append) each time you finish work on a project, so returning after a gap tells you where things stand without re-reading the whole project. For full history, see the `✅ Completed` log in `active_tasks.md` instead.

| Project | Date | What was done |
| :--- | :--- | :--- |
| `cv-generator` | 2026-10-30 | Local `main` was 2 commits behind GitHub (PR #4, "observability notes," merged externally) — fast-forwarded clean, no conflicts. |
| `wealthtrack` | 2026-12-09 | [PR #26](https://github.com/fedefailla18/wealthtrack/pull/26) **open, awaiting review** — resilient Google Sheets column handling. Triggered by new `USDT Dif. %`/`Totales %` columns in the Balance sheet breaking every Balance read. Columns now resolve by header name (required vs optional; extras/reordered/inserted tolerated) for Balance, Registro_Saldos and Cuentas; `pnpm check:sheets` on `predev` (warn-only) + `/api/health` `sheetSchema` detect drift before it bites; pages show a `SheetSchemaAlert` naming the missing columns instead of crashing. 102→137 tests, tsc + build clean. Not yet verified against the real sheet. Known gap: `/api/cuentas` write paths still assume Cuentas/Categorías are cols A:B. |
| `investracker-ui` | 2026-12-09 | Renamed `importer-porfolio` → `investracker-ui` (repo on GitHub, local directory, `origin` remote, `package.json`'s name — which had actually drifted to a third name, `"crypto-portfolio"` — and `README.md`'s title), to match the already-renamed `investracker` backend and fix the "porfolio" typo. [PR #14](https://github.com/fedefailla18/investracker-ui/pull/14), open. GitHub auto-redirects the old URL, so historical links elsewhere in this doc/`active_tasks.md` pointing at `.../importer-porfolio/pull/N` are left as-is, not rewritten. |
| `project-hub` | 2026-10-22 | [PR #2](https://github.com/fedefailla18/project-hub/pull/2) **merged** — the whole `wp` container-runtime story: runtime detection picks whichever of Docker/Podman is actually running; `run_crypto`/`run_all` run the full crypto stack (db/redis/api/ui) via Docker Compose instead of host processes; `wp` no longer silently claims success when a build fails; dead vars/functions removed. Confirmed live that this also fixes a real race the user hit on the old flow — `gradlew bootRun` on the host could start before Postgres was ready (`start_crypto_db` returned right after `up -d`, no health wait); now that `crypto-api` runs through Compose too, `depends_on: crypto-db: condition: service_healthy` makes Compose itself wait (verified in the log: `crypto-db Healthy` before `crypto-api Starting`). Branch deleted post-merge. Separately: the user's SSH agent has no loaded identities (`git push` over SSH fails with `Permission denied (publickey)`) — still pushing via HTTPS + `gh auth token` as a workaround; they should `ssh-add` their key. [PR #1](https://github.com/fedefailla18/project-hub/pull/1) (quiet `wp` logs) still open, awaiting review. |
| `healthVault` | 2026-10-30 | The 2026-08-25 "Phase 2 plan" commit had actually never reached GitHub (local-only) — discovered during a workspace-wide git-housekeeping pass and pushed. |
| `investracker` | 2026-10-30 | [PR #66](https://github.com/fedefailla18/investracker/pull/66) **merged** — fixed the dead-$0.00 "Open Unrealized P&L" tile (computed value was never wired into the `HoldingDto` builder) and added live-price valuation to the single-holding endpoint; cleaned up the duplicate/misnamed profit fields on `CoinInformationResponse`. 147 tests, same 11 pre-existing failures, 0 new. Local `main` already matched post-merge. One uncommitted, unrelated one-line change sitting in the working tree (`TransactionController.java` — removes a confirmed-unused `PortfolioProcessingResult` import): not yet committed, flagged to the user 2026-10-30. Still open from the previous iteration: the `HoldingRecomputeTask` async-queue design (see `active_tasks.md` High Priority) — confirmed, not yet implemented. |
| `agents` | — | Not yet tracked here. Known open item: `main` is 33 commits behind origin. |
| `java-servlets` | — | Not yet tracked here. |

## Project Notes

### WealthTrack (`wealthtrack/`)
- Consolidated net worth & AI wealth advisor. Deployed on Vercel (Node 22).
- Migrated to **pnpm** + production-ready **Docker** multi-stage build.
- Google Sheets automation (`Registro_Saldos`/`Balance` rollforward) lives in a Google Apps Script, mirrored locally at `apps-script/wealthtrack-core.gs.js`.
- "Sync Data" button forces a full refresh across every sheet-reading route (`SHEET_DATA_ROUTES` in `lib/actions.ts`); passive cache TTL stays 24h otherwise.

### InvestTracker (`investracker/`)
- Crypto transaction history ingestion and P&L calculation. Renamed from `file-importer` 2026-09-12 (started as a single-purpose upload-a-file tool, grew into a full multi-exchange portfolio tracker — repo, local dir, gradle, jar, docs all say `investracker` now; Java package `com.importer.fileimporter` and DB schema `file_importer_schema` deliberately not renamed).
- Multi-stage `Dockerfile` (gradle build stage → JRE runtime stage); builds natively on arm64 and amd64. `project-hub/docker-compose.yml`'s `crypto-*` services build this same file, targeting the same Postgres data as `investracker/docker/docker-compose.yml` — don't run both postgres services at once.
- Docs reorganized 2026-09-12: 20 markdown files → 8, in `investracker/docs/`, organized by feature (architecture, accounting-scenarios, exchange-integrations, authentication, testing, roadmap, deploy-guide, api-documentation-guide) instead of by author/date.
- `BinanceSyncServiceSpec` (all 7 tests) fails on an unrelated pre-existing NPE — `Mock(TransactionProcessor)`, a class that no longer exists in `src/main` (accounting logic moved to `CoinInformationService` + `CalculateAmountSpent` when PR #60 removed it in favor of lazy evaluation — not simply renamed to a single class). Fallout from the old `integration/new-portfolio-syncing-app` refactor (already merged); nobody's fixed the test file since.
- Binance full-sync (PR #65, pending review): `sync_job`/`sync_job_chunk` tables track it as 5 independently-retryable jobs (trades/deposits/withdrawals/fiat/convert), each broken into chunks (one symbol, or one 90/30-day window). Deliberately separate from the older `binance_sync_progress`/`BinanceOrderSyncService` tables, which back a different, still-live diagnostic feature (raw per-symbol orders via `BinanceIntegrationController`) — don't conflate the two when reading the schema.
- **Portfolio vs Exchanges** (same PR #65): "Portfolio" (manual entries) and "Exchanges" (API-synced) are meant to be two comparable, separately-owned views — `Portfolio.exchangeName` marks which. Every sync path resolves its target through `PortfolioService.resolveExchangePortfolio(...)`, which refuses to write into a manually-managed or wrong-exchange portfolio (400). `POST /portfolio/consolidate` is the explicit, repeat-safe way to merge an exchange portfolio's transactions into a manual one — sync itself never does this.

### Investracker UI (`investracker-ui/`)
- Frontend for the crypto tracking system. Renamed from `importer-porfolio` 2026-12-09, to match the backend's own `investracker` naming.
- Migrated to **pnpm**. `Dockerfile` added 2026-09-09 (multi-stage: pnpm build → nginx) — [PR #10](https://github.com/fedefailla18/importer-porfolio/pull/10), pending merge.
- `SyncJobsPanel` (PR #11, pending review) shows live status for investracker's new Binance sync-job model — 5 rows (trades/deposits/withdrawals/fiat/convert), chunk progress, retry on FAILED. Polls `GET /transaction/sync/binance/jobs` every 4s while any job is active; the WebSocket `JOB_FINISHED`/`JOB_CRASHED` messages just nudge an earlier refresh, they aren't the source of truth.
- `ConsolidateDialog` (same PR) lets the user merge an exchange portfolio's data into a manually-managed one they're viewing (`POST /portfolio/consolidate`); `PortfolioExchangesGuide` is a dismissible banner on `PortfolioHubPage`/`ExchangesLandingPage` explaining why the two sections stay separate.

### CV Generator (`cv-generator/`)
- Dual-purpose: interactive CV builder + interview management/calibration hub.
- Migrated to **pnpm**. Now has `CLAUDE.md` at parity with `GEMINI.md`; both AI skills (`senior-interviewer`, `master-fe-requirement-cv-template-translator`) mirrored under `.claude/skills/` and `.gemini/skills/`.
- New **Engineering (Senior)** CV theme (reference implementation for future theme refactors); legacy themes (Modern/Minimal/Compact/Two-Column) still pending migration onto shared components.

---
*Last Updated: 2026-09-16*
