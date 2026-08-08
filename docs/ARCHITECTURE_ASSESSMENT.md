# Tactical Mutual Fund Acceleration & Rotation System — Architecture Assessment

**Status:** Awaiting approval before Phase 1 implementation  
**Repository:** `surya2rjy-crypto/Momentum-MF`  
**Date:** 2026-08-08  
**Branch:** `cursor/phase1-architecture-assessment-74af`

---

## 1. Current Repository Assessment

### Finding

The repository is a **greenfield project**. There is no existing application code to reuse or extend.

| Item | Status |
|------|--------|
| Application source (`app/`) | Absent |
| Tests | Absent |
| Dependencies (`requirements.txt` / `pyproject.toml`) | Absent |
| Docker / Compose | Absent |
| Database migrations | Absent |
| Config / `.env.example` | Absent |
| Existing README | Placeholder only (`# Momentum-MF`) |

### Git state

- Branch at assessment time: `main`
- Single commit: `Initial commit`
- No prior modules, packages, or data pipelines

### Reusable modules

**None.** All layers must be created from scratch. No risk of overwriting production logic.

### Implication

Phase 1 can establish the full skeleton (config, data layer, providers, DB schema for funds/NAV, CLI, tests) without migration conflicts from legacy code.

---

## 2. Proposed Architecture

### High-level layout (matches specification §6)

```text
project/
├── app/
│   ├── __init__.py
│   ├── cli.py                 # Typer/Click CLI entrypoints
│   ├── config/
│   │   ├── __init__.py
│   │   ├── settings.py        # Pydantic Settings from env + YAML
│   │   └── defaults.py
│   ├── data/                  # DB session, repositories
│   ├── models/                # SQLAlchemy ORM + Pydantic DTOs
│   ├── ingestion/             # Provider adapters + pipelines
│   │   ├── providers/
│   │   │   ├── base.py
│   │   │   ├── amfi_nav.py
│   │   │   └── amfi_metadata.py
│   │   ├── rate_limit.py
│   │   ├── cache.py
│   │   └── validation.py
│   ├── features/              # Phase 2+
│   ├── scoring/               # Phase 3–4+
│   ├── portfolio/             # Phase 6+
│   ├── backtest/              # Phase 5+
│   ├── reports/               # Phase 8–9
│   ├── api/                   # FastAPI (Phase 8)
│   └── ui/                    # React + TypeScript (Phase 8)
├── alembic/                   # Migrations
├── tests/
├── scripts/
├── data/{raw,processed,cache,exports}/
├── logs/
├── notebooks/
├── config.yaml
├── pyproject.toml
├── requirements.txt
├── .env.example
├── docker-compose.yml
├── Dockerfile
└── README.md
```

### Layering principles

| Layer | Responsibility | Depends on |
|-------|----------------|------------|
| `ingestion` | Fetch + persist raw/canonical records with provenance | providers, models, config |
| `features` | Pure calculations from stored history | models, config |
| `scoring` | Configurable weighted scores + state machine | features, config |
| `backtest` | Point-in-time simulation, no look-ahead | features, scoring, models |
| `portfolio` | Positions, sizing, rebalance rules | scoring, config |
| `api` / `ui` | Read models + controlled writes | all above via services |
| `reports` / alerts | Explainable outputs | scoring, portfolio |

### Design constraints (from spec)

- Prefer **Direct Growth** schemes for rankings; never mix Direct/Regular in one ranking set.
- Distinguish **long-term MF / tactical MF / direct-stock** capital; this app manages **tactical MF only**.
- Transparent rules in v1 — **no black-box ML**.
- Every data record: `source`, `retrieved_at`, `data_date`, `confidence/status`.
- Never silently use stale data; return `DATA_INSUFFICIENT` when required inputs are missing.
- Financial precision: `Decimal` where money/NAV matters; timezone-aware timestamps (UTC storage, IST display).

### Tech stack (Phase 1 baseline)

