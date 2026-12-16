C# (.NET) ve C++ ile iş yazılımları, ERP çekirdek modülleri ve Windows sistem araçları geliştiriyorum. Bir yandan kurumsal backend ve muhasebe/stok mimarileri üzerinde çalışırken, diğer yandan Win32 belleği, API kancaları ve ağ protokolleri gibi alt seviye konularla uğraşıyorum.

### Kullandığım teknolojiler

- Backend ve ERP: C# (.NET 10), ASP.NET Core Minimal API, SQLite (WAL, transaction izolasyonu, iyimser eşzamanlılık), xUnit, UBL-TR XML
- Masaüstü ve arayüz: Windows Forms, ImGui, Node.js tabanlı yerel web araçları
- Sistem ve alt seviye: C++, Win32 API, x86/x64 DLL proxy, MinHook / Detours, Direct3D9, HTTP / RakNet protokol çözümleme

### ERP ve iş yazılımları

- [meridian-erp](https://github.com/iMontreal/meridian-erp): Çok depolu stok takibi, sipariş onayı sırasında çift rezervasyonu ve negatif stoğu engelleyen iyimser eşzamanlılık (`RowVersion`), satınalmada sipariş-irsaliye-fatura üçlü eşleştirmesi, Tek Düzen Hesap Planı ile dengeli yevmiye kaydı, `Idempotency-Key` destekli HTTP API ve WinForms masaüstü istemcisi. (8 xUnit testi + GitHub Actions Windows CI)
- [ubl-tr-efatura](https://github.com/iMontreal/ubl-tr-efatura): Harici şema kütüphanesi kullanmadan doğrudan `System.Xml.Linq` ile GİB UBL-TR 1.2 XML üreten, ayrıştıran ve tutarlılık denetleyen motor. 10 haneli VKN ve 11 haneli TCKN kontrol basamağı sağlamaları, karma KDV oranları, kuruş artığı dağıtımlı belge iskontosu, KDV tevkifatı ve CLI üzerinden HTML fatura önizlemesi içerir. (17 xUnit testi)
- [mrp-bom-engine](https://github.com/iMontreal/mrp-bom-engine): Üç renkli DFS ile döngüsel ürün ağacı bağımlılıklarını yakalayan BOM patlatma motoru, ortak bileşenli ağaçlarda fire paylı net ihtiyaç hesabı, emniyet stoğu ve MOQ/katlı yuvarlamalı zaman fazlı MRP planlayıcı, FEFO/FIFO lot tahsisi ve geri çağırma izleme grafiği. (6 xUnit testi)

### Masaüstü, sunucu emülasyonu ve araçlar

- [Hitman-Absolution-Kontratlar](https://github.com/iMontreal/Hitman-Absolution-Kontratlar): Resmi sunucuları kapatılan Hitman: Absolution Kontratlar modunu yerelde çalıştırmak için yazdığım `dinput8.dll` proxy DLL kancası ve oyunun beklediği JSON yanıtlarını üreten yerel HTTP sunucusu.
- [steam-hour-booster](https://github.com/iMontreal/steam-hour-booster): Birden fazla Steam hesabı için arka planda oyun saati yöneten, VDS kurulum scriptleri ve web arayüzü içeren Node.js uygulaması.
- [Steam-Achievement-Unlocker](https://github.com/iMontreal/Steam-Achievement-Unlocker): C# ve Steamworks API entegrasyonu ile kütüphanedeki oyunların başarımlarını yöneten masaüstü aracı.

### C++, arayüz ve eski sistem arşivi

- [ImGuiBuilder-main](https://github.com/iMontreal/ImGuiBuilder-main): Eski ImGui projelerinde arayüz taslakları hazırlamak için kullandığım C++ düzenleyici arşivi.
- [RapidFire-s-Cheaters-Revenge-Project](https://github.com/iMontreal/RapidFire-s-Cheaters-Revenge-Project) ve [RapidFire-Project-Attack-v10](https://github.com/iMontreal/RapidFire-Project-Attack-v10): Eski dönem C++, Direct3D9 render kancaları, `Detours` bellek yamaları ve RakNet `BitStream` paket yapısı üzerine geliştirdiğim çalışmaların arşivi.
- [CAC-Emulator](https://github.com/iMontreal/CAC-Emulator): SA:MP için geliştirilen SAMPCAC anti-hile emülasyonu sürecinde teknik önerilerle katkı sağladığım C++ / `MinHook` projesi.
