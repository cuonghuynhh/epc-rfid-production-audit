# GATE_RESULT.md — Phase 3A Read-Only Environment, Build, Test & Config Parity Verification

- **Executed by**: Milestone 3 (Read-Only Environment Verifier & Empirical Test Plan Designer)
- **Window (UTC)**: `2026-12-17T06:36:45Z` – `2026-12-17T06:37:46Z`
- **Workspace**: `/Users/gryffindor/Desktop/antigra_conversation/dashboard_hmk` (`epc.api`, `epc-app`, `local-stack`) and `/Users/gryffindor/Desktop/ws/LT-C9082`
- **Read-Only Invariant**: **PASSED** — Zero tracked or untracked files created, modified, or deleted in `epc.api`, `epc-app`, `local-stack`, or `LT-C9082`.
- **Overall Gate Verdict (Read-Only Verification)**: **ENVIRONMENT BLOCKED FOR EXECUTABLE BUILD/TEST & HARDWARE RUNS** (all static, binary, cache, toolchain, device, and config-parity checks executed cleanly; compile/unit-test/device runs are unexecutable under strict read-only workspace constraints without prior offline restore/JDK/SDK/device).

---

## 1. Git Baseline & Cleanliness (Pre-Check)

**Timestamp**: `2026-12-17T06:36:45Z`

| Command | Exit Code | Observed Output |
|---|---:|---|
| `git -C /Users/gryffindor/Desktop/antigra_conversation/dashboard_hmk/epc.api status -sb` | `0` | `## main...origin/main [behind 2]` / `?? .codegraph/` |
| `git -C /Users/gryffindor/Desktop/antigra_conversation/dashboard_hmk/epc.api log -1 --oneline` | `0` | `f1343113 (HEAD -> main, origin/RFID-840/feature/sync-stocktransfer-to-pos) Merge pull request #671 from eggstech/hotfix-sync-sale-order` |
| `git -C /Users/gryffindor/Desktop/antigra_conversation/dashboard_hmk/epc-app status -sb` | `0` | `## main...origin/main` / `?? .codegraph/` |
| `git -C /Users/gryffindor/Desktop/antigra_conversation/dashboard_hmk/epc-app log -1 --oneline` | `0` | `575e962 (HEAD -> main, origin/main, origin/HEAD) Merge pull request #154 from eggstech/RFID-766/feature/update_field_warehouseid_for_stock_get_page` |
| `git -C /Users/gryffindor/Desktop/antigra_conversation/dashboard_hmk/local-stack status -sb` | `128` | `fatal: not a git repository (or any of the parent directories): .git` |

---

## 2. Toolchain, Hardware Device & Container Inventory

| Command | Exit Code | Observed Output Summary | Operational Implication |
|---|---:|---|---|
| `dotnet --version` | `0` | `9.0.319` | Only .NET 9 SDK installed; `epc.api` (`Epc.Api.sln`, `Application.csproj`, `PackingListTests.csproj`) targets `net7.0`. |
| `dotnet --list-sdks` / `dotnet --list-runtimes` | `0` | SDK `9.0.319`; Runtimes `Microsoft.AspNetCore.App 9.0.21`, `Microsoft.NETCore.App 9.0.21` | No `net7.0` SDK or runtime present on host. |
| `/Users/gryffindor/development/flutter/bin/flutter --version` | `0` | `Flutter 3.35.4 • channel stable`, `Engine • hash feee8ee8fb...`, `Tools • Dart 3.9.2 • DevTools 2.48.0` | Compatible with `epc-app/pubspec.yaml` (`sdk: '>=3.4.3 <4.0.0'`). |
| `java -version` | `1` (from `/usr/bin/java` shim) | `Unable to locate a Java Runtime.` | No JDK/JRE installed (`/usr/libexec/java_home -V` and `/Library/Java/JavaVirtualMachines` empty; `javap` not present on host). |
| `which adb && adb devices` | `0` | `/opt/homebrew/bin/adb`; daemon started at `tcp:5037`; `List of devices attached` (0 devices) | **No physical PDA (H105 / 906 / LT-C9082) attached** — live RF/hardware testing cannot run in this environment. |
| `docker ps` | `0` | 2 unrelated Postgres containers running (`rocky2712-pg` on `:55433`, `umedia-pg` on `:55432`) | Neither `epc.api` nor `local-stack` containers are running. |

---

## 3. Offline Cache, Test Inventory & Non-Mutating Build/Static Checks

### 3.1 Offline Cache Pre-Check

