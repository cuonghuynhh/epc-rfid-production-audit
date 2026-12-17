# Backend & Infrastructure Technical Analysis (`epc.api`)

> **Scope**: Strictly read-only architectural, configuration, integration-flow, and root-cause evaluation of `epc.api` (Milestone 1).  
> **Secret Hygiene Notice**: Production hosts, connection strings, passwords, tokens, signing keys, and secret values from `appsettings*.json` / `appsetting*.json` / `DockerComposes/*` / `.github/workflows/*` / `SettingCodes.cs` are intentionally omitted; only file paths, JSON key paths, structural shapes, and non-secret operational values are cited.

---

## 1. Complete Module & Architecture Inventory (R1)

### 1.1 Solution, Project Layers & Build/Deployment Artifacts
`Epc.Api.sln` (`net7.0` across all projects) organizes the backend into 4 Onion/Clean-style projects plus 1 standalone console test runner (`Tests/PackingListTests`, not in `.sln`):

| Layer / Artifact | Path | Target / Key Dependencies | Role |
|---|---|---|---|
| **Domain** | `Src/Domain/Domain.csproj` | `net7.0`, `TripleSix.Core` 7.6.14, `Npgsql.EntityFrameworkCore.PostgreSQL` 7.0.18, `EFCore.BulkExtensions` 8.1.2, `ClosedXML` 0.104.2, `RestSharp` 112.1.0, `Otp.NET`, `QRCoder` | Entities, constants/enums, exceptions, `Appsettings/` (`CopyToOutputDirectory="PreserveNewest"`), `AppsettingTypes/`, `IdentityContext`, `OptimisticLockingExtensions` |
| **Application** | `Src/Application/Application.csproj` | `net7.0`, ref `Domain`, `Microsoft.AspNetCore.SignalR` 1.2.0, `MassTransit.RabbitMQ` 9.2.3, `MiniExcel` 1.34.2, `Minio` 6.0.2, `Fody`/`PropertyChanged.Fody`, `Lib/LazopSdk.dll` | Business services, DTOs/validators, Hangfire job contracts, external `RequestClients`, `SignalHub`, `Consumers` (note: 86 legacy service files excluded via `<Compile Remove="Services\..." />` in `Application.csproj` L13–97) |
| **Infrastructure** | `Src/Infrastructure/Infrastructure.csproj` | `net7.0`, ref `Application`, `Hangfire.PostgreSql` 1.21.1, `Microsoft.EntityFrameworkCore.Tools` 7.0.17 | `ApplicationDbContext` + `DbSet` partials, `MigrationDbContextFactory`, `Migrations/*`, `DataSeeds/*` |
| **WebApi** | `Src/WebApi/WebApi.csproj` | `net7.0`, ref `Infrastructure`, `Hangfire.Dashboard.BasicAuthorization` 1.0.2, `Hangfire.Dashboard.Management.v2` 2.2.0 | `Program.cs`, `Startup.cs`, `AutofacModule.cs`, `Middlewares/`, `Hangfire/`, `Controllers/{Apps,Admins,Commons}` |
| **Tests** | `Tests/PackingListTests/PackingListTests.csproj` | `net7.0`, Console `Exe`, ref `Application` | Standalone in-memory console test suite (`Program.cs`, 22 test cases TC01–TC22 using `ClosedXML` `MemoryStream` and `new PackingListService(null!)`; zero DB/network/disk writes) |
| **Shared Build Props** | `Directory.Build.props` | `StyleCop.Analyzers` 1.1.118 (`PrivateAssets="all"`) | Enforces StyleCop rules across all projects |
| **Dockerfiles** | `Dockerfile` (root), `Src/WebApi/Dockerfile` | `sdk:7.0` -> `aspnet:7.0` | Multi-stage publish of `Epc.WebApi.dll`; patches `/etc/ssl/openssl.cnf` (`DEFAULT@SECLEVEL=2` -> `1`) for PostgreSQL SSL compatibility |
| **Docker Composes** | `DockerComposes/docker-compose.{dev,staging,demo,prod}.yml`, `docker-compose.local.yml`, `docker-compose.eggstech-dev.yml` | External network `app`, Traefik labels | All 4 env composes set `ASPNETCORE_ENVIRONMENT=Production` and volume-mount `../Src/Domain/Appsettings/appsettings.Production.json:/app/Appsettings/appsettings.Production.json` |
| **CI/CD** | `.github/workflows/{dev,staging,demo,production}.yml`, `bitbucket-pipelines.yml` | GitHub Actions (`lab` build runner + env deploy runners) | Builds Docker image, pushes to private registry, writes `${{ secrets.ENV_* }}` into `Src/Domain/Appsettings/appsettings.Production.json` via `cat <<EOF >> ...`, runs `docker compose up -d --force-recreate` |

### 1.2 Bootstrap & Cross-Cutting Infrastructure
- **Entrypoint** (`Src/WebApi/Program.cs` L5–8): Calls `await Startup.BuildApp(args)` and `.Run()`.
- **Configuration Loading** (`Src/WebApi/Startup.cs` L49–59):
  1. `Appsettings/appsettings.json` (`optional: true`)
  2. `Appsettings/appsettings.{envName}.json` (`optional: true`, where `envName = Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT")`)
  3. `AddEnvironmentVariables()`
  4. `AddCommandLine(args)`
- **Autofac DI Modules**:
  - `Domain.AutofacModule` (`Src/Domain/AutofacModule.cs` L14–22): `RegisterIdentityContext<IdentityContext>()`, `RegisterAllAppsetting(assembly)`, `RegisterHangfireCore()`.
  - `Application.AutofacModule` (`Src/Application/AutofacModule.cs` L14–22): `RegisterAllMapper(assembly)`, `RegisterAllRepository(assembly)`, `RegisterAllService(assembly)`.
  - `Infrastructure.AutofacModule` (`Src/Infrastructure/AutofacModule.cs` L14–22): `RegisterDbContext<ApplicationDbContext>()` with `configuration`, `RegisterAllAutoInjection(assembly)`.
  - `WebApi.AutofacModule` (`Src/WebApi/AutofacModule.cs` L13–21): `RegisterAllQuartzJob(assembly)`, `RegisterAllController(assembly)`, `RegisterHangfireStartup(assembly)`.
