# 6 - Servisler

İlgili issue: #6 · PR: #28

Bu sayfada uygulamanın dış dünyayla konuşan iki servisini anlatıyoruz: kitapları `books.json`'dan okuyan `BookService` ve tarayıcının localStorage'ına yazıp okuyan `LocalStorageService`. İkisi de `KutuphaneOdunc\Services\` klasöründe duruyor. Bir de bu servislerin ve `TimeProvider`'ın `Program.cs`'te nasıl kaydedildiğini anlatıyoruz.

## Neden servis?

Bileşenler kitapları kendileri okuyabilir, localStorage'a kendileri yazabilirdi. Bunu servislere taşımamızın sebepleri şunlar:

- **Kod tek yerde duruyor.** `/books` sayfası da `/books/{id}` sayfası da kitap listesine ihtiyaç duyuyor. Okuma kodu her sayfada tekrar yazılmıyor.
- **Test edilebiliyor.** Bileşen gerçek dosyayı ya da gerçek tarayıcıyı değil, servisi kullanıyor. Testlerde servisin yerine sahtesi verilebiliyor.
- **Değerlendirme kriteri.** Ödev, verinin `HttpClient` / `BookService` yapısıyla okunmasını istiyor (kriter 1).

Her servisin bir **interface**'i (arayüzü) var: `IBookService`, `ILocalStorageService`. Interface, bir sınıfın hangi metotları olacağını söyleyen ama bu metotların içini yazmayan bir sözleşme. Uygulamanın geri kalanı servisi her zaman interface'i üzerinden istiyor. Böylece testte aynı interface'i uygulayan sahte bir sınıf verilebiliyor. #7'deki `FakeBookService` ve `FakeLocalStorage` bu şekilde çalışacak.

## BookService

```csharp
public interface IBookService
{
    Task<List<Book>> GetBooksAsync();
}
```

```csharp
public class BookService : IBookService
{
    private readonly HttpClient _http;

    public BookService(HttpClient http)
    {
        _http = http;
    }

    public async Task<List<Book>> GetBooksAsync()
    {
        var books = await _http.GetFromJsonAsync<List<Book>>("data/books.json");
        return books ?? new List<Book>();
    }
}
```

- **`HttpClient`:** HTTP isteği gönderen .NET sınıfı. Blazor WebAssembly'de uygulama tarayıcıda çalıştığı için `wwwroot` içindeki dosyaları okumanın yolu, onları sunucudan HTTP ile istemek. `books.json` diskten değil, `http://localhost:xxxx/data/books.json` adresinden indiriliyor.
- **Constructor'dan gelen `HttpClient`:** `BookService` kendi `HttpClient`'ını oluşturmuyor, constructor'da istiyor. Buna **dependency injection** deniyor. Gereken nesneyi .NET'in servis sistemi veriyor (aşağıda `Program.cs`). Testte de buraya sahte bir `HttpClient` verebiliyoruz.
- **`GetFromJsonAsync<List<Book>>`:** İsteği gönderiyor, gelen JSON'u `List<Book>`'a çeviriyor. Bu metot JSON'daki adlarda büyük-küçük harf ayrımı yapmıyor. Bu yüzden JSON'daki `totalCopies` alanı C#'taki `TotalCopies` özelliğine kendiliğinden eşleşiyor.
- **`async` / `await`:** Dosya ağdan indirilirken uygulama donmuyor. `await` satırında metot bekliyor, bu sırada tarayıcı ekranı çizmeye devam ediyor. Ödev verilerin **asenkron** okunmasını istiyor (kriter 1).
- **`?? new List<Book>()`:** Dosyanın içi `null` gelirse boş liste döndürüyor. Böylece servisi kullanan kod `null` kontrolü yapmak zorunda kalmıyor.

## LocalStorageService

**localStorage**, tarayıcının her site için ayırdığı küçük bir depo. Veriler anahtar-değer çifti olarak, metin halinde saklanıyor ve sayfa yenilense ya da tarayıcı kapatılsa da kalıyor. Kayıtların yenilemede kaybolmaması (K11) bu depo sayesinde olacak.

localStorage bir JavaScript özelliği. C#'tan doğrudan erişilemiyor. Blazor'da JavaScript fonksiyonları **`IJSRuntime`** ile çağrılıyor.

```csharp
public interface ILocalStorageService
{
    Task<T?> GetAsync<T>(string key);
    Task SetAsync<T>(string key, T value);
}
```

`<T>` metodun **generic** olduğunu gösteriyor: Aynı metot her türle çalışıyor. Kayıt listesi için `GetAsync<List<Loan>>("kutuphane.loans")`, kopya sayıları için `GetAsync<Dictionary<string, int>>("kutuphane.availability")` çağrılacak. Her tür için ayrı metot yazmak gerekmiyor.

```csharp
public async Task SetAsync<T>(string key, T value)
{
    var json = JsonSerializer.Serialize(value);
    await _js.InvokeVoidAsync("localStorage.setItem", key, json);
}
```