| Path | Status | Detail |
|---|---|---|
| `epc.api/Src/WebApi/obj/project.assets.json` | **MISSING** | Repo not restored. |
| `epc.api/Tests/PackingListTests/obj/project.assets.json` | **MISSING** | Repo not restored. |
| `~/.nuget/packages` | **EXISTS** | 366 package directories cached globally. |
| `epc-app/.dart_tool/package_config.json` | **MISSING** | `flutter pub get` not run in workspace. |
| `epc-app/pubspec.lock` | **MISSING** | Lockfile not present in workspace. |
| `~/.pub-cache` | **EXISTS** | 343 packages cached in `~/.pub-cache/hosted/pub.dev`. |
| `epc-app/android/.gradle` | **MISSING** | No project Gradle cache. |
| `epc-app/android/gradlew*` | **MISSING** | Gradle wrapper script not generated in `epc-app/android/`. |
| `~/.gradle/caches` | **MISSING** | No global Gradle cache. |

### 3.2 Test Inventory Inspection

1. **`epc.api/Tests/PackingListTests/Program.cs`** (791 lines, 22 test cases `TC01`–`TC22`):
   - **Purely in-memory**: Uses `ClosedXML.Excel` (`XLWorkbook`, `MemoryStream`) and `new PackingListService(null!)`; zero database, network, or disk writes.
   - **Project file**: `PackingListTests.csproj` targets `net7.0` (`OutputType: Exe`) referencing `..\..\Src\Application\Application.csproj` (which also targets `net7.0` and references `Domain.csproj`, `MiniExcel`, `Minio`, `Npgsql`, `MassTransit.RabbitMQ`, `Fody`, `LazopSdk.dll`, etc., plus `Directory.Build.props` `StyleCop.Analyzers`).
2. **`epc-app/test/`**: **MISSING** — 0 Dart unit/widget/integration tests exist in `epc-app`.
3. **`epc-app/android/app/src/test/kotlin/com/example/rfid_app/LocateLoopTest.kt`** (220 lines, 15 JUnit4 `@Test` methods):
   - Pure JVM unit tests for `LocateLoop` (hit/miss reporting, probe-after-10-misses, dead-reader stop, miss round padding, `toLocatableEpc` validation).
   - `build.gradle` L123 notes `./gradlew :app:testDebugUnitTest`, but `gradlew`, JDK 17 (`compileOptions.sourceCompatibility = JavaVersion.VERSION_17`), and `~/.gradle/caches` are all absent.

### 3.3 Executed Non-Mutating Build & Static Checks

| Check | Command | Exit Code | Observed Output & Root Cause |
|---|---|---:|---|
| Flutter static analysis (`--no-pub`) | `cd epc-app && /Users/gryffindor/development/flutter/bin/flutter analyze --no-pub` | `1` | `16599 issues found. (ran in 3.7s)` — fails with `include_file_not_found` (`package:flutter_lints/flutter.yaml`) and `uri_does_not_exist` (even `dart:ui` / `package:flutter/*`) because `epc-app/.dart_tool/package_config.json` is missing and `flutter pub get` is forbidden under the read-only invariant. |
| `PackingListTests` build (`--no-restore`, out-of-repo artifacts) | `dotnet build epc.api/Tests/PackingListTests/PackingListTests.csproj --no-restore --artifacts-path <scratch>/dotnet_artifacts` | `1` | Warning `NETSDK1138` (`net7.0` EOL); Error `NETSDK1004: Assets file '.../obj/PackingListTests/project.assets.json' not found. Run a NuGet package restore to generate this file.` (0.31s). |
| `Epc.Api.sln` build (`--no-restore`, out-of-repo artifacts) | `dotnet build epc.api/Epc.Api.sln --no-restore --artifacts-path <scratch>/dotnet_artifacts` | `1` | Warning `NETSDK1138` (`net7.0` EOL); Error `NETSDK1004` on all 4 projects (`Domain`, `Infrastructure`, `Application`, `WebApi`) due to missing `project.assets.json` (0.67s). |
| `LocateLoopTest.kt` JVM test | *(not runnable)* | N/A | Blocked: `java` runtime / JDK 17 missing, `epc-app/android/gradlew` missing, `~/.gradle/caches` missing. |

---

## 4. Read-Only `.aar` Binary & Config Parity Checks

### 4.1 `.aar` Binary Comparison (`epc-app/android/app/libs/` vs `LT-C9082`)

Inspection via `ls -lh`, `shasum -a 256`, `unzip -l`, and Python `zipfile` read-only stream inspection (no repo writes; `javap` unavailable because no JDK is installed):