- **HTTP Server & Middleware Pipeline** (`Src/WebApi/Startup.cs` L36, L69–156):
  - **Kestrel**: `options.Limits.MaxRequestBodySize = 1099511627776` (**1 TB**, L36).
  - **Legacy Npgsql Timestamp**: `AppContext.SetSwitch("Npgsql.EnableLegacyTimestampBehavior", true)` (L30, L73).
  - **CORS**: Policy `"CorsPolicy"` registered only when `Cors:Origins` is non-empty (`WithOrigins(...).AllowAnyHeader().AllowAnyMethod().AllowCredentials()`, L75–88, L126).
  - **Auth**: `AddAuthentication().AddJwtAccessToken(configuration)` (L95); `UseAuthentication()` / `UseAuthorization()` (L127–128).
  - **Internal Secret Middleware**: `InternalSecretKeyMiddleware` (`Src/WebApi/Middlewares/InternalSecretKeyMiddleware.cs` L19–41) checks `RequireInternalSecretKeyAttribute` on endpoint metadata against header `X-Internal-Secret-Key` and `_configuration["Service:InternalSecretKey"]` (placed after `UseRouting()` at `Startup.cs` L124–125).
  - **SignalR**: `services.AddSignalR()` (L91 — default options, no custom timeouts/buffer sizes) and `app.MapHub<SignalHub>("/hub")` (L134 — no `[Authorize]` on `SignalHub`, `Src/Application/Services/Admin/SignalHub.cs` L5–7).
  - **Hangfire**: `AddHangfireWorker(configuration, ...)` using `UsePostgreSqlStorage` + `UseManagementPages(WebApiAssembly)` (`Startup.cs` L96–100), `UseHangfireDashboard(configuration)` (L132), and `await serviceProvider.StartHangfire()` (L155). `HangfireStartup.Setup()` is a no-op (`Src/WebApi/Hangfire/HangfireStartup.cs` L7–10).
  - **MassTransit/RabbitMQ**: Commented out in `Startup.cs` L102–118 and `ServiceAppsetting.cs` L22–26 (`OrderCreatedConsumer.cs` exists as an unmounted stub with `// TODO`).
  - **OpenTelemetry**: `SetupOpenTelemetryV2` (`Startup.cs` L171–259) conditionally enables OTLP tracing + ASP.NET Core + HttpClient (with `ToCurl()` tag capture) + SqlClient instrumentation when `OpenTelemetry:Enable == true`.
  - **Startup Migrations & Mapping Validation**: `MapperConfiguration.ValidateConfiguration()` (`Startup.cs` L143–144); if `Migration:ApplyOnStartup == true`, runs `await db.MigrateAsync()` (`Startup.cs` L147–152).

### 1.3 Complete WebApi Controller Inventory (111 Controllers + 4 Generic Endpoints)

#### A. Base Controllers & Auth Posture
- `AppController` (`Src/WebApi/Abstracts/AppController.cs`): `[Route("App/[controller]")]`, `[Authorize]`, `[SwaggerTagGroup("App", 1)]`.
- `AdminController` (`Src/WebApi/Abstracts/AdminController.cs`): `[Route("Admin/[controller]")]`, `[Authorize]`, `[RequireScope("admin")]`, `[SwaggerTagGroup("Admin", 2)]`.
- `CommonController` (`Src/WebApi/Abstracts/CommonController.cs`): `[Route("[controller]")]`, `[SwaggerTagGroup("General", 0)]` — **NO `[Authorize]` and NO `[RequireInternalSecretKey]` by default**.

#### B. `Src/WebApi/Controllers/Apps/` (37 controllers — all inherit `AppController` / `[Authorize]`)
- **Stocktake / Inventory Audit**: `StockTakeController`, `StockTakeItemController`, `StockTakeRFIDItemController`.
- **Inbound & Procurement**: `PackingListController`, `PackingListItemController`, `PurchaseOrderController`, `PurchaseOrderItemController`, `PurchaseOrderRFIDItemController`, `InboundDeliveryController`, `InboundDeliveryItemController`, `InboundDeliveryRFIDItemController`.
- **Transfers & Repositioning**: `StockTransferOrderController`, `StockTransferOrderItemController`, `StockTransferOrderRFIDItemController`, `InventoryTransferTicketController`, `ChangePositionController`, `ChangePositionItemController`, `ChangePositionRFIDItemController`.
- **Outbound & Disposal**: `OutboundDeliveryController`, `StockDamageController`, `StockDamageItemController`, `StockDamageRFIDItemController`, `StockDamageReasonController`.
- **RFID Lifecycle & Batches**: `RFIDBatchController`, `RFIDBatchErrorItemController`, `RFIDController`, `RFIDStateHistoryController`.
- **Master Data, Stock & Infra**: `AccountController`, `AttachmentController`, `ObjectProcessingController`, `ProductController`, `ProductWarehouseController`, `StockHistoryController`, `WarehouseController`, `WarehouseLocationController`, `WarehouseLocationLevelController`, `WorkflowStateController`.

#### C. `Src/WebApi/Controllers/Admins/` (45 controllers + 4 `Endpoints/*.cs` — all inherit `AdminController` / `[Authorize]` + `[RequireScope("admin")]`)
- **Generic Endpoint Mixins (`Endpoints/`)**: `AdminCreateEndpoint`, `AdminReadEndpoint`, `AdminSoftDeleteEndpoint`, `AdminUpdateEndpoint`.
- **Identity & Access**: `AccountController`, `AppPermissionController`, `AppRoleController`, `IdentityController`, `StaffController`, `SiteController`.
- **Devices & Tracking**: `DeviceController` (CRUD on `Device`), `EpcTrackingController` (CRUD on `EpcTracking`), `ImportHistoryController`, `ReportV2Controller`, `AttachmentController`.
- **Products & Stock**: `ParentProductController`, `ParentProductSiteController`, `ParentProductStockHistoryController`, `ProductController`, `ProductSiteController`, `StockHistoryController`, `SupplierController`.
- **Warehouse Operations**: `PackingListController`, `PackingListItemController`, `PackingListReturnTransferOrderHistoryController`, `PurchaseOrderController`, `InboundDeliveryController`, `StockTransferOrderController`, `ChangePositionController`, `ChangePositionItemController`, `ChangePositionRFIDItemController`, `StockTakeController`, `StockDamageController`, `StockDamageReasonController`, `WarehouseController`, `WarehouseLocationController`, `WarehouseLocationLevelController`, `WorkflowStateController`.
- **RFID, Mapping & Sales/Returns**: `RFIDController`, `RFIDStateHistoryController`, `MappingEpcProductController`, `EPCReactivateController`, `SaleOrderController`, `SaleOrderItemController`, `ReturnSaleOrderItemController`, `ReturnSaleOrderRFIDItemController`, `ReturnTransferOrderController`, `ReturnTransferOrderReturnOrderController`, `ReturnTransferOrderReturnOrderParentProductController`.

