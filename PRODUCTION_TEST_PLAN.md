# KẾ HOẠCH KIỂM THỬ THỰC TẾ & NGHIỆM THU TIỀN PRODUCTION (`epc`: `epc-app` + `epc.api`)

> **Phiên bản Baseline đối chiếu**: `epc-app` nhánh **`development`** commit **`8a179f5`** (PR `#156`).  
> **Điểm thuận lợi sẵn có trên Baseline `8a179f5`**: `RfidManager.kt` đã có sẵn **`readReaderInfo()` trả về `band` + `power` thực tế** (`L1346–1368`), **`RfPowerPolicy` log mức yêu cầu vs mức đọc lại** (`L1218`), và **`logSessionSummary()` log đầy đủ `lượt đọc`, `EPC duy nhất`, `thời gian`, `EPC đầu`, `EPC mới cuối`** (`L1833–1845`) — rất thuận tiện để đo Baseline ngay qua `adb logcat -s RfidManager` trước khi build Candidate A/B!  
> **Phạm vi & Ràng buộc chỉ đọc (`GATE_RESULT.md`)**:  
> - Tại thời điểm đánh giá (`2026-12-17T06:37:46Z`), môi trường hiện tại **không có máy PDA vật lý** (`adb devices` = 0 thiết bị), **không có .NET 7 runtime/SDK** (chỉ có `.NET 9.0.319`), **không có JDK 17 / Gradle cache**, và **không có container `epc.api` / `local-stack` đang chạy** (`GATE_RESULT.md` §2–§3).  
> - Toàn bộ tài liệu này được thiết kế như **quy trình thử nghiệm thực tế (Field & Staging A/B Execution Protocol)** dựa trên bằng chứng mã nguồn đã kiểm chứng trong `BACKEND_ANALYSIS.md`, `FRONTEND_ANALYSIS.md` và `GATE_RESULT.md`, giữ nguyên tuyệt đối trạng thái read-only của codebase và **không chứa secrets/mật khẩu/token/prod host**.

---

## 1. Tiền điều kiện & Kiến trúc đối chứng Baseline vs. Candidate (A/B)

### 1.1 Phân tách phạm vi chạy ngay vs. cần bản build thử nghiệm
1. **Nhóm 1 — Kiểm thử chạy ngay không cần sửa mã nguồn (Zero-Code / Baseline Characterization)**:
   - Chạy trực tiếp bản `epc-app` hiện tại (hoặc kiểm tra đọc băng tần mặc định của đầu đọc qua app demo `ScanView` của nhà sản xuất `LT-C9082` nếu kiểm chứng trên thiết bị mới) để thu thập **số liệu nền Baseline**:
     - Xác nhận băng tần/vùng (`band`, `MaxFre`, `MinFre`), công suất thực tế đang lưu trong EEPROM của từng máy PDA (`H105` / `906` / `LT-C9082`).
     - Đo Baseline khoảng cách `40–150 cm` (Suite 1), khay kính gọng kim loại bị che khuất ở `5–15 cm` (Suite 2), đọc tràn khay kế cận (Suite 3), và độ trễ/lỗi pipeline `EpcWorkerIsolate` + `epc.api` (Suite 4–5).
   - Kiểm tra/vá **cấu hình không cần sửa code** ở backend (`appsettings.Production.json`, `APP_ENV`, CI `>`, Traefik router name) trước khi nối thiết bị vào Staging/Prod.
2. **Nhóm 2 — Kiểm thử bản build đối chứng (Candidate A & Candidate B)**:
   - Vì toàn bộ thông số RF hiện đang hardcode trong `epc-app` (`RfidConfig`, `RfidManager.kt`, `ReaderHelp`) và `epc.api` **không lưu/đẩy cấu hình RF** (`BACKEND_ANALYSIS.md` §3.1), việc thử nghiệm các phương án khắc phục (`SetRegion`, `Bit7=1`, `ScanTime=10..20`, `SetDRM`, `S1` Single-Target / `S2` Dual-Target hoặc auto-session `252..254`, lọc RSSI, fix `EpcWorkerManager`/`flush()`/API) **bắt buộc phải build APK thử nghiệm (staging/beta)** có toggle chọn Profile (Baseline vs Candidate A vs Candidate B) hoặc build 2 APK song song.

### 1.2 Ma trận cấu hình đối chứng: Baseline vs. Candidate A vs. Candidate B

