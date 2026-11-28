# android-client

Android TV and mobile clients for the [stoganet](https://github.com/stoganet/stoganet) API.

- `:core`: data layer shared by both apps
- `:tv`: Android TV app (`com.stoganet.tv`)
- `:mobile`: phone and tablet app (`com.stoganet.mobile`)

## Build

```bash
./gradlew :tv:installDebug
./gradlew :mobile:installDebug
./gradlew :core:testDebugUnitTest :tv:testDebugUnitTest
./gradlew detekt
```

## API base URL

Release builds use `https://api.stoganet.com/`. Debug builds use the `apiBaseUrl` Gradle property, then the `API_BASE_URL` environment variable, then `http://10.0.2.2:8080/` (stoganet on the emulator's host).

After copying `openapi/openapi.yaml` from stoganet, run `./gradlew :core:openApiGenerate`.
