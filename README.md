# Software Developer | C#/.NET & C++

C# (.NET) ve C++ kullanarak iş yazılımları, ERP sistemleri, backend servisleri ve Windows masaüstü uygulamaları geliştiriyorum.

Çalışmalarım ağırlıklı olarak kurumsal yazılım mimarileri, veri yönetimi, muhasebe ve stok süreçleri üzerine yoğunlaşıyor. Bunun yanında Windows API, DLL mimarileri, bellek yönetimi ve ağ protokolleri gibi sistem programlama konularıyla da ilgileniyorum.

Yazılım geliştirirken veri tutarlılığı, sürdürülebilirlik, hata yönetimi ve test edilebilirliği ön planda tutuyorum. Teorik bilgiyi çalışan uygulamalara dönüştürmeye ve geliştirdiğim sistemlerin teknik ayrıntılarını anlamaya önem veriyorum.
Discord adım: psychicdriving
Instagram: worldateofficial
X: harbxrbutcher

## Technical Skills

**Backend & Enterprise Development**
- C# / .NET 10
- ASP.NET Core Minimal API, JWT Authentication & RBAC
- SQL Server (T-SQL, LocalDB / Container) & SQLite (WAL)
- Optimistic Concurrency Control & ACID Transactions
- UBL-TR 1.2 XML & Docker Compose

**Desktop & Web Tooling**
- Windows Forms
- Local Studio Web Dashboards (HTML/JS + REST)
- ImGui & Node.js Tools

**Systems Programming**
- C++
- Win32 API & x86/x64 DLL Proxy / Hooking
- MinHook & HTTP / Game Protocol Analysis

**Testing & CI**
- xUnit (unit, concurrency & DB integration tests)
- Git & GitHub Actions

## Featured Projects

### Enterprise Software & ERP

**[meridian-erp](https://github.com/iMontreal/meridian-erp)**

Multi-warehouse ERP core covering inventory control, P2P three-way matching, double-entry accounting, JWT RBAC API, and GİB UBL-TR e-Invoice XML export.

- Dual database provider (`SqliteErpService` + `SqlServerErpService` via shared `RelationalErpService` / `ISqlDialect`) with `RowVersion` optimistic concurrency.
- Prevention of duplicate reservations and negative inventory under concurrent order confirmations.
- Three-way matching between purchase orders, goods receipts (`GR/IR`), and vendor invoices.
- Balanced journal entries aligned with the Turkish Uniform Chart of Accounts (`Tek Düzen Hesap Planı`).
- JWT Bearer role-based endpoints (`Admin`, `Sales`, `Warehouse`, `Accountant`), `Idempotency-Key` protection, and `SalesOrderUblExporter` for invoiced orders.
- Windows Forms desktop client, built-in web portal, and `docker-compose.yml` (`meridian-api` + `mssql`).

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

### Windows Applications & System Tools

**[Hitman-Absolution-Kontratlar](https://github.com/iMontreal/Hitman-Absolution-Kontratlar)**

Local server emulation and x86 `dinput8.dll` proxy hook developed to restore Hitman: Absolution Contracts mode after official servers shut down.

**[steam-hour-booster](https://github.com/iMontreal/steam-hour-booster)**

Node.js application for managing Steam account activity with a local web UI and VDS deployment scripts.

**[ImGuiBuilder-main](https://github.com/iMontreal/ImGuiBuilder-main)**

C++ interface design archive for building ImGui layouts.
