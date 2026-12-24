# 85 - Ödünç Yönetimi (/staff/loans)

İlgili issue: #85 · PR: #101

Vizede iade butonu üyenin kendi kayıt kartındaydı. Gerçek kütüphanede kitabın teslim alındığını görevli onaylar; finalde iade sadece bu sayfadan yapılıyor. Üyenin kartındaki buton #84'te kaldırıldı.

## Görevli ne yapıyor?

1. Menüden **Ödünç Yönetimi**'ni açıyor. Gecikmiş kayıt varsa menüdeki linkte kırmızı bir sayı görünüyor.
2. Sayfa **Gecikenler** görünümüyle açılıyor: en çok geciken en üstte, her satırda "6 gün gecikti" gibi gecikme süresi var. Gecikmiş kayıt yoksa "Gecikmiş kayıt yok." yazıyor.
3. **Bütün kayıtlar** görünümünde durum (Aktif, Gecikmiş, İade edildi) seçip kod, kitap adı ya da üye adıyla arayabiliyor.
4. Kitabı teslim alınca satırdaki **İadeyi onayla**'ya basıyor. Aynı satırda soru çıkıyor: "LIB-2026-101 kodlu kaydın iadesini onaylıyor musunuz?". **Evet** denince iade kaydediliyor, **Vazgeç** hiçbir şey değiştirmiyor.
5. Sonuç hem sayfada hem bildirimde görünüyor: "İade alındı. Veri Yapıları ve Algoritmalar için kullanılabilir kopya: 4." Liste yeniden okunuyor, kayıt gecikenlerden kalkıyor.

## Neden satır içi onay?

Tarayıcının `confirm()` penceresi Blazor Server'da JavaScript çağrısı gerektiriyor, görünümü değiştirilemiyor ve testte ayrıca yakalanması gerekiyor. Satır içi soru sayfanın bir parçası; klavyeyle de kullanılabiliyor. Soru açılınca odak soruya, Vazgeç'ten sonra aynı satırın butonuna dönüyor. İade bitince satır listeden kalktığı için odak sonuç mesajına taşınıyor.

Onay sürerken butonlar pasif ve "İşleniyor…" yazıyor; çift tıklama ikinci bir istek göndermiyor.

## İki görevli aynı kaydı iade ederse

Sayfa açıkken başka bir görevli (ya da aynı görevli başka sekmede) kaydı iade etmiş olabilir. Bu durumda buton hâlâ görünür. Basılınca `LoanService.ReturnAsync` sadece açık kaydı güncellediği için ikinci istek hiçbir satırı değiştirmez ve kopya sayısı artmaz ([[82 numaralı sayfa|82-eszamanlilik]]). Sayfa servisin mesajını gösteriyor:

> Bu kayıt zaten iade edilmiş; kopya sayısı değişmedi.

Başarısız olsa da liste yeniden okunuyor; satır "İade edildi" olarak görünüyor. Bunu E2E'de iki sekmeyle deniyoruz.

## Bileşen: StaffLoanTable

| Parametre | Ne işe yarıyor |
|---|---|
| `Loans` | Gösterilecek kayıtlar (`LoanView`) |
| `Today` | Durum ve gecikme günü bu tarihe göre hesaplanıyor; sayfa `TimeProvider`'dan veriyor, testte sabit gün |
| `ShowOverdueDays` | "N gün gecikti" satırı; sadece Gecikenler görünümünde açık |
| `OnReturn` | Evet denince kayıt koduyla çağrılıyor; iadeyi sayfa yapıyor |
| `Caption`, `EmptyText` | Ekran okuyucu için tablo başlığı, boş liste mesajı |

Bileşen servise dokunmuyor; iade ve listeyi yenileme sayfada. Böylece bileşen testleri servis olmadan yazılabildi.

Gecikme günü `LoanRules.RemainingDays`'in eksisi. Son teslim günü bugünse kayıt henüz gecikmiş sayılmıyor (aynı kural üyenin sayfasında da geçerli).

Altı sütunlu tablo yan menüyle birlikte ancak 1200 px'ten geniş ekranda rahat sığıyor. Daha dar ekranda her kayıt bir kart: tablette yan yana, telefonda tek sütun. Sütun adları `data-label`'dan her değerin yanına CSS ile yazılıyor.

## Menüdeki sayı

Görevli menüsündeki sayı `GetOverdueLoansAsync().Count`. Menü ilk çizildiğinde ve her sayfa değişiminde okunuyor. İade aynı sayfada yapılınca sayı bir sonraki sayfa değişiminde güncelleniyor. Anında güncelleme ve üyenin rozeti #87'de (`LoanNotifier`).

## Testler

- `StaffLoanTableTests`: gecikme günü (1, 6, 30 gün; son gün bugünse gecikmiş değil), iade edilmiş satır, onay sorusu, Vazgeç, Evet, işlem sürerken pasif butonlar, butonun okunan adı.
- `StaffLoansPageTests`: açılışta gecikenler ve sıralama, boş liste, bütün kayıtlar, durum süzgeci, Türkçe harflerle arama, başarılı iade, zaten iade edilmiş kayıt, yükleme hatası, odak.
- `MenuYetkiTests`: gecikmiş kayıt varken sayı, yokken sayı yok.
- `GorevliTestleri` (E2E): kabul senaryosu "İade ve gecikme" (101 iade edilir, B003'ün kopyası 3'ten 4'e çıkar, rozet kalkar), iki sekmede aynı kaydın iadesi, Vazgeç, süzgeç ve arama, telefonda kart görünümü.