| Artifact | Size | SHA-256 (prefix) | Embedded JARs & Top-Level Classes | Native `.so` Libraries |
|---|---:|---|---|---|
| `epc-app/android/app/libs/rfiddrive-release.aar` | `135K` (`138,670 B` ZIP; `223,846 B` uncompressed) | `b6d97960...` | `classes.jar` (`71,088 B`, 8 classes: `com/iflytek/rfiddrive/BuildConfig`, `com/rfid/serialport/{SerialPort,SerialPortFinder}`, `com/rfid/trans/{BaseReader,MaskClass,MessageTran,OtgUtils,ReaderHelp}`); `libs/RfidV2.2.jar` (`2,877 B`, 5 classes: `CReader`, `RFIDLogCallBack`, `ReadTag`, `ReaderParameter`, `TagCallback`); `libs/platform_sdk_rr_v3.1.221124.jar` (`40,060 B`, 18 classes under `android/device/*`) | `libserial_port.so` (`arm64-v8a`: `9,920 B`; `armeabi`: `13,792 B`; `armeabi-v7a`: `13,792 B`) |
| `/Users/gryffindor/Desktop/ws/LT-C9082/English/UHF/SDK/rfiddrive-release.aar` | `70K` (`71,798 B` ZIP; `160,519 B` uncompressed) | `5fdc11d8...` | `classes.jar` (`37,641 B`, 6 classes: lacks `MaskClass` and `OtgUtils`); `libs/rfidV2.1.jar` (`3,104 B`, 5 classes); **no** `platform_sdk_rr_v3.1.221124.jar` | `libserial_port.so` (identical byte sizes: `9,920 B` / `13,792 B` / `13,792 B`) |
| `epc-app/android/app/libs/UHF_SDK-release.aar` | `560K` (`573,452 B` ZIP; `1,107,856 B` uncompressed) | `8b4cf28e...` | `classes.jar` (`178,405 B`, 73 classes: `com/pda/uhf/*` incl. `UHFEngine`, `FastInventoryThread`, `NormalInventoryThread`, `InventoryParams`, `com/uhf/api/cls/*` R2000 APIs); `libs/Module_Android_Power.jar` (`53,295 B`, 23 classes); `libs/powercntrl.jar` (`1,359 B`, 2 classes) | `arm64-v8a`: `libAndroid_commdkg.so`, `libModuleAPIJni.so` (`497,560 B`), `libnative-lib.so`, `libpowercntrl.so`; `armeabi-v7a`: `libAndroid_commdkg.so`, `libModuleAPIJni.so` (`321,164 B`) |

**Key binary finding**: `epc-app` bundles a **newer/larger** `rfiddrive-release.aar` (`135K`, `RfidV2.2.jar` + `MaskClass` + `OtgUtils` + `platform_sdk_rr_v3.1.221124.jar`) than the `LT-C9082` reference SDK (`70K`, `rfidV2.1.jar`), alongside `UHF_SDK-release.aar` (`560K`, used for `UHFEngine.getEngine().powerOn()`).

### 4.2 Config Parity Checks (Non-Secret)

1. **`epc.api` Appsettings filenames vs `Startup.cs` vs `DockerComposes/`**:
   - **On disk (`epc.api/Src/Domain/Appsettings/`)**:
     - `appsettings.json` (plural, `2,807 B`)
     - `appsettings.PosLocal.json` (plural, `2,987 B`)
     - `appsetting.Staging.json` (**singular `appsetting.`**, `2,490 B`)
     - `appsetting.stg.json` (**singular `appsetting.`**, `2,403 B`)
     - `appsettings.Production.json` is **absent** from the repo.
   - **`epc.api/Src/WebApi/Startup.cs` L49–59 (`LoadConfiguration`)**:
     - Reads `ASPNETCORE_ENVIRONMENT` and loads `Path.Combine("Appsettings", "appsettings.json")` (`optional: true`) and `Path.Combine("Appsettings", $"appsettings.{envName}.json")` (`optional: true`, **plural `appsettings.`**).
   - **`epc.api/DockerComposes/docker-compose.{dev,staging,demo,prod}.yml`**:
     - All 4 compose files set `ASPNETCORE_ENVIRONMENT=Production` and bind-mount `../Src/Domain/Appsettings/appsettings.Production.json:/app/Appsettings/appsettings.Production.json` (external to git, with per-environment host labels `<redacted-dev-host>`, `<redacted-stg-host>`, `<redacted-demo-host>`, `<redacted-prod-host>`).
   - **Mismatch risk**: If `ASPNETCORE_ENVIRONMENT` is set to `Staging` or `stg` without an external `appsettings.<env>.json` mount, `Startup.cs` L55 silently skips both `appsetting.Staging.json` and `appsetting.stg.json` due to the singular-vs-plural filename typo (`appsetting.` vs `appsettings.`).