#### D. `Src/WebApi/Controllers/Commons/` (29 files — inherit `CommonController`)
> **Critical Security Finding**: Out of 29 files in `Commons/`, **2** are completely commented out (`ResetDataController.cs` L1–8 and `EPCReactivateController.cs` L1–19), and `SettingController.cs` has `[Authorize]` on `UpdateVersion` (`L61`) only (`CheckVersion` is anonymous). **All other 26 active controllers in `Commons/` are completely unauthenticated** (plus `SettingController.CheckVersion`; no `[Authorize]` and no active `[RequireInternalSecretKey]`; 10 controllers including `SaleOrderController.cs` L17 have `//[RequireInternalSecretKey]` commented out):
- **Diagnostics / Test / Reset**:
  - `TestDataController.cs`: Active `POST /TestData/Purchase/{id}/Sync` (`[Transactional]`, unauthenticated).
  - `ResetDataController.cs`: Fully commented out (`L1–8`).
  - `ErrorLogController.cs`: Active `POST /ErrorLog/Create` (`multipart/form-data`, unauthenticated).
  - `SettingController.cs`: `GET /Setting/CheckVersion` (public/intentional) + `[Authorize] POST /Setting/UpdateVersion`.
- **Sync & Stock Mutation (Unauthenticated)**:
  - `SyncController.cs`, `SyncV2Controller.cs` (POS master/order/inventory batch sync + Excel/CSV stock imports via `ParentProductSiteService`/`ParentProductService`).
  - `StockController.cs` (`POST /Stock/SetStock`, `POST /Stock/SyncStockFromPos`).
  - `RFIDController.cs` (`POST /RFID/Init` — inserts hardcoded test EPCs with hardcoded `WorkflowId`/`StateId` GUIDs, L15–47).
- **POS/Ecom Integration & Master Lookups (Unauthenticated)**: `BrandController`, `EPCReactivateController` (commented out), `OutboundDeliveryController` (`POST /OutboundDelivery/Ecom/CreateBundle`), `ParentProductController`, `ParentProductSiteController`, `PermissionController`, `ProductCategoryController`, `PurchaseOrderController`, `ReturnSaleOrderController`, `SaleOrderController` (`BundleCreate`, `MapRfid`, `FixUnmappedSoldActiveRfid`, `Ecom/CreateDraft`, `Scan`), `SiteController`, `StockDamageReasonController`, `StockTakeController`, `StockTransferOrderController`, `SupplierController`, `VatTypeController`, `WarehouseController`, `WarehouseLocationController`, `WorkflowController`, `WorkflowStateController`, `WorkflowStepController`.

### 1.4 Application Services, Clients, Jobs, Domain & Persistence Inventory
- **Top-level `Src/Application/Services/` (5 files)**: `ReportService.cs`, `SettingService.cs`, `NonRfidProductMappingExportService.cs`, plus `PosSessionService.cs` and `PosSessionStaffService.cs` (both excluded in `Application.csproj` L37–38).
- **`Services/App/` (36 files + 6 subdirectories = 75+ files)**:
  - `StockTakeService.cs` + partials `.ScanCount.cs`, `.EpcClassify.cs`, `.SubmitV2.cs`, `StockTakeItemService.cs`, `StockTakeRFIDItemService.cs`.
  - `InboundDelivery/` (`InboundDeliveryService.cs`, `.Scan.cs`, `.SaveDraftV2.cs`, `.Autofix.cs`, `.CompleteRfid.cs`, `.CreateBundle.cs`, item services).
  - `StockTransferOrder/` (`StockTransferOrderService.cs`, `.Scan.cs`, `.SaveDraftV2.cs`, `StockTransferOrderSevice.Autofix.cs`, `.CompleteRfid.cs`, item services).
  - `PurchaseOrder/` (`PurchaseOrderService.cs`, `.Scan.cs`, `.SaveDraftV2.cs`, `.Import.cs`, item services).
  - `OutboundDelivery/` (`OutboundDeliveryService.cs`, `.CreateBundle.cs`, item services).
  - `ChangePositionService.cs`, `ChangePositionItemService.cs`, `ChangePositionRFIDItemService.cs`.
  - `StockDamage/` (`StockDamageService.cs`, item/reason services).
  - `PackingList/` (`PackingListService.cs`, `PackingListItemService.cs`).
  - `RFIDBatchService.cs`, `RFIDBatchService.Excel.cs`, `RFIDBatchErrorItemService.cs`, `RFIDService.cs`, `RFIDStateHistoryService.cs`, `RFIDStateHistoryService.Bulk.cs`.
  - `EPCReactivateService.cs` (fully commented out L1–440), `ObjectProcessingService.cs`, `InventoryTransferTicketService.cs` + `.Autofix.cs`, `SaleOrderService.cs`, `SyncService.cs`, `ProductWarehouseService.cs`, `WarehouseService.cs`, `WarehouseLocationService.cs`, etc.
