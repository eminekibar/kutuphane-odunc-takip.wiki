# 18 - Uçtan Uca Testler (Playwright)

İlgili issue: #18 · PR: #55

Bu sayfada uygulamanın baştan sona otomatik test edilmesini anlatıyoruz. Testler `KutuphaneOdunc.E2ETests` projesinde duruyor.

## Neden otomatik?

#18'in ilk planı elle yapılan bir testti: ödevdeki kuralları (K1–K11) 34 adımda tarayıcıda tek tek denemek. Adımların yarısını elle yaptık ve bir hata bulduk (#52). Ama elle test her seferinde yarım saat sürüyor, bir adım kolayca atlanıyor ve her yeni özellikten sonra baştan yapılması gerekiyor.

Bu yüzden 34 adımı **uçtan uca (end-to-end, E2E) testlere** çevirdik. Uçtan uca test, uygulamayı gerçek bir kullanıcı gibi kullanan bir test:
- Gerçek bir tarayıcı açıyor.
- Sayfaya gidiyor, butona tıklıyor, forma yazıyor.
- Ekranda doğru şeyin göründüğünü kontrol ediyor.

Projedeki diğer testlerden farkı:

| | bUnit testleri (`KutuphaneOdunc.Tests`) | Uçtan uca testler (`KutuphaneOdunc.E2ETests`) |
|---|---|---|
| Ne test ediliyor | Tek bir bileşen ya da sınıf | Bütün uygulama, sayfalar arası geçişlerle birlikte |
| Tarayıcı | Yok, bileşen bellekte çiziliyor | Gerçek Chromium |
| Veri | Sahte servisler | Gerçek `books.json`, gerçek localStorage |
| CSS | Uygulanmıyor | Uygulanıyor |
| Süre | 143 test yaklaşık 1 saniye | 38 test yaklaşık 1 dakika |

İkisi birbirinin yerine geçmiyor. bUnit testleri hızlı ve hatanın hangi bileşende olduğunu doğrudan gösteriyor. Uçtan uca testler ise parçaların birlikte doğru çalıştığını gösteriyor.

Örneğin #52'deki hatayı (formun beyaz kart içinde görünmemesi) hiçbir bUnit testi yakalayamazdı, çünkü bUnit CSS uygulamıyor. Uçtan uca testlerden biri artık bunu kontrol ediyor.

**Playwright**, Microsoft'un tarayıcı otomasyon kütüphanesi. Chromium, Firefox ve WebKit'i koddan yönetebiliyor. .NET sürümü NuGet'ten `Microsoft.Playwright` paketiyle kuruldu (sürüm 1.64.1).

## Projenin kurulması

```powershell
dotnet sln add KutuphaneOdunc.E2ETests
dotnet add KutuphaneOdunc.E2ETests package Microsoft.Playwright
```

- **`dotnet sln add`**: Yeni projeyi solution'a ekliyor.
- **`dotnet add package`**: Playwright'ı projeye ekliyor.

Proje dosyasında (`KutuphaneOdunc.E2ETests.csproj`) bUnit projesinden farklı olarak bir satır daha var:

```xml
<FrameworkReference Include="Microsoft.AspNetCore.App" />
```

Bu satır, testlerin içinde küçük bir web sunucusu çalıştırabilmek için ASP.NET Core'u projeye ekliyor. Neden gerektiği aşağıda anlatılıyor.

Bu proje uygulama projesine **referans vermiyor**. Uygulamanın sınıflarını kullanmıyor, onu dışarıdan, tarayıcı üzerinden kullanıyor. Gerçek bir kullanıcı gibi.

## Uygulamanın test için ayağa kaldırılması: AppFixture

Bir tarayıcının uygulamayı açabilmesi için uygulamanın bir adreste çalışıyor olması gerekiyor. Testler başlamadan önce Visual Studio'dan uygulamayı elle çalıştırmak hem unutulur hem de CI'da mümkün değil. Bu iş `AppFixture` sınıfında otomatik yapılıyor.

Bütün testler başlamadan önce bir kez:

**1. Uygulama publish ediliyor.**

```csharp
await RunAsync("dotnet", $"publish \"{project}\" -c Release -o \"{_publishDir}\"", root);
```