2. **`epc-app` Flavor / Manifest / Dart `EnvConfig` Parity**:
   - **`epc-app/android/app/build.gradle` L35–53 & L80 (`appEnvByTarget`)**:
     - `main_prod.dart` -> `"PRODUCTION"`
     - `main_dev.dart` -> `"DEVELOPMENT"`
     - `main_beta.dart` -> `"STAGING"`
     - Injected into `AndroidManifest.xml` L45–47 (`com.eggstech.rfid.app.APP_ENV` = `${appEnvCode}`). Release builds (`:app:assembleRelease`) fail fast if `appEnvCode == "UNKNOWN"`.
   - **`epc-app/lib/main_{dev,beta,prod}.dart` + `lib/config/app_config.dart` L44–76 (`EnvConfig.envCode`)**:
     - `main_prod.dart` -> `EnvConfig.production()` (`EnvType.PROD`) -> `envCode = 'PRODUCTION'` (**matches** `build.gradle`).
     - `main_dev.dart` -> `EnvConfig.dev()` (`EnvType.DEV`) -> `envCode = 'DEVELOPMENT'` (**matches** `build.gradle`).
     - `main_beta.dart` -> `EnvConfig.beta()` (`EnvType.BETA`) -> `envCode = 'STAGING'` (**matches** `build.gradle`).
     - *Observed URL parity note (endpoints redacted)*: In `app_config.dart` L62–68, `EnvConfig.beta()` sets `baseUrlAuthClient` and `baseUrlRestClient` to staging hosts while `baseUrlNotificationClient` and `baseUrlStorageClient` point to the same `<dev-notification-host>` / `<dev-storage-host>` as `EnvConfig.dev()`.

---

## 5. Post-Check Git Cleanliness

**Timestamp**: `2026-12-17T06:37:46Z`

| Command | Exit Code | Observed Output |
|---|---:|---|
| `git -C /Users/gryffindor/Desktop/antigra_conversation/dashboard_hmk/epc.api status -sb` | `0` | `## main...origin/main [behind 2]` / `?? .codegraph/` |
| `git -C /Users/gryffindor/Desktop/antigra_conversation/dashboard_hmk/epc.api diff --stat` | `0` | *(empty — 0 modified files)* |
| `git -C /Users/gryffindor/Desktop/antigra_conversation/dashboard_hmk/epc-app status -sb` | `0` | `## main...origin/main` / `?? .codegraph/` |
| `git -C /Users/gryffindor/Desktop/antigra_conversation/dashboard_hmk/epc-app diff --stat` | `0` | *(empty — 0 modified files)* |

---

## Addendum — Đồng bộ nhánh `development` của `epc-app` (`8a179f5`, PR #156)

- **Lệnh kiểm chứng**:
  - `git -C epc-app fetch origin` → `origin/development` ở commit **`8a179f5`** (so với `main` `575e962`, gồm 10 commit với PR `#156` `RFID-845/feature/improve_scan_epc` và PR `#155`).
  - `git -C epc-app checkout -B development origin/development` → `git status -sb`: `## development...origin/development` (`?? .codegraph/`, 0 file sửa đổi).
- **Kiểm kê Test trên `epc-app` (`8a179f5`)**:
  - **Android Kotlin Unit Tests (`9` file)**: `LocateLoopTest.kt` + 8 file mới trong PR `#156` (`EmptySessionProbeTest.kt`, `HidServiceHandoffTest.kt`, `ReadThreadWatchTest.kt`, `RfPowerPolicyTest.kt`, `SdkReadThreadTest.kt`, `SdkSoundThreadTest.kt`, `TagBatcherTest.kt`, `TriggerSessionGateTest.kt`).
  - **Flutter Dart Unit Tests (`4` file mới trong PR `#156`)**: `test/core/rfid/rfid_channel_test.dart`, `test/core/rfid/rfid_connection_controller_test.dart`, `test/core/rfid/scan_recovery_test.dart`, `test/presentation/viewmodels/epc_list_new_viewmodel_expected_tab_test.dart`.
- **Xác minh grep RF SDK calls trên `8a179f5`**:
  - `SetRegion`: **0** lời gọi trong `android/app/src/main/`.
  - `SetDRM`: **0** lời gọi trong `android/app/src/main/`.
  - `ScanTime`: **0** lời gọi trong `android/app/src/main/`.
  - `SetRfPower`: `RfidManager.kt:1201` (`reader.SetRfPower(power.toByte())`, vẫn `Bit7 = 0`).
  - `lib/core/rfid/rfid_config.dart`: **0 dòng thay đổi** so với `575e962`.
