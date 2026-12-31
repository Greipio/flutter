## 2.0.1 — 2026-12-31

### Changed

- Pinned `http` dependency for pub.dev publish validation.
- Updated `flutter_lints` to 6.0.0.
- Dependabot PRs now routed to maintainers; scheduled version updates disabled (security updates only).

## 2.0.0 — 2026-03-19

### Breaking

- Targets **Greip API v2** (`https://v2.greipapi.com`) with **Bearer** authorization via `setToken`.
- HTTP routes and methods updated (lookup, IP score / threats, bulk, country, ASN, profanity POST, payments POST, etc.).
- Responses use the v2 envelope: `success`, `data`, `execution_ms` — read fields from `result['data']` (`ip.address`, `geo.country_code`, `is_valid`, `risk_level`, …).

### Added

- Live integration tests including `threats()`.

## 1.1.0

- BaseURL changed from `gregeoip.com` to `greipapi.com`
- New method added (IP Threats)

## 1.0.2

- Example added to the package

## 1.0.1

- More comments added to `lib/greip.dart` file
- All package files are formatted to match the Dart formatter
- Package description modified

## 1.0.0

- Initial commit