| Thành phần / Tham số | **Baseline (Code hiện tại)** | **Candidate A (An toàn / Chuẩn hóa Firmware + Pipeline)** | **Candidate B (Đa máy / Mật độ cao / Chống tràn nghiêm ngặt)** | Nguồn tham chiếu mã nguồn |
|---|---|---|---|---|
| **Vùng tần số (`SetRegion`)** | **Không gọi** (lệ thuộc EEPROM mặc định US `902–928` hoặc EU `865–868 MHz`; có thể đọc sẵn `band` qua `getReaderInfo()` trên `8a179f5`) | **`SetRegion(3, 29, 7)`** (KR `918.5–922.9 MHz`, 23 kênh — chuẩn VN QCVN 117; *ghi EEPROM, cần lưu giá trị cũ để rollback*) | **`SetRegion(1, 11, 0)`** (CN2 `920.125–922.875 MHz`, 12 kênh; *ghi EEPROM*) để đối chứng nhiễu hẹp băng | `RfidManager.kt:285–419, 1346–1368`, `ScanView.java:414–483` |
| **Ghi công suất TX (`SetRfPower`)** | `SetRfPower(power.toByte())` (`Bit7 = 0`, ghi EEPROM khi đổi mức/reopen; `8a179f5` đã có `RfPowerPolicy` check status + fallback `30 dBm` + readback) | `SetRfPower((power \| 0x80).toByte())` (**`Bit7 = 1`, RAM-only**), giữ nguyên `RfPowerPolicy` + readback | Như Candidate A + `SetWritePower((15 \| 0x80))` nếu dùng chức năng ghi/mã hoá tem | `RfidManager.kt:1191–1225`, `RfPowerPolicy.kt`, `BaseReader.SetRfPower` |
| **`ScanTime` (`x100 ms`)** | `50` (**5.0 giây**, mặc định `ReaderHelp.<init>()`) | **`15–20`** (`1.5–2.0 s`) cho kiểm kê/nhận hàng; **`10`** (`1.0 s`) cho bàn đóng gói/vị trí | **`10–15`** (`1.0–1.5 s`) để quay vòng nhanh giữa các slot & đảo `Target` | `rfiddrive-release.aar` `ReaderHelp.<init>()`, `ScanView.java` |
| **`Session` & `Target`** | **`S0` (`session=0`)**, `ReaderHelp.ReadRfid()` khóa cứng `Target=A` (`0`) cho `Session==0\|\|1` | **`S2` Dual-Target** (`ScanTime=10..15` giảm độ trễ `NoCardCOunt > 1`; nếu `ModuleType == 2` dùng auto-session **`252..254`**; hoặc tự viết vòng Kotlin gọi `BaseReader.Inventory_G2(...)` nếu cần đảo `A<->B` mỗi vòng) | **`S1` Single-Target** cho quét một lượt kệ/xuất hủy (lưu ý `ReaderHelp.ReadRfid()` luôn khóa `Target=A` ở `S1`); **`S2` Dual-Target** (`ScanTime=10..15` / `252..254`) cho kiểm kê/nhận thùng | `rfid_config.dart:24–71`, `ReaderHelp.ReadRfid()` bytecode offsets `6–25, 1840–1919` |
| **`QValue`** | `Q = 12` (StockTake, 4096 slots), `Q = 8` (8 màn còn lại, 256 slots) | Theo nghiệp vụ: **`Q = 3–4`** (bàn/từng SKU), **`Q = 5–6`** (khay/thùng), **`Q = 7–8`** (kiểm kê toàn kho) | Tinh chỉnh động theo mật độ thực tế: **`Q = 4`** (<20 kính/khay), **`Q = 6`** (20–60 kính), **`Q = 8`** (>100 kính) | `rfid_config.dart:24–71`, `FRONTEND_ANALYSIS.md` §5.2 |
| **Dense Reader Mode (`SetDRM`)** | **Không gọi** (`DRM = 0` mặc định) | `DRM = 0` khi 1 máy; bật **`SetDRM(1)`** khi >= 2 PDA cùng khu vực | **`SetDRM(1)` bắt buộc** ở kho tổng DC & cửa hàng giờ cao điểm | `RfidManager.kt`, `SDK Development Document.doc` §4.3.16 |
| **Lọc RSSI (`tag.rssi`, thang `31..98`)** | **Không lọc** trong inventory (`handleTagRead` nhận hết) | Không lọc ở kiểm kê tổng; **`rssi >= 55`** (~`-75 dBm`) cho Store Receiving | **`rssi >= 55`** (nhận hàng CH), **`rssi >= 68`** (~`-62 dBm`) cho quầy POS / bàn dán tem | `RfidManager.kt:982–1109`, `locate_signal.dart:23,27` |
| **`applyConfig` & Lock** | 5 lệnh MethodChannel rời; `setQValue`/`setSession` không có `operationLock` | **1 lệnh atomic `applyConfig(Map)`** dưới `operationLock` | Như Candidate A + kiểm tra lại config khi `connect()` / reconnect | `rfid_service.dart:194–222`, `RfidManager.kt:1212–1261` |
| **Flutter Isolate & Worker** | `initialize()` không đợi `SendPort`; `RateLimiter` kẹt `epcBuffer`; không `flush()` khi nhả cò | Đợi `SendPort` `Completer`; `RateLimiter` đặt lại `batchTimer`; **`flush()` khi `isScanning == false`** | Như Candidate A + giảm debounce `800 ms -> 350 ms` khi đang quét streaming | `epc_worker_manager.dart:30–71`, `epc_worker_isolate.dart:89–142`, `scan_rfid_viewmodel.dart:544–668` |
| **Backend (`epc.api`)** | `NormalizeEpcList` dùng `Ordinal`; `[Transactional]` bọc Hangfire 0 ms; `Contains` không chunk | Sửa `OrdinalIgnoreCase`/`Trim().ToUpperInvariant()`; tách `Enqueue` ra sau commit; chunk `Contains` 500–1000 EPC | Như Candidate A + tắt `Task.Delay(10000)` legacy, `SignalHub` auth + group theo user/kho | `StockTakeService.ScanCount.cs:157`, `StockTakeService.SubmitV2.cs:16–199`, `BACKEND_ANALYSIS.md` §4.3 |

---

## 2. Kịch bản thử nghiệm thực tế chi tiết (5 Test Suites)

> **Cảnh báo an toàn dữ liệu cho Baseline RF Sweeps (Suites 1–3)**: **TUYỆT ĐỐI KHÔNG** chạy các bài quét thử RF Zero-Code Baseline trên màn hình `GoodsTransferDetailsView` (`App/StockTransferOrder/{id}/Scan`) hoặc `ReceiveGoodsDetailsView` (`App/InboundDelivery/{id}/Scan`), vì các endpoint `ScanCount` này **tự động ghi/cập nhật DB (`ApplyAutoFix...`)** ngay cả khi người dùng chưa bấm Submit. Chỉ thực hiện Suites 1–3 bằng `InventoryCountSheetView` (`App/StockTake/Scan` chỉ đọc, **không bấm Submit**) hoặc app `ScanView` của nhà sản xuất trên kho/môi trường Staging cô lập.

