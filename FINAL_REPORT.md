# Báo Cáo Đánh Giá Kỹ Thuật, Cấu Hình Production & Phương Án Thử Nghiệm Thực Tế Ứng Dụng `epc` (`epc.api` + `epc-app`)

> **Trạng thái kiểm chứng**: Đã hoàn tất đánh giá **chỉ đọc (read-only)** 100%, được xác minh độc lập bởi Gate 1 (`GATE_RESULT.md`) và Gate 2 (`teamwork_reviewer` + `teamwork_challenger` đều đạt **PASS** trên trạng thái cuối cùng).  
> **Nguyên tắc bảo mật**: Toàn bộ thông tin nhạy cảm (connection string, mật khẩu DB, JWT key, secret CI/CD, MinIO/SMTP/Harbor credentials, DSN) đều được ẩn/che theo quy định `CLAUDE.md`.

---

## 1. Hồ Sơ Tài Liệu Chi Tiết Đã Bàn Giao

| Tài liệu | Đường dẫn tuyệt đối | Nội dung chính |
|---|---|---|
| **Báo cáo tổng hợp (tệp này)** | `/Users/gryffindor/.gemini/antigravity/brain/7a4b65d8-82b2-4dd3-86c5-bbf4625cc0f5/scratch/.agents/teamwork/teamwork_orchestrator_1/messages/b47c3161-e8f5-4431-8d41-b96234b749b3/FINAL_REPORT.md` | Tổng hợp R1, R2, R3 và trạng thái nghiệm thu AC1–AC7 |
| **Phân tích Backend (`epc.api`)** | `/Users/gryffindor/.gemini/antigravity/brain/7a4b65d8-82b2-4dd3-86c5-bbf4625cc0f5/scratch/.agents/teamwork/teamwork_orchestrator_1/BACKEND_ANALYSIS.md` | Toàn bộ module, controller (`111` + `4` endpoints), cấu hình `appsettings*`, luồng xử lý Hangfire/SignalR/DB, lỗi tiềm ẩn và đề xuất production |
| **Phân tích Frontend & Native RFID (`epc-app` + `LT-C9082`)** | `/Users/gryffindor/.gemini/antigravity/brain/7a4b65d8-82b2-4dd3-86c5-bbf4625cc0f5/scratch/.agents/teamwork/teamwork_orchestrator_1/FRONTEND_ANALYSIS.md` | Đối chiếu conversation `5916a4e5`, bytecode `.aar`, module Flutter/Kotlin, mapping màn hình–RF, chẩn đoán gốc hai lỗi quét EPC và đề xuất cấu hình/code |
| **Kết quả kiểm tra Read-Only (Gate 1)** | `/Users/gryffindor/.gemini/antigravity/brain/7a4b65d8-82b2-4dd3-86c5-bbf4625cc0f5/scratch/.agents/teamwork/teamwork_orchestrator_1/GATE_RESULT.md` | Bằng chứng chạy lệnh read-only (toolchain, `adb devices`, `.aar`, config parity, offline cache, build/analyze/test, `git status` trước & sau) |
| **Kịch bản thử nghiệm thực tế (R3)** | `/Users/gryffindor/.gemini/antigravity/brain/7a4b65d8-82b2-4dd3-86c5-bbf4625cc0f5/scratch/.agents/teamwork/teamwork_orchestrator_1/PRODUCTION_TEST_PLAN.md` | Thiết kế A/B (Baseline vs Candidate A/B), 5 Test Suites (khoảng cách >60cm, che khuất gọng kim loại, đọc tràn, từng màn hình `epc-app`, đa máy/nhiệt/WiFi/E2E backend), tiêu chí Pass/Fail và quy trình rollback |

---

## 2. Tổng Hợp Kết Quả Theo Yêu Cầu (R1, R2, R3)

