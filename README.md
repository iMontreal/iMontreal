# Software Developer | C#/.NET & C++

C# (.NET) ve C++ kullanarak iş yazılımları, ERP sistemleri, backend servisleri ve Windows masaüstü uygulamaları geliştiriyorum.

Çalışmalarım ağırlıklı olarak kurumsal yazılım mimarileri, veri yönetimi, muhasebe ve stok süreçleri üzerine yoğunlaşıyor. Bunun yanında Windows API, DLL mimarileri, bellek yönetimi ve ağ protokolleri gibi sistem programlama konularıyla da ilgileniyorum.

Yazılım geliştirirken veri tutarlılığı, sürdürülebilirlik, hata yönetimi ve test edilebilirliği ön planda tutuyorum. Teorik bilgiyi çalışan uygulamalara dönüştürmeye ve geliştirdiğim sistemlerin teknik ayrıntılarını anlamaya önem veriyorum.
Discord adım: psychicdriving
Instagram: worldateofficial
X: harbxrbutcher

## Technical Skills

**Backend & Distributed Systems**
- C# / .NET 10
- ASP.NET Core Minimal API, JWT Authentication & RBAC
- PostgreSQL (`FOR UPDATE SKIP LOCKED`), SQL Server (`RowVersion`) & SQLite (WAL)
- Redis (Lua TokenBucket Rate Limiting & Redis Streams)
- Distributed Patterns: Transactional Outbox, Saga Compensation, Idempotency & Circuit Breaker
- Binary TCP Protocols (`System.IO.Pipelines` + CRC32 Segmented WAL)
- UBL-TR 1.2 XML & Docker Compose

**Desktop & Web Tooling**
- Windows Forms & Embedded Telemetry Consoles
- Local Studio Web Dashboards (HTML/JS + REST + Prometheus `/metrics`)
- ImGui & Node.js Tools

**Systems Programming & Security (C++20 / Win32)**
- Modern C++20, CMake & MSVC (`/W4 /WX`)
- Win32 Process/Memory Inspection (`VirtualQueryEx`, `WinVerifyTrust`, `BCrypt`)
- PE32+ Parser, IAT/Inline Hook Detection & Lock-Free SPSC Ring Buffers
- Hardware-Bound Licensing (Windows TPM 2.0 CNG, `AES-256-GCM`, `ECDSA P-256`, HWID)

**Testing & CI**
- xUnit (unit, concurrency, PostgreSQL/Redis & SQL Server container integration tests) & CTest
- Git & GitHub Actions

## Featured Projects

### Distributed Systems, Messaging & Enterprise Backend