- **`Services/Admin/`**: `SignalHub.cs`, `SignalRService.cs`, `DeviceService.cs`, `EpcTrackingService.cs`, `EPCReactivateService.cs` (commented out), `MappingEpcProduct/*` (4 files), `PackingList/*` (6 files), `ParentProductSiteService*.cs` (8 files), `ParentProductService*.cs` (6 files), `StockTakeService*.cs` (3 files), `StockTransferOrderService*.cs` (3 files), `PurchaseOrderService*.cs` (3 files), `InboundDeliveryService.cs`, `OutboundDeliveryService.cs`, `ReturnSaleOrder*`, `ReturnTransferOrder*`, `StockDamageService.cs`, `ShopeeService.cs`, `SendEmailService.cs`, etc.
- **`Services/Commons/` (13 files)**: `SyncServiceV2.cs` + partials `.MasterData.cs`, `.ParentProduct.cs`, `.InboundDelivery.cs`, `.OutboundDelivery.cs`, `.PurchaseOrder.cs`, `.SaleOrder.cs`, `.ReturnSaleOrder.cs`, `.PreOrder.cs`, `.StockAdjustment.cs`, `.StockHistory.cs`, `.StockTake.cs`, `.StockTransfer.cs`.
- **`Services/Ecom/`**: `OutboundDeliveryService.Ecom.cs`.
- **`Services/EcomStockSync/` (40 files)**: `EcomStockSyncOrchestratorService.cs`, `EcomStockQueueService.cs`, `EcomStockPhysicalTransactionGuardService.cs`, `EcomOrderDeltaSyncService.cs`, `EcomDailyInventoryReconciliationService.cs`, `EcomCommittedReconciliationService.cs`, `EcomMismatchCorrectionService.cs`, `EcomForceSyncBypassService.cs`, `EcomForceSyncBypassBatchService.cs`, `EcomOrderCancelStockService.cs`, `EcomRtsStockService.cs`, `EcomUninspectedCancelStockService.cs`, `EcomUninspectedScrapService.cs`, `EcomStockBackfillService.cs`, `ParentProductSiteStockWriter.cs` (PostgreSQL `FOR UPDATE` + atomic `UPDATE ... RETURNING`), `EcomOrderSyncLock.cs` (`pg_advisory_xact_lock`), `WmsCommittedQuantityService.cs`, `ShopeeStockSyncProvider.cs`, `TikTokShopStockSyncProvider.cs`, `TikTokShopInventoryWebhookService.cs`, etc.
- **`Services/Helpers/` (63 files)**: Service partial helpers (e.g., `StockTakeService.Helper.cs`, `InboundDeliveryService.Helper.cs`, `StockTransferOrderSevice.Helper.cs`, `RFIDBatchService.Hepler.cs`).
- **`RequestClients/`**: `Pos/` (`PosRequestClient*.cs`, 7 files), `Identity/` (`EggstechIdentityRequestClient*.cs`, 3 files), `Notification/` (`NotificationRequestClient*.cs`, 3 files), `Storage/` (`EggstechStorageRequestClient*.cs`, 3 files).
- **`Hangfire/` & `Consumers/`**: `HangfireEcomQueues.cs` (`pos-ecom`, `pos-ecom-order`, `pos-ecom-stock`, per-channel queues); `OrderCreatedConsumer.cs` (`IConsumer<OrderCreatedEvent>` — unmounted stub).
- **`Domain/Entities/` & `Infrastructure/`**: 69 entity/interface files (`RFID.cs`, `Device.cs`, `StockTake.cs`, `StockTransferOrder.cs`, `InboundDelivery.cs`, `OutboundDelivery.cs`, `ChangePosition.cs`, `ParentProductSite.cs`, `ParentProductSiteEcomStock.cs`, `IOptimisticLockEntity.cs`, `ObjectProcessing.cs`, etc.); `ApplicationDbContext.cs` + `ApplicationDbContext.DbSet.cs`; `Migrations/*` (latest: `20261130053503_AddAppEnvironmentCode.cs`, `20261021051704_CreateCompositeIndex.cs`, `20260928091115_MappingEpcProduct.cs`).
- **`Document/` & Root Docs**: `StockTake.ScanSubmitV2.md`, `MODULE_CHUYEN_VI_TRI_EPC.md`, `MODULE_MAPPING_EPC_PRODUCT.md`, `Document/pos_sync_performance_bottlenecks_report.md`, `Document/pos_to_epc_sync_flow_and_triggers_report.md`, `Document/performance_analysis_outbound_delivery_and_inventory_sync.md`, `Document/analysis_return_sale_order_bundle_create.md`.

---

## 2. Current Team Configurations & Config Mismatches (R1 / R2)

### 2.1 Configuration Files & Key Matrix (Secrets Redacted)

| Setting Path | `appsettings.json` (Base) | `appsettings.PosLocal.json` | `appsetting.Staging.json` (singular!) | `appsetting.stg.json` (singular!) | Runtime Prod (`docker-compose.*.yml` + GH Actions) |
|---|---|---|---|---|---|
| **Loaded by `Startup.cs` L54–55?** | Yes (always) | Only if `ASPNETCORE_ENVIRONMENT=PosLocal` | **NO** (`appsettings.Staging.json` expected) | **NO** (`appsettings.stg.json` expected) | Yes (`ASPNETCORE_ENVIRONMENT=Production` mounts `appsettings.Production.json`) |
| `WebApi:ShowStackTrace` | `true` | `true` | `true` | `true` | Inherited `true` unless overridden in `ENV_PROD_RFID` |
| `Swagger:Enable` | `true` (`Title: "RFID"`) | `true` | `true` | `true` | Inherited `true` unless overridden in `ENV_PROD_RFID` |
| `Migration:ApplyOnStartup` | `false` | `true` | `true` | `true` | Inherited `false` unless overridden |
| `Cors:Origins` | 6 origins (`localhost:3000–3002` + dev/stg domains) | 4 `localhost` origins | 2 origins | 5 origins | Defined by `appsettings.Production.json` or base |
| `Identity:BypassUserIds` | 1 GUID present | 1 GUID present | 1 GUID present | 1 GUID present | Inherited from `appsettings.json` unless overridden |
| `Service:Email` | Present | Present | **MISSING** (`ServiceAppsetting` throws if null) | Present | Supplied by `ENV_*` or base |
| `Service:InternalSecretKey` | **Absent** | **Absent** | **Absent** | **Absent** | Must come from `ENV_*` or middleware rejects `[RequireInternalSecretKey]` |
| `Hangfire:Enable` | `true` | `true` | `true` | `true` | Inherited `true` |
| `Hangfire:Queues` | `["epc","epc-stock","epc-email"]` | `["epc","epc-stock","epc-email"]` | `["epc"]` (missing `epc-stock`, `epc-email`) | `["epc","epc-stock","epc-email"]` | Inherited unless overridden |
| `Hangfire:Dashboard:Enable` | `true` (`Path: "/hangfire"`) | `true` | Absent | Absent | Inherited `true` from `appsettings.json` |
| `OpenTelemetry:Enable` | Absent | `true` (`ServiceName: "[Local] RFID API"`) | Absent | Absent | Absent unless in `ENV_*` |