localStorage sadece metin saklayabildiği için değer önce JSON metnine çevriliyor (**serialize**). Sonra JavaScript'teki `localStorage.setItem(key, json)` fonksiyonu çağrılıyor. `InvokeVoidAsync`, geri değer döndürmeyen bir JS fonksiyonunu çağırmak için.

```csharp
public async Task<T?> GetAsync<T>(string key)
{
    var json = await _js.InvokeAsync<string?>("localStorage.getItem", key);
    if (string.IsNullOrEmpty(json))
        return default;

    try
    {
        return JsonSerializer.Deserialize<T>(json);
    }
    catch (JsonException)
    {
        return default;
    }
}
```

- `localStorage.getItem(key)` çağrılıyor ve gelen metin `T` türüne geri çevriliyor (**deserialize**).
- O anahtarla hiç kayıt yoksa `getItem` `null` döndürüyor. Bu durumda metot da `default` döndürüyor. Liste ve sözlük gibi türler için `default`, `null` demek. Uygulamanın ilk açılışında durum bu olacak ve `LibraryState` (#8) bunu "henüz kayıt yok" diye anlayacak.
- Kayıt tarayıcının geliştirici araçlarından elle değiştirilip bozulmuşsa `Deserialize` hata (`JsonException`) fırlatıyor. Bu hatayı yakalayıp yine `default` döndürüyoruz. Böylece uygulama açılırken çökmüyor, hiç kayıt yokmuş gibi devam ediyor.

## Program.cs

```csharp
builder.Services.AddScoped<IBookService, BookService>();
builder.Services.AddScoped<ILocalStorageService, LocalStorageService>();
builder.Services.AddSingleton(TimeProvider.System);
```

Bu satırlar servisleri .NET'in **servis kapsayıcısına** (DI container) kaydediyor. Bir bileşen ya da başka bir servis `IBookService` istediğinde kapsayıcı ona bir `BookService` veriyor. `BookService` de `HttpClient` istiyor. Kapsayıcı onu da bir üst satırdaki `HttpClient` kaydından bulup veriyor.

- **`AddScoped<IBookService, BookService>()`:** "`IBookService` istenince `BookService` ver" demek. **Scoped**, Blazor WebAssembly'de tarayıcı sekmesi açık kaldığı sürece aynı nesnenin kullanılması demek. Sayfalar arasında gezinirken servis yeniden oluşturulmuyor. Ödev de durum için scoped servis istiyor (kriter 5).
- **`AddSingleton(TimeProvider.System)`:** `TimeProvider`, .NET 8'le gelen ve bugünün tarihini veren sınıf. `TimeProvider.System` gerçek saati veriyor. Uygulama `DateTime.Now`'u doğrudan okumayacak, tarihi bu kayıttan alacak. Testlerde yerine sabit bir tarih veren `FixedTimeProvider` konacak (#7). Böylece "15 gün sonra kayıt gecikmiş görünüyor mu" gibi testler gerçekten 15 gün beklemeden yazılabilecek. **Singleton**, uygulama boyunca tek bir nesne demek. Saatin bir durumu olmadığı için birden fazla nesneye gerek yok.

`_Imports.razor` dosyasına da iki satır eklendi:

```razor
@using KutuphaneOdunc.Models
@using KutuphaneOdunc.Services
```

`_Imports.razor`'daki `@using` satırları bütün `.razor` dosyalarına uygulanıyor. Sonraki issue'larda yazılacak bileşenler `Book`, `IBookService` gibi türleri her dosyanın başına `using` yazmadan kullanabilecek.

## Testler

### BookServiceTests

`BookService`'i test ederken gerçek bir sunucuya istek göndermek istemiyoruz. `HttpClient` isteği kendisi göndermiyor, bu işi içindeki bir **`HttpMessageHandler`**'a yaptırıyor. Testte bu handler'ın yerine sahtesini veriyoruz:

```csharp
public class FakeHttpMessageHandler : HttpMessageHandler
{
    private readonly string _json;

    public FakeHttpMessageHandler(string json)
    {
        _json = json;
    }

    public Uri? LastRequestUri { get; private set; }

    protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
    {
        LastRequestUri = request.RequestUri;

        var response = new HttpResponseMessage(HttpStatusCode.OK)
        {
            Content = new StringContent(_json, Encoding.UTF8, "application/json")
        };
        return Task.FromResult(response);
    }
}
```

`SendAsync`, `HttpClient`'ın her istekte çağırdığı metot. Sahte handler ağa çıkmıyor. İsteğin adresini `LastRequestUri`'ye kaydediyor ve kendisine verilen JSON'u "200 OK" cevabı olarak döndürüyor. Bu sınıf `KutuphaneOdunc.Tests\Fakes\` klasöründe. #7'deki diğer sahte sınıflar da buraya gelecek.

Testlerde servis şöyle oluşturuluyor:

```csharp
var handler = new FakeHttpMessageHandler(json);
var http = new HttpClient(handler) { BaseAddress = new Uri("http://localhost/") };
var service = new BookService(http);
```

`BaseAddress` gerekiyor çünkü servis göreli bir adres (`data/books.json`) istiyor. Uygulamada bu adresi `Program.cs`'teki `HttpClient` kaydı veriyor.

Testlerde 2 kitaplık örnek bir JSON kullanılıyor. Denenen durumlar:

| Test | Kontrol ettiği |
|---|---|
| `Json_dosyasindaki_kitap_sayisi_kadar_kitap_donmeli` | 2 kitaplık JSON'dan 2 kitap dönüyor. |
| `Kitabin_butun_alanlari_dolu_gelmeli` | İlk kitabın 9 alanının hepsi JSON'daki değerle aynı. Türkçe karakterler de bozulmadan geliyor. |
| `Istek_data_books_json_adresine_gitmeli` | İstek `http://localhost/data/books.json` adresine gidiyor. |
| `Gercek_books_json_dosyasi_okunabilmeli` | Uygulamadaki gerçek `books.json` servisten geçirilince 18 kitap dönüyor ve her kitabın id'si, adı ve kopya sayısı dolu. |

Son test issue'da istenenlere ek olarak yazıldı. Örnek JSON'u biz yazdığımız için alan adlarını doğru yazmış olabiliriz. Gerçek dosyadaki bir alan adı modeldekiyle uyuşmasaydı o alan sessizce boş kalırdı. Bu test bu ihtimali kontrol ediyor. Gerçek dosya test çıktısına #3'te eklenen `TestData\books.json` bağlantısıyla geliyor.

### LocalStorageServiceTests

`LocalStorageService` JavaScript çağırıyor ama testler tarayıcıda değil, düz .NET'te çalışıyor. Burada **bUnit**'ten yararlandık. bUnit, Blazor bileşenlerini tarayıcı olmadan test etmek için kullanılan bir kütüphane. İçinde `IJSRuntime`'ın sahte bir sürümü olan **`BunitJSInterop`** var:

```csharp
private readonly BunitJSInterop _jsInterop = new();

private LocalStorageService CreateService() => new(_jsInterop.JSRuntime);
```

`_jsInterop.JSRuntime`, gerçek `IJSRuntime`'ın yerine geçen nesne. Servise bunu veriyoruz. Sahte JS ortamı her çağrıyı kaydediyor ve önceden ayarlanan cevabı döndürüyor. Ayarlanmamış bir JS fonksiyonu çağrılırsa test hata veriyor. Böylece servis beklemediğimiz bir çağrı yaparsa fark ediyoruz.

Yazma testi:

```csharp
[Fact]
public async Task SetAsync_degeri_json_olarak_setItem_ile_yazmali()
{
    _jsInterop.SetupVoid("localStorage.setItem", _ => true).SetVoidResult();

    await CreateService().SetAsync("kutuphane.availability", new Dictionary<string, int> { ["B001"] = 2 });

    var invocation = _jsInterop.VerifyInvoke("localStorage.setItem");
    Assert.Equal("kutuphane.availability", invocation.Arguments[0]);
    Assert.Equal("""{"B001":2}""", invocation.Arguments[1]);
}
```

- `SetupVoid(...)`: `localStorage.setItem` çağrılabilir diye sahte ortama haber veriyor. `_ => true`, argümanlar ne olursa olsun bu çağrıyı kabul et demek.
- `VerifyInvoke(...)`: Fonksiyonun gerçekten çağrıldığını kontrol ediyor ve çağrının bilgisini döndürüyor. Hiç çağrılmadıysa test hata veriyor.
- Son iki satır anahtarın doğru olduğunu ve değerin JSON metni olarak gönderildiğini kontrol ediyor.

Okuma testleri `Setup<string?>("localStorage.getItem", anahtar).SetResult(...)` ile sahte ortamın `getItem`'a ne cevap vereceğini ayarlıyor:

| Test | `getItem`'ın döndürdüğü | Beklenen |
|---|---|---|
| `GetAsync_getItem_ile_okunan_jsonu_nesneye_cevirmeli` | `{"B001":2,"B002":0}` | B001 → 2, B002 → 0 olan bir sözlük |
| `GetAsync_kayit_yoksa_null_donmeli` | `null` | `null` |
| `GetAsync_bozuk_jsonda_null_donmeli` | `{bozuk` | `null`, hata fırlatılmıyor |

Testler çalıştırıldı:

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:    48, Atlanan:     0, Toplam:    48
```

#5'e kadar 40 test vardı. `BookService` için 4, `LocalStorageService` için 4 test eklendi, toplam 48. PR'da CI (`build-test`) da aynı testleri çalıştırdı ve geçti.

Servisleri henüz hiçbir sayfa kullanmıyor. Uygulamanın içinde çalıştıklarını #8'de (`LibraryState`) ve #14'te (`/books` sayfası) göreceğiz.
