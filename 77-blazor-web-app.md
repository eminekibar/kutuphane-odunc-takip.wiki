# 77 - Blazor Web App'e Geçiş

İlgili issue: #77 · PR: #92

Final ödevinin ilk işi. Vize uygulaması **Blazor WebAssembly** projesiydi; final ödevi ise **Blazor Web App**, **EF Core ile ilişkisel veritabanı** ve **oturum açma** istiyor. Bu sayfada proje tipini nasıl değiştirdiğimizi ve neden böyle yaptığımızı anlatıyoruz.

Bu işte uygulamanın davranışı değişmedi. Kitaplar hâlâ `books.json`'dan geliyor, ödünç kayıtları hâlâ tarayıcının localStorage'ında duruyor. Veritabanı modeli #78'de, giriş ve roller #80'de, iş kuralları #81'de geliyor. Değişikliği parçalara böldük ki her adım ayrı ayrı gözden geçirilebilsin ve her adımın sonunda uygulama çalışır durumda kalsın.

## WebAssembly ile Web App arasındaki fark

| | Vize: Blazor WebAssembly | Final: Blazor Web App (Interactive Server) |
|---|---|---|
| C# kodu nerede çalışıyor? | Kullanıcının tarayıcısında (`.wasm` olarak indiriliyor) | Sunucuda |
| Tarayıcı ile sunucu arasında | Sadece dosya indirme | Sürekli açık bir bağlantı (SignalR, WebSocket) |
| Veri nerede saklanabilir? | Sadece tarayıcıda (localStorage) | Sunucudaki veritabanında, herkes için ortak |
| Giriş / şifre kontrolü | Güvenli yapılamaz, kod kullanıcının elinde | Sunucuda yapılır, kullanıcı kodu değiştiremez |
| Yayın | Sabit dosya sunan her yer (GitHub Pages) | Çalışan bir .NET sunucusu gerekir |

Interactive Server modunda kullanıcı bir butona bastığında tarayıcı bunu bağlantı üzerinden sunucuya bildiriyor. Sunucu C# kodunu çalıştırıyor, sayfanın değişen kısmını hesaplayıp tarayıcıya geri gönderiyor. Her kullanıcının sunucuda kendine ait bir oturumu (**circuit**) var. `Program.cs`'te `AddScoped` ile kaydedilen servisler her circuit için bir kez oluşuyor; yani her kullanıcının kendi `ToastService`'i, kendi `LibraryState`'i var.

Ödevdeki "kullanıcı yalnızca kendi kayıtlarını görebilmeli, bu sunucuda denetlenmeli" şartı ancak bu yapıyla karşılanabiliyor: kontrol kodu kullanıcının bilgisayarında değil, sunucuda çalışıyor.

## Şablon

Boş bir klasörde şu komutla şablonu ürettik ve dosyalarını kendi projemize taşıdık:

```powershell
dotnet new blazor -n KutuphaneOdunc -f net8.0 -au Individual --interactivity Server --all-interactive
```

| Seçenek | Anlamı |
|---|---|
| `-f net8.0` | Vizedeki gibi .NET 8. `global.json` değişmedi. |
| `-au Individual` | ASP.NET Core Identity ile kullanıcı hesapları: giriş, kayıt, şifre değiştirme sayfaları, kullanıcı tabloları. |
| `--interactivity Server` | Etkileşim sunucuda (yukarıdaki tablo). |
| `--all-interactive` | Bütün sayfalar etkileşimli; tek tek sayfalara ayar yazmak gerekmiyor. |

Şablon veritabanı olarak SQLite seçiyor. SQLite tek bir dosyadan oluşan bir veritabanı; ayrı bir veritabanı sunucusu kurmak gerekmiyor. Hocanın projeyi açıp `dotnet run` ile çalıştırabilmesi için en kolay seçenek bu.

Projeyi aynı adla ve aynı klasörde değiştirdik. Böylece `KutuphaneOdunc.sln` ve test projelerindeki proje referansları olduğu gibi çalışmaya devam etti.

## Klasör yapısı

Şablon bütün Razor dosyalarını `Components` klasörünün altında topluyor. Vizede `Components` adını tekrar kullanılan bileşenlerimiz için kullanmıştık; çakışmasın diye onları `Components/Shared`'e taşıdık.