### 2.2 Verified Configuration & Infrastructure Mismatches
1. **Filename Mismatch (`appsetting.*.json` vs `appsettings.*.json`)**: `Startup.cs` L55 calls `.AddJsonFile(Path.Combine("Appsettings", $"appsettings.{envName}.json"), true)`. Both `Src/Domain/Appsettings/appsetting.Staging.json` and `Src/Domain/Appsettings/appsetting.stg.json` use singular `appsetting.`, so they are **silently ignored** when `ASPNETCORE_ENVIRONMENT` is `Staging` or `stg`.
2. **All 4 Docker Composes Collapse to `ASPNETCORE_ENVIRONMENT=Production`**: `DockerComposes/docker-compose.{dev,staging,demo,prod}.yml` all set `ASPNETCORE_ENVIRONMENT=Production` and bind-mount `../Src/Domain/Appsettings/appsettings.Production.json`. All 4 compose files also reuse the same Traefik router identifier `traefik.http.routers.epc-api-dev.*`.
3. **CI Secret Append Hazard (`>>`)**: `.github/workflows/{dev,staging,demo,production}.yml` (L34–36) append (`cat <<EOF >> Src/Domain/Appsettings/appsettings.Production.json`) instead of overwrite (`>`). If a self-hosted runner workspace is not clean, appending creates malformed concatenated JSON.
4. **Base Config Inheritance Leak**: Because `appsettings.json` is loaded first (`Startup.cs` L54) and copied into the image (`Domain.csproj` L17), any key omitted from `${{ secrets.ENV_PROD_RFID }}` falls back to `appsettings.json` defaults: `WebApi:ShowStackTrace = true`, `Swagger:Enable = true`, `Hangfire:Dashboard:Enable = true`, `Cors:Origins` containing `localhost` and dev/stg origins, and `Identity:BypassUserIds` containing a bypass GUID.
5. **Infrastructure Limits & Timeouts**:
   - **Kestrel**: `MaxRequestBodySize = 1099511627776` (1 TB, `Startup.cs` L36) — exposes memory/disk exhaustion risk on multipart endpoints.
   - **EF Core CommandTimeout**: `options.CommandTimeout(1200)` (20 minutes, `ApplicationDbContext.cs` L19) — allows runaway queries/locks to hold DB connections and thread-pool threads for 20 minutes.
   - **SignalR**: `services.AddSignalR()` (`Startup.cs` L91) configures **no** `MaximumReceiveMessageSize`, `ClientTimeoutInterval`, `KeepAliveInterval`, or `EnableDetailedErrors`, and `SignalHub` has **no** authentication or connection-group mapping.
   - **Hangfire Queues**: `appsetting.Staging.json` only listens to `["epc"]`, dropping `epc-stock`, `epc-email`, and ecom queues (`HangfireEcomQueues.cs`: `pos-ecom`, `pos-ecom-order`, `pos-ecom-stock`). Worker count is left to `TripleSix.Core` `AddHangfireWorker` defaults.
   - **Fresh DB `APP_ENV` Trap**: Migration `20261130053503_AddAppEnvironmentCode.cs` L13–16 inserts `Setting(Code="APP_ENV", Value=null)`. Until `UpdateVersion` is called with `EnvCode`, `GET /Setting/CheckVersion?EnvCode=...` (`SettingController.cs` L31–33) throws `"Môi trường không đúng"`.

---

## 3. End-to-End Backend EPC Scan & Sync Flows (R1 / R2)

### 3.1 RF Settings Ownership Verification (`SettingController` & `DeviceController`)
- **Verified**: `epc.api` **neither stores nor pushes any RFID RF settings** (`power`, `Q`, `session`, `target`, `region`, `rssi` threshold, `DRM`, `scanTime`, `interval`).
  - `SettingCodes.cs` (L3–432) only holds sequence counters, `CURRENT_VERSION`, `ANDROID_URL`, `IOS_URL`, `APP_ENV`, and ecom/MISA integration keys.
  - `SettingController.cs` (`Commons/`, L16–80) only exposes `CheckVersion` and `UpdateVersion`.
  - `Device.cs` (L4–38) and `Admins/DeviceController.cs` / `DeviceService.cs` only manage `Code`, `Name`, `Ip`, `Mac`, `Port`, `Description`, `IsActive`, `SiteId` (no `App/` device endpoint exists).
- **Conclusion**: 100% of RF parameters live exclusively on `epc-app`.

### 3.2 Workflow-by-Workflow Backend Trace