### Test Suite 1 — Điều kiện lý tưởng (EPC không chồng lấn), quét khoảng cách > 60 cm
- **Mục tiêu**: Kiểm chứng giả thuyết gốc rễ lỗi **> 60 cm không đọc được gì** (`Missing SetRegion`, suy hao `26 dBm` vs `30–33 dBm`, phân cực & hướng tem cờ kính mắt, và tương thích phần cứng `H105`/`906` vs `LT-C9082`).
- **Chuẩn bị mẫu vật (Ground Truth)**:
  - **20 kính mắt mẫu**: 10 kính **gọng nhựa/acetate** + 10 kính **gọng kim loại/titanium**; mỗi chiếc gắn 1 tem RFID cờ/gọng chuẩn sản xuất của HMK (EPC đã tồn tại trên môi trường test/staging ở trạng thái `RFID_ACTIVE`).
  - Bố trí trên giá gỗ/nhựa **không kim loại**, mỗi kính cách nhau tối thiểu **25 cm** (không chồng lấn, không phản xạ từ tường/kệ sắt trong bán kính 1.5 m).
  - Đo và đánh dấu vạch khoảng cách trên sàn: **`40 cm`, `60 cm`, `80 cm`, `100 cm`, `120 cm`, `150 cm`**.
- **Biến số cô lập từng bước (Step-by-Step A/B)**:
  1. **S1.0 — Kiểm tra phần cứng & vùng mặc định (bắt buộc cho Rollback)**: Đọc và **lưu lại** `GetReaderInformation()` (`band`, `MinFre`, `MaxFre`, `Power`, `Version`, `ModuleType`) trên từng dòng máy (`H105`, `906`, `LT-C9082`) để làm mốc phục hồi EEPROM (`§4.3`). Kiểm chứng trên `LT-C9082` xem keycode kích hoạt (`MainActivity.kt:26–27` chỉ bắt `292`/`523`), cổng serial (`/dev/ttysWK0` vs `/dev/ttyHSL0`) và `UHFEngine.powerOn()` có mở được module RF hay không.
  2. **S1.1 — Baseline (`No SetRegion`, `ScanTime=50`, `S0`)**:
     - Quét `mediumRange` (`26 dBm, Q=8, S0`) và `longRange` (`33 dBm, Q=12, S0`) ở từng mốc `40 -> 150 cm`, giữ cò **5 giây/mốc**, lặp lại **3 lần/mốc**.
  3. **S1.2 — Candidate A (`SetRegion(3, 29, 7)`, `Bit7=1`, `ScanTime=15`, `S0`)** vs **Candidate B (`SetRegion(1, 11, 0)`)**:
     - Quét ở 3 mức công suất: **`26 dBm`**, **`30 dBm`**, **`33 dBm`** với `Q = 5` (phù hợp 20 tem: `2^5 = 32` slots).
  4. **S1.3 — Ảnh hưởng gọng & góc tem**:
     - Lặp lại ở mốc `80 cm` và `120 cm` cho 4 tổ hợp: *(Gọng nhựa vs Gọng kim loại)* x *(Tem cờ dựng tách 3–5 mm vs Tem gập sát gọng)* x *(PDA cầm thẳng đứng `0°` vs xoay `90°`)*.
- **Đo đạc**: Tỉ lệ đọc (`Read Rate % = UniqueEPC / 20`), thời gian đọc đủ 95%/100% tem (TTFR & Time-to-100%), phân bố `tag.rssi` (`31..98`) ghi từ logcat `RfidManager`.
- **Tiêu chí Đạt (Pass)**:
  - Trên gọng nhựa + tem cờ tách chuẩn: Candidate đạt **`100%`** tại `<= 100 cm` và **`>= 95%`** tại `120 cm` với `26–30 dBm` trong `<= 3 giây`.
  - Trên gọng kim loại + tem cờ tách chuẩn: Candidate đạt **`>= 95%`** tại `80–100 cm` với `30 dBm` (cải thiện rõ rệt so với mức `< 60 cm` của Baseline nếu Baseline đang lệch region EU/US).
  - Xác định rõ trong báo cáo thử nghiệm dòng PDA nào hoạt động được với `epc-app` (`H105`/`906` vs `LT-C9082` nếu cần adapter `/dev/ttyHSL0` + keycode).

---

### Test Suite 2 — Điều kiện bình thường (EPC bị che một phần/hoàn toàn, gọng kim loại, đưa máy sát)
- **Mục tiêu**: Kiểm chứng nguyên nhân **đưa máy lại sát vẫn không đọc được cho tới khi sắp xếp lại** (`S0` khóa `Target=A` gây đói tem bị che, `Q=12` lãng phí 4096 slots, `ScanTime=50` làm nghẽn vòng, và hiệu ứng `S11` detuning / bão hòa đầu thu vùng gần `5–15 cm` trên gọng kim loại).
- **Chuẩn bị mẫu vật**:
  - **Bộ A (Khay tiêu chuẩn 30 chiếc)**: 30 kính hỗn hợp (15 kim loại/titanium + 15 acetate) xếp trong khay nhung/nhựa kích thước `45 x 30 cm`.
  - **Bộ B (Chồng mật độ cao bị che hoàn toàn — 50 chiếc)**: 50 kính xếp 2–3 lớp chồng lên nhau trong thùng carton/túi nilon (kính lớp dưới bị che bởi gọng kim loại lớp trên).
  - **Bộ C (Tủ trưng bày / Ngăn kéo kim loại)**: 20 kính nằm trong ngăn kéo viền kim loại (thử 2 trạng thái: *ngăn kéo đóng/hé 5 cm* vs *kéo mở hoàn toàn*).