| Vizede | Şimdi | İçinde |
|---|---|---|
| `App.razor` | `Components/Routes.razor` | Adres → sayfa eşleştirmesi |
| — | `Components/App.razor` | HTML iskeleti (vizedeki `wwwroot/index.html`'in yerini aldı) |
| `_Imports.razor` | `Components/_Imports.razor` | Ortak `@using` satırları |
| `Pages/` | `Components/Pages/` | Sayfalar |
| `Layout/` | `Components/Layout/` | Menü ve sayfa düzeni |
| `Components/` | `Components/Shared/` | `BookCard`, `BookList`, `BorrowForm`, `LoanStatus` vb. |
| — | `Components/Account/` | Şablondan gelen giriş, kayıt ve hesap sayfaları |
| — | `Data/` | `ApplicationDbContext`, `ApplicationUser`, migration'lar |

Taşımaları `git mv` ile yaptık; GitHub'da dosyaların geçmişi kaybolmuyor, PR'da "renamed" olarak görünüyor.

Razor dosyalarının namespace'i klasörden geliyor. `Components/Shared/BookCard.razor`'ın sınıfı artık `KutuphaneOdunc.Components.Shared.BookCard`. Testlerdeki `using` satırları buna göre güncellendi; testlerin içeriği değişmedi.

## Ön render neden kapalı?

Blazor Web App varsayılan olarak sayfayı önce sunucuda bir kez HTML olarak üretip gönderiyor (**prerender**), sonra bağlantı kurulunca aynı bileşeni bir kez daha, bu sefer etkileşimli olarak çalıştırıyor. Bunun iki sonucu var:

1. `OnInitializedAsync` iki kez çalışıyor; veri iki kez yükleniyor.
2. İlk çalışmada tarayıcıyla bağlantı yok. JavaScript çağrıları (localStorage okuma, `.ics` dosyası indirme) bu aşamada hata veriyor.

Bizim sayfalarımız açılırken localStorage'dan okuyordu. Bu yüzden ön render'ı kapattık:

```razor
private static readonly IComponentRenderMode InteractiveServerWithoutPrerender =
    new InteractiveServerRenderMode(prerender: false);
```

Sayfa ilk açıldığında bağlantı kurulana kadar (yerelde birkaç yüz milisaniye) boş görünüyor, sonra içerik geliyor.

## Hesap sayfaları neden etkileşimli değil?

`/Account` ile başlayan sayfalar (giriş, kayıt, hesabım) şablondaki gibi **statik** render ediliyor: sunucu HTML'i bir kez üretip gönderiyor, arada bağlantı yok.

```razor
private IComponentRenderMode? RenderModeForPage => HttpContext.Request.Path.StartsWithSegments("/Account")
    ? null
    : InteractiveServerWithoutPrerender;
```

Sebebi: giriş yapınca sunucu tarayıcıya bir **çerez** yazıyor. Çerez sadece normal bir HTTP cevabıyla yazılabiliyor; etkileşimli moddaki bağlantı (WebSocket) üzerinden yazılamıyor.

Bu bir hataya yol açtı: hesap sayfaları da bizim menümüzü kullanıyor ve menüdeki profil alanı açılırken localStorage'ı okumaya çalışıyordu. Statik render'da tarayıcıyla bağlantı olmadığı için sayfa 500 hatası veriyordu. Bileşen statik mi render ediliyor, bunu `HttpContext`'in dolu olup olmamasından anlıyoruz (etkileşimli modda `HttpContext` yok):

```razor
[CascadingParameter]
private HttpContext? HttpContext { get; set; }

protected override async Task OnInitializedAsync()
{
    Profiles.OnChange += HandleProfileChanged;

    if (HttpContext is null)
        await Profiles.InitializeAsync();
}
```

Aynı kontrol `NavMenu`'de de var. Hatayı yakalayan test: `HesapSayfalariTestleri` (giriş ve kayıt sayfası 200 ile açılıyor ve şifre alanı görünüyor).

## BookService

Vizede `BookService`, `books.json`'ı `HttpClient` ile indiriyordu; uygulama tarayıcıda çalıştığı için başka yolu yoktu. Artık kod sunucuda, dosya da sunucunun diskinde. Sunucunun kendi adresine HTTP isteği atması gereksiz (ve adresi bilmesi gerekir). Dosyayı doğrudan okuyoruz:

```csharp
var file = _files.GetFileInfo("data/books.json");
if (!file.Exists)
    throw new FileNotFoundException("Kitap verisi bulunamadı.", BooksPath);

await using var stream = file.CreateReadStream();
var books = await JsonSerializer.DeserializeAsync<List<Book>>(stream, JsonOptions);
```

`IFileProvider`, `Program.cs`'te `wwwroot` klasörüne bakan sağlayıcı olarak veriliyor (`WebRootFileProvider`). Testlerde geçici bir klasöre bakan `PhysicalFileProvider` veriliyor; böylece servis sahte bir HTTP sunucusuna gerek kalmadan test ediliyor. `FakeHttpMessageHandler` artık kullanılmadığı için silindi.

## Veritabanı

`appsettings.json`'daki bağlantı dizesi:

```json
"DefaultConnection": "Data Source=kutuphane.db"
```

Dosya, uygulamanın çalıştığı klasörde (`dotnet run` ile `KutuphaneOdunc/`) oluşuyor ve `.gitignore`'da; repoya girmiyor.

Uygulama açılırken eksik migration'lar uygulanıyor:

```csharp
await using (var scope = app.Services.CreateAsyncScope())
{
    var db = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
    await db.Database.MigrateAsync();
}
```

Yani veritabanı için ayrı bir kurulum adımı yok; ilk `dotnet run` dosyayı ve tabloları oluşturuyor. Şu an sadece Identity'nin kullanıcı tabloları var. Kitap ve ödünç tabloları #78'de ekleniyor.

Şablon e-posta onayı istiyordu (`RequireConfirmedAccount = true`). E-posta gönderen bir servisimiz olmadığı için kapattık; kayıt olan kullanıcı hemen giriş yapabiliyor.

## Bulunamayan sayfa

Vizede bilinmeyen bir adres açılınca Router'ın `<NotFound>` bölümü "Sayfa bulunamadı" yazıyordu. Web App'te bu bölüm sadece uygulama içindeki link tıklamalarında çalışıyor. Adres çubuğuna yazılan bilinmeyen bir adres önce sunucuya gidiyor; sunucu o adreste bir sayfa bulamayınca boş bir 404 cevabı dönüyordu. İki E2E testi (`Olmayan_sayfada_bulunamadi_mesaji_gorunmeli`, `Bulunamayan_sayfa_WCAG_ihlali_icermemeli`) bunu yakaladı.

Çözüm:

```csharp
app.UseStatusCodePagesWithReExecute("/not-found");
```

Sunucu 404 ürettiğinde isteği `/not-found` sayfasıyla yeniden çalıştırıyor. Tarayıcı yine 404 durum kodunu alıyor ama içerik "Sayfa bulunamadı" sayfası. Aynı içerik (`NotFoundPage.razor`) `Routes.razor`'daki `<NotFound>` bölümünde de kullanılıyor; iki yerde ayrı ayrı metin yazmıyoruz.

## Uçtan uca testler

Vizede E2E fixture'ı uygulamayı publish edip `wwwroot` klasörünü testin içinde küçük bir sabit dosya sunucusuyla sunuyordu. Artık uygulama kendisi bir sunucu. Fixture publish çıktısını ayrı bir süreç olarak başlatıyor:

```csharp
var info = new ProcessStartInfo("dotnet", "KutuphaneOdunc.dll") { WorkingDirectory = _publishDir, ... };
info.Environment["ASPNETCORE_URLS"] = BaseUrl;                         // boş bir port
info.Environment["ConnectionStrings__DefaultConnection"] = "Data Source=<geçici klasör>/e2e.db";
```

- **Port:** İşletim sisteminden boş bir port alınıyor (`TcpListener` ile port 0). Bilgisayarda başka bir şey 5000'i kullanıyor olsa bile testler çalışıyor.
- **Veritabanı:** Ortam değişkeniyle bağlantı dizesi değiştiriliyor. ASP.NET Core'da `ConnectionStrings__DefaultConnection` ortam değişkeni `appsettings.json`'daki değeri ezer. Her test çalıştırması geçici klasörde boş bir veritabanıyla başlıyor; geliştirme veritabanına dokunulmuyor.
- **Hazır olmayı beklemek:** `/books` adresi 200 dönene kadar (en fazla 60 saniye) bekleniyor. Uygulama açılırken kapanırsa, çıktısı hata mesajına ekleniyor; CI'da neyin bozulduğu görülebiliyor.
- **Kapanış:** Testler bitince süreç ve geçici klasör siliniyor.

Sayfanın yüklendiğini anlamak da değişti. WebAssembly'de bir yükleme dairesi vardı, onun kaybolmasını bekliyorduk. Ön render kapalıyken sayfa iskeleti (`.page`) ancak sunucuyla bağlantı kurulup ilk çizim yapıldığında görünüyor; testler artık onu bekliyor.

## GitHub Pages

`pages.yml` silindi. GitHub Pages sadece sabit dosya sunabiliyor; sunucuda C# çalıştıramıyor. Pages'te yayında olan sürüm vize sürümü olarak kalıyor; README'de bunu belirteceğiz (#90).

## Nasıl test edildi

| Ne | Sonuç |
|---|---|
| `dotnet build -c Release` | 0 uyarı, 0 hata |
| `dotnet test KutuphaneOdunc.Tests` | 277 test geçti (vizedeki sayı) |
| `dotnet test KutuphaneOdunc.E2ETests` | 84 test geçti (82 vize testi + giriş ve kayıt sayfası) |
| Elle | `/books` listesi, B007'yi ödünç alma (kod ve 14 gün sonrası teslim tarihi), `/my-loans`, sayfa yenilenince kaydın durması, `/Account/Login` ve `/Account/Register` sayfalarının açılması |

## Bilinen eksik

Hesap sayfaları statik olduğu için telefonda menünün aç/kapat butonu o sayfalarda çalışmıyor (buton C# koduyla çalışıyor, statik sayfada C# tıklamayı dinlemiyor). Menü #80'de giriş/çıkış linkleriyle birlikte yeniden yazılacak; orada çözülecek.
