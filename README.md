# EPC RFID Production Audit & Test Plan

> **Đã đồng bộ mã nguồn mới nhất**: `epc-app` nhánh **`development`** commit **`8a179f5`** (PR `#156` `RFID-845/feature/improve_scan_epc`) và `epc.api` (`main` `f1343113` / đối chiếu `origin/development` `5f4e47f1`).

Báo cáo đánh giá kỹ thuật, phân tích cấu hình/kiến trúc module của ứng dụng **EPC** (`epc.api` + `epc-app`), đối chiếu những hạng mục PR `#156` **đã xử lý** với các nguyên nhân gốc RF **vẫn còn mở**, đề xuất cấu hình cho môi trường Production và kịch bản thử nghiệm đối chứng A/B.

## Danh mục tài liệu

| STT | Tài liệu | Nội dung chính |
|---:|---|---|
| 1 | **[FINAL_REPORT.md](./FINAL_REPORT.md)** | Báo cáo tổng hợp: bối cảnh, tổng quan kiến trúc, nguyên nhân gốc 2 lỗi quét EPC (`> 60 cm` & bị che khuất), danh sách đề xuất cấu hình Production ưu tiên cho cả Backend và Frontend/Native RF. *(Nên đọc đầu tiên)* |
| 2 | **[FRONTEND_ANALYSIS.md](./FRONTEND_ANALYSIS.md)** | Phân tích chi tiết `epc-app` (Flutter + Android Native RFID), đối chiếu bytecode `rfiddrive-release.aar` / `UHF_SDK-release.aar` với `LT-C9082`, cấu hình `RfidConfig` theo từng màn hình và các rủi ro RF/Native. |
| 3 | **[BACKEND_ANALYSIS.md](./BACKEND_ANALYSIS.md)** | Phân tích chi tiết `epc.api` (.NET 7): danh sách module/controller, cấu hình `appsettings`/Docker/CI/CD, luồng tích hợp EPC, vấn đề bảo mật, đồng thời và tính nhất quán dữ liệu. |
| 4 | **[PRODUCTION_TEST_PLAN.md](./PRODUCTION_TEST_PLAN.md)** | Kịch bản thử nghiệm thực tế (5 Test Suites đối chứng Baseline vs Candidate A/B), lưu ý an toàn dữ liệu khi test, quy trình sao lưu/khôi phục EEPROM `SetRegion` và bộ tiêu chí Pass/Fail. |
| 5 | **[GATE_RESULT.md](./GATE_RESULT.md)** | Bằng chứng kiểm tra read-only trên môi trường hiện tại và xác nhận toàn vẹn mã nguồn. |

## Thứ tự khuyến nghị cho Dev Team

1. **Tech Lead / PM**: Đọc [FINAL_REPORT.md](./FINAL_REPORT.md) để nắm tổng quan nguyên nhân và danh sách hạng mục ưu tiên.
2. **Mobile / RFID Dev**: Đọc [FRONTEND_ANALYSIS.md](./FRONTEND_ANALYSIS.md) và triển khai thử nghiệm theo [PRODUCTION_TEST_PLAN.md](./PRODUCTION_TEST_PLAN.md).
3. **Backend / DevOps**: Đọc [BACKEND_ANALYSIS.md](./BACKEND_ANALYSIS.md) để rà soát cấu hình `appsettings`, Docker/Traefik, CI/CD và các điểm race condition / bảo mật trước khi lên Production.
