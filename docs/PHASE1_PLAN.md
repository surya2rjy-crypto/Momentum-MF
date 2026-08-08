# Phase 1 Plan — NAV + Fund Universe

**Prerequisite:** Approval of `docs/ARCHITECTURE_ASSESSMENT.md`

## Objective

Build the data foundation: configurable Indian equity mutual-fund universe + daily NAV history with provenance, validation, caching, and CLI updates.

## Checklist (post-approval)

- [ ] Scaffold Python 3.12 project (`pyproject.toml`, lint/test tooling)
- [ ] `config.yaml` + `.env.example` + Pydantic Settings
- [ ] Docker Compose PostgreSQL + Alembic migration for `funds`, `fund_nav`, `categories`, `data_quality`
- [ ] Provider interfaces + AMFI metadata/NAV adapters
- [ ] Rate limit, retry, cache, structured logging
- [ ] Equity universe include/exclude filters; Direct Growth preference
- [ ] CLI `update-data` with date/fund/category/force-refresh flags
- [ ] Unit + integration tests; fix all failures
- [ ] README + `docs/DATA_SOURCES.md`
- [ ] Commit, push, update PR with test results

## Out of scope

Returns, alpha, scoring, backtest, holdings, dashboard, alerts, ML.

## Exit criteria

Ingest Direct Growth equity NAVs incrementally; never invent missing data; tests green.