| Concern | Choice |
|---------|--------|
| Language | Python 3.12+ |
| Config | `config.yaml` + `.env` via Pydantic Settings |
| ORM | SQLAlchemy 2.x |
| Migrations | Alembic |
| DB | PostgreSQL (Docker Compose); SQLite allowed for unit tests only |
| HTTP client | `httpx` with retries + rate limiting |
| CLI | Typer |
| Validation | Pydantic v2 |
| Lint/format | Ruff + Black |
| Tests | pytest |
| Logging | structured logging → `logs/` |

FastAPI + React dashboard deferred to Phase 8.

---

## 3. Data-Source Assessment

### Provider interface strategy

```text
BaseDataProvider
├── NAVProvider
├── FundMetadataProvider
├── PortfolioProvider          # Phase 6
├── BenchmarkProvider          # Phase 2+
├── MarketDataProvider         # Phase 7 / regime
└── EarningsProvider           # Phase 7 / later
```

Providers return typed records with provenance; ingestion validates and upserts.

### Phase 1 primary sources

| Source | Use | Strengths | Limitations |
|--------|-----|-----------|-------------|
| **AMFI NAV history reports** (`DownloadNAVHistoryReport_Po.aspx`) | Historical + incremental NAV | Official, free, scheme-code keyed | Semicolon text format; rate limits; occasional gaps; limited metadata richness |
| **AMFI scheme master** (`DownloadSchemeData_Po.aspx?mf=0`) | Scheme codes, names, ISINs, AMC linkage | Official master list | Category taxonomy may need mapping; Direct/Regular/Growth parsing from names; plan fields incomplete |
| **AMFI open-ended NAV open file** (daily) | Latest NAV refresh | Simple daily snapshot | Not a full history substitute |

### Optional / secondary (behind interfaces; not hard-coded as sole path)

| Source | Use | Caveats |
|--------|-----|---------|
| **mfapi.in** | Convenient NAV history by scheme code | Third-party aggregator; availability/ToS may change; always store AMFI as preferred primary when possible |
| **mfdata.in** | Scheme details, holdings (later phases) | Third-party; validate license/ToS; provenance must still be recorded |
| **AMC factsheets / portfolio disclosures** | Holdings, managers, expense (Phases 6–7) | PDF/HTML variability; disclosure lag → **availability_date** mandatory for look-ahead safety |
| **NSE/BSE / index providers** | Benchmarks, sectors, stocks (Phases 2, 7, 24) | Rate limits; licensing; not needed for Phase 1 NAV universe |

### Phase 1 universe filter

**Include (equity diversified):** Flexi Cap, Large Cap, Large & Mid Cap, Mid Cap, Small Cap, Multi Cap, Focused, Value, Contra, ELSS / Dividend Yield if classifiable from metadata.

**Exclude by default:** Debt, Liquid, Overnight, Money Market, Arbitrage, Gold, International — unless enabled in `config.yaml`.

### Data provenance (mandatory fields)

Every persisted NAV / metadata row:

- `source` (e.g. `amfi_nav_history`)
- `retrieved_at` (UTC)
- `data_date` (NAV date or as-of date)
- `confidence` / `status` (`ok`, `stale`, `partial`, `insufficient`)

### Known data gaps for later phases

- Portfolio holdings lag and incomplete history → survivorship + look-ahead risk
- Manager tenure often incomplete in free sources
- Expense ratio / AUM / exit load may require factsheet or secondary APIs
- Closed/merged schemes need explicit historical identity mapping for survivorship-bias control (§41)

---

## 4. Database Schema Plan

PostgreSQL. Phase 1 implements core identity + NAV + quality logging. Later tables are designed now so migrations stay additive.

### Phase 1 tables

