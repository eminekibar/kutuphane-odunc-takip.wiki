# 15 - /books/{id} Sayfası

İlgili issue: #15 · PR: #38

Bu sayfada bir kitabın ayrıntılarını gösteren ve kitabın ödünç alındığı `/books/{id}` sayfasını anlatıyoruz. Dosyalar `KutuphaneOdunc/Pages/BookDetail.razor` ve `BookDetail.razor.css`. `/books` sayfasında bir kitap kartına tıklanınca bu sayfa açılıyor (#14).

Bu iş daha önce yazılan üç parçayı birleştiriyor:
- #8'deki `LibraryState`: kitabı bulan ve ödünç alma işlemini yapan servis
- #11'deki `BookDetails`: kitabın bilgilerini ve "Ödünç Al" butonunu gösteren bileşen
- #12'deki `BorrowForm`: ad soyad ve e-posta isteyen, doğrulamayı yapan form

Bu sayfayla uygulamanın bütün ekranları tamamlandı. Kullanıcı artık kitap seçip ödünç alabiliyor, kayıtlarına gidip süre uzatabiliyor ve iade edebiliyor.

## Sayfa ne gösteriyor?

| Durum | Ekranda |
|---|---|
| Veri yükleniyor | "Yükleniyor..." |
| `books.json` okunamadı | Kırmızı hata kutusu |
| Adresteki id'ye ait kitap yok | "Kitap bulunamadı" başlığı ve "Kitap listesine dön" butonu |
| Kitap bulundu | `BookDetails` ve "Ödünç Al" butonu |
| "Ödünç Al"a tıklandı | `BookDetails`'in altında `BorrowForm` |
| Form gönderildi, ödünç alındı | Yeşil kutuda ödünç kodu, son teslim tarihi ve "Ödünç kayıtlarıma git" linki |
| Form gönderildi, ödünç reddedildi | Kırmızı kutuda `LibraryState`'in mesajı |

Bütün durumlarda sayfanın üstünde "← Kitaplara dön" linki var.

## Adresten gelen id

```razor
@page "/books/{Id}"
@inject LibraryState Library
```

```csharp
[Parameter]
public string Id { get; set; } = "";
```

`{Id}` bir **route parametresi**. Adresin o kısmına ne yazılırsa Blazor onu aynı adlı `[Parameter]` özelliğine koyuyor. `/books/B001` adresinde `Id` `"B001"` oluyor. `/books` sayfası kart tıklanınca bu adrese gidiyor (#14).

Kullanıcı adres çubuğuna istediği şeyi yazabildiği için `Id` listede olmayan bir değer de olabilir. Sayfa bu durumu da karşılıyor (aşağıda).

## Kitabın bulunması

```csharp
private bool loaded;
private string? errorMessage;
private Book? book;

protected override async Task OnInitializedAsync()
{
    try
    {
        await Library.InitializeAsync();
        loaded = true;
    }
    catch (Exception)
    {
        errorMessage = "Kitap bilgileri yüklenemedi. Sayfayı yenileyip tekrar deneyin.";
    }
}

// OnInitializedAsync bittikten sonra, ve adres başka bir kitaba değiştiğinde (sayfa yeniden oluşturulmadan) çalışır.
protected override void OnParametersSet()
{
    if (!loaded)
        return;

    book = Library.Books.FirstOrDefault(b => string.Equals(b.Id, Id, StringComparison.OrdinalIgnoreCase));
    showForm = false;
    result = null;
}
```

Yükleme `/books` (#14) ve `/my-loans` (#16) sayfalarıyla aynı şekilde yapılıyor. Kullanıcı bu sayfayı doğrudan adres çubuğundan açabilir ya da sayfayı yenileyebilir. Bu durumda `LibraryState` henüz yüklenmemiş oluyor ve `InitializeAsync()` yüklemeyi yapıyor. Daha önce başka bir sayfa açıldıysa yükleme zaten yapılmış oluyor ve bu çağrı hemen bitiyor (#8).

Kitap `OnInitializedAsync`'te değil, **`OnParametersSet`**'te aranıyor. İkisi de Blazor bileşeninin yaşam döngüsü metotları:

- **`OnInitializedAsync`:** Bileşen ilk oluşturulduğunda bir kez çalışıyor.
- **`OnParametersSet`:** `OnInitializedAsync` bittikten sonra çalışıyor. Ayrıca bileşenin parametreleri her değiştiğinde de tekrar çalışıyor.

Bu farkın önemli olduğu bir durum var. Kullanıcı `/books/B001`'deyken adres çubuğuna `/books/B002` yazarsa Blazor sayfayı silip yeniden oluşturmuyor, aynı sayfanın `Id` parametresini değiştiriyor. `OnInitializedAsync` bir daha çalışmıyor. Kitap orada aransaydı ekranda B001 kalırdı. `OnParametersSet` her seferinde çalıştığı için doğru kitap bulunuyor. Önceki kitabın formu ve sonuç mesajı da sıfırlanıyor.

`if (!loaded) return;`: Yükleme hata verdiyse kitap listesi boş. Arama yapılsaydı kitap bulunamazdı ve ekranda hata mesajı yerine "Kitap bulunamadı" görünürdü.

**`string.Equals(..., StringComparison.OrdinalIgnoreCase)`:** İki metni büyük-küçük harf farkını önemsemeden karşılaştırıyor. `/books/b001` adresi de B001'i buluyor. `Ordinal`, harfleri dil kurallarına göre değil, kodlarına göre karşılaştırmak demek. Id'ler `B001` gibi İngilizce harf ve rakamlardan oluştuğu için Türkçedeki "i/İ" farkı burada sorun çıkarmıyor.

### Kitap bulunamazsa

```razor
else if (book is null)
{
    <div class="not-found">
        <h1>Kitap bulunamadı</h1>
        <p>Aradığınız kitap listede yok. Adres yanlış yazılmış olabilir.</p>
        <a class="btn btn-primary" href="books">Kitap listesine dön</a>
    </div>
}
```

Sayfanın ana başlığı (`<h1>`) normalde kitabın adı. Bu başlığı `BookDetails` çiziyor (#11). Kitap bulunamazsa `BookDetails` çizilmiyor, o yüzden `<h1>`'i burada sayfanın kendisi veriyor. `App.razor`'daki `FocusOnNavigate` sayfa açılınca odağı `<h1>`'e taşıyor (#9). Ekran okuyucu kullanan biri sayfa açılır açılmaz "Kitap bulunamadı" duyuyor.

Sekme başlığı da duruma göre değişiyor:

```csharp
private string PageTitleText =>
    book is not null ? book.Title
    : loaded ? "Kitap bulunamadı"
    : "Kitap";
```

```razor
<PageTitle>@PageTitleText - Kütüphane Ödünç Takip</PageTitle>
```

`<PageTitle>`, tarayıcı sekmesinde görünen başlığı belirliyor. Kitap bulunduysa kitabın adı, yükleme bitip kitap bulunamadıysa "Kitap bulunamadı", yükleme sürerken "Kitap" yazıyor.

## Formun açılması

```razor
<BookDetails Book="book" HasActiveLoan="Library.HasActiveLoan(book.Id)" OnBorrowClick="OpenForm" />

@if (showForm)
{
    <BorrowForm OnSubmit="BorrowAsync" OnCancel="CloseForm" />
}
```

```csharp
private bool showForm;

private void OpenForm()
{
    result = null;
    showForm = true;
}

private void CloseForm()
{
    showForm = false;
}
```

- **`HasActiveLoan`:** `BookDetails`'e kitabın iade edilmemiş bir kaydı olup olmadığı veriliyor. `true` ise "Ödünç Al" butonu pasif oluyor ve altında "Bu kitabı zaten ödünç aldınız." yazıyor (K4, #11). Mevcut kopya 0 ise de buton pasif oluyor (K3). Bu kontrolü `BookDetails` kendisi yapıyor.
- **`OnBorrowClick`:** "Ödünç Al"a tıklanınca `BookDetails` bu EventCallback ile sayfaya haber veriyor. Sayfa `showForm`'u true yapıyor ve form çiziliyor.
- **`OnCancel`:** Formdaki "Vazgeç" butonu formu kapatıyor.

Form, `@if (showForm)` içinde olduğu için kapalıyken HTML'de hiç yok. Her açılışta yeni bir `BorrowForm` oluşuyor ve alanlar boş geliyor.

## Ödünç alma

```csharp
private ActionResult? result;

private async Task BorrowAsync(BorrowFormModel form)
{
    result = await Library.BorrowAsync(book!.Id, form);
    showForm = false;
}
```

`BorrowForm`, `OnValidSubmit` kullanıyor. Yani `OnSubmit` sadece bütün doğrulamalar geçince çağrılıyor (#12). Boş ad, kısa ad ya da hatalı e-posta varsa form kendi hata mesajlarını gösteriyor ve bu metot hiç çalışmıyor. Sayfa doğrulama yapmıyor, doğrulanmış formu alıyor.

Metot formdaki bilgilerle `LibraryState.BorrowAsync`'i çağırıyor (#8). Bu metot K4 ve K6'yı kontrol ediyor, kaydı oluşturuyor, kopya sayısını 1 azaltıyor ve localStorage'a yazıyor. Sonuç (`ActionResult`, #7) `result`'a konuyor ve form kapanıyor.

- **`book!.Id`:** Adresteki `Id` değil, bulunan kitabın id'si kullanılıyor. Kullanıcı `/books/b001` adresinden geldiyse `Id` küçük harfli. `LibraryState` ise id'leri birebir karşılaştırıyor. `!`, derleyiciye "`book` burada `null` değil" diyor. Form sadece kitap bulunduğunda çizildiği için bu doğru.
- **Form her durumda kapanıyor.** İşlem reddedildiyse sebebi (kopya yok ya da kitap zaten kullanıcıda) aynı formla tekrar denemekle değişmiyor.

### Sonucun gösterilmesi

```razor
@if (result is not null)
{
    @if (result.Success && result.Loan is not null)
    {
        <div class="alert alert-success result" role="status">
            <p class="result-title">Kitap ödünç alındı.</p>
            <dl class="result-facts">
                <dt>Ödünç kodu</dt>
                <dd class="code">@result.Loan.Id</dd>
                <dt>Son teslim tarihi</dt>
                <dd>@result.Loan.DueDate.ToString("dd.MM.yyyy")</dd>
            </dl>
            <a href="my-loans">Ödünç kayıtlarıma git</a>
        </div>
    }
    else
    {
        <div class="alert alert-danger result" role="alert">@result.Message</div>
    }
}
```

- **Başarılıysa:** Yeşil kutuda ödünç kodu (`LIB-2026-101`) ve son teslim tarihi. Kod ve tarih `ActionResult`'ın `Loan` alanından geliyor. Altında `/my-loans`'a giden "Ödünç kayıtlarıma git" linki var. Kullanıcı kodu not almak isteyebilir ama zorunda değil, kod kayıtlar sayfasında da görünüyor (K10).
- **Başarısızsa:** Kırmızı kutuda `LibraryState`'in Türkçe mesajı. Örneğin "Bu kitap için iade edilmemiş bir ödünç kaydınız var."
- **`role="status"` ve `role="alert"`:** Ekran okuyucu bu kutudaki mesajı kullanıcı kutuya gelmeden okuyor. `/my-loans`'ta (#16) da aynısı yapılıyor: Başarı mesajı acil değil (`status`), hata mesajı acil (`alert`).

Ödünç alındıktan sonra sayfa kendini yeniden çizdiğinde `BookDetails` güncel bilgileri gösteriyor:

- **Ödünç alınabilir kopya 1 azalmış görünüyor.** `book`, `LibraryState`'in listesindeki kitap nesnesinin kendisi. `LibraryState` kopya sayısını bu nesnede azalttığı için sayfanın ayrıca bir şey yapmasına gerek yok.
- **"Ödünç Al" butonu pasif.** `Library.HasActiveLoan(book.Id)` artık `true` döndürüyor.

Kırmızı mesaj normal kullanımda nadiren görünür, çünkü "Ödünç Al" butonu kurala aykırı durumlarda zaten pasif. Görünebileceği bir durum testlerde kuruldu (aşağıda).

## Tasarım (scoped CSS)

Stil dosyası `BookDetail.razor.css`.

- **Geri linki:** Altı çizgisiz. Fare üzerine gelince ya da klavyeyle odaklanınca (`:hover`, `:focus`) altı çiziliyor. Klavye kullanan biri de linkin seçili olduğunu görebiliyor.
- **"Kitap bulunamadı" kutusu:** `/my-loans`'taki "Henüz ödünç kaydınız yok" kutusuyla aynı görünüşte: kesik çizgili, ortalanmış. İki sayfadaki "burada gösterilecek bir şey yok" durumları aynı görünüyor.
- **Sonuç kutusu:** Genişliği formla aynı (en fazla 520 piksel). Form kapanınca sonuç kutusu aynı yerde ve aynı genişlikte çıkıyor. Ödünç kodu, kayıt kartlarındaki gibi (#13) eş aralıklı yazı tipinde (`Consolas`). Kodun harfleri ve rakamları kolay okunuyor.

## Tarayıcıda deneme

Uygulama çalıştırıldı ve localStorage temizlendikten sonra baştan sona şu akış denendi:

1. `/books` sayfasında "Yazılım Tasarımına Giriş" kartına tıklandı. `/books/B001` açıldı, ödünç alınabilir kopya 3 görünüyordu.
2. "Ödünç Al"a tıklandı. Kitap bilgilerinin altında form açıldı.
3. Form boş gönderildi. Ad soyad ve e-posta alanlarının altında "Ad soyad zorunludur." ve "E-posta zorunludur." mesajları çıktı.
4. Ad soyad ve e-posta doldurulup form gönderildi. Form kapandı, yeşil kutuda "Kitap ödünç alındı.", ödünç kodu `LIB-2026-101` ve son teslim tarihi `21.11.2026` göründü. Deneme 7 Kasım'da yapıldı, 14 gün sonrası 21 Kasım. Ödünç alınabilir kopya 2'ye indi. "Ödünç Al" butonu pasif oldu ve altında "Bu kitabı zaten ödünç aldınız." yazdı.
5. "Ödünç kayıtlarıma git" linkine tıklandı. `/my-loans` açıldı, kayıt "Güncel kayıtlar"da "Aktif" etiketiyle görünüyordu.
6. "Süreyi Uzat"a tıklandı. "Süre 7 gün uzatıldı. Yeni teslim tarihi: 28.11.2026" mesajı çıktı, "Uzatıldı" etiketi göründü ve uzat butonu pasif oldu.
7. "İade Et"e tıklandı. Kayıt "Geçmiş" bölümüne geçti.
8. `/books/B001` tekrar açıldı. Ödünç alınabilir kopya yine 3'tü ve "Ödünç Al" butonu aktifti. localStorage'daki kayıt iade edilmiş ve uzatılmış olarak duruyordu.
9. Adres çubuğuna `/books/B999` yazıldı. "Kitap bulunamadı" başlığı ve "Kitap listesine dön" butonu göründü.

Bu deneme, ödevdeki kullanıcı senaryosunun tamamını ilk kez baştan sona kapsadı.

## Testler

Testler `KutuphaneOdunc.Tests/Pages/BookDetailPageTests.cs` dosyasında. bUnit ile yazıldı. Önceki sayfa testlerindeki gibi (#14, #16) `LibraryState` gerçek, kullandığı servisler sahte. Testlerde bugünün tarihi 10 Kasım 2026, yani son teslim tarihi 24 Kasım 2026 oluyor.

```csharp
private IRenderedComponent<BookDetail> SayfayiAc(string id)
{
    var cut = Render<BookDetail>(p => p.Add(x => x.Id, id));
    cut.WaitForAssertion(() => Assert.Empty(cut.FindAll(".loading")));
    return cut;
}

private static void FormuDoldurVeGonder(IRenderedComponent<BookDetail> cut)
{
    cut.Find("#borrow-fullname").Change("Ayşe Yılmaz");
    cut.Find("#borrow-email").Change("ayse@ornek.com");
    cut.Find("form").Submit();
}
```

- **`p.Add(x => x.Id, id)`:** Route parametresini veriyor. Testte adres çubuğu yok, `Id` doğrudan parametre olarak veriliyor.
- **`.Change(...)`:** Bir alana yazı yazılmış gibi yapıyor. `BorrowForm`'un alanları `#borrow-fullname` ve `#borrow-email` id'lerini taşıyor (#12).
- **`.Submit()`:** Formu gönderiyor.

### Issue'daki testler

```csharp
[Fact]
public void Odunc_alma_sonrasi_kopya_sayisi_ekranda_1_azalmali()
{
    ServisleriKaydet();
    var cut = SayfayiAc("B001");
    Assert.Equal("3", MevcutKopya(cut));

    cut.Find(".borrow-button").Click();
    FormuDoldurVeGonder(cut);

    cut.WaitForAssertion(() => Assert.Equal("2", MevcutKopya(cut)));
}
```

`MevcutKopya`, `BookDetails`'teki "Ödünç alınabilir" değerini (`.available`) okuyor. Test kopya sayısının sadece `LibraryState`'te değil, ekranda da azaldığını kontrol ediyor.

```csharp
[Fact]
public void Gecersiz_id_de_Kitap_bulunamadi_ve_liste_linki_gorunmeli()
{
    ServisleriKaydet();

    var cut = SayfayiAc("B999");

    Assert.Equal("Kitap bulunamadı", cut.Find("h1").TextContent);
    Assert.Equal("books", cut.Find(".not-found a").GetAttribute("href"));
    Assert.Empty(cut.FindAll(".book-details"));
}
```

### Örnek: Reddedilen ödünç

```csharp
[Fact]
public void Odunc_reddedilirse_donen_mesaj_gorunmeli()
{
    ServisleriKaydet();
    var cut = SayfayiAc("B001");
    cut.Find(".borrow-button").Click();

    // Form açıkken aynı kitap başka bir yerden ödünç alındı.
    var library = Services.GetRequiredService<LibraryState>();
    cut.InvokeAsync(() => library.BorrowAsync("B001", new BorrowFormModel { FullName = "Ali Kaya", Email = "ali@ornek.com" }));
    FormuDoldurVeGonder(cut);

    cut.WaitForAssertion(() =>
        Assert.Equal("Bu kitap için iade edilmemiş bir ödünç kaydınız var.", cut.Find(".alert-danger").TextContent));
    Assert.Empty(cut.FindAll(".alert-success"));
    Assert.Single(library.Loans);
}
```

Butonlar kurala aykırı durumlarda pasif olduğu için hata mesajını ekrandan tetiklemek zor. Test bunu şöyle kuruyor: Form açıldıktan sonra aynı kitap, sayfanın dışından doğrudan `LibraryState` üzerinden ödünç alınıyor. Form hâlâ açık. Form gönderilince `LibraryState` K4'e göre isteği reddediyor. Test kırmızı mesajın göründüğünü, yeşil kutunun görünmediğini ve ikinci bir kayıt oluşmadığını kontrol ediyor. Butonun ya da formun açık kalması kuralı delmiyor, çünkü son kararı `LibraryState` veriyor.

`cut.InvokeAsync(...)`: `LibraryState`'in işlemi bileşenin çizim akışı içinde çalıştırılıyor. bUnit, bileşenle ilgili işlerin bu akışta yapılmasını istiyor.

### Bütün testler

| Test | Kontrol ettiği |
|---|---|
| `Kitap_bilgileri_gosterilmeli_ve_form_kapali_olmali` | Başlıkta kitabın adı var, form henüz yok. |
| `Odunc_Al_a_tiklaninca_form_acilmali` | "Ödünç Al"a tıklanınca form çiziliyor. |
| `Vazgec_formu_kapatmali` | "Vazgeç"e tıklanınca form kayboluyor. |
| `Odunc_alma_sonrasi_kopya_sayisi_ekranda_1_azalmali` | **Issue'daki test.** Kopya 3'ten 2'ye iniyor. |
| `Basarili_odunc_sonrasi_kod_teslim_tarihi_ve_link_gorunmeli` | Yeşil kutuda `LIB-2026-101` ve `24.11.2026` var. Link `my-loans`'a gidiyor ve "Ödünç kayıtlarıma git" yazıyor. Form kapanmış. |
| `Odunc_sonrasi_buton_pasif_olmali_ve_sebebi_yazmali` | "Ödünç Al" pasif, altında "Bu kitabı zaten ödünç aldınız." yazıyor. |
| `Odunc_reddedilirse_donen_mesaj_gorunmeli` | Yukarıdaki örnek. |
| `Gecersiz_id_de_Kitap_bulunamadi_ve_liste_linki_gorunmeli` | **Issue'daki test.** Yukarıdaki örnek. |
| `Id_buyuk_kucuk_harf_farkiyla_da_bulunmali` | `b001` ile açılan sayfa B001'i gösteriyor. |
| `Kitaplar_okunamazsa_hata_mesaji_gorunmeli` | `books.json` okunamazsa "Kitap bilgileri yüklenemedi" mesajı çıkıyor, kitap bilgileri çizilmiyor. |

Testler çalıştırıldı:

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:   141, Atlanan:     0, Toplam:   141
```

10 yeni test eklendi, toplam 141 testin hepsi geçti. PR'da CI (`build-test`) da aynı testleri çalıştırdı ve geçti.
