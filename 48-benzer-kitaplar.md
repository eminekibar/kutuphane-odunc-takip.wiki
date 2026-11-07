# 48 - Benzer Kitaplar

İlgili issue: #48 · PR: #65

Bu sayfada kitap detay sayfasının (`/books/{id}`, #15) altına eklenen "Bu kategoriden diğer kitaplar" bölümünü anlatıyoruz. Bölüm, gösterilen kitapla aynı kategorideki diğer kitapları kart olarak gösteriyor. Kullanıcı kitap listesine dönmeden bir sonraki kitaba geçebiliyor.

Değişiklik üç dosyada:
- `Components/SimilarBooks.razor` ve `.css`: Bölümün kendisi, yeni bileşen.
- `Pages/BookDetail.razor`: Bölümü gösteren ve karta tıklanınca başka kitaba geçen sayfa.
- `Components/BookDetails.razor`: Başlığa odaklanabilmek için küçük bir ek (aşağıda).

## Ne gösteriyor?

- Gösterilen kitapla **aynı kategorideki** kitaplar.
- **Gösterilen kitabın kendisi hariç.**
- **Önce ödünç alınabilir olanlar.** Kopyası olmayanlar en sonda.
- **En fazla 4 kitap.**
- Kartlar kitap listesindeki kartlarla (#10) aynı: kapak, ad, yazar, kategori, mevcut kopya ve gerekirse "Stokta yok" etiketi.
- Gösterilecek kitap yoksa bölüm hiç görünmüyor. Boş bir başlık kalmıyor.

`books.json`'daki bütün kategorilerde en az 3 kitap olduğu için uygulamada bölüm her kitapta görünüyor. "Bölüm görünmesin" durumu, ileride tek kitaplı bir kategori eklenirse diye var ve testlerde deneniyor.

## SimilarBooks

```razor
@* Gösterilecek kitap yoksa bölüm hiç çizilmez; boş bir başlık kalmasın. *@
@if (Similar.Count > 0)
{
    <section class="similar-books" aria-labelledby="similar-heading">
        <h2 id="similar-heading" class="section-title">Bu kategoriden diğer kitaplar</h2>
        <div class="similar-grid">
            @foreach (var book in Similar)
            {
                @* Kitap listesindeki kart (#10) aynen kullanılıyor. *@
                <BookCard @key="book.Id" Book="book" OnSelect="OnSelect" />
            }
        </div>
    </section>
}

@code {
    private const int MaxCount = 4;

    [Parameter, EditorRequired]
    public Book Current { get; set; } = default!;

    [Parameter, EditorRequired]
    public IReadOnlyList<Book> Books { get; set; } = Array.Empty<Book>();

    [Parameter]
    public EventCallback<Book> OnSelect { get; set; }
}
```

- **`Current`:** Sayfada gösterilen kitap. Kategorisi buradan alınıyor ve kendisi listeden çıkarılıyor.
- **`Books`:** Bütün kitaplar. Sayfa bunu `LibraryState.Books`'tan veriyor. Kopya sayıları burada güncel. Kullanıcı bir kitabı ödünç aldıysa kartında azalmış sayı görünüyor.
- **`OnSelect`:** Karta tıklanınca hangi kitabın seçildiğini sayfaya bildiriyor. Bileşen kendisi bir yere gitmiyor. Ne yapılacağına sayfa karar veriyor. #10'daki `BookList` de aynı şekilde çalışıyor.
- **`<section>` ve `<h2>`:** Bölüm sayfanın ayrı bir parçası. Sayfanın ana başlığı `<h1>` (kitabın adı), bu bölümün başlığı `<h2>`. Ekran okuyucu kullanan biri başlıklar arasında atlayarak bölüme gelebiliyor.

### BookCard'ın tekrar kullanılması

Kartlar için yeni bir bileşen yazılmadı. #10'da kitap listesi için yazılan `BookCard` aynen kullanılıyor. Ödev bileşen tabanlı yapıyı ve bileşenler arası veri akışını değerlendiriyor (kriter 2). Aynı bileşenin iki farklı yerde, iki farklı üst bileşenle kullanılması bunun bir örneği:

| | Kitap listesi (`/books`) | Benzer kitaplar |
|---|---|---|
| Üst bileşen | `BookList` | `SimilarBooks` |
| `BookCard`'a verilen | `Book` | `Book` |
| `OnSelect` ile ne oluyor | `/books/{id}`'ye gidiliyor | `/books/{id}`'ye gidiliyor |

`BookCard` nerede kullanıldığını bilmiyor. Sadece bir kitap alıyor ve tıklanınca haber veriyor.

### Kitapların seçilmesi

```csharp
// Aynı kategori, gösterilen kitap hariç, önce ödünç alınabilir olanlar, en fazla 4.
// OrderByDescending sırayı bozmuyor: aynı gruptakiler books.json'daki sırasıyla kalıyor.
private List<Book> Similar => Books
    .Where(b => b.Category == Current.Category && b.Id != Current.Id)
    .OrderByDescending(b => b.AvailableCopies > 0)
    .Take(MaxCount)
    .ToList();
```

Bu bir **LINQ** sorgusu (#16'da da kullanıldı):

- **`Where(...)`:** Aynı kategorideki ve gösterilen kitap olmayan kitapları seçiyor.
- **`OrderByDescending(b => b.AvailableCopies > 0)`:** Kitapları bir `bool` değere göre sıralıyor: kopyası varsa `true`, yoksa `false`. `true` büyük sayıldığı için azalan sıralamada ödünç alınabilir kitaplar öne geliyor.
- **`Take(MaxCount)`:** İlk 4 kitabı alıyor.

Kullanıcıya önce şu an ödünç alabileceği kitaplar gösteriliyor. Kategoride 4'ten fazla kitap varsa ve bazılarının kopyası yoksa, kopyası olmayanlar 4'lük listeye hiç girmeyebiliyor.

LINQ'in `OrderBy` ve `OrderByDescending` metotları **kararlı** (stable) sıralama yapıyor: Sıralama değeri aynı olan elemanların aralarındaki sıra değişmiyor. Ödünç alınabilir kitaplar kendi aralarında `books.json`'daki sırayla kalıyor. Bu yüzden ayrıca bir ikinci sıralama kuralı yazılmadı.

`MaxCount` bir sabit. 4 sayısı kodun içine yazılmadı. Değiştirilmek istenirse tek bir yerden değiştiriliyor.

### Tasarım (scoped CSS)

```css
.similar-books {
    margin-top: 2.5rem;
    padding-top: 1.5rem;
    border-top: 1px solid var(--renk-kenar);
}

/* Kitap listesindeki ızgarayla (#10) aynı kırılım noktaları. */
.similar-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
}

@media (min-width: 576px) {
    .similar-grid { grid-template-columns: repeat(2, 1fr); }
}

@media (min-width: 992px) {
    .similar-grid { grid-template-columns: repeat(3, 1fr); }
}

@media (min-width: 1200px) {
    .similar-grid { grid-template-columns: repeat(4, 1fr); }
}
```

- **Üstteki ince çizgi ve boşluk:** Bölümü kitabın kendi bilgilerinden ayırıyor. Kullanıcı aşağı kaydırınca başka kitaplara geçtiğini anlıyor.
- **Izgara:** Telefonda tek sütun, sonra 2, 3 ve geniş ekranda 4 sütun. Kitap listesindeki ızgarayla (#10) aynı genişliklerde değişiyor. İki sayfadaki kartlar aynı boyutta görünüyor.

Izgara stili `BookList.razor.css`'teki `.book-grid`'den kopyalanmadı, ayrı yazıldı. Scoped CSS'te bir bileşenin stili başka bir bileşenin elemanlarına uygulanmıyor (#10). `SimilarBooks`'un elemanları `BookList`'in `.book-grid` kuralını almazdı.

## BookDetail: bölümün gösterilmesi

```razor
<SimilarBooks Current="book" Books="Library.Books" OnSelect="OpenBook" />
```

```csharp
// Benzer kitaba tıklanınca adres değişir; Blazor sayfayı yeniden oluşturmaz, sadece Id parametresini
// değiştirir. Kitap, form ve sonuç OnParametersSet'te yeni Id'ye göre sıfırlanır (#15).
private void OpenBook(Book selected)
{
    Navigation.NavigateTo($"books/{selected.Id}");
}
```

Bölüm sayfanın en altında, ödünç alma formunun ve sonuç kutusunun altında. Kullanıcı önce gösterilen kitapla ilgili işini yapıyor, benzer kitaplar sonra geliyor.

Karta tıklanınca `NavigationManager.NavigateTo` ile yeni kitabın adresine gidiliyor. `/books` sayfası da kart tıklanınca aynı şeyi yapıyor (#14).

### Aynı sayfanın yeni kitapla tekrar kullanılması

Kullanıcı `/books/B001`'deyken `/books/B003`'e gidince Blazor sayfayı silip yeniden oluşturmuyor. İki adres de aynı sayfa bileşenini (`BookDetail`) kullandığı için aynı bileşenin sadece `Id` parametresini değiştiriyor. `OnInitializedAsync` tekrar çalışmıyor. Bileşenin içindeki değişkenler (form açık mı, sonuç ne) olduğu gibi kalıyor.

Bu durumu #15'te zaten düşünmüştük. Kitap `OnInitializedAsync`'te değil, parametre her değiştiğinde çalışan `OnParametersSet`'te aranıyor. Form ve sonuç da orada sıfırlanıyor:

```csharp
protected override void OnParametersSet()
{
    // ...
    book = Library.Books.FirstOrDefault(b => string.Equals(b.Id, Id, StringComparison.OrdinalIgnoreCase));
    showForm = false;
    result = null;
}
```

Issue `OnParametersSetAsync` kullanılmasını öneriyordu. Burada beklenecek bir işlem olmadığı için (kitaplar zaten yüklü) senkron `OnParametersSet` yeterli. İkisi aynı anda çalışıyor.

Bu sayede B001'de ödünç formu açıkken benzer bir kitaba geçilirse, B003'ün sayfasında form kapalı açılıyor. B001'in "Kitap ödünç alındı" mesajı da B003'te görünmüyor.

## Kaydırma ve odak sorunu

İlk denemede kitap ve adres doğru değişiyordu ama iki sorun vardı:

1. **Sayfa aşağıda kalıyordu.** Benzer kitaplar sayfanın en altında. Kullanıcı oraya kaydırıp bir karta tıklıyor. Sayfa baştan yüklenmediği için tarayıcı kaydırma konumunu koruyordu. Kullanıcı yeni kitabın başlığını ve kapağını değil, yine sayfanın altını görüyordu. Yeni kitaba geçtiğini fark etmeyebilirdi.
2. **Odak kayboluyordu.** Kullanıcı B003'ün kartına tıklıyor. B003'ün sayfasında benzer kitaplar listesinde B003'ün kendisi yok. Tıklanan kart ekrandan kalkınca odak sayfanın başına düşüyordu (#17'deki sorunun aynısı).

`App.razor`'daki **`FocusOnNavigate`** (#9) normalde her sayfa geçişinde odağı yeni sayfanın `<h1>` başlığına taşıyor. Ama bu bileşen sadece farklı bir sayfaya geçildiğinde çalışıyor. Burada sayfa değişmiyor, aynı sayfanın parametresi değişiyor.

Tarayıcıda ölçüldü: Tıklamadan önce başlık ekranın 250 piksel üstündeydi, yani görünmüyordu. Tıklamadan sonra da sayfa aynı yerde kaldı ve odak `<body>`'deydi.

### Düzeltme

Sayfa, açıkken başka bir kitaba geçildiğini kendisi fark ediyor ve iki şey yapıyor:

```csharp
// İlk açılışta değil, sadece sayfa açıkken başka bir kitaba geçildiğinde.
if (shownId is not null && !string.Equals(shownId, Id, StringComparison.OrdinalIgnoreCase))
    moveToTop = true;
shownId = Id;
```

```csharp
protected override async Task OnAfterRenderAsync(bool firstRender)
{
    // ...
    if (moveToTop)
    {
        moveToTop = false;
        await JS.InvokeVoidAsync("scrollTo", 0, 0);
        if (details is not null)
            await details.FocusTitleAsync();
    }
}
```

- **`shownId`:** Sayfanın şu an gösterdiği kitabın id'si. `OnParametersSet` her çalıştığında yeni `Id` ile karşılaştırılıyor. Farklıysa başka bir kitaba geçilmiş demek. İlk açılışta `shownId` `null` olduğu için bu yapılmıyor. Sayfa ilk açıldığında `FocusOnNavigate` zaten çalışıyor ve sayfa zaten en üstte.
- **`moveToTop`:** "Bir sonraki çizimden sonra en üste kaydır" notu. Kaydırma ve odak, yeni kitap ekrana çizildikten sonra yapılmalı. Bu yüzden `OnAfterRenderAsync`'te yapılıyor (#17'de anlatıldı).
- **`JS.InvokeVoidAsync("scrollTo", 0, 0)`:** Tarayıcının kendi `window.scrollTo(0, 0)` fonksiyonunu çağırıyor ve sayfayı en üste kaydırıyor. Bunun için ayrı bir JavaScript dosyası yazmak gerekmedi. `IJSRuntime`, `window` üzerindeki her fonksiyonu adıyla çağırabiliyor.
- **`details.FocusTitleAsync()`:** Odağı yeni kitabın başlığına taşıyor (aşağıda). Ekran okuyucu yeni kitabın adını okuyor. Klavye kullanan biri bir Tab'la "Ödünç Al" butonuna geliyor.

### BookDetails: başlığa odaklanma

Kitabın başlığı (`<h1>`) sayfanın değil, `BookDetails` bileşeninin (#11) içinde. Sayfa bu elemana doğrudan ulaşamıyor. Bu yüzden `BookDetails`'e küçük bir metot eklendi:

```razor
@* tabindex="-1": başlık Tab sırasına girmez ama koddan odaklanabilir (bkz. FocusTitleAsync). *@
<h1 @ref="titleElement" id="book-title" class="title" tabindex="-1">@Book.Title</h1>
```

```csharp
private ElementReference titleElement;

// Sayfa aynı kalıp başka bir kitaba geçince (#48) odak yeni kitabın başlığına taşınır.
// Kaydırmayı sayfa yaptığı için odak sayfayı ayrıca kaydırmaz.
public ValueTask FocusTitleAsync() => titleElement.FocusAsync(preventScroll: true);
```

Sayfa da `BookDetails` bileşenine bir referans tutuyor:

```razor
<BookDetails @ref="details" Book="book" ... />
```

- **Bileşene `@ref`:** #17'de `@ref`'i bir HTML elemanına koymuştuk. Bir bileşene konunca bileşenin kendisine (C# nesnesine) bir referans veriyor. Sayfa bu referansla bileşenin `public` metotlarını çağırabiliyor.
- **`tabindex="-1"`:** Başlıklar normalde odaklanamıyor. Bu nitelik başlığı koddan odaklanabilir yapıyor ama Tab sırasına eklemiyor (#17).
- **`preventScroll: true`:** Bir elemana odaklanınca tarayıcı o elemanı görünür yapmak için sayfayı kaydırıyor. Sayfa zaten en üste kaydırıldığı için bu ikinci kaydırma istenmiyor. Kapak başlığın üstünde. Odak kaydırsaydı, telefonda başlık en üste gelip kapak ekranın dışında kalabilirdi.
- `app.css`'teki `h1:focus { outline: none; }` kuralı (#9) odaklanan başlığın etrafında çerçeve çıkmasını önlüyor. `FocusOnNavigate` de aynı başlığa odaklanıyor.

Düzeltmeden sonra tarayıcıda tekrar ölçüldü: Tıklamadan önce başlık ekranın 250 piksel üstündeydi. Tıklamadan sonra sayfa en üstteydi, başlık ekranın içindeydi ve odak başlıktaydı. Bir Tab'la "Ödünç Al" butonuna gelindi.

## Tarayıcıda deneme

1. `/books/B001` (Yazılım Tasarımına Giriş, Bilgisayar Bilimleri) açıldı. Sayfanın altında "Bu kategoriden diğer kitaplar" başlığı ve üç kart göründü: "Veri Yapıları ve Algoritmalar", "Web Uygulamalarında Bileşen Mimarisi", "Ağ Güvenliğinin Temelleri". Kopyası olmayan "Ağ Güvenliğinin Temelleri" en sondaydı. Sayfa yana taşmıyordu.
2. Sayfa aşağı kaydırılıp "Veri Yapıları ve Algoritmalar" kartına tıklandı. Adres `/books/B003` oldu. Başlık, sekme başlığı ve kitap bilgileri yeni kitaba göre değişti. Benzer kitaplarda artık "Yazılım Tasarımına Giriş" vardı, B003'ün kendisi yoktu.
3. Sayfa en üste kaydı ve odak "Veri Yapıları ve Algoritmalar" başlığına geldi. Tab'a basınca odak "Ödünç Al" butonuna geçti.

## Testler

### SimilarBooksTests

Bileşen testleri bUnit ile yazıldı. Test verisinde 6 kitaplık "Bilim" kategorisi var. Bunlardan biri (B002) stokta yok. Bir de tek kitaplı "Tarih" kategorisi var.

| Test | Kontrol ettiği |
|---|---|
| `Sadece_ayni_kategoriden_gosterilen_kitap_haric_en_fazla_4_kitap_olmali` | **Issue'daki test.** B001 gösterilirken 4 kart var. B001 (gösterilen) ve B003 (başka kategori) yok. |
| `Odunc_alinabilir_kitaplar_once_gelmeli` | **Issue'daki test.** Kartlar sırasıyla B004, B005, B006, B007. Kopyası olmayan B002, 4 sınırı yüzünden hiç görünmüyor. |
| `Kategoride_baska_kitap_yoksa_bolum_olmamali` | **Issue'daki test.** Tarih kategorisindeki tek kitap gösterilince bileşen hiçbir şey çizmiyor. |
| `Mevcut_olmayan_kitap_yer_kalirsa_en_sonda_gorunmeli` | Kategoride 3 kitap varken kopyası olmayan kitap sonda görünüyor. Yani kopyası olmayanlar gizlenmiyor, sadece sona alınıyor. |
| `Baslik_gorunmeli` | Başlık "Bu kategoriden diğer kitaplar". |
| `Karta_tiklaninca_OnSelect_o_kitapla_cagrilmali` | İkinci karta tıklanınca `OnSelect` o kartın kitabıyla (B005) çağrılıyor. |

### BookDetailPageTests

```csharp
[Fact]
public void Benzer_kitaba_tiklaninca_adres_ve_gosterilen_kitap_degismeli()
{
    ServisleriKaydet(AyniKategoridenKitaplar());
    JSInterop.SetupVoid("scrollTo", _ => true).SetVoidResult();
    var navigation = Services.GetRequiredService<NavigationManager>();
    var cut = SayfayiAc("B001");

    cut.Find(".similar-books .book-card").Click();

    Assert.EndsWith("/books/B003", navigation.Uri);

    // Gerçek uygulamada Router bu adres için aynı sayfa bileşenine yeni Id'yi veriyor; testte bunu biz yapıyoruz.
    cut.Render(p => p.Add(x => x.Id, "B003"));

    Assert.Equal("Veri Yapıları ve Algoritmalar", cut.Find("h1").TextContent);
    Assert.Equal("4", MevcutKopya(cut));
    Assert.Equal(new[] { "Yazılım Tasarımına Giriş" },
        cut.FindAll(".similar-books .book-card .title").Select(t => t.TextContent));
}
```

bUnit'te `Router` yok. Sayfa tek başına çiziliyor. Karta tıklanınca bUnit'in sahte `NavigationManager`'ının adresi değişiyor ama sayfaya yeni `Id`'yi veren kimse yok. Test bunu `cut.Render(p => p.Add(x => x.Id, "B003"))` ile kendisi yapıyor. Gerçek uygulamada `Router`'ın yaptığı da bu: Aynı sayfa bileşenine yeni parametreyi vermek.

`scrollTo` çağrısı için `SetupVoid` gerekiyor. bUnit katı modda ayarlanmamış bir JavaScript fonksiyonu çağrılınca test hata veriyor.

| Test | Kontrol ettiği |
|---|---|
| `Benzer_kitaba_tiklaninca_adres_ve_gosterilen_kitap_degismeli` | **Issue'daki test.** Yukarıdaki örnek. |
| `Benzer_kitaplar_bolumunde_ayni_kategoriden_kitap_gorunmeli` | B001'in sayfasında bölümde sadece aynı kategorideki B003 var. |
| `Baska_kitaba_gecince_acik_form_ve_sonuc_sifirlanmali` | B001'de form açıkken B003'e geçilince form ve sonuç kutusu yok. |
| `Baska_kitaba_gecince_sayfa_en_uste_kaymali_ve_odak_basliga_gitmeli` | `scrollTo(0, 0)` çağrılıyor, odak çağrısı yapılıyor, başlık `tabindex="-1"` taşıyor ve yeni kitabın adını gösteriyor. |
| `Ilk_acilista_sayfa_kaydirilmamali` | Sayfa ilk açıldığında `scrollTo` hiç çağrılmıyor. Bu testte `scrollTo` ayarlanmadı. Çağrılsaydı bUnit'in katı modu testi başarısız yapardı. |

Odak testinde #17'deki gibi odağın tam olarak hangi elemana gittiği kontrol edilmedi. Başlık `BookDetails` alt bileşeninin içinde ve bUnit alt bileşendeki elemanın kimliğini HTML'e yazmıyor. Test odak çağrısının yapıldığını ve başlığın odaklanabilir olduğunu kontrol ediyor. Odağın gerçekten başlığa gittiği tarayıcıda denendi.

Testler çalıştırıldı:

```powershell
dotnet test KutuphaneOdunc.Tests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   247, Atlanan:     0, Toplam:   247
```

```powershell
dotnet test KutuphaneOdunc.E2ETests
```

```
Başarılı!  - Başarısız:     0, Başarılı:    43, Atlanan:     0, Toplam:    43
```

11 yeni test eklendi (6 bileşen, 5 sayfa), toplam 247 testin hepsi geçti. Playwright testlerinin 43'ü de geçti. Bu sayılar `feature/48-benzer-kitaplar` branch'inde, #47 ve #49'un merge edilmesinden önce alındı. PR'da CI'daki iki iş de yeşil geçti.
