# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-11

### Changed
- `AsyncWebServer` support now targets only ESP32Async/ESPAsyncWebServer v3.12.1 with AsyncTCP v3.6.1. The archived `me-no-dev/ESPAsyncWebServer` is no longer supported.
- Documented the ESPAsyncWebServer and AsyncTCP version requirements in `README.md`, and pinned the `esp32-async` PlatformIO environment to those release tags.

### Removed
- ESP8266 support: removed `espressif8266` from `library.json` and `esp8266` from `library.properties`, since the code uses ESP-IDF-only headers.


### Added
- Separate `examples/webserver/` and `examples/async-webserver/` sketches, replacing the single `examples/basic/` example.
- Dedicated PlatformIO environments (`esp32`, `esp32-async`) with per-example source filters and `ESPAsyncWebServer`/`AsyncTCP` dependencies for the async environment.

### Fixed
- `OtaPortal::begin(AsyncWebServer&)` now registers the portal's base path with an exact-match URI matcher, so it no longer shadows the `/api/info`, `/api/firmware`, and `/api/filesystem` routes. Previously, device info (and uploads) failed to load in the async example because the base-path handler intercepted every sub-path request.

### Changed
- Updated `README.md` to document both examples and their build commands.

## [0.1.4] - 2026-09-19

### Fixed
- Fixed dropzone click handler logic in the OTA portal UI.

## [0.1.3] - 2026-09-19

### Changed
- Enhanced theme handling in the OTA portal UI; fixed auto dark mode incorrectly applying dark mode in some browser extensions.

[Unreleased]: https://github.com/Puch4tek/ESPOtaPortal/compare/0.3.0...HEAD
[0.3.0]: https://github.com/Puch4tek/ESPOtaPortal/compare/0.2.0...0.3.0
[0.2.0]: https://github.com/Puch4tek/ESPOtaPortal/compare/0.1.4...0.2.0
[0.1.4]: https://github.com/Puch4tek/ESPOtaPortal/compare/0.1.3...0.1.4
[0.1.3]: https://github.com/Puch4tek/ESPOtaPortal/releases/tag/0.1.3