### R1. Bối cảnh `5916a4e5-0f6e-49fe-aaf3-6b3a0c381220`, cấu hình hiện tại & luồng tích hợp
1. **Đối chiếu conversation `5916a4e5-0f6e-49fe-aaf3-6b3a0c381220` (`transcript_full.jsonl`, `step_index: 19` & `45`) và `/Users/gryffindor/Desktop/ws/LT-C9082`**:
   - Đã truy xuất đầy đủ bản không cắt xén (`transcript_full.jsonl`) và đối chiếu trực tiếp với `epc-app` + bytecode hai file `.aar` (`rfiddrive-release.aar` `138,670 B` / `SDKVersion="3.22"` / `RfidV2.2.jar` + `UHF_SDK-release.aar` `573,452 B`) và thư mục `LT-C9082` (`rfiddrive-release.aar` `71,798 B` / `rfidV2.1.jar`).
   - **Phát hiện lệch phần cứng/SDK quan trọng**:
     - `epc-app` đang viết cho thiết bị **H105** (phím `292`) và **906** (phím `523`), mở serial `/dev/ttysWK0` (`115200` baud) và bật nguồn bằng `UHFEngine.getEngine().powerOn()` (`MainActivity.kt:26–27, 86–88`, `RfidManager.kt:282, 303–305`). Trong khi đó `LT-C9082` Demo dùng `/dev/ttyHSL0`, `PowerControll`/`OtgUtils`, và `rfidV2.1.jar` cũ hơn (không có `FindEPC`).
     - Các đề xuất cốt lõi từ `5916a4e5` như `SetRegion(3, 29, 7)` (băng tần VN `918.5–922.9 MHz`), `SetRfPower(power | 0x80)` (`Bit7=1` ghi RAM), `SetDRM((byte) 1)`, `GetRFIDTempreture()`, lọc `tag.rssi` (`31..98`) đều **chưa được gọi** trong `RfidManager.kt` (`SetRfPower(power.toByte())` hiện đang ghi EEPROM với `Bit7=0` tại `L582, 713, 1175, 1663`).

2. **Kiến trúc & cấu hình `epc.api` (Backend .NET 7 Clean Architecture)**:
   - `Epc.Api.sln` gồm `Domain`, `Infrastructure`, `Application`, `WebApi` + `Tests/PackingListTests` (22 test in-memory).
   - **111 controller + 4 endpoint mixin**: `Apps/` (37, `[Authorize]`), `Admins/` (45 + 4 `Endpoints/*.cs`, `[Authorize]` + `[RequireScope("admin")]`), `Commons/` (29 file: `ResetDataController` & `EPCReactivateController` đã comment, `SettingController.UpdateVersion` có `[Authorize]`, còn lại **26 controller hoạt động không xác thực** + `SettingController.CheckVersion`, gồm cả `TestDataController`, `SyncController`, `SyncV2Controller`, `StockController`, `RFIDController.Init`, `SaleOrderController` với `//[RequireInternalSecretKey]` bị comment).
   - **Xác minh quyền sở hữu tham số RF**: `SettingCodes.cs`, `SettingController.cs`, `Device.cs`, `Admins/DeviceController.cs` **không lưu và không đẩy bất kỳ tham số RF nào** (`power`, `Q`, `session`, `region`, `rssi`, `DRM`, `scanTime`). 100% cấu hình RF nằm ở `epc-app`.
   - **Sai lệch cấu hình team (`epc.api`)**: `appsetting.Staging.json` & `appsetting.stg.json` viết sai số ít (`appsetting.`) so với `Startup.cs:55` (`appsettings.{envName}.json`) nên bị bỏ qua thầm lặng; cả 4 `docker-compose.{dev,staging,demo,prod}.yml` đều đặt `ASPNETCORE_ENVIRONMENT=Production` và dùng chung router Traefik `epc-api-dev`; `.github/workflows/*.yml` dùng `cat <<EOF >>` (append) dễ làm hỏng JSON; mọi key thiếu trong `appsettings.Production.json` sẽ kế thừa từ `appsettings.json` (`ShowStackTrace: true`, `Swagger:Enable: true`, `Hangfire:Dashboard:Enable: true`, `Identity:BypassUserIds`, `Cors:Origins` có `localhost`).