**[meridian-ledger](https://github.com/iMontreal/meridian-ledger)**

Distributed double-entry settlement engine in .NET 10 combining integer-precision accounting (`Sum(BalanceKurus) == 0`), Transactional Outbox, Saga auto-compensation, Redis Lua rate limiting, and Circuit Breaker resilience.

- PostgreSQL `FOR UPDATE SKIP LOCKED` outbox worker polling and Redis Streams (`XADD`/`XREADGROUP`) event delivery with persistent `InboxProcessed` deduplication.
- `Idempotency-Key` request-hash caching, exponential backoff retries, Dead-Letter Queue (`DLQ`) replay, Prometheus `/metrics`, and a standalone `MeridianLedger.Relay` worker.
- Load tested locally at `848-982 req/sec` (`Concurrency=16`, zero double-spends, `100%` balance conservation) with `postgres:16` and `redis:7` integration CI.

**[pulse-mq](https://github.com/iMontreal/pulse-mq)**

Custom binary TCP message broker built from scratch in .NET 10 using `System.IO.Pipelines` and segmented CRC32 Write-Ahead Logs (`WAL`), without external broker libraries.

- Custom `PMv1` big-endian framing (`Magic`, `OpCode`, `CorrelationId` request multiplexing, `CRC32` frame integrity) resilient to TCP packet fragmentation.
- Multi-segment `.wal` storage with crash recovery truncating torn-write tail bytes, plus Consumer Group lease tracking, `.chk` offset checkpoints, `Nack` redelivery, and automatic `.dlq` routing.
- Measured loopback wire throughput of `8,202 msg/sec` (`p50=0.106 ms`) for single pipelined frames and `83,299 msg/sec` (`20.34 MiB/sec`) for batched frames.

**[meridian-erp](https://github.com/iMontreal/meridian-erp)**

Multi-warehouse ERP core covering inventory control, P2P three-way matching, double-entry accounting, JWT RBAC API, GİB UBL-TR e-Invoice XML export, and embedded TPM 2.0 + AES-256 hardware licensing.

- Dual database provider (`SqliteErpService` + `SqlServerErpService` via shared `RelationalErpService` / `ISqlDialect`) with `RowVersion` optimistic concurrency.
- Prevention of duplicate reservations and negative inventory under concurrent order confirmations.
- Three-way matching between purchase orders, goods receipts (`GR/IR`), and vendor invoices.
- Balanced journal entries aligned with the Turkish Uniform Chart of Accounts (`Tek Düzen Hesap Planı`).
- JWT Bearer role-based endpoints (`Admin`, `Sales`, `Warehouse`, `Accountant`), `Idempotency-Key` protection, `SalesOrderUblExporter`, and `ErpLicenseGuard` (`MeridianAuth` integration).
- Windows Forms desktop client (`Lisans & TPM 2.0` view), built-in web portal, and `docker-compose.yml` (`meridian-api` + `mssql`).

**[ubl-tr-efatura](https://github.com/iMontreal/ubl-tr-efatura)**

A .NET 10 UBL-TR 1.2 engine for generating, parsing and validating Turkish e-Invoice XML documents, paired with an interactive browser studio (`UblTr.Studio`) and CLI.

- Zero-dependency XML generation and parsing using `System.Xml.Linq`.
- 10-digit VKN and 11-digit TCKN checksum validation.
- Multi-rate VAT, kuruş-exact discount distribution, `İstisna` and `Tevkifat` withholding calculations.
- Interactive web studio (`http://127.0.0.1:5142`) with live XML verification and printable HTML preview.

**[mrp-bom-engine](https://github.com/iMontreal/mrp-bom-engine)**

A production planning engine focused on Bill of Materials (BOM) DAG validation, time-phased MRP planning, and lot traceability, with an interactive web studio (`MrpBom.Studio`).

- Three-color DFS cycle detection reporting exact circular dependency paths.
- Diamond BOM explosion with scrap factors and shared sub-assembly aggregation.
- Safety stock, MOQ / order-multiple lot sizing, scheduled receipt cutoff dates, and backward lead-time scheduling.
- FEFO/FIFO lot allocation excluding expired stock and multi-tier forward/backward recall graph.

**[meridian-auth](https://github.com/iMontreal/meridian-auth)**

Web-managed ERP licensing and hardware-bound authentication system backed by AES-256-GCM, ECDSA P-256 signatures, HWID binding, and Windows TPM 2.0.

- Per-license `AES-256-GCM` envelopes with `AAD` bound to hardware identity and signed by the authority with `ECDSA P-256`.
- Non-exportable `RSA-2048` keys inside `Microsoft Platform Crypto Provider` (`TPM 2.0`) wrapping DEKs via `RSA-OAEP-SHA256` and signing `RSA-PSS` challenges.
- Composite `HWID` collector combining Windows `MachineGuid`, SMBIOS UUID, and system disk volume serial.
- JWT-protected web control panel (`MeridianAuth.Web`) with SQLite WAL persistence, ERP module entitlements, AES-256 envelope inspector, hardware reset, and live kill-switch.

### Windows Systems Programming, Security & Tooling

**[sentinel-sysmon](https://github.com/iMontreal/sentinel-sysmon)**

Zero-dependency modern C++20 (`/W4 /WX`) Win32 process, Authenticode trust, PE32+ and memory/hook integrity sensor with an embedded Winsock2 SOC telemetry console.

- Bounds-checked PE32/PE32+ header, section, export, and IAT parser alongside `WinVerifyTrust` / `CryptQueryObject` / `BCrypt` SHA-256 verification.
- IAT pointer bounds auditing, on-disk vs in-memory executable prologue diffing (`E9`, `FF 25`, `48 B8 .. FF E0`), and `VirtualQueryEx` `MEM_PRIVATE` executable/RWX scanning.
- Lock-free cache-aligned (`alignas(64)`) SPSC telemetry ring buffer verified in CTest on `100,000` ordered events.

**[Hitman-Absolution-Kontratlar](https://github.com/iMontreal/Hitman-Absolution-Kontratlar)**

Local server emulation and x86 `dinput8.dll` proxy hook developed to restore Hitman: Absolution Contracts mode after official servers shut down.

**[steam-hour-booster](https://github.com/iMontreal/steam-hour-booster)**

Node.js application for managing Steam account activity with a local web UI and VDS deployment scripts.

**[ImGuiBuilder-main](https://github.com/iMontreal/ImGuiBuilder-main)**

C++ interface design archive for building ImGui layouts.
