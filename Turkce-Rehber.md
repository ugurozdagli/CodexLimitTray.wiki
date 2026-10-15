# Türkçe rehber

**CodexLimitTray (CLT)**, Codex aboneliğinin kalan kullanımını Windows görev çubuğunda gösterir. Bu rehber v1.4.1 özelliklerini anlatır.

## İndir ve çalıştır

1. [Resmî son sürümü](https://github.com/ugurozdagli/CodexLimitTray/releases/latest) aç.
2. Windows x64 EXE'yi indir veya ZIP'i çıkarıp CodexLimitTray.exe'yi çalıştır. Kaynak kod arşivi uygulama paketi değildir.
3. İndirmeyi [doğrula](https://github.com/ugurozdagli/CodexLimitTray/wiki/Privacy-and-Security#verify-a-download).
4. Codex masaüstü uygulaması/CLI kurulu ve kendi ChatGPT hesabınla giriş yapılmış olsun.

.NET çalışma ortamı pakete dahildir. Ayrı API anahtarı, CLT hesabı veya yönetici izni gerekmez. Hedef Windows 11 x64 ve yatay görev çubuğudur. Karma DPI, çoklu monitör ve Uzak Masaüstü düzenleri daha geniş cihaz testi gerektirir.

## Günlük kullanım

- **Sol tık:** Kullanım panelini açar.
- **Dişli:** Ayarlar'ı açar.
- **Sağ tık:** Görünüm, yenileme, konum kilidi/sıfırlama ve Çıkış menüsüdür.
- **Sürükle:** Kilit kapalıyken göstergeyi yatay taşır.
- **Escape veya panel dışına tık:** Kullanım panelini kapatır.

Yedek simge Windows'un **^** menüsünde olabilir. Uygulamayı ikinci kez açmak çalışan eski kopyanın panelini açar; yeni sürüme geçerken önce Çıkış yap.

## Yüzdeler ve yenilenme

CLT **kalan** yüzdesini gösterir: %28 kullanılmışsa %72 kalır. %35 üstü yeşil, %16–35 sarı, %0–15 kırmızıdır. Renk eşikleri bildirim eşiklerinden ayrıdır.

Limit süreleri hesabın verisinden gelir; her hesapta mutlaka 5 saatlik ve haftalık iki pencere olmak zorunda değildir. Eksik veri sıfır kabul edilmez. Tarihler yerel saattedir. Sayaç sıfıra inse bile yeni sunucu verisi gelmeden yenilenmiş sayılmaz.

Sağlıklı bağlantıda kullanım 60 saniyede bir alınır; hatalarda bekleme süresi artar. Eski veri güncelmiş gibi sunulmaz.

## Görünüm ve bildirimler

Ayarlar'dan Basit/Detaylı görünüm, koyu/açık/sistem panel teması, üç gösterge yazı boyutu, detaylı görünümde tarih/geri sayım/gizleme ve monitör seçimi yapılır. Seçilen ekranın görev çubuğu yoksa ana ekran kullanılır. Windows görev çubuğunda CLT için yer ayırmaz; gerekirse göstergeyi boş alana taşı.

Bildirimler başlangıçta **kapalıdır**. Açarsan varsayılan düşük/kritik eşikler kalan **%20 / %5** olur; bunları değiştirebilirsin. İlk okuma sessizdir. Aynı eşik aynı dönemde tekrarlanmaz; hesap değişimi, hata veya uzun aradan sonra yeniden sessiz başlangıç yapılır.

Yenilenme bildirimi için süre penceresi ilerlemeli, eski reset zamanı geçmiş olmalı, kalan kota en az 10 puan artmalı ve Codex kullanım iznini doğrulamalıdır. Gerekli bilgiyi vermeyen eski Codex sürümleriyle bildirim çalışmayabilir. CLT kapalıyken bildirim yapılmaz; Windows bildirim izinleri de açık olmalı.

## Güncelleme ve gizlilik

Yeni EXE'ye geçmeden önce çalışan CLT'den Çıkış yap. Dosya yolu/adı değiştiyse yeni kopyada Windows ile başlat seçeneğini kapatıp aç. Tercihler **%LOCALAPPDATA%\CodexLimitTray** klasöründeki settings.json ve önceki kopyasında korunur.

Güncellemeleri kontrol et, yalnızca tıklayınca GitHub'a sürüm sorgusu yapar; hesap/kota bilgisi göndermez ve güncelleme dosyası çalıştırmaz. CLT Codex'in kimlik dosyasını doğrudan okumaz, token saklamaz ve telemetri göndermez. Bildirim devamlılığı için tek yönlü hesap özeti yalnızca bellekte tutulur.

Sorun yaşarsan [sorun giderme](https://github.com/ugurozdagli/CodexLimitTray/wiki/Troubleshooting-and-FAQ) sayfasına bak. Bug raporlarına auth.json, token, hesap kimliği veya incelenmemiş tanı dosyası ekleme. Uygulama şu anda imzasızdır; güvenlik korumalarını kapatma.

[Wiki ana sayfası](https://github.com/ugurozdagli/CodexLimitTray/wiki) · [İngilizce başlangıç rehberi](https://github.com/ugurozdagli/CodexLimitTray/wiki/Getting-Started)