3. **Kiến trúc & luồng tích hợp `epc-app` (Flutter MVVM + Kotlin Bridge) ↔ `epc.api`**:
   - 3 flavor (`main_dev.dart`, `main_beta.dart`, `main_prod.dart`) khớp `appEnvByTarget` trong `android/app/build.gradle:35–44` (`DEVELOPMENT`, `STAGING`, `PRODUCTION`); iOS (`AppDelegate.swift`) không có native RFID.
   - **Luồng quét đầu-cuối**: Hardware trigger (`292`/`523`) → `RfidManager.kt` (`ReaderHelp.StartRead` / `LocateLoop.FindEPC`) → `EventChannel` (`com.rfid_app/rfid_events`) → `RfidChannel` → `RfidService` → `ScanRfidViewmodel` (`_knownEpcs`) → nhánh **Streaming** (`EpcWorkerIsolate`: debounce **800 ms** [khác `300–500 ms` trong `PROJECT_MAP.md`], chunk **1000 EPC**, `RateLimiter` **5 req/s** → `EpcScanStrategy`) hoặc nhánh **Raw/Summary** (`summarizeEpcsInChunks` / `submitInChunks` 1000 EPC) → `DioClient` (`WifiConnectivityInterceptor` → `RedactingDioLogger` → `DioInterceptor` timeout 2 phút, retry 3x trừ timeout) → `epc.api` (`ScanCount` → `SubmitV2`/`SaveDraftV2` chuyển `HANDLING` + `ObjectProcessing` + `BackgroundJobClient.EnqueueExternal`) → `SignalRService.Send` qua `/hub` (`Clients.All`) → `SignalrService` (`signalr_netcore`, chưa cấu hình `accessTokenFactory`).
   - **Phân bổ Preset thực tế trên màn hình**: `InventoryCountSheetView` là **màn hình duy nhất** dùng `ScanRFIDMode.longRange` (`33 dBm, Q=12, S0`); **8/9 luồng còn lại** (bao gồm cả `EpcDetectionViewmodel` dù doc nói `shortRange`) đều dùng `mediumRange` (`26 dBm, Q=8, S0`); `shortRange` (`2 dBm, Q=1, S0`) có **0 màn hình sử dụng**; `CreateInventoryAdjustmentView` đang chạy route thật với dữ liệu mock (`Bánh xèo`, `Dầu ăn`) và không gọi API.

---

### R2. Nguyên nhân gốc hai trường hợp quét lỗi & các rủi ro chưa được ghi nhận

1. **Trường hợp 1 — Điều kiện lý tưởng (EPC không chồng lấn), khoảng cách > 60 cm không quét được**:
   - **Thiếu `SetRegion` trong `RfidManager.kt`**: `connect()` không bao giờ gọi `SetRegion(...)`. Nếu module đang giữ mặc định EU (`865–868 MHz`) hoặc US hopping 50 kênh (`902–928 MHz`) thay vì băng tần VN (`918.5–922.9 MHz`, `SetRegion(3, 29, 7)`), độ lệch cộng hưởng với tem gọng kính khiến tầm đọc lý tưởng rơi xuống `< 40–60 cm`.
   - **Link budget tem cờ (flag-tag) kính mắt & mặc định `26 dBm`**: Tem gọng kính nhỏ suy hao 40–60% so với tem may mặc; ở `26 dBm` (`8/9` màn hình) so với `33 dBm` (giảm 7 dB ≈ giảm 2.24x tầm đọc lý tưởng), kết hợp lệch phân cực 90° hoặc tem gập sát gọng sẽ mất đọc ngay ngoài 60 cm.
   - **Lỗi cấu hình & phần cứng**: `ReaderHelp.<init>()` đặt `ScanTime = 50` (5.0 s); `RfidService.applyConfig()` gửi 5 MethodChannel tuần tự không nguyên tử; `RfidManager.setPower()` bỏ qua mã lỗi trả về của `SetRfPower`; `setQValue`/`setSession` thiếu `operationLock`; nếu chạy trên `LT-C9082`, khác biệt `/dev/ttysWK0` vs `/dev/ttyHSL0`, `UHFEngine` vs `PowerControll`, keycode `292/523` sẽ gây lỗi khởi tạo hoặc không nhận trigger.

