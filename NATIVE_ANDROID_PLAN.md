# Native Android Migration Plan

## Executive recommendation

Build a new native Android application in Kotlin with Jetpack Compose, then migrate
the existing FIT Track business rules and data model into Android-native modules.
Do not use the React web app inside a WebView as the initial implementation:

- Android users would not receive a true native navigation, permissions, background
  sync, notification, Health Connect, or offline-storage experience.
- A WebView would also retain browser-era OAuth, token storage, and CORS behavior
  rather than replacing the existing integration risks.
- The React PWA can remain operational while the Android app reaches feature parity.

For the first Android release, retain the existing Express backend for provider
credential exchanges and AI requests. Move all secrets off the Android app and
browser code, add server-side authenticated user sessions, and replace browser
`localStorage` credentials with Android Keystore-backed storage.

## Current system assessment

### Existing product areas

- Activity list, filtering, activity details, streams, laps, calibration, deletion,
  renaming, and activity-name rules.
- Strava OAuth, activity synchronization, stream downloads, FIT generation, and
  activity upload.
- Garmin synchronization and health/recovery data.
- Google authentication and Google Sheets backup/sync.
- Athlete profile, thresholds, injuries, work availability, goals, and milestones.
- Recovery logs and readiness calculations.
- Fitness CTL/ATL/TSB calculations and triathlon fitness index.
- Running, cycling, swimming performance views.
- Rule-based sports-science coach and optional Gemini-backed coach endpoints.
- PWA installation, local demo data, and browser theme/display preferences.

The UI is concentrated in [src/App.tsx](/C:/Users/green/Documents/vscode/FIT/src/App.tsx),
with domain logic under [src/utils/](/C:/Users/green/Documents/vscode/FIT/src/utils/)
and supporting data types under [src/types/](/C:/Users/green/Documents/vscode/FIT/src/types/).
The Express API is in [server.ts](/C:/Users/green/Documents/vscode/FIT/server.ts),
and Gemini coach behavior is in [serverCoach.ts](/C:/Users/green/Documents/vscode/FIT/serverCoach.ts).

### State and storage

The web app uses browser `localStorage` for:

- Athlete profile and goals.
- Recovery logs.
- Strava and Google credentials/tokens.
- Cached activities and activity details.
- Theme and display settings.
- Garmin state and cached sync state.
- Rename rules and coach data.

This is suitable for a PWA but is not a sufficient Android data layer. The native
app should use Room/SQLite for structured, queryable, offline data and Android
Keystore/EncryptedSharedPreferences only for sensitive provider session material.

### Integration architecture

The app currently contains direct provider calls and a server API:

- Strava OAuth and API calls.
- Garmin token and synchronization endpoints.
- Google Firebase authentication and Sheets API calls.
- Gemini coach API through Express, with a local rule-based fallback.

The Android app should keep provider-specific network code in an integration
layer and keep workout calculations in a separate domain layer. Provider responses
must be normalized into Android domain models; UI code must not depend directly on
Strava, Garmin, or Google JSON shapes.

## Immediate security and correctness blockers

These must be completed before Android OAuth credentials or Play Store builds are
configured:

1. Remove the hardcoded Strava client secret from
   [src/utils/stravaOAuth.ts](/C:/Users/green/Documents/vscode/FIT/src/utils/stravaOAuth.ts)
   and [server.ts](/C:/Users/green/Documents/vscode/FIT/server.ts).
   Rotate the secret and remove it from git history if it was committed.
2. Remove the hardcoded Garmin email/token state and credentials from
   [src/App.tsx](/C:/Users/green/Documents/vscode/FIT/src/App.tsx).
   Rotate or revoke any live personal API token.
3. Move Gemini and provider API credentials out of browser code and APK resources.
   The APK cannot be treated as a secret store.
4. Replace permissive CORS and provider-credential fallback behavior with explicit
   backend authentication and allowlisted origins/callback schemes.
5. Replace the Firebase/Google browser access-token `localStorage` behavior with
   secure Android credential storage and an account/session restoration flow.
6. Add a data-export and migration format for existing PWA users before changing
   storage formats.

## Target Android architecture

### Technical stack

- Kotlin and Coroutines/Flow.
- Jetpack Compose and Material 3.
- Room for offline structured data.
- Hilt for dependency injection.
- Retrofit/OkHttp for backend and provider API transport.
- WorkManager for scheduled incremental sync and retries.
- Android Keystore for secrets and provider token material.
- Health Connect for Android health data where the user grants access.
- MVVM/Clean Architecture at module boundaries:

```text
app/
feature/
  activities/
  recovery/
  fitness/
  performance/
  goals/
  coach/
  settings/
domain/
  model/
  repository/
  usecase/
data/
  local/Room
  remote/backend
  providers/
  sync/
core/
  design/
  calculations/
  common/
```