- **Ma trận thử nghiệm (A/B)**:
  1. **S2.1 — Quét tĩnh ở sát (`5–15 cm`, giữ nguyên 1 góc trong 5 s)**:
     - So sánh **Baseline** (`26/33 dBm, S0, Q=8/12, ScanTime=50`) vs **Candidate A** (`S2` Dual-Target hoặc `252..254`, `ScanTime=15`, `Q=6`, thử 3 mức công suất **`18 dBm`**, **`24 dBm`**, **`30 dBm`**) để kiểm chứng xem giảm công suất xuống `18–24 dBm` ở cự ly sát có giảm bão hòa đầu thu và tăng đọc được các tem phía sau gọng kim loại hay không.
  2. **S2.2 — Quét quét góc / xoay `45°–90°` ở cự ly `15–30 cm` (không chạm xếp lại kính)**:
     - Quét vòng quanh khay/thùng theo góc nghiêng `45°` và `90°` trong `5–8 giây` (phá điểm nút sóng đứng `lambda/4 ≈ 8.1 cm` và lệch phân cực).
  3. **S2.3 — Đóng gói xếp chuẩn SOP (Gập gọng đồng hướng, tem cờ không ép sát kim loại) + Mở ngăn kéo kim loại**:
     - Lặp lại S2.1/S2.2 trên cùng 30/50 kính sau khi xếp đồng hướng.
- **Đo đạc**: Số tem đọc được ở giây thứ 1, 3, 5, 10 (`T+1s`, `T+3s`, `T+5s`, `T+10s`), tổng Read Rate %, danh sách EPC bị sót thuộc nhóm gọng nào (kim loại hay nhựa, lớp trên hay lớp dưới), và kiểm tra log `ReaderHelp` xem chế độ `S2` / auto-session có bị stall `0.7–1.4 s` như ghi chú cũ trong `rfid_config.dart:40–62` hay không.
- **Tiêu chí Đạt (Pass)**:
  - **Không còn stall `>= 0.7 s`** giữa các vòng quét khi chạy Candidate `S2` Dual-Target (`ScanTime=10..15` / auto-session `252..254` / vòng `BaseReader.Inventory_G2`) hoặc `S1` Single-Target (`ScanTime=10..15`).
  - Với Bộ A (30 kính, quét xoay góc `15–30 cm` không sắp lại): Candidate đạt **`>= 98–100%`** (30/30 hoặc >= 29/30) trong **`<= 5 giây`** (tăng rõ rệt so với Baseline ở chế độ tĩnh/S0).
  - Với Bộ B (50 kính xếp chồng 2–3 lớp): Candidate `S2 Dual-Target` + `Q=6` đạt **`>= 95%`** trong **`<= 8 giây`** mà không cần đổ tung thùng ra; nếu ngăn kéo kim loại đóng kín (`Bộ C`), ghi nhận rõ mức suy hao Faraday để chuẩn hóa SOP "bắt buộc kéo mở ngăn kéo khi quét".

---

### Test Suite 3 — Chống đọc tràn (Bleed-over) sang khay / kệ / quầy kế cận
- **Mục tiêu**: Đánh giá đánh đổi giữa tăng công suất/độ nhạy (để chữa lỗi >60 cm và che khuất) với nguy cơ **đọc nhầm hàng của bàn/kệ/thùng bên cạnh**, đặc biệt trên các quy trình có tính nhạy cảm cao (Xuất hủy, Đóng gói SKU, Nhận hàng tại cửa hàng, Chuyển vị trí).
- **Thiết lập bố trí**:
  - **Vùng mục tiêu (`Zone Target`)**: 20 kính cần quét đặt tại vị trí thao tác (`0–40 cm` trước mũi PDA).
  - **Vùng nhiễu (`Zone Bleed`)**: 20 kính *không thuộc phiếu* đặt ở khay/kệ kế cận ở các khoảng cách mép-tới-mép **`50 cm`**, **`80 cm`**, **`120 cm`** (có thể đặt sau vách kính tủ trưng bày hoặc vách thùng carton).
- **Biến số thử nghiệm**:
  - **Baseline**: `mediumRange` (`26 dBm, Q=8, S0`, **không lọc RSSI**).
  - **Candidate A (giảm TX Power)**: `14 dBm`, `18 dBm`, `22 dBm`, `Q=4–5`, không lọc RSSI.
  - **Candidate B (Power + Ngưỡng lọc SDK `tag.rssi`)**: `22–26 dBm` kết hợp lọc **`tag.rssi >= 55`** (~`-75 dBm` cho Nhận hàng cửa hàng) và **`tag.rssi >= 68`** (~`-62 dBm` cho Bàn POS / Bàn gắn tem `14–18 dBm`).
- **Đo đạc**:
  - `Target Read Rate % = (Target EPC đọc được / 20) * 100%`
  - `Bleed-over Rate % = (Bleed EPC đọc nhầm / 20) * 100%`
  - Ghi bảng phân bố `tag.rssi` của nhóm `Zone Target` so với `Zone Bleed` để xác nhận ngưỡng cắt tối ưu (`55` / `68`).
