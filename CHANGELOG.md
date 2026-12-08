# Changelog

All notable changes to the Disclosure Contact Lookup ZAP add-on are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1.2] - 2026-12-08

### Changed

- The result dialog separates a contact's type and value with a colon.

## [1.1.1] - 2026-12-08

### Fixed

- Lookups now use a 60s per-request response timeout instead of ZAP's global 20s
  default, which failed most first-time lookups for large organizations (30 to 40s).
- A 503 "service busy" response is retried once after its Retry-After delay (capped
  at 15s), and a clear busy message is shown if it still fails.

## [1.1.0] - 2026-08-13

### Changed

- Contacts are grouped by the party that receives the report, in the order lookup.disclose.io returns them.
- Requests identify the add-on to the service.
- When the service is busy or rate-limited, the add-on says so and when to retry.

## [1.0.1] - 2026-07-08

### Changed

- Renamed "OWASP ZAP" to "ZAP" throughout docs, matching the project's current branding.
- Replaced the JDK's `java.net.http.HttpClient` with ZAP's own `HttpSender`/`HttpMessage`
  API, so outbound lookup requests respect ZAP's configured proxy, session, and
  connection-timeout settings instead of bypassing them.
- Now targets ZAP 2.17.0 (was 2.16.0).

## [1.0.0] - 2026-07-06

### Added

- Right-click "Find disclosure contact" menu item on any HTTP message.
- Resolves the message host via the lookup.disclose.io attribution API and shows
  the owning organization plus ranked disclosure contacts in a message dialog.
- Host-only privacy contract: only the bare hostname is transmitted.