Use KMP/shared Kotlin only if the team later commits to a second native platform.
In phase 1, a Kotlin Android implementation is faster and preserves access to
Android APIs and background scheduling.

### Core data entities

Create explicit Room entities for:

- Athlete profiles and thresholds.
- Goals, goal milestones, event details, and status.
- Recovery logs.
- Injuries and training availability.
- Activities and normalized activity summaries.
- Activity details, laps, calibrations, and ignored laps.
- Activity streams (store only the required series initially).
- Provider identities and sync metadata.
- Benchmarks and benchmark evidence.
- Cached coach recommendations/plans.
- Imported PWA records and migration state.

Use stable internal IDs and preserve external provider IDs. Store timestamps in
UTC and represent units in canonical metric values; add display-unit conversion
at the presentation layer only.

### Domain modules

Port and test these existing engines before integrating UI:

- Fitness CTL/ATL/TSB timeline:
  [src/utils/fitnessEngine.ts](/C:/Users/green/Documents/vscode/FIT/src/utils/fitnessEngine.ts).
- Readiness:
  [src/utils/readinessEngine.ts](/C:/Users/green/Documents/vscode/FIT/src/utils/readinessEngine.ts).
- Training load, activity classification, and TSS:
  [src/utils/stravaActivities.ts](/C:/Users/green/Documents/vscode/FIT/src/utils/stravaActivities.ts).
- Sports science coach:
  [src/utils/sportsScienceEngine.ts](/C:/Users/green/Documents/vscode/FIT/src/utils/sportsScienceEngine.ts).
- Workout reviews and matching:
  [src/utils/workoutReviewEngine.ts](/C:/Users/green/Documents/vscode/FIT/src/utils/workoutReviewEngine.ts)
  and [src/utils/coachWorkoutMatcher.ts](/C:/Users/green/Documents/vscode/FIT/src/utils/coachWorkoutMatcher.ts).
- FIT generation/upload:
  [src/utils/fitGenerator.ts](/C:/Users/green/Documents/vscode/FIT/src/utils/fitGenerator.ts)
  and [src/utils/stravaUpload.ts](/C:/Users/green/Documents/vscode/FIT/src/utils/stravaUpload.ts).

The Android implementation must use golden datasets and expected values produced
by the web implementation. Do not begin with a broad visual rewrite and correct
the formulas later.

## Provider and sync strategy

### Strava

- Implement Android Custom Tabs/App Links OAuth callback.
- Exchange authorization codes and refresh tokens through the backend.
- Store refresh/access state only through Android secure storage or an authenticated
  server session.
- Sync activities incrementally, with a full-refresh recovery mode.
- Cache activity summaries and streams in Room.
- Preserve provider IDs, deletion state, and local calibration/renaming state.
- Run stream downloads and FIT uploads as WorkManager jobs with visible progress,
  retry rules, and user-cancelable work.

### Garmin

- Keep the Garmin Personal API integration behind the backend because credentials
  are sensitive and personal API behavior is changing.
- Normalize dailies, sleep, HRV, stress, weight, and downloaded FIT activity data.
- Use one provider adapter and an explicit data-quality/conflict policy.
- Do not silently mix Garmin and Health Connect values for the same metric/date;
  record source and precedence.

### Health Connect

- Use it as one optional Android-native source for:
  - Sleep.
  - Resting and continuous heart rate.
  - HRV.
  - Activity/workout summaries.
  - Steps and weight where supported.
- Request only the data types needed by the active feature.
- Make consent revocable and explain the purpose before the OS permission sheet.
- Add fallback behavior for devices/apps that do not expose a data type.

### Google Sheets

- Use Android Credential Manager/Google Sign-In with least-privilege scopes.
- Keep the Sheets data format and spreadsheet schema stable.
- Perform conflict-safe backup and incremental export.
- The Android app should not embed the Firebase API configuration as a secret,
  and must use the correct Android OAuth client configuration.

### AI coach

- Send the existing normalized coach payload to an authenticated backend.
- Keep Gemini behind the server; never place API keys in the APK.
- Preserve the local rule-based fallback for offline/use-without-Gemini behavior.
- Add payload-size limits, redaction, and provider logs that avoid storing
  unnecessary personal health data.

## Migration and rollout phases

### Phase 0 - Safety, baseline, and decisions

- Secure and rotate exposed provider credentials.
- Remove personal fallback values and live tokens from application defaults.
- Add web-side export/import and backup format.
- Add tests for fitness, readiness, and coach formulas.
- Record current PWA behavior with a smoke-test matrix.
- Decide Android minimum SDK; recommend API 26+ for first release unless project
  requirements demand an older baseline.

Exit criteria:

- No live secrets in source or build resources.
- Core engine fixtures pass in the web app.
- PWA data can be exported deterministically.

### Phase 1 - Android foundation

- Create Gradle project and Compose navigation.
- Implement Room schema and repositories.
- Implement secure settings, profile, goals, and recovery storage.
- Build offline domain state and migration/import.
- Set up WorkManager sync framework.
- Set up backend authenticated API client.

Exit criteria:

- User can install, create a profile, enter recovery data, and restore after
  relaunch with no network dependency.

### Phase 2 - Core native experience

Build in this order:

1. Activities list/detail and search/filter.
2. Recovery and readiness.
3. Fitness CTL/ATL/TSB charts.
4. Performance and goals.
5. Coach.
6. Settings/provider connections.

Use Compose reusable components and tests for ViewModel state transitions.
The native app should first match PWA functionality and data semantics, not
invent unrelated Android-only flows.

### Phase 3 - Provider parity

- Strava OAuth and incremental activity sync.
- Garmin/Health Connect import.
- Google Sheets backup.
- FIT upload and stream sync.
- Background refresh and sync status notifications.
- PWA-to-Android migration/import.

Exit criteria:

- Existing PWA data imports correctly.
- Strava/Garmin/Health Connect data can be distinguished by source.
- Incremental sync survives process and network interruption.

### Phase 4 - Android-specific quality

- Android notifications for sync and coach-plan events.
- Widgets for readiness/fitness summary, if justified.
- Health Connect revocation and data-deletion flows.
- Wear OS or automatic workout capture only after core parity.
- App backup rules and encrypted export.
- Accessibility, TalkBack, dynamic text, foldables, and tablet layout.
- Battery/network-aware sync.
- Play Store privacy, health, and account-deletion disclosures.

### Phase 5 - Stabilization and release

- Internal testing and beta cohort.
- Crash and ANR monitoring.
- Instrumented database migration tests.
- Offline and rate-limit scenarios.
- Provider revocation and expired-token scenarios.
- Play Store staged rollout.
- Keep PWA as fallback until Android telemetry and provider parity are accepted.

## Feature backlog and native implementation notes

The Android version should treat these roadmap items as typed domain features,
not ad hoc UI:

- Goal race details, status, and evidence.
- Race readiness for Sprint/70.3/IRONMAN, run, swim, and bike event types.
- Performance benchmarks with date, source, conditions, confidence, and aging.
- Injury and training availability scheduling.
- Macrocycle/mesocycle phase planning.
- Lap editing and stream recalculation.
- Lap ignore support across all sports.
- Editable stream markers and rolling averages.
- Calibrated zone and pace recalculation.
- Running/cycling/swim selector-driven fitness headings.
- Duplicate/overwrite safety for FIT uploads.
- Dataset/version migration for existing localStorage and Room data.

## Testing strategy

### Unit tests

- Fitness CTL/ATL/TSB and triathlon fitness index.
- Readiness correlation and scoring.
- TSS, zones, pace, cadence, and lap calculations.
- Race readiness and target models.
- PWA JSON import/export.
- OAuth token expiration and refresh decisions.

### Integration tests

- Room migrations and provider sync metadata.
- WorkManager retry/abort behavior.
- Strava activity pagination and stream download.
- Garmin and Health Connect normalization/conflicts.
- Google Sheets backup restore/conflict behavior.
- Backend authorization and provider revocation.

### UI tests

- Compose navigation.
- Activity filtering and detail selection.
- Recovery entry and recalculation.
- Provider consent and disconnect flows.
- Offline and incomplete-data states.

### Validation set

Create fixed sample records from real exported PWA data and compare Android
outputs against web outputs for:

- One 45-day fitness timeline.
- One recovery 7-day rolling window.
- Swim/bike/run TSS samples.
- One lap-calibration scenario.
- One coach recommendation and plan payload.
- A known race-goal readiness case.

## Release and operations

- Separate debug, beta, and production flavors/configuration.
- Define backend API versioning.
- Add structured sync diagnostics with redaction.
- Add account deletion and provider data removal.
- Add export/delete controls for health data.
- Keep provider API quota/rate-limit telemetry.
- Document supported Android and Health Connect versions.
- Monitor crash-free sessions, ANRs, sync success, OAuth failure, and upload
  completion rather than only app usage.

## Recommended decision

Start with **Kotlin + Jetpack Compose + Room + WorkManager**, backed by the existing
Express API for secrets and AI. Port the TypeScript domain engines into Kotlin
with golden fixtures first, because calculation parity is more valuable than an
early visual port.

Do not retain browser-style OAuth or `localStorage` as the Android security model.
The PWA should remain as a stable source for migration and a comparison baseline
until the native app passes provider and calculation parity.
