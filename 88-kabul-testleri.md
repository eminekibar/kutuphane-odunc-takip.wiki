# 88 - Kabul Senaryolarının Uçtan Uca Testleri

İlgili issue: #88 · PR: #102

Ödev dört kabul senaryosu istiyor ve her biri için kullanılan hesabı, adımları ve gözlenen sonucu teslim dokümanına yazmamızı söylüyor. Çakışma senaryolarında iki ayrı oturum kullanılmalı. Bu senaryoları elle denemek yerine Playwright'la gerçek tarayıcıda otomatik çalıştırıyoruz. Her PR'da CI'da çalıştıkları için README'deki tablo (#90) her zaman kodla uyumlu kalıyor.

## Senaryolar

| # | Hesaplar | Ne deneniyor |
|---|---|---|
| S1 | uye1 | Ödünç al (son teslim bugün + 14), uzat (bugün + 21), ikinci uzatma yok, uygulama yeniden başlatılınca kayıt aynı |
| S2 | uye1 + uye2 | Tek kopyalı B005'i ikisi aynı anda istiyor; sadece biri alıyor, kopya 0'ın altına inmiyor |
| S3 | gorevli | Gecikmiş 101'in iadesi kopyayı bir artırıyor; ikinci sekmeden tekrar iade reddediliyor |
| S4 | uye1 + uye2 | uye2, uye1'in kaydını adresini yazarak açamıyor ve listesinde görmüyor |

Ayrıntılı adımlar ve beklenen mesajlar PR açıklamasındaki tabloda.

## İki ayrı oturum

Playwright'ta her `IBrowserContext` ayrı bir tarayıcı profili gibi: çerezleri, localStorage'ı ayrı. İki üye için iki context açınca sunucu iki farklı oturum görüyor; bir sekmede çıkış yapmak diğerini etkilemiyor. Testte bunu `YeniOturumAsync(eposta)` yapıyor:

```csharp
var uye1 = await YeniOturumAsync(UyeEposta);
var uye2 = await YeniOturumAsync(Uye2Eposta);
```

Giriş her hesap için bir kez yapılıyor, oturum çerezi saklanıp yeni context'lere veriliyor (`StorageState`). S3'teki iki sekme ise aynı context'te iki sayfa; aynı görevlinin iki sekmesi gibi.

## Yarış nasıl oluşturuluyor?

S2'de iki sayfa da formu açıp onay kutusunu işaretliyor, sonra iki "Ödünç Al" tıklaması aynı anda başlatılıyor:

```csharp
await Task.WhenAll(
    uye1.Locator("main form button[type=submit]").ClickAsync(),
    uye2.Locator("main form button[type=submit]").ClickAsync());
```

İki istek sunucuya milisaniyeler arayla varıyor. Kimin kazanacağı belli değil; test sadece **tam olarak birinin** kazandığını kontrol ediyor. Kaybedenin mesajı da varış sırasına bağlı:

- Ön kontrolü kopya alınmadan geçtiyse koşullu `UPDATE` 0 satır günceller: "Bu kitabın son kopyası az önce başka bir üye tarafından ödünç alındı."
- Kopya alındıktan sonra geldiyse ön kontrol yakalar: "Bu kitabın şu anda ödünç alınabilir kopyası yok."

İkisi de doğru sonuç. Yarışın kendisini [[82 numaralı sayfadaki|82-eszamanlilik]] birim testi kesin olarak oluşturuyor; buradaki test gerçek tarayıcıda da aynı şeyin olduğunu gösteriyor.

## Uygulama testte nasıl yeniden başlatılıyor?

E2E testleri uygulamayı ayrı bir süreç olarak başlatıyor (`AppFixture`). S1'in son adımında `App.YenidenBaslatAsync()` süreci durduruyor ve aynı veritabanı dosyasıyla tekrar başlatıyor. Ardından yeni bir context'te giriş yapılıp kayda bakılıyor. Vizede kayıtlar tarayıcıdaydı; finalde verinin sunucuda kalıcı olduğunu bu adım gösteriyor.

## Temiz veritabanı

İlk açılışta örnek veri yüklenince veritabanı dosyası şablon olarak kopyalanıyor. Diğer test sınıfları sınıf başında, kabul senaryoları ise her testten önce şablona dönüyor (`HerTesteTemizVeritabani`). Böylece S3'te 101 her zaman gecikmiş, S2'de B005'in her zaman 1 kopyası var; testlerin sırası sonucu değiştirmiyor.

## Hata olunca: Playwright trace

CI'da `E2E_TRACE=1` açık. Her context'in trace'i (her adımın ekran görüntüsü, DOM'u, ağ istekleri) kaydediliyor. `e2e` job'ı başarısız olursa bu dosyalar `playwright-traces` artifact'i olarak yükleniyor. Zip'i https://trace.playwright.dev adresine sürükleyince test adım adım izlenebiliyor.

## Ekran görüntüleri

```
SCREENSHOTS=1 dotnet test KutuphaneOdunc.E2ETests --filter KabulSenaryolari
```

Her senaryonun sonucu `docs/images/senaryolar/` altına kaydediliyor. README'deki görüntüler bunlar; arayüz değişirse aynı komutla yenileniyor.

## Diğer testlere eklenen sayfalar

- Responsive: `/staff/loans` (onay sorusu açıkken) ve `/Account/Login`, 375/768/1280 piksel.
- Klavye: giriş, görevlinin iadesi (Vazgeç ve Evet), katalog formu, kayıt detayında uzatma.
- axe (WCAG 2.1 AA): `/staff/loans` ve `/Account/Login`. "Bütün kayıtlar" düğmesinin kontrastı yetersiz çıktı ve düzeltildi.

## Atlanan testler

Üç test (`MenuTestleri`'nde rozetle ilgili iki test ve `BonusSenaryoTestleri`) #87'de üyenin menü rozeti veritabanına bağlanınca düzeltilecek.