| Workflow | Controller & Endpoint(s) | Validation & DB Write | Async / Hangfire / Delay | SignalR Event & Response |
|---|---|---|---|---|
| **StockTake (`ScanCount` + `SubmitV2` + `Complete`)** | `Apps/StockTakeController.cs`:<br>`POST App/StockTake/Scan` (`[Transactional]`, L51–58)<br>`PUT App/StockTake/Submit` (`[Transactional]`, L64–71)<br>`PUT App/StockTake/{id}/Complete` (`[Transactional]`, L73–80) | **ScanCount** (`StockTakeService.ScanCount.cs` L18–155): `NormalizeEpcList` (distinct Ordinal, no Trim/Upper), projection on `StockTake`, loads 6 `WorkflowState` IDs, queries `Db.RFID.Where(x => allScannedEPCs.Contains(x.Epc))`, runs `ClassifyEpcResultType` (`StockTakeService.EpcClassify.cs` L89–164), returns `{ TotalScanned, ValidCount, InvalidCount, NotFoundCount }`. No DB mutation.<br>**SubmitV2** (`StockTakeService.SubmitV2.cs` L16–104): Checks `ObjectProcessing` + `Draft/Processing`, atomic `ExecuteUpdateAsync` -> `STOCK_TAKE_HANDLING`, `ObjectProcessingService.StartAsync`, enqueues `JobSubmitV2`. | `JobSubmitV2` (`StockTakeService.SubmitV2.cs` L109–199): **0 ms delay** -> `ProcessSubmitV2Async` (skips duplicates, calls `ValidateEPC`, inserts `StockTakeRFIDItem` + updates `StockTakeItem.ActualQuantity` & aggregates) -> restores `PreviousStateId` -> `ObjectProcessing.EndAsync`.<br>`JobProcessComplete` (`StockTakeService.cs` L1204+): **`await Task.Delay(10000)`** (L1208) -> autofix (`ChangePositionService.CreateAndComplete`, `InventoryTransferTicketService.CreateBundle`, Lost<->Active) -> enqueues `JobComplete` (L1237/1893). | `SubmitV2` returns HTTP 200 immediately; `JobSubmitV2` broadcasts `SignalREvents.SaveDraft` (`"SaveDraft"`) to `Clients.All` (`AccountIds = [accountId]`).<br>`Complete` broadcasts `SignalREvents.Complete` (`"Complete"`). |
| **StockTransferOrder** | `Apps/StockTransferOrderController.cs`:<br>`POST App/StockTransferOrder/{id}/Scan` (`[Transactional]`, L72–79)<br>`POST App/StockTransferOrder/{id}/SaveDraft` (`[Transactional]`, L90–97)<br>`PUT App/StockTransferOrder/Submit` (`[Transactional]`, L45–52) | **ScanCount** (`StockTransferOrderService.Scan.cs` L223–387): Rejects not-found, in-other-active-order, unmapped `ProductId`, Sold/Returned/Cancelled/ReceiptConfirmed; auto-fixes Lost/wrong-warehouse via `ApplyAutoFixForStockTransferOrderAsync` **during ScanCount** (mutates DB).<br>**SaveDraftV2** (`StockTransferOrderService.SaveDraftV2.cs` L23–93): `ObjectProcessing` + `Draft` -> `HANDLING` -> enqueues `JobSaveDraftV2`. | `JobSaveDraftV2` (L95–175): 0 ms delay -> `ProcessSaveDraftV2Async` (resolves `ProductId` from `RFID`, creates `StockTransferOrderItem` + `StockTransferOrderRFIDItem`, runs autofix).<br>`JobSaveDraft` (legacy, `StockTransferOrderService.cs` L1063): **`Task.Delay(10000)`**.<br>`JobComplete` (L1122+): 0 ms delay (`Task.Delay` commented out L1124) -> creates `OutboundDelivery` + deducts stock + syncs POS. | `SaveDraftV2` -> `SignalREvents.SaveDraft`; `Complete` -> `SignalREvents.Complete`. |
| **InboundDelivery** | `Apps/InboundDeliveryController.cs`:<br>`POST App/InboundDelivery/{id}/Scan` (`[Transactional]`, L37–44)<br>`POST App/InboundDelivery/{id}/SaveDraft` (`[Transactional]`, L64–71)<br>`PUT App/InboundDelivery/Complete` (`[Transactional]`, L73–80) | **ScanCount** (`InboundDeliveryService.Scan.cs` L247–426): Checks expected EPCs on `StockTransferOrder`, classifies Sold/Cancelled/Lost/WrongBranch (uses **hardcoded warehouse GUID** `0ede6ef6-260a-41e1-8e44-a3a817eec817` at L351), **mutates DB** via `ApplyAutoFixForInboundDeliveryAsync` (L386).<br>**SaveDraftV2** (`InboundDeliveryService.SaveDraftV2.cs` L21–83): `PROCESSING` -> `HANDLING` + `ObjectProcessing.StartAsync` -> enqueues `JobSaveDraftV2`. | `JobSaveDraftV2` (L85–166): 0 ms delay -> `ProcessSaveDraftV2Async` (uses `rfidWarehouse.SiteId == null` for central warehouse at L438, auto-fixes on save draft).<br>Legacy `JobSaveDraft` (`InboundDeliveryService.cs` L1138, L1156) and `JobComplete` (L1200, L1224) each have **2x `Task.Delay(10000)` = 20 s artificial delay**. | `SaveDraftV2` -> `SignalREvents.SaveDraft`; `Complete` -> `SignalREvents.Complete`. |
| **PurchaseOrder** | `Apps/PurchaseOrderController.cs`:<br>`POST App/PurchaseOrder/Scan` (no `[Transactional]`, L61–67)<br>`POST App/PurchaseOrder/SaveDraftV2` (`[Transactional]`, L78–85)<br>`PUT App/PurchaseOrder/{id}/Complete` (`[Transactional]`, L96–103) | **ScanCount** (`PurchaseOrderService.Scan.cs` L333–518): Requires `RFID_RECEIPT_CONFIRMED` state; checks duplicates in current PO / other POs using **hardcoded StateId GUIDs** (L95, L415).<br>**SaveDraftV2** (`PurchaseOrderService.SaveDraftV2.cs` L19–91): `DRAFT` -> `HANDLING` + `ObjectProcessing` -> enqueues `JobSaveDraftV2`. | `JobSaveDraftV2`: 0 ms delay.<br>Legacy `JobSaveDraft` (`PurchaseOrderService.cs` L1040) and `JobComplete` (L1113) each sleep **`Task.Delay(10000)`** (10 s). | `SaveDraftV2` -> `SignalREvents.SaveDraft`; `Complete` -> `SignalREvents.Complete`. |
| **OutboundDelivery** | `Apps/OutboundDeliveryController.cs`, `Commons/OutboundDeliveryController.cs` | App `Create`/`BundleCreate`/`CompleteInternal` (`OutboundDeliveryService.cs` L126–350): Validates stock (`ProductWarehouse.StockQuantity`), calls `ProductWarehouseService.UpdateMultiple` or `UpdateStockForAdmin`, writes `StockHistory` + `StockHistoryRFIDItem`, sets `OUTBOUND_DELIVERY_COMPLETED`.<br>`EcomCreateBundle` (`OutboundDeliveryService.Ecom.cs` L9–77): Non-RFID ecom deduction by `ParentProductId`. | Synchronous within request (`[Transactional]`), except `Create` schedules `AutoGenerateCode` at +2 s (L31). | Synchronous HTTP result. |
| **ChangePosition** | `Apps/ChangePositionController.cs`:<br>`CreateDraft` (L27), `Scan` (`[Transactional]`, L36), `SubmitScan` (`[Transactional]`, L45), `DeleteEPC` (L54), `Complete` (`[Transactional]`, L80) | **Synchronous (no Hangfire)**: `Scan` (`ChangePositionService.cs` L593–622) -> `ValidateEPCsOnly` (requires `RFID_ACTIVE`, checks not already at `ToWarehouseLocationId` and same `WarehouseId`; no DB write). `SubmitScan` (L624–645) -> `ValidateAndCreateItemsOptimized` (inserts `ChangePositionItem` + `ChangePositionRFIDItem`). `Complete` -> `ProcessSubmitAsync` updates `RFID.WarehouseLocationId`, logs `RFIDStateHistory` & `WarehouseLocationHistory`. | None (all synchronous). | Synchronous HTTP result. |
| **RFIDBatch** | `Apps/RFIDBatchController.cs`:<br>`Scan` (L87), `Submit` (`[Transactional]`, L95), `Complete` (`[Transactional]`, L104) | `Scan` (`RFIDBatchService.cs` L178–216) uses `StringComparer.OrdinalIgnoreCase` & `Chunk(BulkChunkSize)`, validates batch membership and states (`CREATED`, `LOST`, `BATCH_CANCELLED`, `SENT_TO_SUPPLIER`). `Submit` -> `RFID_BATCH_HANDLING` + `ObjectProcessing`. | `JobSubmit` (`RFIDBatchService.cs` L273) and `JobComplete` (L473) both sleep **`Task.Delay(10000)`** (10 s). `Complete` marks unconfirmed `CREATED`/`SENT_TO_SUPPLIER` EPCs as `RFID_BATCH_CANCELLED`. | `SignalREvents.SaveDraft` / `SignalREvents.Complete`. |
| **StockDamage** | `Apps/StockDamageController.cs`:<br>`Scan` (L65), `SaveDraft` (`[Transactional]`, L82), `Complete` (`[Transactional]`, L73) | `SaveDraft` (`StockDamageService.cs` L328–359) accepts `RFID_ACTIVE` or `RFID_LOST` in matching `WarehouseId`. `Complete` transitions EPCs to `RFID_OPERATIONALLY_CANCELLED` and deducts stock via `ProductWarehouseService.UpdateMultiple`. | `JobSaveDraft` (`StockDamageService.cs` L496) and `JobComplete` (L571) both sleep **`Task.Delay(10000)`** (10 s). | `SignalREvents.SaveDraft` / `SignalREvents.Complete`. |
| **EPCReactivate** | `Commons/EPCReactivateController.cs` | **Disabled**: `App/EPCReactivateService.cs` (L1–440), `Admin/EPCReactivateService.cs` (L1–6), and `Commons/EPCReactivateController.cs` (L1–19) are all commented out. | — | — |
| **EpcTracking / Detection** | `Admins/EpcTrackingController.cs` | `EpcTrackingService.cs` (`GetPage`, `Create`, `Update`, `Delete`, `GetByRfidIdAndSaleOrderId`). Admin-only tracking table; not part of handheld UHF Geiger/detection scan loop. | — | — |
| **POS / Ecom Sync** | `Commons/SyncController.cs`, `Commons/SyncV2Controller.cs` | `SyncServiceV2*.cs` enqueues Hangfire batch sync jobs (`ParentProduct`, `ParentProductSite`, `SaleOrder`, `PurchaseOrder`, etc.) from `PosRequestClient` and CSV/Excel imports (`ParentProductSiteStockWriter` uses PostgreSQL `FOR UPDATE` + atomic `UPDATE ... RETURNING`). | Hangfire background batches (`epc`, `epc-stock`). | Hangfire / email / Telegram alerts (`EcomStockSync`). |