#### `funds`

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID / BIGSERIAL PK | Internal ID |
| `amfi_code` | VARCHAR UNIQUE | AMFI scheme code |
| `isin` | VARCHAR NULL | When available |
| `name` | TEXT | Scheme name |
| `amc` | VARCHAR | Fund house |
| `category` | VARCHAR | Normalized category |
| `sub_category` | VARCHAR NULL | |
| `plan_type` | VARCHAR | Direct / Regular |
| `option_type` | VARCHAR | Growth / IDCW |
| `benchmark_name` | VARCHAR NULL | Free text until Phase 2 |
| `inception_date` | DATE NULL | |
| `expense_ratio` | NUMERIC NULL | |
| `aum` | NUMERIC NULL | |
| `exit_load` | TEXT NULL | |
| `min_investment` | NUMERIC NULL | |
| `sip_available` | BOOLEAN NULL | |
| `is_active` | BOOLEAN | Soft survivorship flag |
| `status` | VARCHAR | active / merged / closed / renamed |
| `successor_fund_id` | FK NULL | Mergers/renames |
| `source` | VARCHAR | |
| `retrieved_at` | TIMESTAMPTZ | |
| `data_date` | DATE NULL | |
| `confidence` | VARCHAR | |
| `created_at` / `updated_at` | TIMESTAMPTZ | |

**Indexes:** `amfi_code`, `(category, plan_type, option_type)`, `is_active`

#### `fund_nav`

| Column | Type | Notes |
|--------|------|-------|
| `id` | BIGSERIAL PK | |
| `scheme_id` | FK → funds.id | |
| `date` | DATE | NAV date |
| `nav` | NUMERIC(18,6) | Must be > 0 |
| `source` | VARCHAR | |
| `retrieved_at` | TIMESTAMPTZ | |
| UNIQUE(`scheme_id`, `date`) | | Reject duplicates |

**Indexes:** `(scheme_id, date DESC)`, `date`

#### `categories`

Static / seeded reference for allowed categories and exclusion flags.

#### `data_quality`

| Column | Notes |
|--------|-------|
| entity_type, entity_id | fund / nav batch |
| check_name | e.g. `nav_gap`, `negative_nav` |
| status | pass / fail / warn |
| details | JSON |
| observed_at | TIMESTAMPTZ |

#### `system_logs` (optional Phase 1)

Structured operational events mirrored also to files under `logs/`.

### Later-phase tables (planned, not in Phase 1 migration)

`benchmarks`, `benchmark_prices`, `fund_category_history`, `fund_managers`, `manager_history`, `fund_portfolios`, `portfolio_holdings`, `portfolio_changes`, `sectors`, `sector_prices`, `company_prices`, `company_fundamentals`, `fund_features`, `fund_scores`, `fund_signals`, `portfolio_positions`, `backtest_runs`, `backtest_trades`, `market_regimes`

### Validation rules (enforced in ingestion)

- NAV > 0
- Dates ordered; gaps flagged in `data_quality`
- Duplicate `(scheme_id, date)` rejected
- Unexpected category change logged to `fund_category_history` (Phase 2+)

---

## 5. Phase-1 Implementation Plan

**Goal:** NAV + configurable Indian equity mutual-fund universe with clean ingestion, provenance, CLI, tests — **no** scoring, backtest, or UI yet.

### Deliverables

1. Project skeleton (`pyproject.toml`, `requirements.txt`, package layout, Docker Compose for Postgres)
2. `config.yaml` + `.env.example` + Pydantic settings
3. SQLAlchemy models + Alembic migration for Phase 1 tables
4. Provider interfaces + AMFI NAV + scheme-master adapters
5. Rate limiting, retries, file cache under `data/cache/`, request logging
6. Universe filter (include equity categories; exclude debt/liquid/etc.)
7. Prefer Direct Growth filtering for tactical comparison sets
8. CLI:
   - `python -m app.cli update-data` (metadata + NAV)
   - `--start-date`, `--end-date`, `--fund`, `--category`, `--force-refresh`
9. Validation + `data_quality` recording
10. Unit tests for parsing, validation, Decimal NAV handling, universe filters
11. Integration tests against Postgres (Compose) or testcontainers/SQLite where appropriate
12. Professional README sections for purpose, install, data sources, limitations, risk warnings
13. `docs/DATA_SOURCES.md` documenting dependencies and limitations

### Explicitly out of scope for Phase 1

- Returns / alpha / acceleration
- Scoring and signals
- Backtesting
- Portfolio holdings
- Sector/holding momentum
- Dashboard / FastAPI
- Alerts / ML

### Success criteria for Phase 1 exit

- Can ingest and store scheme metadata + daily NAV for Direct Growth equity schemes
- Can re-run incremental updates without corrupting history
- Stale/missing data is flagged, not invented
- Tests pass; lint clean under Ruff/Black baseline
- README documents how to update data and known AMFI limitations