- **Tiêu chí Đạt (Pass)**:
  - Ở bàn dán tem / POS (`Candidate B`: `14–18 dBm`, hoặc `rssi >= 68` ở `<= 50 cm`): `Target Read Rate = 100%`, **`Bleed-over Rate = 0%`** với vùng nhiễu cách `>= 80 cm`.
  - Ở kệ/nhận hàng cửa hàng (`20–24 dBm` + `rssi >= 55`): `Target Read Rate >= 98%`, **`Bleed-over Rate <= 2%`** (hoặc `0%` sau vách kính/cách `>= 100 cm`).

---

### Test Suite 4 — Kiểm thử A/B theo từng màn hình & nghiệp vụ thực tế của `epc-app`

> **Lưu ý an toàn**: Màn hình `CreateInventoryAdjustmentView` (`create_inventory_adjustment_view.dart:177`) đang dùng mock data (`Bánh xèo`, `Dầu ăn`, `Future.delayed(500ms)`, `tabList: true` với `isValid = false`). **CẤM dùng để nghiệm thu production**; kiểm tra riêng xem nó đã bị ẩn/gate hoặc thay bằng API thật hay chưa.

Thực hiện tối thiểu **3 lượt quét lặp lại/nghiệp vụ** trên dữ liệu Staging thật (đã tạo sẵn phiếu nháp trên CMS/App), đối chiếu số lượng vật lý -> App -> DB:

| STT | Màn hình / Nghiệp vụ (`epc-app` -> `epc.api`) | Cấu hình **Baseline** | Cấu hình **Candidate đề xuất** | Kịch bản kiểm thử thực tế | Tiêu chí Đạt (Pass) |
|---|---|---|---|---|---|
| **4.1** | **Kiểm kê (`InventoryCountSheetView`)**<br>`App/StockTake/{Scan,Submit,Complete}` | `longRange`: `33 dBm, Q=12, S0, ScanTime=50` | **DC**: `27–30 dBm, Q=7–8, S2 Dual-Target, ScanTime=20, DRM=1`<br>**Store**: `22–26 dBm, Q=6–7, S2 Dual-Target (hoặc 252..254), ScanTime=15–20, DRM=1` | Quét 1 khu vực **200–500 kính** (gồm tủ trưng bày + hộp dự trữ dưới gầm), bấm **Ghi nhận** -> chờ SignalR `SaveDraft` -> **Hoàn tất** (`Complete`). | Read Rate **`>= 99%`** trong thời gian giảm >= 30% so với Baseline; 0 tem hợp lệ bị kẹt trạng thái; DB `StockTakeRFIDItem` khớp `100%` số tem app hiển thị. |
| **4.2** | **Chuyển hàng (`GoodsTransferDetailsView`)**<br>`App/StockTransferOrder/{Scan,SaveDraft,Submit}` | `mediumRange`: `26 dBm, Q=8, S0, ScanTime=50` | `20–24 dBm, Q=5–6, S2 Dual-Target (ScanTime=15) hoặc S1 Single-Target (ScanTime=10), DRM=1` | Quét 2 thùng chuyển kho kế nhau (mỗi thùng **50 kính**, chỉ chọn kiểm 1 thùng đích); kiểm tra **không tự ý sửa trạng thái DB ngoài ý muốn khi mới bấm Scan** (`ApplyAutoFix` rủi ro). | Đọc đủ `50/50` tem thùng đích, `0%` đọc tràn thùng bên cạnh (cách 80 cm); `SaveDraft` + `Submit` hoàn tất và đồng bộ `OutboundDelivery`. |
| **4.3** | **Nhận hàng Inbound (`ReceiveGoodsDetailsView`)**<br>`App/InboundDelivery/{Scan,SaveDraft,Complete}` | `mediumRange`: `26 dBm, Q=8, S0, ScanTime=50` | **DC**: `24–26 dBm, Q=6, S2 Dual-Target, ScanTime=15–20, DRM=1`<br>**Store**: `22–26 dBm, Q=5–6, rssi>=55` | Quét thùng hàng nhập **60 kính** có 2–3 tem cố tình thuộc trạng thái `RFID_LOST` hoặc sai chi nhánh (đối chiếu phân loại `WRONGBRANCH` không bị lỗi GUID cứng ở staging/prod). | Read Rate `100%` cho tem trong thùng; phân loại đúng tem hợp lệ / sai chi nhánh / thừa thiếu; hoàn tất nhận hàng cập nhật đúng `ProductWarehouse`. |
| **4.4** | **Nhập hàng NCC theo SKU (`GoodsReceiptDetailsView` -> `SkuDraftTabSection`)**<br>`App/PurchaseOrder/{Scan,SaveDraft,Complete}` | `mediumRange`: `26 dBm, Q=8, S0, ScanTime=50` | `14–18 dBm, Q=3–4, S0, ScanTime=10` (bàn đóng gói tách riêng) | Đặt 2 hộp kính khác SKU trên bàn đóng gói cách nhau `60 cm` (mỗi hộp 20 kính `RFID_RECEIPT_CONFIRMED`). Quét hộp 1 để gán vào PO. | Đọc `20/20` tem hộp 1, **`0` tem đọc tràn** từ hộp 2; `SaveDraft` & `Complete` không dính lỗi GUID cứng `PurchaseOrderService.Scan.cs`. |
| **4.5** | **Lô EPC (`EpcBatchDetailsView`)**<br>`App/RFIDBatch/{Scan,Submit,Complete}` (`EpcBatchScanStrategy`) | `mediumRange`: `26 dBm, Q=8, S0` (Streaming `800 ms`) | `18–22 dBm, Q=4–5, S2 Dual-Target (ScanTime=15) hoặc S1 Single-Target, + flush() khi nhả cò | Quét lô **100 tem mới** theo từng đợt ngắn (bóp/nhả cò 5 lần, mỗi lần 20 tem). | Không rơi tem ở mép nhả cò; UI cập nhật badge hợp lệ/lỗi < 1 s sau nhả cò; `Complete` hủy đúng các tem thiếu (`RFID_BATCH_CANCELLED`). |
| **4.6** | **Xuất hủy (`CreateEpcDisposalView`)**<br>`App/StockDamage/{Scan,SaveDraft,Complete}` (`DisposalScanStrategy`) | `mediumRange`: `26 dBm, Q=8, S0` | `18–22 dBm, Q=4–5, S1 Single-Target (quét 1 lượt) hoặc S2 Dual-Target, ScanTime=15` | Đặt 10 kính hỏng cạnh kệ hàng bán bình thường cách `80 cm`. | **`0` kính bình thường trên kệ bị quét nhầm vào phiếu xuất hủy**; `10/10` kính hỏng được hủy thành công. |
| **4.7** | **Chuyển vị trí (`SelectDestinationLocationView` & `SpecifySkuWidget`)**<br>`App/ChangePosition/{Scan,SubmitScan,Complete}` (`ChangePositionScanStrategy`) | `mediumRange`: `26 dBm, Q=8, S0` | `20–24 dBm, Q=5, S1 Single-Target (hoặc vòng BaseReader.Inventory_G2 đảo A<->B), ScanTime=15` | Thực hiện cả 2 nhánh: chung và **chỉ định theo SKU** tại kệ 3 ngăn kế cận; thử cả trường hợp quét xong **nhả cò rồi bấm Ghi nhận ngay**. | Chuyển vị trí thành công 100% tem mục tiêu; không tràn sang ngăn kệ kế; `_pendingApiCount` về `0` ngay sau nhả cò. |
| **4.8** | **Tìm kiếm / Định vị Geiger (`EpcDetectionView`)**<br>`LocateLoop` (`FindEPC`) + `LocateSignal` | `mediumRange` `26 dBm` -> `FindEPC` (`Q=2, S0, ScanTime=3`) | `28 dBm` khởi đầu -> giảm bước **`28 -> 20 -> 14 dBm`** khi `rssi > 65` (**bắt buộc thực thi đồng bộ ngay bên trong `LocateLoop` trên `locateThread` giữa các lần gọi `FindEPC()`, tuyệt đối KHÔNG gọi `RfidService.setPower()` song song vì `BaseReader.SendCMD/GetCMDData/SetRfPower` không `synchronized`**) + hiệu chuẩn ngưỡng `45 / 65` | 1) Giấu 1 kính đích giữa khay 30 kính kim loại cách `2–3 m`, tìm từ xa rồi rà từng chiếc.<br>2) **Test rò rỉ `targetEpc`**: thoát `EpcDetectionView` khi đầu đọc đang mất kết nối (`EpcDetectionViewmodel.cleanup()`), sau đó kết nối lại ở một màn quét thường (`InventoryCountSheetView`). | Phát hiện được ở `>= 2 m`; ở `10–20 cm` phân biệt rõ kính đích; `LocateLoop` không crash/lỗi serial khi hạ công suất > 2 phút; sau khi thoát lúc disconnect và reconnect ở màn khác, đầu đọc quét đa tem bình thường (**không bị kẹt lọc `targetEpc` cũ**). |

---

### Test Suite 5 — Đa máy quét đồng thời (Multi-PDA), Nhiệt độ, WiFi Roaming & End-to-End Backend (`epc.api`)

1. **T5.1 — Đa máy quét đồng thời (`DRM=0` vs `DRM=1`)**:
   - **Kịch bản**: `2–4` máy PDA đứng cách nhau **`1.5–2.0 m`** trong cùng gian kho/cửa hàng, quét đồng thời trong `3 phút` trên 2 lô kính riêng (mỗi lô 100 chiếc) khi tắt DRM (`DRM=0`) vs bật DRM (`SetDRM(1)`).
   - **Tiêu chí Đạt**: Với `DRM=1`, tỷ lệ đọc mỗi máy đạt **`>= 98%`** (không bị rớt chéo/nghẽn khung truyền so với khi chỉ có 1 máy); thời gian hoàn tất chênh lệch không quá `+30%` so với chạy đơn máy.
2. **T5.2 — Độ bền nhiệt (`GetRFIDTempreture`) với chế độ `TriggerBehavior.TOGGLE`**:
   - **Kịch bản**: Bật `TOGGLE`, quét liên tục **15–20 phút** (giả lập tổng kiểm kê DC). Đọc `GetRFIDTempreture()` và tốc độ đọc (`tags/sec`) mỗi `60 giây`.
   - **Tiêu chí Đạt**: Không xảy ra rớt cổng `/dev/ttysWK0`, không treo `EventSink`, nhiệt độ module ổn định dưới ngưỡng cảnh báo phần cứng (hoặc trigger cảnh báo UI/tạm nghỉ hoạt động đúng nếu vượt ngưỡng), tốc độ đọc phút thứ 15 không sụt giảm > 25% so với phút thứ 1.
3. **T5.3 — Rủi ro Flutter Isolate, Trigger Race & Hàng đợi `RateLimiter`**:
   - **Test A (Immediate Trigger Pull)**: Khởi động lại app -> vào màn quét -> bóp cò **ngay lập tức** (`< 200 ms` sau khi màn hình vừa hiện). Xác nhận lỗi `_sendPort == null` làm kẹt `_pendingApiCount > 0` (vô hiệu hóa nút "Ghi nhận" vĩnh viễn) **không xảy ra** trên bản Candidate.
   - **Test B (Nhả cò đột ngột + `RateLimiter > 5 req/s`)**: Liên tục quét nhanh nhiều tem rồi nhả cò ngay. Xác nhận `flush()` đẩy ngay nhóm EPC cuối (không đợi 800 ms vô ích) và không có EPC nào kẹt lại trong `epcBuffer`.
4. **T5.4 — Rớt mạng / Chuyển vùng WiFi AP khi Submit theo chunk `1000` EPC**:
   - **Kịch bản**: Quét `2.500` EPC (tạo 3 chunk `1000 + 1000 + 500` trong `submitInChunks`). Tắt WiFi hoặc đi bộ sang vùng chết WiFi đúng lúc chunk 2 đang gửi.
   - **Tiêu chí Đạt**: `WifiConnectivityInterceptor` hiển thị cảnh báo mất mạng đúng cách, sau khi có WiFi lại không bị gửi trùng làm hỏng dữ liệu hoặc treo `ProcessingWaitMixin` vô thời hạn; xác minh phản hồi từ server nhất quán.
5. **T5.5 — Backend `epc.api`: EPC Casing, Concurrent Submit (`HANDLING`), Hangfire 0 ms Race & SignalR**:
   - **Test A (Chuẩn hóa EPC chữ thường/khoảng trắng)**: Gửi payload test có EPC chữ thường/khoảng trắng (`" a001..."`) vào `ScanCount` trên môi trường Staging (hoặc đối chiếu trên DB Staging). Baseline (`Ordinal`) sẽ trả về `NotFound`; Candidate (`.Trim().ToUpperInvariant()`) phải khớp `100%`.
   - **Test B (Xung đột đa máy cùng submit 1 phiếu `StockTake` / `InboundDelivery` + Race `[Transactional]`)**: Cho **2 PDA cùng bấm Ghi nhận/Submit** trên cùng 1 `StockTakeId` trong vòng `500 ms`, lặp lại **10 lần**.
     - *Baseline*: Quan sát tỷ lệ `DonotHandleException` (`"Phiếu đang được xử lý"`) và kiểm tra bảng `ObjectProcessing` / trạng thái `STOCK_TAKE_HANDLING` có bị kẹt vĩnh viễn do Hangfire `JobSubmitV2` (0 ms delay) chạy trước khi transaction HTTP commit hay không.
     - *Candidate*: **0 lần phiếu bị kẹt `HANDLING` vĩnh viễn**, `ObjectProcessing` luôn được đóng sạch sau khi job xong, sự kiện SignalR `SaveDraft` / `Complete` về đúng thiết bị (và chỉ user/kho liên quan khi bật group/auth).
   - **Test C (Độ trễ End-to-End)**: Đo P50 / P95 từ lúc bấm "Ghi nhận" (`SubmitV2` / `SaveDraftV2`) đến khi UI nhận được SignalR `SaveDraft` với `1.000` và `3.000` EPC (Baseline vs Candidate bỏ `Task.Delay(10000)` + chunk `Contains`). Mục tiêu Candidate: **P95 <= 5 giây** cho `1.000` EPC và **<= 15 giây** cho `3.000` EPC.

---

## 3. Phương pháp đo đạc, Công cụ quan sát & Bảng tiêu chí nghiệm thu tổng hợp

### 3.1 Bộ công cụ đo đạc (Instrumentation)
| Tầng hệ thống | Công cụ / Lệnh thu thập log (Read-Only khi vận hành) | Chỉ số cần ghi lại |
|---|---|---|
| **Native Android & Hardware** | `adb logcat -v time -s RfidManager:D MainActivity:D LocateLoop:D WifiConnectivityManager:D AndroidRuntime:E` | `GetReaderInformation()` (`band`, `MinFre`, `MaxFre`, `Power`, `ModuleType`), mã lỗi trả về của `SetRfPower`/`SetRegion`/`SetDRM`, `tag.rssi` (`31..98`), `GetRFIDTempreture()`, timestamp mỗi round `LocateLoop`, sự kiện keycode `292`/`523`/khác. |
| **Flutter App (`epc-app`)** | - Màn hình debug **Talker** (`DebugLogLayer` ở build `dev`/`beta`) + `RedactingDioLogger` (16 KB cap)<br>- **Sentry** (`epc-app`, filter theo `environment=beta/prod`, `app_env`, breadcrumb route `SentryNavigatorObserver`) | Thời gian `startScan -> tagStream -> EpcWorkerIsolate -> Dio API`, số lần `_pendingApiCount` bị kẹt, tổng thời gian `submitInChunks`, retry `DioInterceptor`, mất kết nối WiFi/SignalR. |
| **Backend (`epc.api`)** | - **OpenTelemetry** (`OpenTelemetry:Enable=true` ở Staging): trace ASP.NET Core -> SqlClient<br>- **Hangfire Dashboard / PostgreSQL**: bảng `Hangfire.Job`, `ObjectProcessing`, `StockTake`, `StockTakeRFIDItem`, `RFIDStateHistory` | Độ trễ query `Contains(x.Epc)`, thời gian thực thi `JobSubmitV2` / `JobSaveDraftV2` / `JobComplete`, trạng thái stuck `*_HANDLING`, thời điểm gửi `SignalREvents.SaveDraft`/`Complete`. |
| **Đối chứng vật lý** | Bảng kiểm Excel/giấy ghi tay số lượng & mã SKU/EPC thực tế của từng khay/thùng mẫu trước khi quét | Ground Truth N (tổng kính đặt vào), danh sách EPC bỏ sót (để soi chất liệu gọng & vị trí lớp). |

### 3.2 Tổng hợp tiêu chí Đạt / Không đạt (Go / No-Go Gates)
- **GATE RF-1 (>60 cm lý tưởng)**: `Read Rate >= 95%` tại `120 cm` trên gọng nhựa và `>= 95%` tại `80–100 cm` trên gọng kim loại (tem cờ tách chuẩn).
- **GATE RF-2 (Bị che / Gọng kim loại gần)**: `Read Rate >= 98%` trên khay 30 kính và `>= 95%` trên thùng 50 kính xếp chồng trong `<= 8 s` bằng thao tác xoay góc quét (không cần trải từng chiếc ra bàn); **0 lần stall >= 0.7 s** ở `S1`/`S2`.
- **GATE RF-3 (Chống đọc tràn)**: `Bleed-over = 0%` tại bàn dán tem/POS (`>= 80 cm`) và `<= 2%` tại quầy/kệ nhận hàng cửa hàng.
- **GATE HW-4 (Đa máy & Nhiệt độ)**: `>= 98%` mỗi máy khi `2–4` PDA chạy song song (`DRM=1`); chạy liên tục `15 phút` `TOGGLE` không sụt tốc độ > 25% và không rớt serial.
- **GATE E2E-5 (App + Backend)**: **0 lần** kẹt nút "Ghi nhận" (`_pendingApiCount > 0`), **0 phiếu** kẹt vĩnh viễn ở `*_HANDLING` / `ObjectProcessing`, khớp `100%` số tem giữa App và DB, P95 chu trình `SubmitV2 -> SignalR SaveDraft` cho 1.000 EPC **`<= 5 giây`**.

---

## 4. Quy trình kiểm tra tiền Production (Pre-Prod Checklist & Rollback)

### 4.1 Checklist cấu hình & bảo mật Backend (`epc.api`) — Bắt buộc trước Rollback/Go-Live
- [ ] **Đóng lỗ hổng kế thừa từ `appsettings.json`** trong `appsettings.Production.json` (`ENV_PROD_RFID`): đặt rõ `WebApi:ShowStackTrace = false`, `Swagger:Enable = false`, `Migration:ApplyOnStartup = false`, `Hangfire:Dashboard:Enable = false` (hoặc khóa sau VPN/IP allowlist), `Identity:BypassUserIds = []`, `Cors:Origins` chỉ chứa domain admin production, và cung cấp `Service:InternalSecretKey`.
- [ ] **Khóa các controller `Commons/` không xác thực** (27 controller hiện mở công khai trong `Src/WebApi/Controllers/Commons/`): bật lại `[RequireInternalSecretKey]` cho nhóm Sync/POS/SaleOrder, tắt/gỡ `TestDataController` và `Commons/RFIDController.Init` khỏi Production, bật `[Authorize]` + phân group/user cho `SignalHub`.
- [ ] **Sửa lỗi CI & Docker Compose**: đổi `>>` thành `>` khi ghi `appsettings.Production.json` trong `.github/workflows/*.yml`; đặt tên router Traefik riêng cho từng môi trường trong `DockerComposes/docker-compose.*.yml`; đổi tên `appsetting.{Staging,stg}.json` thành `appsettings.*.json` (số nhiều) khớp `Startup.cs:55`.
- [ ] **Khởi tạo `APP_ENV = PRODUCTION`**: gọi `POST /Setting/UpdateVersion` (có auth) để `GET /Setting/CheckVersion?EnvCode=PRODUCTION` (`SettingController.cs:31–33`) không từ chối app PDA khi khởi động.

### 4.2 Checklist Mobile & Phần cứng (`epc-app`)
- [ ] **Xác nhận đúng model PDA triển khai**: xác minh thiết bị cửa hàng/kho là `H105` (keycode `292`), `906` (keycode `523`) hay `LT-C9082` (nếu có `LT-C9082`, phải bổ sung abstraction cho `/dev/ttyHSL0`, `PowerControll`, và keycode của máy đó trước khi phát hành).
- [ ] **Xác thực `APP_ENV` & Sentry**: build release bằng `--target lib/main_prod.dart` (khớp `build.gradle:35–53` `appEnvCode = "PRODUCTION"` và `EnvConfig.production()`).
- [ ] **Gating màn hình mock**: xác nhận `CreateInventoryAdjustmentView` (`create_inventory_adjustment_view.dart:177`) không hiển thị/không cho sử dụng trên bản Production cho tới khi nối API thật.

### 4.3 Phương án Rollback nhanh tại hiện trường (RAM vs. EEPROM)
- **Công suất TX (RAM-only)**: Vì Candidate dùng **`SetRfPower(power | 0x80)` (`Bit7 = 1`, RAM-only)**, mọi thay đổi công suất thử nghiệm không ghi đè EEPROM của module RF.
- **Vùng tần số `SetRegion` (Ghi EEPROM — BẮT BUỘC KHÔI PHỤC NẾU REVERT)**: Khác với `SetRfPower | 0x80`, lệnh `SetRegion(3, 29, 7)` / `(1, 11, 0)` **ghi trực tiếp vào EEPROM** của module UHF. Do đó, trước khi chạy thử `SetRegion`, phải ghi nhận `band`, `MinFre`, `MaxFre` gốc từ `GetReaderInformation()` ở bước `S1.0`. Nếu rollback máy PDA thử nghiệm về bản APK cũ (vốn không gọi `SetRegion`), kỹ thuật viên **phải gọi lại `SetRegion(band, MaxFre, MinFre)` về đúng thông số gốc đã lưu** để tránh để lại cấu hình EEPROM khác với trạng thái ban đầu.
- **Quy trình revert APK**: Gỡ bản `beta`/`staging`, cài lại APK `prod` trước đó (hoặc chuyển về Preset `mediumRange` `S0`), và xác nhận lại `GetReaderInformation()` trên máy đã revert.
