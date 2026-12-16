# Merhaba, ben Montreal.

C# (.NET) ve C++ ile ağırlıklı olarak Windows uygulamaları, ERP sistemleri ve backend servisleri geliştiriyorum.

Çalışmalarımın bir tarafında muhasebe, stok yönetimi, üretim planlama ve e-Fatura gibi kurumsal süreçler bulunuyor. Diğer tarafında ise Win32 API, DLL yapıları, bellek yönetimi ve ağ protokolleri gibi daha düşük seviyeli sistem konularıyla ilgileniyorum.

Genellikle bir teknolojiyi yalnızca kullanmakla yetinmeyip, arka planda nasıl çalıştığını da anlamaya çalışıyorum.

## Teknolojiler

- **Backend:** C# (.NET 10), ASP.NET Core Minimal API, Node.js
- **Veritabanı:** SQLite, WAL, transaction yönetimi, iyimser eşzamanlılık
- **Masaüstü:** Windows Forms, ImGui
- **Sistem Programlama:** C++, Win32 API, x86/x64 DLL
- **Diğer:** MinHook, Detours, Direct3D9, HTTP, RakNet
- **Test:** xUnit, GitHub Actions

## Öne Çıkan Projeler

### ERP ve İş Yazılımları

- **[meridian-erp](https://github.com/iMontreal/meridian-erp)**  
  Çok depolu stok yönetimi, sipariş ve rezervasyon süreçleri, muhasebe kayıtları ve WinForms istemcisi içeren bir ERP projesi. Veri tutarlılığı için RowVersion tabanlı iyimser eşzamanlılık ve API tarafında Idempotency-Key desteği bulunuyor.

- **[ubl-tr-efatura](https://github.com/iMontreal/ubl-tr-efatura)**  
  UBL-TR 1.2 standardında XML tabanlı e-Fatura oluşturma, ayrıştırma ve doğrulama işlemlerini gerçekleştiren bir .NET projesi. KDV hesaplamaları, tevkifat, belge iskontosu ve fatura önizlemesi içeriyor.

- **[mrp-bom-engine](https://github.com/iMontreal/mrp-bom-engine)**  
  Ürün ağaçları ve üretim planlaması üzerine geliştirdiğim bir motor. BOM patlatma, döngü tespiti, ihtiyaç hesaplama, stok güvenlik seviyeleri ve FEFO/FIFO lot tahsisi gibi işlevleri bulunuyor.

### Windows Araçları ve Emülasyon

- **[Hitman-Absolution-Kontratlar](https://github.com/iMontreal/Hitman-Absolution-Kontratlar)**  
  Resmi sunucuları kapatılan Hitman: Absolution Kontratlar modunu yerel ortamda çalıştırmak için geliştirdiğim DLL proxy ve HTTP sunucusu projesi, ufak bir şey.

- **[steam-hour-booster](https://github.com/iMontreal/steam-hour-booster)**  
  Birden fazla Steam hesabı için oyun saati yönetimi sağlayan, Node.js tabanlı ve web arayüzüne sahip bir uygulama.

- **[Steam-Achievement-Unlocker](https://github.com/iMontreal/Steam-Achievement-Unlocker)**  
  C# ve Steamworks API kullanılarak geliştirilmiş bir masaüstü aracı.

### C++ ve Diğer Çalışmalar

- **[ImGuiBuilder-main](https://github.com/iMontreal/ImGuiBuilder-main)**  
  ImGui tabanlı projelerde arayüz tasarlamak için geliştirdiğim C++ düzenleyici arşivi.

- **[RapidFire-s-Cheaters-Revenge-Project](https://github.com/iMontreal/RapidFire-s-Cheaters-Revenge-Project)** ve **[RapidFire-Project-Attack-v10](https://github.com/iMontreal/RapidFire-Project-Attack-v10)**  
  Önceki çalışmalarım arasından C++, Direct3D9, DLL kancaları ve RakNet paket yapıları üzerine geliştirdiğim projeler.

- **[CAC-Emulator](https://github.com/iMontreal/CAC-Emulator)**  
  SA:MP için SAMPCAC anti-hile emülasyonu üzerine teknik katkıda bulunduğum C++ projesi.

---

Kod yazarken benim için önemli olan yalnızca sonucun çalışması değil, nasıl çalıştığını anlayabilmek ve gerektiğinde sistemin her katmanına inebilmektir.