2. **Trường hợp 2 — Điều kiện bình thường (EPC bị che một phần/hoàn toàn), đưa máy sát vẫn không quét được đến khi sắp xếp lại**:
   - **Cơ chế khóa `Target = A` + đói tem (tag starvation) ở `S0` (chứng minh từ bytecode `ReaderHelp.ReadRfid()`)**:
     - `RfidConfig` ép `session: 0` (`S0`) ở cả 3 preset (`rfid_config.dart:24–71`). Trong `S0`, các tem bên ngoài (SNR mạnh) tự reset `B -> A` ngay khi mất sóng giữa các lượt và chiếm hết khe thời gian mỗi vòng Inventory, làm tem bị che bên trong (SNR yếu) bị đói khe liên tục dù đưa máy lại sát.
     - **Giải thích nguyên nhân team từng gặp khựng 0.7–1.4s khi thử `S1`/`S2` (`rfid_config.dart:40–62`)**: Bytecode `ReaderHelp.ReadRfid()` (offset `6–25`) **cố định `this.Target = 0` (`A`)** khi `Session == 0 || 1` (nên `S1` không bao giờ lật sang `B`), và khi `Session == 2/3` (offset `1840–1919`) chỉ lật `Target A <-> B` sau **`NoCardCOunt > 1`** (tức **2 vòng liên tiếp 0 tem** với `ScanTime` mặc định `50` = 5.0 s!). Trong khi đó với `ModuleType == 2`, `StartRead()` có chế độ auto-session `251..254`.
   - **Lệch `Q` cố định (`Q=12` = 4,096 slots / `Q=8` = 256 slots) so với mật độ khay**: Với 10–30 kính trong khay gần, `Q=12` lãng phí >99% slot trống, làm chậm tốc độ quay vòng giữa các góc quét.
   - **Vật lý RF trường gần (near-field) trên gọng kim loại/titanium ở `26–33 dBm`**: Đưa ăng-ten phân cực tuyến tính lại sát `5–15 cm` theo **cùng góc** với gọng kim loại xếp song song gây suy giảm cộng hưởng `S11` (detuning), điểm chết sóng đứng đa đường (`λ/4 ≈ 8.1 cm`, `λ/2 ≈ 16.3 cm` tại 920 MHz) và bão hòa bộ thu (self-jammer) — chỉ thoát khỏi điểm null khi xoay/sắp xếp lại gọng kính.

3. **Các rủi ro tiềm ẩn đầu-cuối chưa được ghi nhận**:
   - **Native/Hardware**: Mòn EEPROM (`SetRfPower(power.toByte())` `Bit7=0` ở 4 vị trí); thiếu `SetDRM(1)` khi nhiều PDA quét cùng kho; thiếu `GetRFIDTempreture()`; `LocateLoop` gọi `FindEPC()` đồng thời không đồng bộ trên `BaseReader` (nên không được gọi `setPower()` từ ngoài trong lúc đang locate); lỗi rò `targetEpc` khi thoát `EpcDetectionViewmodel.cleanup()` lúc mất kết nối (`L567–569` + `RfidManager.kt:71, 592`).
   - **Flutter**: Race condition `EpcWorkerManager.initialize()` (`_sendPort == null` làm rớt EPC nhưng `_pendingApiCount > 0` kẹt vĩnh viễn nút "Ghi nhận"); `RateLimiter` trong `EpcWorkerIsolate` return sớm không đặt lại `batchTimer`; thiếu `flush()` khi nhả trigger; `WifiConnectivityInterceptor` treo vô thời hạn khi roam WiFi (không có hàng đợi offline); `SignalrService` thiếu `accessTokenFactory`.
   - **Backend (`epc.api`)**: Lỗi race `[Transactional]` bọc `HANDLING` + `ObjectProcessing` + `BackgroundJobClient.EnqueueExternal` (0 ms trên V2 có thể đọc trước khi HTTP commit, khóa vĩnh viễn phiếu ở `HANDLING`; 12 job cũ còn `Task.Delay(10000)`); khóa đơn luồng `HANDLING` chặn nhiều PDA hoặc chunked submit đồng thời; `NormalizeEpcList` dùng `Ordinal` không `Trim/ToUpper`; truy vấn `Contains` không chunk; `ScanCount` của `InboundDelivery`/`StockTransferOrder` tự động mutate DB (`ApplyAutoFix...`); `SignalHub` `/hub` không auth và broadcast `Clients.All`; `ParentProductSite` thiếu `UsePostgresXminConcurrency()`; `26` controller `Commons/` mở công khai.

