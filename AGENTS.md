# android-client

Android TV and mobile apps for Stoganet. Kotlin + Compose, modules `:core` (data, shared), `:tv` and `:mobile` (separate apps). Follows `~/.agents/stacks/android-mvi.md`.

## Rules

- All network calls go to the stoganet API (`https://api.stoganet.com`), never to Jellyfin directly.
- `openapi/openapi.yaml` is a copy of stoganet's `api/openapi.yaml`. Copy it over, then `./gradlew :core:openApiGenerate`. Never edit `core/build/generated/`.
- `refreshTokens` must call `markAsRefreshTokenRequest()`, or a 401 on refresh loops forever. `sendWithoutRequest` stays scoped to the API host.
- Tokens are read and written only through `TokenStore`.
- Never block the main thread with `runBlocking`, including in ViewModel `initializer {}` blocks.
- Every interactive TV element sets `contentDescription` through `Modifier.semantics`.
- User-visible text lives in `res/values/strings.xml`.
- No telemetry, crash reporting or analytics.
- `tv/src/main/AndroidManifest.xml` keeps `LEANBACK_LAUNCHER`, the leanback `uses-feature`, the banner and `allowBackup="false"`.
- R8 keep rules for `:core` live only in `core/consumer-rules.pro`.

## Commands

```bash
./gradlew :core:testDebugUnitTest :tv:testDebugUnitTest
./gradlew detekt
./gradlew :tv:installDebug
```