### 3.3 Documentation vs. Code Discrepancies Verified
- `Src/Application/Services/App/StockTake.ScanSubmitV2.md` L152 states that `WarehouseId == null || ProductId == null` classifies as `ErrorBlockingStatus`, whereas actual code in `StockTakeService.EpcClassify.cs` L129–130 returns `StockTakeRFIDItemResultType.ErrorWrongSKU`.

---

## 4. Backend Root-Cause & Latent Risk Assessment + Production Proposals (R2)

### 4.1 Role in Reported Scan Failures (>60 cm Ideal & Close-Range Occluded)
1. **Direct RF Cause**: **None.** Because `epc.api` stores and pushes zero RF parameters (`power`, `Q`, `session`, `region`, `rssi`, `DRM`), backend configuration cannot directly cause a tag not to be read at >60 cm or when occluded at close range.
2. **Backend Amplification / "Scan Appears Lost or Uncounted" Mechanisms**:
   - **EPC Normalization Mismatch (`Ordinal` without `Trim`/`ToUpper`)**: `StockTakeService.ScanCount.cs` L157–173 (`NormalizeEpcList`), `InboundDeliveryService.Scan.cs` L258, `StockTransferOrderService.Scan.cs` L231, `PurchaseOrderService.Scan.cs` L41, and `ChangePositionService.cs` L612 do not trim whitespace or normalize hex casing before `Db.RFID.Where(x => epcs.Contains(x.Epc))` (PostgreSQL exact `= ANY(...)`). Any casing mismatch (`a001` vs `A001`) causes silent `NotFound` / `Invalid` classification.
   - **Strict State Guards & Unmapped EPCs**: `ChangePosition` requires `RFID_ACTIVE` (`ChangePositionService.cs` L916–918); `PurchaseOrder` requires `RFID_RECEIPT_CONFIRMED` (`PurchaseOrderService.Scan.cs` L496); `StockTake` blocks `RFID_SOLD` / `RFID_IN_TRANSACTION` / `RFID_BATCH_CANCELLED` (`StockTakeService.EpcClassify.cs` L119–122). Hardcoded warehouse/state GUIDs (`InboundDeliveryService.Scan.cs` L351, `PurchaseOrderService.Scan.cs` L95/415) cause cross-environment misclassification (`WRONGBRANCH_OTHER` vs `WRONGBRANCH_CENTRAL`).
   - **Side-Effecting `ScanCount` Endpoints**: `InboundDeliveryService.ScanCount` (L386) and `StockTransferOrderService.ScanCount` (L347) **mutate DB state (`ApplyAutoFix...`) during a Scan**, creating `InventoryTransferTicket` records and changing `RFID_LOST` -> `RFID_ACTIVE` before the user submits.

### 4.2 Unrecorded Backend Latent Production Risks (High-Concurrency & Operational)
1. **Uncommitted-Transaction vs. Hangfire Race Condition (CRITICAL)**:
   - `StockTakeController.Submit`, `InboundDeliveryController.SaveDraftV2`, `StockTransferOrderController.SaveDraftV2`, `PurchaseOrderController.SaveDraftV2`, `RFIDBatchController.Submit`, and `StockDamageController.SaveDraft` all carry `[Transactional]`.
   - Each service executes `StateId = HANDLING`, `ObjectProcessingService.StartAsync(...)`, and `BackgroundJobClient.EnqueueExternal(...)` **before the `[Transactional]` HTTP DB transaction commits**.
   - In the new **V2** jobs (`StockTakeService.JobSubmitV2`, `InboundDeliveryService.JobSaveDraftV2`, `StockTransferOrderService.JobSaveDraftV2`, `PurchaseOrderService.JobSaveDraftV2`), the old `Task.Delay(10000)` workaround was removed (**0 ms delay**). Under fast Hangfire polling, the worker can run before the HTTP transaction commits, fail to see `HANDLING`, skip `RestoreStockTakeStateAsync`, or deadlock — potentially leaving a ticket **permanently stuck in `HANDLING` + `ObjectProcessing` lock**.
   - Conversely, the 12 legacy jobs with `await Task.Delay(10000)` (`InboundDeliveryService.cs` has **20 s** per job) tie up Hangfire worker threads and enforce a mandatory 10–20 s stall per submit/complete.
2. **Multi-PDA & Chunked-Submit Lock Contention (`HANDLING` + `ObjectProcessing`)**:
   - `SubmitV2` / `SaveDraftV2` transitions the entire document (`StockTake`, `InboundDelivery`, `StockTransferOrder`, `PurchaseOrder`) to `*_HANDLING` and inserts a unique `ObjectProcessing` row.
   - If two PDAs scan the same `StockTake` concurrently, or if a single PDA sends chunked `Submit` batches back-to-back before the first Hangfire job completes, the second request fails with `DonotHandleException` (`"Phiếu kiểm kho đã được xử lý bởi thao tác khác"` / `"Phiếu đang được xử lý"`).
3. **Unbounded `Contains(x.Epc)` Queries & Heavy Navigation Loading**:
   - Unlike `RFIDBatchService.cs` (which chunks by `BulkChunkSize`, L811), `StockTakeService.ScanCount` (L58), `StockTakeService.SubmitV2` (L234), `InboundDeliveryService.ScanCount` (L273), `StockTransferOrderService.ScanCount` (L260), and `ChangePositionService` (L842, L1109) pass unbounded `epcs.Contains(x.Epc)` lists directly to Npgsql/PostgreSQL and load multiple `.Include(...)` navigations inside `Db.BeginTransactionAsync()`.