4. **Tổng hợp đề xuất cấu hình Production (chi tiết trong `BACKEND_ANALYSIS.md` §4.3 & `FRONTEND_ANALYSIS.md` §5)**:
   - **Backend Config/Infra (0 sửa code)**: Ép `ShowStackTrace=false`, `Swagger:Enable=false`, `Hangfire:Dashboard:Enable=false`, `Migration:ApplyOnStartup=false`, `Identity:BypassUserIds=[]`, `Cors:Origins` hẹp, `InternalSecretKey` mạnh trong `ENV_PROD_RFID`; đổi `>>` sang `>` trong `.github/workflows/*.yml`; tách tên router Traefik từng môi trường; đổi `appsetting.{Staging,stg}.json` thành `appsettings.*`; seed `APP_ENV=PRODUCTION` trước khi rollout.
   - **RF & Native Config**: Gọi `SetRegion(3, 29, 7)` lúc `connect()`; đổi `SetRfPower((power | 0x80).toByte())` (`Bit7=1`) + kiểm tra return code; thêm `SetDRM`, hạ `ScanTime` từ `50` xuống `10–20`, dùng `S2` Dual-Target (`252..254` hoặc `ScanTime=10..15`) hoặc `BaseReader.Inventory_G2` tùy biến cho khay che khuất, gộp `applyConfig()` nguyên tử dưới `operationLock`, và phân tầng công suất theo nghiệp vụ (`14–18 dBm` bàn SKU, `24–26 dBm` nhận hàng `Q=6`, `27–30 dBm` DC / `22–26 dBm` cửa hàng kiểm kê `Q=7–8`, `18–22 dBm` xuất huỷ/lô, `28 -> 20 -> 14 dBm` tuần tự bên trong `LocateLoop`).

---

### R3. Kiểm chứng Read-Only & Phương án Thử nghiệm Thực tế

1. **Bằng chứng kiểm tra Read-Only (`GATE_RESULT.md`)**:
   - **Tính nguyên vẹn mã nguồn**: `git -C epc.api status -sb` (`## main...origin/main [behind 2]`, `?? .codegraph/`, `diff --stat` rỗng) và `git -C epc-app status -sb` (`## main...origin/main`, `?? .codegraph/`, `diff --stat` rỗng) trước và sau toàn bộ quá trình đều **không có bất kỳ thay đổi nào**.
   - **Toolchain & Môi trường thực thi**: Host hiện có `.NET 9.0.319` (thiếu `net7.0` SDK/runtime cho `epc.api`), `Flutter 3.35.4 / Dart 3.9.2`, thiếu JDK/JRE (`java -version` exit 1, thiếu `gradlew` và `~/.gradle/caches`), `adb devices` có **0 thiết bị PDA kết nối**, `docker ps` không có container `epc`/`local-stack` đang chạy, và workspace chưa restore (`obj/project.assets.json`, `.dart_tool/package_config.json`, `pubspec.lock` đều vắng).
   - **Kết quả chạy lệnh không ghi workspace**: `flutter analyze --no-pub` (exit `1`, `16599 issues` do thiếu `.dart_tool/package_config.json`), `dotnet build Tests/PackingListTests/PackingListTests.csproj --no-restore --artifacts-path <scratch>` & `dotnet build Epc.Api.sln --no-restore --artifacts-path <scratch>` (exit `1`, `NETSDK1004` thiếu `project.assets.json` + `NETSDK1138` `net7.0` EOL). Đã kiểm tra read-only `Tests/PackingListTests/Program.cs` (791 dòng, 22 test in-memory an toàn) và `epc-app` có `0` Dart test + `1` Kotlin test (`LocateLoopTest.kt`, 15 test).
   - **So sánh nhị phân `.aar` & đối khớp cấu hình**: Xác minh chính xác SHA-256, nội dung JAR/SO giữa `epc-app` (`rfiddrive-release.aar` `135K` + `UHF_SDK-release.aar` `560K`) và `LT-C9082` (`rfiddrive-release.aar` `70K`), cùng đối khớp `Startup.cs` vs `appsetting*.json` và `build.gradle` `appEnvByTarget` vs `EnvConfig`.

