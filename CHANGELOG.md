# Stackline changes

## 1.0.3

- Development and build dependencies moved to fixed releases reported by `npm audit`.
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 4).

## 1.0.0

- Scoped maintenance fork preserving runtime task files, dependency ranges, API and engines.
- Retained every upstream functional test assertion; modernized the test runner and removed obsolete lint/release dependencies.
- Added exact packed-consumer tests, audited CI, CodeQL, provenance and immutable artifact releases.

- Refreshed output fixtures for the supported UglifyJS3.19.3 resolution, with independent execution and source-map location checks. Runtime task implementation is unchanged.
