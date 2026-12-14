# Fomo · Android weather forecasts

Fomo displays current conditions and hourly forecasts. The app keeps local weather data in Room so the forecast screen can reuse saved observations when connectivity changes.

[Android module](app/) · [Unit tests](app/src/test/) · [Operations](docs/operations/) · [Architecture notes](docs/upgrade/)

## 1. Prerequisites

- **Java Development Kit (JDK)**: OpenJDK 17 LTS (Microsoft OpenJDK 17 or Eclipse Temurin recommended).
- **Android SDK**: API Level 34 Platform with Build Tools 34.0.0.
- **Gradle**: 8.9 (included via Gradle Wrapper).

---

## 2. Local Setup & Environment

Ensure `JAVA_HOME` and `ANDROID_HOME` are configured in your development environment:

```powershell
# Windows PowerShell
$env:JAVA_HOME = "C:\Program Files\Microsoft\jdk-17.0.21.21-hotspot"
$env:ANDROID_HOME = "C:\Users\<username>\AppData\Local\Android\Sdk"
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
```

To configure the Android SDK directory for Gradle, create `local.properties` in the project root:

```properties
sdk.dir=C:\\Users\\<username>\\AppData\\Local\\Android\\Sdk
```

---

## 3. Development Commands

### Build Debug APK
```bash
./gradlew assembleDebug
```
The compiled APK will be located at:
`app/build/outputs/apk/debug/app-debug.apk`

### Run Unit Tests
```bash
./gradlew testDebugUnitTest
```

### Run Android Lint
```bash
./gradlew lintDebug
```

---

## 4. How a forecast reaches the screen

1. [MainActivity](app/src/main/java/com/example/fomo/ui/main/MainActivity.java) renders the forecast and handles user interaction.
2. [WeatherViewModel](app/src/main/java/com/example/fomo/ui/viewmodel/WeatherViewModel.java) coordinates requests through the [weather repository interface](app/src/main/java/com/example/fomo/domain/repository/WeatherRepository.java).
3. [OfflineFirstWeatherRepository](app/src/main/java/com/example/fomo/data/repository/OfflineFirstWeatherRepository.java) coordinates cached and remote weather data. [FomoDatabase](app/src/main/java/com/example/fomo/data/local/database/FomoDatabase.java) defines the Room database.

For a manual check, open a forecast while online. Revisit the same location offline, then reconnect and check that the screen refreshes. Test a location with no cached forecast separately.