2. **Kịch bản thử nghiệm thực tế (`PRODUCTION_TEST_PLAN.md`)**:
   - Đã thiết kế đầy đủ **5 Test Suites (A/B Baseline vs Candidate A/B)** với cảnh báo an toàn dữ liệu (chỉ quét Baseline trên `InventoryCountSheetView` không bấm `Submit` hoặc `ScanView`, tuyệt đối không quét trên `GoodsTransfer`/`ReceiveGoods` vì `ScanCount` tự ghi DB), kèm lưu/khôi phục EEPROM `SetRegion` khi rollback, hướng dẫn đo Logcat/Talker/Sentry/Hangfire/DB và 5 cổng tiêu chí Đạt/Không đạt định lượng (`RF-1`..`E2E-5`).

---

## 3. Bảng Đối Chiếu Acceptance Criteria

| Tiêu chí nghiệm thu (AC) | Trạng thái | Bằng chứng xác minh |
|---|---|---|
| **AC1**: Tổng hợp & đối chiếu `5916a4e5-0f6e-49fe-aaf3-6b3a0c381220` với mã nguồn | **Đạt** | `FRONTEND_ANALYSIS.md` §1–§2 (`transcript_full.jsonl` `step_index: 19, 45` đối chiếu `RfidManager.kt`, `rfid_config.dart`, `.aar` & `LT-C9082`) |
| **AC2**: Liệt kê toàn bộ module BE/FE, cấu hình team & luồng tích hợp kèm đường dẫn/symbol/giá trị | **Đạt** | `BACKEND_ANALYSIS.md` §1–§3 & `FRONTEND_ANALYSIS.md` §3 |
| **AC3**: Mọi đề xuất cấu hình production trích dẫn mã nguồn & lý do kỹ thuật | **Đạt** | `BACKEND_ANALYSIS.md` §4.3 & `FRONTEND_ANALYSIS.md` §5 |
| **AC4**: Bao phủ 2 trường hợp lỗi quét EPC & các rủi ro tiềm ẩn khác | **Đạt** | `FRONTEND_ANALYSIS.md` §4 & `BACKEND_ANALYSIS.md` §4.1–§4.2 |
| **AC5**: Có bằng chứng chạy kiểm tra/thử nghiệm read-only (lệnh & kết quả) | **Đạt** | `GATE_RESULT.md` §1–§5 (lệnh, exit code, output thực tế & blocker xác minh) |
| **AC6**: Kịch bản thử nghiệm thực tế chi tiết (thông số, điều kiện, đo đạc, Pass/Fail) | **Đạt** | `PRODUCTION_TEST_PLAN.md` §1–§4 |
| **AC7**: Mã nguồn trong thư mục làm việc không bị chỉnh sửa | **Đạt** | `git status -sb` & `diff --stat` xác nhận sạch ở cả `epc.api` và `epc-app` |