`dotnet publish`, uygulamayı yayına hazır hale getirip geçici bir klasöre koyuyor. Blazor WebAssembly'de çıktı, tarayıcının indireceği dosyalardan oluşuyor: `index.html`, CSS, görseller, `books.json`, `_framework` klasöründeki `.wasm` ve `.dll` dosyaları. Testler uygulamanın yayına çıkacak halini deniyor.

**2. Bu dosyalar küçük bir web sunucusuyla sunuluyor.**

```csharp
var builder = WebApplication.CreateBuilder(new WebApplicationOptions { WebRootPath = webRoot });
builder.WebHost.UseUrls("http://127.0.0.1:0");

_server = builder.Build();
_server.UseDefaultFiles();
_server.UseStaticFiles(new StaticFileOptions { ServeUnknownFileTypes = true });
_server.MapFallbackToFile("index.html");
await _server.StartAsync();
```

- **`UseUrls("http://127.0.0.1:0")`**: Port olarak 0 verilince işletim sistemi boş bir port seçiyor. Visual Studio'da uygulama çalışıyor olsa bile çakışma olmuyor. Seçilen gerçek adres sunucu başladıktan sonra okunuyor ve testler bu adresi kullanıyor.
- **`UseStaticFiles`**: Klasördeki dosyaları olduğu gibi sunuyor. `ServeUnknownFileTypes`, sunucunun tanımadığı dosya türlerinin de (örneğin Blazor'un dil verisi `.dat`) gönderilmesini sağlıyor.
- **`MapFallbackToFile("index.html")`**: `/books/B001` gibi bir adres sunucuda bir dosyaya karşılık gelmiyor. Bu adresleri tarayıcıdaki Blazor router'ı çözüyor. Bu satır bulunamayan her adres için `index.html`'i döndürüyor, böylece Blazor açılıp doğru sayfayı gösterebiliyor.

**3. Chromium kuruluyor ve başlatılıyor.**

```csharp
var exitCode = Microsoft.Playwright.Program.Main(new[] { "install", "chromium" });
...
Browser = await _playwright.Chromium.LaunchAsync(new()
{
    Headless = !headed,
    SlowMo = headed ? 300 : 0
});
```

- **Kurulum:** İlk çalıştırmada Chromium indiriliyor (yaklaşık 150 MB). Sonraki çalıştırmalarda zaten kurulu olduğu için hiçbir şey yapılmıyor.
- **Headless:** Tarayıcı varsayılan olarak **headless**, yani ekranda pencere açmadan çalışıyor.
- **İzlemek için:** `HEADED=1` ortam değişkeni verilirse görünür bir pencerede açılıyor ve her işlem 300 milisaniye yavaşlatılıyor:

  ```powershell
  $env:HEADED = "1"; dotnet test KutuphaneOdunc.E2ETests; Remove-Item Env:HEADED
  ```

**Bütün testlerde bir kez:** `AppFixture` bir xUnit **collection fixture**. Publish, sunucu ve tarayıcı bütün testler için bir kez hazırlanıyor ve testler bitince kapatılıyor. Her test için tekrarlansaydı 38 test yarım saat sürerdi.

```csharp
[CollectionDefinition(Name)]
public class AppCollection : ICollectionFixture<AppFixture>
```

## Her test temiz başlıyor: E2ETest

Bütün test sınıfları `E2ETest` sınıfından türüyor. Bu sınıf her test için yeni bir **tarayıcı bağlamı** (browser context) açıyor:

```csharp
_context = await _app.Browser.NewContextAsync(new()
{
    BaseURL = _app.BaseUrl,
    Locale = "tr-TR",
    ViewportSize = new() { Width = 1280, Height = 900 }
});
```

Tarayıcı bağlamı, gizli sekme gibi düşünülebilir: kendi çerezleri ve kendi localStorage'ı var. Her test boş bir localStorage ile başladığı için testler birbirini etkilemiyor ve hangi sırayla çalışırsa çalışsın aynı sonucu veriyor.

Elle test planında adımların sırayla yapılması gerekiyordu. Örneğin 22. adımda uzatılan kayıt 16. adımda oluşturuluyordu. Testlerde ise her test ihtiyaç duyduğu durumu kendisi hazırlıyor.

`E2ETest` aynı zamanda sık yapılan işler için yardımcı metotlar içeriyor:

| Metot | Ne yapıyor |
|---|---|
| `GitAsync("/books")` | Sayfaya gidiyor, Blazor'un açılmasını ve "Yükleniyor..." yazısının kaybolmasını bekliyor |
| `OduncAlAsync("B001")` | Kitabın sayfasına gidiyor, formu açıp dolduruyor, gönderiyor ve oluşan ödünç kodunu döndürüyor |
| `DepolamayiDegistirAsync(js)` | localStorage'ı değiştiren bir JavaScript çalıştırıyor ve sayfayı yeniliyor |
| `KitapKarti("...")`, `KayitKarti("...")` | Kitap adına göre kitap kartını ya da ödünç kaydı kartını buluyor |
| `Kod(101)`, `Tarih(...)` | Beklenen ödünç kodunu (`LIB-2026-101`) ve tarih metnini (`21.11.2026`) üretiyor |

## Bir test nasıl yazılıyor?

```csharp
[Fact]
public async Task K4_ayni_kitap_ikinci_kez_odunc_alinamaz()
{
    await OduncAlAsync("B001");

    await Expect(Page.Locator(".borrow-button")).ToBeDisabledAsync();
    await Expect(Page.Locator(".borrow-reason")).ToHaveTextAsync("Bu kitabı zaten ödünç aldınız.");
}
```

- **`Page.Locator(".borrow-button")`**: Sayfada bir elemanı CSS seçicisiyle tarif ediyor. Locator elemanı hemen aramıyor, kullanıldığı anda arıyor.
- **`Expect(...).ToBeDisabledAsync()`**: Playwright'ın kontrol (assertion) metodu. Koşul hemen sağlanmıyorsa belli bir süre boyunca tekrar tekrar deniyor (bu projede 15 saniye). Blazor sayfayı asenkron güncellediği için bu önemli. Tıklamadan hemen sonra ekran henüz değişmemiş olabilir, test yine de doğru sonucu bekliyor. Elle `Thread.Sleep` ile beklemek gerekmiyor.

Formu doldururken küçük bir ayrıntı var:

```csharp
await Page.Locator("#borrow-fullname").FillAsync(ad);
await Page.Locator("#borrow-email").FillAsync(eposta);
await Page.Locator("#borrow-email").BlurAsync();
```

Blazor'un `InputText` bileşeni değeri `change` olayında alıyor. Bu olay da kullanıcı alandan çıkınca tetikleniyor. `BlurAsync`, son alandan çıkmayı taklit ediyor.

## Arayüzden oluşturulamayan durumlar

Bazı kurallar, normal kullanımla hemen oluşturulamayan durumlar gerektiriyor. Örneğin gecikmiş bir kayıt için 14 gün beklemek gerekirdi. Bu durumlar localStorage doğrudan değiştirilerek oluşturuluyor:

```csharp
await DepolamayiDegistirAsync("""
    const loans = JSON.parse(localStorage.getItem('kutuphane.loans'));
    const d = new Date(); d.setDate(d.getDate() - 3);
    const pad = n => String(n).padStart(2, '0');
    loans.find(l => l.BookId === 'B003').DueDate =
      `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}T00:00:00`;
    localStorage.setItem('kutuphane.loans', JSON.stringify(loans));
    """);
```

