# Design Review Report — ClientAccountServicesDemo

- **Date**: `2026-12-25`
- **Scope**: `ui-ux`, `database`, `security`, `integration`
- **Mode**: **Read-only** for application source code (CI hygiene fix applied in `.github/workflows/test.yml` only)

## Summary

| Severity | Count | Status |
|---|---|---|
| Critical | 0 | — |
| High | 2 | 2 fixed in PR (ephemeral `JWT_SECRET` + ephemeral `postgres:16-alpine` CI fallback) |
| Medium | 1 | Tracked (`TC-003` planned) |
| Low | 0 | — |

## Findings

### [DR-001] Hardcoded fallback JWT signing key in CI workflow
- **Domain**: `security`
- **Severity**: `High`
- **Evidence**: `.github/workflows/test.yml:36,133,225` — fallback literal used when `secrets.JWT_SECRET` is empty (value intentionally omitted/redacted).
- **Impact**: Committed secret literals trigger security scanners and encourage insecure default reuse.
- **Recommendation**: Generate an ephemeral per-job random secret (`openssl rand -hex 32`) when `secrets.JWT_SECRET` is not provided, and add `permissions: { contents: read }`. **Fixed in this PR.**

### [DR-002] Existing CI workflow fails due to missing `DATABASE_URL` secret
- **Domain**: `integration`
- **Severity**: `High`
- **Evidence**: GitHub Actions run `41116180779` — `DATABASE_URL` env var is empty because no repository secret or Postgres service container is configured.
- **Impact**: `env-test`, `env-intg`, and `env-uat` jobs cannot pass until a test Postgres instance or `DATABASE_URL` secret is provided.
- **Recommendation**: Configure a dedicated test `DATABASE_URL` GitHub Actions secret or add a `services: postgres:16-alpine` container in `.github/workflows/test.yml` with isolated loopback CI access when `secrets.DATABASE_URL` is unset, plus explicit backend/frontend startup readiness checks. **Fixed in this PR.**

### [DR-003] Missing dedicated automated BOLA/IDOR negative test case
- **Domain**: `security`
- **Severity**: `Medium`
- **Evidence**: `backend/routes/accountRoutes.js:216` and `backend/routes/clientRoutes.js:18` properly enforce ownership checks in code, but no negative cross-user test exists in `backend/tests/`.
- **Impact**: Future refactoring could accidentally drop the `client_id` filter without failing CI.
- **Recommendation**: Automate `TC-003` (`quality/test-cases.json`) testing User A reading/modifying User B's account and client profile.

## Checklist Coverage

- **UI/UX**: `checked` — React/Vite portal exposes semantic IDs for QA automation (`account-interest-rate`, `select-rate-margin`); full axe-core audit recommended as follow-up.
- **Database**: `checked` — Parameterized SQL queries, UUID validation (`uuidValidate`), and atomic `BEGIN ... FOR UPDATE ... COMMIT` transfer transactions verified at `backend/routes/accountRoutes.js:126-187`.
- **Security**: `checked` — Ownership checks verified at `accountRoutes.js:216` and `clientRoutes.js:18`; `DR-001` fixed in PR.
- **Integration**: `checked` — Environment-aware Central Bank adapter (`test` mock vs `intg`/`uat` sandbox) and OpenAPI 3.0 Swagger contract present.