4. **SignalR `Clients.All` Broadcasts, Missing Auth & Default Timeouts**:
   - `SignalRService.Send` (`SignalRService.cs` L16) calls `SignalHubContext.Clients.All.SendAsync(...)` over an unauthenticated `/hub` endpoint (`SignalHub.cs` L5). Every connected PDA and admin browser receives all events for all users/warehouses (amplifying traffic and leaking operational payloads), and default SignalR timeouts/payload limits are unconfigured for flaky warehouse Wi-Fi.
5. **Optimistic Locking Gap (`IOptimisticLockEntity`)**:
   - `ParentProductSite` implements `IOptimisticLockEntity` (`uint Version`) (`ParentProductSite.cs` L4, L58), **but** `ParentProductSite.Configure()` (L70–80) never calls `builder.UsePostgresXminConcurrency()` (unlike `ParentProductSiteEcomStock.cs` L61). Furthermore, **0** `DbUpdateConcurrencyException` handlers exist anywhere in `Src/Application/`. Stock updates rely instead on `ParentProductSiteStockWriter` (`FOR UPDATE` + atomic SQL) and `EcomOrderSyncLock` (`pg_advisory_xact_lock`).
6. **Severe Production Security & Config Exposure**:
   - **26 completely unauthenticated active `Commons/` controllers** (plus `SettingController.CheckVersion`, with 2 commented-out files `ResetDataController.cs` and `EPCReactivateController.cs`; incl. `TestDataController`, `SyncController`, `SyncV2Controller`, `StockController`, `RFIDController.Init`, `SaleOrderController` with `//[RequireInternalSecretKey]` commented out, etc.) are publicly callable on the API host.
   - `WebApi:ShowStackTrace: true`, `Swagger:Enable: true`, `Hangfire:Dashboard:Enable: true`, `Identity:BypassUserIds` inherited from `appsettings.json` unless explicitly overridden in `ENV_PROD_RFID`.
   - `Startup.cs` L36 `MaxRequestBodySize = 1 TB`; `ApplicationDbContext.cs` L19 `CommandTimeout(1200)`.

### 4.3 Production Recommendations (Separated: Config vs. Code/Architecture)

#### A. Production Configuration & Infrastructure Changes (Zero Code Edits Required)
1. **Override Risky Base Keys in Production Secrets (`ENV_PROD_RFID` -> `appsettings.Production.json`)**:
   - Explicitly set `"WebApi": { "ShowStackTrace": false }`, `"Swagger": { "Enable": false }`, `"Migration": { "ApplyOnStartup": false }`, `"Hangfire": { "Dashboard": { "Enable": false } }` (or restrict via Traefik IP allowlist/VPN), `"Identity": { "BypassUserIds": [] }`, `"Cors": { "Origins": ["<exact-prod-admin-origin>"] }`, and non-empty `"Service": { "InternalSecretKey": "<rotated-secret>" }` (`InternalSecretKeyMiddleware.cs` L32).
2. **Fix CI Workflow `>` Overwrite & Separate Compose Router Names**:
   - Change `cat <<EOF >> Src/Domain/Appsettings/appsettings.Production.json` to `>` (overwrite) in `.github/workflows/{dev,staging,demo,production}.yml` (L34).
   - Rename `traefik.http.routers.epc-api-dev.*` uniquely per environment in `DockerComposes/docker-compose.{staging,demo,prod}.yml`.
3. **Fix Staging Config Filenames & Queues**:
   - Rename `Src/Domain/Appsettings/appsetting.Staging.json` and `appsetting.stg.json` to plural `appsettings.Staging.json` / `appsettings.stg.json` (matching `Startup.cs` L55) and add `epc-stock`, `epc-email` to `appsetting.Staging.json` `Hangfire:Queues` + `Service:Email`.
4. **Seed `APP_ENV` Before Production App Rollout**:
   - Populate `Setting` row `APP_ENV = "PRODUCTION"` (via authenticated `POST /Setting/UpdateVersion` with `EnvCode=PRODUCTION`) so `CheckVersion` (`SettingController.cs` L31–33) does not reject `epc-app` startup checks.

#### B. Code & Architecture Hardening Changes (Recommended Post-Verification Backlog)
1. **Eliminate `[Transactional]` + `Task.Delay(10000)` Enqueue Race**:
   - Remove `[Transactional]` from read-only `ScanCount`/`Scan` endpoints (`StockTakeController.Scan`, `InboundDeliveryController.ScanCount`, `StockTransferOrderController.ScanCount`, `ChangePositionController.Scan`) and from Hangfire-enqueuing `SubmitV2`/`SaveDraftV2`/`Complete` controller actions; instead commit the `HANDLING` state + `ObjectProcessing` insert *before* calling `BackgroundJobClient.EnqueueExternal(...)`, then remove all 12 `Task.Delay(10000)` calls.
2. **Fix Multi-PDA / Chunked Submit Contention**:
   - On `StockTakeService.SubmitV2` / `SaveDraftV2`, either support idempotent batch append without locking the document in `HANDLING` for the whole duration, or have `epc-app` serialize chunks and await SignalR `SaveDraft` per chunk (or raise chunk size / use optimistic batch queue).
3. **Normalize EPCs & Chunk DB `Contains` Queries**:
   - Update `NormalizeEpcList` (`StockTakeService.ScanCount.cs` L157) and sibling services (`InboundDeliveryService`, `StockTransferOrderService`, `PurchaseOrderService`, `ChangePositionService`) to `.Trim().ToUpperInvariant()` and chunk `Contains` queries (e.g., 500–1,000 EPCs per batch, matching `RFIDBatchService.cs` L811).
   - Replace hardcoded GUIDs in `InboundDeliveryService.Scan.cs` L351 and `PurchaseOrderService.Scan.cs` L95/415 with `SiteId == null` / `WorkflowStateService` lookups.
4. **Lock Down `Commons/` Controllers & SignalR `/hub`**:
   - Uncomment `[RequireInternalSecretKey]` on POS/Ecom webhook/sync controllers (`SaleOrderController.cs`, `SyncController`, `SyncV2Controller`, `StockController`, etc.), disable/remove `TestDataController` and `Commons/RFIDController.Init` in `Production`, add `[Authorize]` + user/group routing (`Clients.Users(...)` / `Clients.Group(...)`) to `SignalHub` & `SignalRService.Send`, and tune `AddSignalR` (`KeepAliveInterval`, `ClientTimeoutInterval`, `MaximumReceiveMessageSize`) + `MaxRequestBodySize` + `CommandTimeout`.
5. **Fix `ParentProductSite` Optimistic Locking**:
   - Add `builder.UsePostgresXminConcurrency()` in `ParentProductSite.Configure()` (matching `ParentProductSiteEcomStock.cs` L61) or remove unused `IOptimisticLockEntity` where raw SQL `FOR UPDATE` is exclusively used.