- **`Page.EvaluateAsync`** (yardımcı metodun içinde): Verilen JavaScript'i tarayıcıda çalıştırıyor. Buradaki kod, B003 kaydının teslim tarihini 3 gün öncesine çekiyor.
- **Yenileme:** Uygulama veriyi açılışta okuduğu için ardından sayfa yenileniyor.
- **`"""`:** C# 11'in **raw string literal** sözdizimi. Çok satırlı metni kaçış karakteri kullanmadan yazmayı sağlıyor. JavaScript kodunun okunur kalması için kullanıldı.

Aynı yöntemle şunlar da test ediliyor:
- Ödünç kodunun "en büyük sıra + 1" olması
- İadenin toplam kopyayı aşmaması
- Bozuk veride uygulamanın çökmemesi

## Testler

38 test, kurallara göre 6 dosyaya ayrıldı:

| Dosya | Kurallar | Kontrol edilenler |
|---|---|---|
| `KatalogTestleri` | K1, K2 | 18 kitabın listelenmesi, kart bilgileri ve kapak görselinin gerçekten yüklenmesi, "Stokta yok" etiketi, arama ve kategori filtresinin 8 farklı kombinasyonu (Türkçe "istanbul" ve büyük harfle "AYŞE" dahil), karttan detaya geçiş, `/` yönlendirmesi, olmayan sayfa |
| `KitapDetayTestleri` | K3 | Detay bilgileri ve sekme başlığı, küçük harfle yazılan kitap kodu, olmayan kitap, kopyası olmayan kitapta pasif buton ve mesaj |
| `OduncFormuTestleri` | K5 | Boş form, kısa ad ve hatalı e-posta mesajları, Vazgeç butonu, formun beyaz kart içinde ve en fazla 520 piksel genişlikte olması (#52) |
| `OduncAlmaTestleri` | K4, K6 | İlk kod `LIB-yıl-101`, teslim tarihi bugün + 14, kopya sayısının azalması, aynı kitabın ikinci kez alınamaması, kodların sırayla artması, en büyük sıra + 1, son kopya alınınca "Stokta yok" |
| `OduncKayitlariTestleri` | K7–K10 | Boş kayıt mesajı, kayıt bilgileri ve "Aktif" etiketi, tek seferlik 7 gün uzatma, gecikmiş kaydın kırmızı etiketi ve uzatılamaması, iade edilen kaydın "Geçmiş" bölümüne inmesi ve işlem yapılamaması, iadeden sonra kopyanın artması ve kitabın tekrar alınabilmesi, iadenin toplam kopyayı aşmaması |
| `KalicilikTestleri` | K11 | Sayfa yenilense de kayıt ve kopya sayısının kalması, yeni sekmede aynı kayıtların görünmesi, bozuk veride uygulamanın çökmemesi |

Test adları ödevdeki kural numarasıyla başlıyor (`K4_...`, `K8_K9_...`). Bir test başarısız olursa hangi kuralın bozulduğu adından okunuyor.

```powershell
dotnet test KutuphaneOdunc.E2ETests
```

```
Başarılı!  - Başarısız:     0, Başarılı:    38, Atlanan:     0, Toplam:    38, Süre: 54 s
```

## CI

`ci.yml`'e uçtan uca testler için ayrı bir job eklendi:

```yaml
  e2e:
    runs-on: ubuntu-latest
    needs: build-test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          global-json-file: global.json
      - run: dotnet build KutuphaneOdunc.E2ETests -c Release
      - run: pwsh KutuphaneOdunc.E2ETests/bin/Release/net8.0/playwright.ps1 install --with-deps chromium
      - run: dotnet test KutuphaneOdunc.E2ETests --no-build -c Release --logger "console;verbosity=normal"
```

- **`needs: build-test`**: Bu job ancak birim testleri geçtikten sonra başlıyor. Birim testleri zaten kırmızıysa birkaç dakikalık E2E çalıştırmasına gerek kalmıyor.
- **`playwright.ps1 install --with-deps chromium`**: GitHub'ın Linux makinesine Chromium'u ve Chromium'un çalışması için gereken sistem kütüphanelerini kuruyor. `--with-deps` olmadan tarayıcı Linux'ta açılmıyor. `pwsh` (PowerShell 7) GitHub'ın Linux makinelerinde hazır kurulu geliyor.

Mevcut `build-test` job'ı da değişti. Artık sadece `KutuphaneOdunc.Tests` projesini çalıştırıyor:

```yaml
      - run: dotnet test KutuphaneOdunc.Tests --no-build -c Release --logger "console;verbosity=normal"
```

Proje adı verilmeseydi `dotnet test` solution'daki bütün test projelerini çalıştırırdı. Bu job'da Chromium kurulu olmadığı için E2E testleri de başarısız olurdu.

PR'da iki job art arda çalıştı ve ikisi de geçti. `e2e` job'ı yaklaşık 3 dakika sürdü. Sürenin çoğu Chromium'un kurulması ve uygulamanın publish edilmesi.
