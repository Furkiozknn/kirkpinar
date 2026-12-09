# Değişiklik günlüğü

## 2.1.3 · Aralık 2026 (Karşılaştırma turu)

Eklenenler (oyun dengesi, puanlama, simülasyon ve kayıt anahtarları değişmedi)
- **Vuruş anı mikro-duraklaması:** atış ve sırt yere düşme anında yaklaşık 70-80 ms'lik yalnızca görüntü duraklaması. Simülasyonun sabit adımları değişmez; azaltılmış harekette, başlık demosunda ve `?auto`'da kapalıdır.
- **"Bir sonraki sefere" ipucu:** yenilgiden sonra sonuç ekranında, o maçın verilerinden (doğru okuma, atış sayısı, bitiş şekli) türeyen tek cümlelik TR/EN ipucu. Antrenman, 2 Oyuncu ve `?auto`'da gösterilmez.

## 2.1.2 · Aralık 2026 (Oynanış turu)

Eklenenler (oyun dengesi, puanlama ve simülasyon değişmedi)
- **Günlük hedefler:** her UTC günü herkese aynı 3 hedef (2 maç kazan, 3 maç oyna, 3 atış yap, tutuşta 2 doğru okuma, 40 sn altında kazan, 8 puan topla). Başlık ekranında özet satırı, sonuç ekranında ilerleme ve maç özeti (atış / doğru okuma), Yenilikler · Rozetler penceresinde hedefler ve toplam istatistik (maç, atış, doğru okuma). Antrenman, 2 Oyuncu ve `?auto` sayılmaz. Yeni kayıt anahtarı: `arena.kirkpinar.goals`.
- **Tutuş Dengesi kayma uyarısı:** işaretçi altın bölgenin dışında kalıp el kaymak üzereyken bant yanıp söner (azaltılmış harekette sabit kırmızı çerçeve), kısa uyarı sesi çalar.
- **Dokunsal geri bildirim:** atış, karşı hamle, kayma, rakibin tutuş yüklenmesi ve hedef tamamlama anlarında titreşim (Erişilebilirlik panelindeki titreşim ayarına uyar; demo ve `?auto`'da yok).

## 2.1.1 · Aralık 2026

Hata düzeltmeleri
- **Başlık demosu:** arka plandaki demo güreşinde fırlatma/savurma anlarında ses ve kamera sarsıntısı sızması giderildi.
- **Duraklatma ve Hamle Listesi:** duraklatıldığında müzik ve kalabalık uğultusu artık susuyor; dokunmatik ve klavye girdileri temizlenerek takılı kalma sorunu önleniyor; duraklatmadan "Baştan" seçildiğinde ses düzgün devam ediyor.
- **Yenilikler · Rozetler penceresi:** pencere açıkken `L` ile dil değiştirildiğinde içeriğin boşalması düzeltildi.
- **Canvas halka ölçeği:** güreşçi ayak halkası artık sıklet ölçeğini (`f.s.scale`) doğru okuyor.
- **Renk körlüğü modu:** zemin ve kıspet üzerindeki çift renk kayması ve kapalı modda kıspet tonu tutarsızlığı giderildi; renk körlüğü etiketi seçili dilde gösteriliyor.
- **`?noassets` bayrağı:** artık `assets/3d/*.webp` dosyalarını istemeden prosedürel görünümle açılıyor.
- **Portal uyumu:** portal ortamlarında (CrazyGames/Poki/Playgama) dış çapraz tanıtım bağlantıları gizleniyor.
- **`404.html`:** başlıktaki yazım hatası düzeltildi ("Er meydanında yok bu sayfa").

Mobil, erişilebilirlik ve performans
- **Mobil HUD yerleşimi:** dar telefonlarda koç şeridi, antrenman rozeti, bildirimler ve renk körlüğü etiketi ölçülen üst çubuk yüksekliğine (`--tbb`) göre hizalanıyor; dokunmatik cihazlarda Tutuş Dengesi veya hamle uyarısı açıkken cazgır konuşmasıyla çakışma giderildi.
- **Dokunmatik Tutuş Dengesi:** Tutuş Dengesi fazında `Çek` ve `İt/Kaldır` dokunmatik düğmeleri doğrudan vurgulanıyor (azaltılmış harekette yanıp sönme yerine çizgili desen).
- **2 Oyuncu modu:** dokunmatik cihazlarda fiziksel klavye gerektiği açıkça belirtiliyor.
- **Erişilebilirlik:** oyun ayarlarındaki Metin ölçeği ile Erişilebilirlik panelindeki Yazı boyutu çift yönlü senkronlandı; sayfa yakınlaştırma kilidi (`user-scalable=no`) kaldırıldı.
- **Performans:** açılışta çift shader derlemesi, çakışan ikinci vinyet/gren katmanı, menülerde boş 2D canvas temizliği, her kare `getComputedStyle` çağrısı ve 0 aktif parçacıkta GPU buffer yüklemesi kaldırıldı.

Değişmeyenler: oyun dengesi, simülasyon kuralları, kayıt anahtarları (`arena.kirkpinar.settings`, `arena.kirkpinar.save`, `arena.kirkpinar.career`, `arena.kirkpinar.ach`).

## 2.1 · Kasım 2026

Yenilikler
- **Rozetler:** ilk galibiyet, Şimşek (25 sn ve altında galibiyet), Künde Ustası, Yere Çalan, Üçleme (üst üste 3 galibiyet), Günün Pehlivanı, On Galibiyet, Başpehlivan ve Altın Kemer. Bu cihazda `arena.kirkpinar.ach` anahtarında saklanır; antrenman, iki oyunculu mod ve `?auto` botu rozet kazanmaz. Güreş sonu kartında yeni rozet görünür.
- **Yenilikler · Rozetler penceresi:** başlık ekranındaki yeni düğmeden açılır; sürüm notları, rozetler ve yerel rekorlar (galibiyet, başpehlivanlık, en hızlı galibiyet, üst üste galibiyet) tek yerde. `Esc` ile kapanır.
- **Sürüm etiketi ve merkez sayfa bağlantısı:** başlık ekranının altında "v2.1 · Kasım 2026" ve "Diğer oyunlar" (https://furkiozknn.github.io/).
- **Erişilebilirlik:** azaltılmış hareket açıkken final konfetisi artık çıkmıyor.

Sayfa
- Türkçe `description` ve paylaşım kartı metni (Open Graph ve Twitter), `og:locale`, `theme-color`, simge (SVG).
- `404.html`: oyuna ve merkez sayfaya dönen düğmeler.

Geliştirme
- `test/duman.mjs`: sayfa açılışı, konsol hatası, oyun başlangıcı, tuş etkileşimi, eski kayıtla açılış, telefon taşması, yeni pencere ve 404 sayfası kontrolü.

Değişmeyenler: oyun adresi, dosya yolları, kayıt anahtarları (`arena.kirkpinar.settings`, `arena.kirkpinar.save`), oynanış ve kurallar.