---

## 6. Expected Limitations

1. **Greenfield:** No historical validation case studies until Phases 2–5 exist.
2. **AMFI category parsing:** Scheme names/categories may need heuristic normalization; edge cases (hybrid naming) will be flagged.
3. **Plan/option detection:** Direct vs Regular and Growth vs IDCW inferred from AMFI fields/names; mislabels possible — store raw name always.
4. **Survivorship:** Phase 1 stores `status` / successor hooks, but complete merger/closure history may be incomplete from free sources.
5. **Metadata richness:** Expense ratio, AUM, managers, benchmarks often incomplete until factsheet/secondary providers (later phases).
6. **Rate limits / downtime:** AMFI downloads can fail or throttle; caching + retries required; full history backfill is slow.
7. **No strategy claims yet:** Phase 1 does not answer acceleration / forward-return questions (§66); those require Phases 2–5.
8. **Third-party APIs:** Optional aggregators may change or disappear; primary path remains AMFI.
9. **Legal/ToS:** Aggressive scraping is forbidden; only documented download endpoints and configured APIs.
10. **Disclaimer:** Research tooling only — not financial advice; no return guarantees (spec §52).

---

## 7. Exact Files to Create / Modify (Phase 1)

### Modify

| Path | Change |
|------|--------|
| `README.md` | Replace placeholder with full project README (purpose, methodology overview, install, data, risks) |

### Create — project root

- `pyproject.toml`
- `requirements.txt`
- `requirements-dev.txt` (optional; or extras in pyproject)
- `.env.example`
- `.gitignore`
- `config.yaml`
- `docker-compose.yml`
- `Dockerfile`
- `alembic.ini`

### Create — docs

- `docs/ARCHITECTURE_ASSESSMENT.md` *(this document)*
- `docs/DATA_SOURCES.md`
- `docs/PHASE1_PLAN.md` *(detailed task checklist)*

### Create — application

- `app/__init__.py`
- `app/__main__.py`
- `app/cli.py`
- `app/config/__init__.py`
- `app/config/settings.py`
- `app/config/defaults.py`
- `app/models/__init__.py`
- `app/models/base.py`
- `app/models/fund.py`
- `app/models/nav.py`
- `app/models/category.py`
- `app/models/data_quality.py`
- `app/models/schemas.py` (Pydantic DTOs)
- `app/data/__init__.py`
- `app/data/db.py`
- `app/data/repositories.py`
- `app/ingestion/__init__.py`
- `app/ingestion/providers/base.py`
- `app/ingestion/providers/amfi_nav.py`
- `app/ingestion/providers/amfi_metadata.py`
- `app/ingestion/rate_limit.py`
- `app/ingestion/cache.py`
- `app/ingestion/validation.py`
- `app/ingestion/pipeline.py`
- `app/logging_config.py`

### Create — migrations & data dirs

- `alembic/env.py`
- `alembic/versions/0001_phase1_funds_nav.py`
- `data/raw/.gitkeep`
- `data/processed/.gitkeep`
- `data/cache/.gitkeep`
- `data/exports/.gitkeep`
- `logs/.gitkeep`

### Create — tests

- `tests/conftest.py`
- `tests/unit/test_amfi_nav_parser.py`
- `tests/unit/test_universe_filter.py`
- `tests/unit/test_nav_validation.py`
- `tests/unit/test_settings.py`
- `tests/integration/test_nav_ingestion.py`

### Placeholder packages (empty `__init__.py` only — no fake logic)

- `app/features/`, `app/scoring/`, `app/portfolio/`, `app/backtest/`, `app/reports/`, `app/api/`, `app/ui/`

**Estimated Phase 1 file count:** ~45–55 files (including empty package markers and gitkeeps). No production paths will present placeholder calculations as real data.

---

## Approval Gate

Per specification §68:

> Wait for approval before implementing Phase 1.

**Please approve** to proceed with Phase 1 exactly as scoped above.  
After approval: implement Phase 1 completely → run tests → report results → only then propose Phase 2.
