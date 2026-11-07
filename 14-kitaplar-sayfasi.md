# 14 - /books Sayfası

İlgili issue: #14 · PR: #36

Bu sayfada uygulamanın açılış ekranı olan kitap listesi sayfasını anlatıyoruz. Dosyalar `KutuphaneOdunc/Pages/Books.razor` ve `Books.razor.css`.

Bu iş daha önce yazılan parçaları birleştiriyor:
- #8'deki `LibraryState`: kitapları yükleyen ve tutan servis
- #10'daki `BookList`: arama, filtre ve kart listesi
- #9'daki yönlendirme: `/` adresi artık bu sayfaya açılıyor

## Sayfa

```razor
@page "/books"
@inject LibraryState Library
@inject NavigationManager Navigation

<PageTitle>Kitaplar - Kütüphane Ödünç Takip</PageTitle>

<h1>Kitaplar</h1>
<p class="lead-text">Ödünç almak istediğiniz kitabı seçin.</p>

@if (errorMessage is not null)
{
    <div class="alert alert-danger" role="alert">@errorMessage</div>
}
else if (books is null)
{
    <p class="loading" role="status">Yükleniyor...</p>
}
else
{
    <BookList Books="books" OnBookSelected="OpenDetails" />
}
```

- **`@page "/books"`**: Bu bileşeni `/books` adresinde açılan bir sayfa yapıyor. Menüdeki "Kitaplar" linki (#9) buraya gidiyor ve artık "Sayfa bulunamadı" yerine bu sayfa açılıyor.
- **`@inject LibraryState Library`**: #8'deki `LibraryState` servisini sayfaya alıyor. `Program.cs`'te `AddScoped` ile kayıtlı. Blazor WebAssembly'de scoped servisten uygulama boyunca tek bir tane oluyor. Bu sayfa, detay sayfası ve ödünç kayıtları sayfası aynı nesneyi kullanıyor ve hepsi aynı kitap ve kayıt bilgisini görüyor. Ödevin istediği "uygulama genelinde scoped servis" bu.
- **`@inject NavigationManager Navigation`**: Kod içinden başka bir sayfaya gitmek için Blazor'un yönlendirme servisi.
- **`<PageTitle>`**: Tarayıcı sekmesinde "Kitaplar - Kütüphane Ödünç Takip" yazıyor.

Sayfa üç durumdan birini gösteriyor:

| Durum | Ne görünüyor |
|---|---|
| Kitaplar henüz yüklenmedi (`books` null) | "Yükleniyor..." |
| Yükleme hata verdi (`errorMessage` dolu) | Kırmızı uyarı kutusu |
| Kitaplar geldi | `BookList` bileşeni |

- **`role="status"`**: "Yükleniyor..." yazısını ekran okuyucuya bir durum bilgisi olarak tanıtıyor.
- **`role="alert"`**: Hata mesajının hemen okunmasını sağlıyor.
- **`alert alert-danger`**: Bootstrap'in hazır kırmızı uyarı kutusu sınıfları.

## Verinin yüklenmesi

```csharp
private List<Book>? books;
private string? errorMessage;

protected override async Task OnInitializedAsync()
{
    try
    {
        await Library.InitializeAsync();
        books = Library.Books.ToList();
    }
    catch (Exception)
    {
        errorMessage = "Kitap listesi yüklenemedi. Sayfayı yenileyip tekrar deneyin.";
    }
}
```

**`OnInitializedAsync`**, Blazor bileşeninin yaşam döngüsü metotlarından biri. Bileşen ilk oluşturulduğunda bir kez çalışıyor. Asenkron olduğu için içinde `await` kullanılabiliyor.

Çalışma sırası şöyle:

1. Sayfa ilk kez çiziliyor. `books` henüz `null` olduğu için ekranda "Yükleniyor..." var.
2. `Library.InitializeAsync()` çağrılıyor. #8'de anlatıldığı gibi bu metot:
   - `BookService` ile `books.json`'u HttpClient üzerinden asenkron okuyor
   - localStorage'daki kopya sayılarını ve ödünç kayıtlarını uyguluyor

   Okuma sırasında `await` sayfayı bekletmiyor, tarayıcı donmuyor.
3. Yükleme bitince kitaplar `books`'a konuyor. Blazor `OnInitializedAsync` bittiğinde sayfayı kendiliğinden yeniden çiziyor ve bu sefer liste görünüyor.

`InitializeAsync` yüklemeyi sadece ilk çağrıda yapıyor. Kullanıcı başka bir sayfadan bu sayfaya geri döndüğünde dosya tekrar okunmuyor, aynı veri kullanılıyor. Böylece ödünç alma sonrası güncellenen kopya sayıları da kaybolmuyor.

`Library.Books`'un tipi `IReadOnlyList<Book>`, yani salt okunur bir liste. `BookList` ise parametre olarak `List<Book>` bekliyor. `.ToList()` bu yüzden var.

**Hata durumu:** `books.json` bulunamazsa ya da içeriği bozuksa okuma sırasında bir hata (exception) fırlatılıyor. Hata `try`/`catch` ile yakalanmasaydı Blazor uygulaması çöker ve altta "Beklenmeyen bir hata oluştu" kutusu çıkardı. Yakalandığı için kullanıcı ne olduğunu ve ne yapabileceğini anlatan bir mesaj görüyor.

## Kitap seçimi

```csharp
private void OpenDetails(Book book)
{
    Navigation.NavigateTo($"books/{book.Id}");
}
```

Kullanıcı bir karta tıklayınca olay şu yoldan geçiyor:
1. `BookCard`'ın `OnSelect`'i
2. `BookList`'in `OnBookSelected`'ı
3. Bu sayfanın `OpenDetails` metodu

Metot kitabın id'siyle detay adresine (`/books/B001` gibi) gidiyor. Bileşenlerin hiçbiri adres bilmiyor, sadece "bu kitap seçildi" diye haber veriyor. Nereye gidileceğine sayfa karar veriyor.

`$"books/{book.Id}"` bir **string interpolation**. Süslü parantez içindeki değer metne yerleştiriliyor. Adres başında `/` olmadan yazıldı, #9'da anlatıldığı gibi `<base href>`'e göre çözülüyor.

## Tasarım (scoped CSS)

`Books.razor.css` kısa. Kartların, aramanın ve ızgaranın stilleri zaten `BookList` ve `BookCard`'ın kendi dosyalarında duruyor. Sayfa sadece kendi elemanlarını düzenliyor:
- başlık ile alt yazı arasındaki boşluk
- "Ödünç almak istediğiniz kitabı seçin." yazısının soluk rengi (`--renk-yazi-soluk`)
- "Yükleniyor..." yazısının boşluğu

## Testler

`KutuphaneOdunc.Tests/Pages/BooksPageTests.cs` dosyasında 4 bUnit testi var. Sayfa gerçek `books.json` ve tarayıcı localStorage'ı yerine #7'de yazılan sahte servislerle açılıyor:

```csharp
private void ServisleriKaydet(IBookService bookService)
{
    Services.AddSingleton(bookService);
    Services.AddSingleton<ILocalStorageService>(new FakeLocalStorage());
    Services.AddSingleton<TimeProvider>(new FixedTimeProvider(new DateTime(2026, 11, 10)));
    Services.AddScoped<LibraryState>();
}
```

bUnit'in `Services` koleksiyonu, `Program.cs`'teki servis kayıtlarının test ortamındaki karşılığı. Sayfa `@inject LibraryState` istediğinde bUnit gerçek `LibraryState`'i oluşturuyor. Ama ona gerçek servisler yerine buradaki sahte servisleri veriyor. Yani test edilen `LibraryState`'in kendisi gerçek, sadece dışarıyla konuştuğu kısımlar (dosya okuma, localStorage, saat) sahte.

Testlerde iki özel sahte servis daha var:

```csharp
// Sonucu test istediğinde veren servis: "Yükleniyor..." durumunu yakalamak için.
private sealed class BekleyenBookService : IBookService
{
    private readonly TaskCompletionSource<List<Book>> _sonuc = new(TaskCreationOptions.RunContinuationsAsynchronously);

    public Task<List<Book>> GetBooksAsync() => _sonuc.Task;

    public void Tamamla(List<Book> kitaplar) => _sonuc.SetResult(kitaplar);
}
```

`FakeBookService` kitapları anında döndürüyor. O yüzden sayfa "Yükleniyor..." durumunda hiç kalmıyor ve bu durum test edilemiyor. `BekleyenBookService` ise **`TaskCompletionSource`** kullanıyor. Bu, sonucu dışarıdan, istenen anda verilebilen bir `Task`. Test önce sayfayı açıyor ve "Yükleniyor..." yazısını kontrol ediyor. Sonra `Tamamla` ile kitapları veriyor ve listenin geldiğini kontrol ediyor.

`HataVerenBookService` ise `books.json` okunamamış gibi bir `HttpRequestException` döndürüyor.

Asenkron yükleme yüzünden sayfa hemen değil, kısa bir süre sonra güncelleniyor. Bu yüzden testlerde **`cut.WaitForAssertion(...)`** kullanıldı. Bu metot içindeki kontrolü, geçene kadar ya da bir süre dolana kadar tekrar tekrar deniyor.

| Test | Ne kontrol ediyor |
|---|---|
| `Sayfa_acilinca_kitaplar_listelenmeli` | Sahte servisteki 2 kitap kart olarak görünüyor, "Yükleniyor..." kalmıyor |
| `Kitaplar_yuklenirken_yukleniyor_yazmali` | Yükleme bitmeden "Yükleniyor..." görünüyor ve kart yok. Bitince kartlar geliyor |
| `Kitaplar_okunamazsa_hata_mesaji_gorunmeli` | Okuma hatasında kırmızı uyarı kutusu ve mesaj var, kart yok |
| `Kitap_secilince_detay_sayfasina_gidilmeli` | İlk karta tıklanınca adres `/books/B001` oluyor |

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:   115, Atlanan:     0, Toplam:   115
```

Bu iş #12 ile aynı anda, ayrı bir branch'te yapıldı. #12'nin 8 testi bu branch'te olmadığı için toplam 115.
