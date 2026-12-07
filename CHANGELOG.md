# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.0] - 2026-12-06

### Added

- Five API operations: `listFolderWorkouts`, `shareFolderWithMe`, `searchForFolders`, `replaceActivityFile`, and `getSftAnalysis`, bringing coverage to 153 operations.
- Submax fatigue-test analysis types and `SubmaxFatigueTest.hr_rise`, `hr_response_secs`, and `status` fields.
- Follower API access settings, carbohydrate-use calculation settings, and iGPSPORT, SIGMA, and OnelapFit connection fields.
- Optional field selection for events, intervals, and athlete/activity curves; date filters for activity CSV downloads; and `listAthletes.preview`.

### Changed

- Refresh generated SDK documentation for follower access with bearer tokens, nested field selection, and sport filtering.

## [0.3.0] - 2026-10-12

### Removed

- **Breaking:** `applyToActivities` and its `ApplyToActivitiesData`, `ApplyToActivitiesResponse`, and `ApplyToActivitiesResponses` types, following removal of the upstream sport-settings apply endpoint. Remove calls and imports; the upstream spec does not define a direct replacement.

### Added

- `SubmaxFatigueTest` and the `submax_fatigue_test` field on `Activity` and `ActivityWithIntervals`.
- Submax fatigue-test settings on `SportSettings`: `sft_type`, `sft_duration`, `sft_max_start_secs`, `sft_threshold_pace`, `sft_ftp`, `sft_target_percent`, `sft_tolerance_percent`, and `sft_max_cv_percent`.
- `Wellness.floorsClimbed`.
- Optional `oldest` and `newest` query parameters for `listMatchingActivities`.

## [0.2.0] - 2026-09-16

### Changed

- **Breaking:** `listMatchingActivities` now returns `ActivitySearchResult[]` instead of `ActivityMini[]`, following the upstream API. The `ActivityMini` export has been removed; replace imports and type annotations with `ActivitySearchResult`.

### Added

- `updateChatBlocked` to block or unblock the other athlete in a private chat using its `on` query parameter.
- `Chat.blocked` and `SportSettings.p30s_exponent` fields from the refreshed upstream OpenAPI spec.

## [0.1.2] - 2026-08-24

### Added

- Types for the running-dynamics fields Intervals.icu added to `Activity`, `ActivityWithIntervals`, `Interval` and `IntervalGroup`: `average_stance_time_percent`, `average_stance_time_balance`, `average_vertical_speed`, `average_leg_spring_stiffness`, `average_impact_loading_rate` (upstream spec as of 2026-08-24).

### Changed

- The weekly spec-drift job now opens a pull request with the refreshed spec and regenerated SDK instead of only failing.

## [0.1.1] - 2026-07-31

### Changed

- Query params that the server defaults are no longer marked required, so callers can omit them: `upsertOnUid` on `createEvent` and `createMultipleEvents`, `updatePlanApplied` on `createMultipleEvents`, `reset` and `snoozeDays` on `updateReminder`, `recalcHrZones` on `updateSportSettings`. Verified against the live API; existing callers that pass these params are unaffected.

### Added

- `configureIntervals` accepts a custom `fetch` implementation (proxies, custom CAs, instrumentation), plus a README section on proxies and restricted networks.

## [0.1.0] - 2026-07-31

### Added

- Initial release: typed client for all 148 operations of the Intervals.icu API v1, generated with @hey-api/openapi-ts from the official OpenAPI spec.
- `configureIntervals()` helper wiring API-key (basic) and OAuth (bearer) auth, with `INTERVALS_API_KEY` / `INTERVALS_ACCESS_TOKEN` environment fallbacks.
- Spec normalization pipeline (`spec/normalize.ts`): JSON-only list endpoints, multipart upload fixes, wildcard media-type cleanup, human operationId names. Fails loudly on upstream drift.
- Dual ESM/CJS build with bundled type declarations, zero runtime dependencies.
- Unit tests (stubbed fetch), opt-in live smoke test, runnable examples.

[Unreleased]: https://github.com/jcurbelo/intervals-icu-sdk/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/jcurbelo/intervals-icu-sdk/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/jcurbelo/intervals-icu-sdk/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/jcurbelo/intervals-icu-sdk/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/jcurbelo/intervals-icu-sdk/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/jcurbelo/intervals-icu-sdk/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/jcurbelo/intervals-icu-sdk/releases/tag/v0.1.0
