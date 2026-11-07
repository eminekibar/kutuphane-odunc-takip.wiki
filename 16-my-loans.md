# 16 - /my-loans Sayfası

İlgili issue: #16 · PR: #37

Bu sayfada kullanıcının ödünç kayıtlarını listelediği, süre uzattığı ve kitap iade ettiği `/my-loans` sayfasını anlatıyoruz. Dosyalar `KutuphaneOdunc/Pages/MyLoans.razor` ve `MyLoans.razor.css`. Menüdeki "Ödünç Kayıtlarım" linki (#9) bu sayfaya gidiyor.

Bu iş daha önce yazılan iki parçayı birleştiriyor:
- #8'deki `LibraryState`: kayıtları tutan, uzatma ve iade işlemlerini yapan servis
- #13'teki `LoanStatus`: tek bir kaydı gösteren kart

## Sayfa ne gösteriyor?

- **Hiç kayıt yoksa:** "Henüz ödünç kaydınız yok." yazısı ve "Kitaplara göz at" butonu. Buton `/books` sayfasına gidiyor.
- **Kayıt varsa iki bölüm:**
  - **Güncel kayıtlar:** İade edilmemiş kayıtlar, yani aktif ve gecikmiş olanlar. Uzat ve İade Et butonları burada çalışıyor.
  - **Geçmiş:** İade edilmiş kayıtlar. Hiç iade edilmiş kayıt yoksa bu bölüm görünmüyor.
- **İşlem sonrası mesaj:** Uzatma ya da iade sonrası başarılıysa yeşil, reddedildiyse kırmızı bir kutuda `LibraryState`'in döndürdüğü mesaj.

K10'un istediği bilgiler (kitap adı, kod, ödünç tarihi, son teslim tarihi, kalan gün ve renkli durum etiketi) her kayıtta `LoanStatus` kartıyla gösteriliyor.

## Sayfanın başı

```razor
@page "/my-loans"
@implements IDisposable
@inject LibraryState Library
@inject TimeProvider Time
```

- **`@page "/my-loans"`:** Sayfanın adresi.
- **`@inject LibraryState Library`:** `Program.cs`'te scoped olarak kayıtlı `LibraryState`'i alıyor. `/books` sayfası da aynı nesneyi kullanıyor (#14). Bir sayfada yapılan işlem diğer sayfada da görünüyor.
- **`@inject TimeProvider Time`:** Bugünün tarihini veren servis (#6). `LoanStatus` kalan günü ve durumu bu tarihe göre hesaplıyor.
- **`@implements IDisposable`:** Sayfanın kapanırken çalışacak bir `Dispose()` metodu olduğunu söylüyor. Neden gerektiği aşağıda, `OnChange` bölümünde.

## Kayıtların bölümlere ayrılması

```csharp
// Teslim tarihi en yakın olan (ve gecikmiş olan) en üstte.
private List<Loan> CurrentLoans => Library.Loans
    .Where(l => l.ReturnedAt is null)
    .OrderBy(l => l.DueDate)
    .ToList();

// En son iade edilen en üstte.
private List<Loan> PastLoans => Library.Loans
    .Where(l => l.ReturnedAt is not null)
    .OrderByDescending(l => l.ReturnedAt)
    .ToList();
```

Bu iki özellik **LINQ** ile yazıldı. LINQ, C#'ta listeler üzerinde filtreleme ve sıralama yapmanın yolu:

- **`Where(...)`:** Şartı sağlayan kayıtları seçiyor. `ReturnedAt` boşsa kayıt iade edilmemiş, doluysa iade edilmiş.
- **`OrderBy(...)`:** Küçükten büyüğe sıralıyor. Güncel kayıtlarda teslim tarihi en yakın olan en üstte. Gecikmiş kayıtların teslim tarihi geçmişte kaldığı için onlar en başa geliyor. Kullanıcı önce acil olanı görüyor.
- **`OrderByDescending(...)`:** Büyükten küçüğe sıralıyor. Geçmişte en son iade edilen en üstte.

Özellikler `=>` ile yazıldığı için her çizimde yeniden hesaplanıyor. Bir kayıt iade edilince bir sonraki çizimde kendiliğinden "Geçmiş"e geçiyor. Kayıtları iki ayrı listede tutup elle taşımak gerekmiyor.

## HTML yapısı

```razor
<section class="loan-section current" aria-labelledby="current-heading">
    <h2 id="current-heading">Güncel kayıtlar</h2>
    @if (CurrentLoans.Count == 0)
    {
        <p class="section-empty">Şu an iade etmeniz gereken bir kitap yok. <a href="books">Kitaplara göz atın.</a></p>
    }
    else
    {
        <ul class="loan-list">
            @foreach (var loan in CurrentLoans)
            {
                <li @key="loan.Id">
                    <LoanStatus Loan="loan" BookTitle="@TitleOf(loan)" Today="Today"
                                OnExtend="ExtendAsync" OnReturn="ReturnAsync" />
                </li>
            }
        </ul>
    }
</section>

@if (PastLoans.Count > 0)
{
    <section class="loan-section history" aria-labelledby="history-heading">
        <h2 id="history-heading">Geçmiş</h2>
        <ul class="loan-list">
            @foreach (var loan in PastLoans)
            {
                <li @key="loan.Id">
                    <LoanStatus Loan="loan" BookTitle="@TitleOf(loan)" Today="Today" />
                </li>
            }
        </ul>
    </section>
}
```

- **`<section>` ve `<h2>`:** Sayfanın ana başlığı `<h1>Ödünç Kayıtlarım</h1>`. İki bölümün başlıkları `<h2>`, kartlardaki kitap adları `<h3>` (#13). Başlıklar bu sırayla dizildiği için ekran okuyucu kullanan biri başlıklar arasında atlayarak sayfayı gezebiliyor. `aria-labelledby`, bölümün adının başlıktaki metin olduğunu söylüyor.
- **`<ul>` ve `<li>`:** Kayıtlar bir liste. Ekran okuyucu listeye girerken "liste, 3 öğe" diye kaç kayıt olduğunu söylüyor.
- **`@foreach`:** Razor'da listedeki her eleman için HTML üretmenin yolu.
- **`@key="loan.Id"`:** Blazor bir listeyi yeniden çizerken hangi `<li>`'nin hangi kayda ait olduğunu bu anahtarla takip ediyor. Kayıtlar sıralandığı ya da biri başka bölüme geçtiği için listenin sırası değişebiliyor. Anahtar olmasaydı Blazor elemanları sırasına göre eşleştirir, bir kartın içeriğini başka bir kaydın verisiyle güncellerdi. Anahtarla her kart kendi kaydıyla birlikte kalıyor.
- **Callback'ler:** Güncel kayıtlarda `OnExtend` ve `OnReturn` sayfanın metotlarına bağlı. Geçmişteki kartlarda callback verilmedi. O kartlarda iki buton da zaten pasif (K9).
- **Güncel kayıt yoksa ama geçmiş varsa:** Kullanıcı bütün kitapları iade etmişse üst bölümde "Şu an iade etmeniz gereken bir kitap yok." yazıyor, geçmiş altta görünmeye devam ediyor.

### Kitap adı

```csharp
private string TitleOf(Loan loan) =>
    Library.Books.FirstOrDefault(b => b.Id == loan.BookId)?.Title ?? $"Bilinmeyen kitap ({loan.BookId})";
```

`Loan` sınıfında kitabın adı değil, sadece id'si var. Ad, `LibraryState`'teki kitap listesinden bulunuyor. `LoanStatus` kartı adı `BookTitle` parametresiyle alıyor (#13).

- **`?.Title`:** Kitap bulunamazsa `FirstOrDefault` `null` döndürüyor. `?.`, `null` üzerinde `.Title` okumaya çalışıp hata vermek yerine sonucu da `null` yapıyor.
- **`??`:** Soldaki değer `null` ise sağdakini kullanıyor.

Kayıt localStorage'da durup kitap `books.json`'dan çıkarılırsa sayfa çökmüyor, kartta "Bilinmeyen kitap (B999)" yazıyor.

## Verinin yüklenmesi

```csharp
private bool loaded;
private string? errorMessage;

protected override async Task OnInitializedAsync()
{
    Library.OnChange += HandleStateChanged;

    try
    {
        await Library.InitializeAsync();
        loaded = true;
    }
    catch (Exception)
    {
        errorMessage = "Ödünç kayıtları yüklenemedi. Sayfayı yenileyip tekrar deneyin.";
    }
}
```

Yükleme `/books` sayfasıyla (#14) aynı şekilde yapılıyor. Kullanıcı uygulamayı doğrudan `/my-loans` adresinden açabilir ya da bu sayfadayken sayfayı yenileyebilir. Bu durumda `LibraryState` henüz yüklenmemiş oluyor. `InitializeAsync()` kitapları ve kayıtları yüklüyor. Önce `/books` açıldıysa yükleme zaten yapılmış oluyor ve bu çağrı hemen bitiyor (#8).

Sayfa üç durumdan birinde oluyor:

| Durum | Ekranda |
|---|---|
| Yükleme sürüyor (`loaded` false) | "Yükleniyor..." |
| Yükleme hata verdi (`errorMessage` dolu) | Kırmızı hata kutusu |
| Yükleme bitti | Boş durum ya da kayıt bölümleri |

## Uzatma ve iade

```csharp
private ActionResult? feedback;

private async Task ExtendAsync(string loanId)
{
    feedback = await Library.ExtendAsync(loanId);
}

private async Task ReturnAsync(string loanId)
{
    feedback = await Library.ReturnAsync(loanId);
}
```

`LoanStatus` kartındaki butona tıklanınca kart, kaydın kodunu `OnExtend` ya da `OnReturn` ile sayfaya gönderiyor (#13). Sayfa bu kodla `LibraryState`'in metodunu çağırıyor. İşlemi kartın değil, sayfanın yapmasının sebebi şu: Kart sadece gösteriyor, durumu değiştirme işi tek yerde, `LibraryState`'te duruyor. Ödevin istediği `[Parameter]` ve `EventCallback` ile veri akışı bu: Veri sayfadan karta parametreyle iniyor, kullanıcının yaptığı iş karttan sayfaya EventCallback ile çıkıyor.

Metodun döndürdüğü `ActionResult` (#7) `feedback` değişkenine konuyor ve sayfanın üstünde gösteriliyor:

```razor
@if (feedback is not null)
{
    <div class="alert @(feedback.Success ? "alert-success" : "alert-danger") feedback"
         role="@(feedback.Success ? "status" : "alert")">
        @feedback.Message
    </div>
}
```

- **Renk:** `Success` true ise Bootstrap'in yeşil `alert-success` kutusu, false ise kırmızı `alert-danger` kutusu.
- **`role`:** Ekran okuyucu bu kutudaki mesajı kullanıcı kutuya gelmeden okuyor. `status` mesajı kullanıcının o an duyduğu şey bittikten sonra, `alert` hemen okutuyor. Başarı mesajı acil değil, hata mesajı acil.
- **Mesaj metinleri** `LibraryState`'ten geliyor (#8). Örneğin "Kitap iade edildi." ya da "Süre 7 gün uzatıldı. Yeni teslim tarihi: 22.11.2026".

Mesaj bir sonraki işleme kadar duruyor. Yeni işlem yapılınca yerine yeni mesaj geliyor.

Butonlar kurala aykırı işlemlerde zaten pasif olduğu için (#13) kırmızı mesaj normal kullanımda nadiren görünür. Görünebileceği bir durum şu: Sayfa gece yarısından önce açılmış, kaydın teslim günü o gün. Gün değişince kayıt gecikmiş oluyor ama sayfa henüz yeniden çizilmediği için uzat butonu aktif görünüyor. Kullanıcı tıklarsa `LibraryState` uzatmayı reddediyor ve "Teslim tarihi geçmiş bir kaydın süresi uzatılamaz." mesajı çıkıyor. Butonun aktif görünmesi kuralı delmiyor, çünkü son kararı `LibraryState` veriyor.

## OnChange ve Dispose

```csharp
// OnChange başka bir bileşenden de tetiklenebilir; InvokeAsync çizimi Blazor'un kendi akışına alır.
private void HandleStateChanged() => InvokeAsync(StateHasChanged);

public void Dispose()
{
    Library.OnChange -= HandleStateChanged;
}
```

`LibraryState`'in `OnChange` event'i her işlemden sonra tetikleniyor (#8). Sayfa `OnInitializedAsync`'in başında `+=` ile bu event'e **abone oluyor**. Bundan sonra `LibraryState`'te bir şey değişince sayfa `StateHasChanged()` ile kendini yeniden çiziyor.

- **`StateHasChanged()`:** Blazor'a "bu bileşenin görünümü değişti, yeniden çiz" diyor. Butona tıklama gibi bileşenin kendi olaylarından sonra Blazor bunu kendisi yapıyor. `OnChange` ise dışarıdan gelen bir olay. Blazor sayfayı yeniden çizmesi gerektiğini kendiliğinden bilemiyor.
- **`InvokeAsync(...)`:** Çizimi Blazor'un kendi çalışma akışında yapıyor. `OnChange` başka bir bileşenin içinden tetiklendiğinde sayfanın çizimi o bileşenin işinin ortasına karışmıyor.

Şu an `/my-loans` açıkken kayıtları değiştiren başka bir bileşen yok. Ama `LibraryState` bütün sayfaların ortak durumu ve ileride örneğin menüde "2 gecikmiş kayıt" gibi bir bilgi gösterilse, aynı event'e o da abone olur. Sayfa bu sayede kendi dışında yapılan değişiklikleri de görüyor.

**`Dispose()`**, kullanıcı başka bir sayfaya geçtiğinde Blazor'un bileşeni kaldırırken çağırdığı metot. Burada `-=` ile abonelik bırakılıyor. Bu yapılmasaydı:

- `LibraryState` scoped olduğu için uygulama açık kaldığı sürece yaşıyor. Event'e abone olan her sayfa nesnesini de bellekte tutmaya devam ederdi. Kullanıcı `/my-loans`'a her girdiğinde yeni bir sayfa nesnesi abone olur, eskileri hiç silinmezdi. Buna **bellek sızıntısı** (memory leak) deniyor.
- Her işlemden sonra artık ekranda olmayan bu sayfalar da yeniden çizilmeye çalışılırdı.

## Tasarım (scoped CSS)

Stil dosyası `MyLoans.razor.css`. Başlık, açıklama ve "Yükleniyor..." stilleri `/books` sayfasıyla (#14) aynı, iki sayfa aynı görünüyor.

```css
.loan-list {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
    margin: 0;
    padding: 0;
    list-style: none;
}

@media (min-width: 992px) {
    .loan-list {
        grid-template-columns: repeat(2, 1fr);
    }
}
```

- **`display: grid`:** Kartları bir ızgaraya diziyor. `grid-template-columns: 1fr` tek sütun demek. `1fr`, kalan boşluğun tamamı.
- **`@media (min-width: 992px)`:** Ekran 992 pikselden genişse iki eşit sütun (`repeat(2, 1fr)`). Telefonda ve tablette kartlar alt alta, geniş ekranda yan yana.
- **`list-style: none`, `padding: 0`:** `<ul>`'un varsayılan madde işaretlerini ve soldaki boşluğunu kaldırıyor. Liste anlamı HTML'de kalıyor ama görünüşte kartlar doğrudan diziliyor.

Boş durum, kesik çizgili (`border: 1px dashed`) beyaz bir kutunun ortasında. Kesik çizgi "burada bir şey olabilirdi ama yok" hissini veriyor ve kayıt kartlarından ayrı görünüyor.

## Tarayıcıda deneme

Uygulama çalıştırılıp `/my-loans` açıldı:

1. Hiç kayıt yokken "Henüz ödünç kaydınız yok." yazısı ve "Kitaplara göz at" butonu göründü.
2. Detay sayfası (#15) henüz olmadığı için kitap ödünç alınamıyordu. Tarayıcının geliştirici araçlarından localStorage'ın `kutuphane.loans` anahtarına üç kayıt elle yazıldı: biri aktif, biri gecikmiş, biri iade edilmiş. Sayfa yenilendi.
3. Gecikmiş ve aktif kayıtlar "Güncel kayıtlar" bölümünde, gecikmiş olan üstte göründü. İade edilmiş kayıt "Geçmiş" bölümünde göründü.
4. Gecikmiş kaydın "İade Et" butonuna tıklandı. Kayıt "Geçmiş" bölümüne geçti ve yeşil "Kitap iade edildi." mesajı çıktı.
5. Sayfa yenilendi. Kayıt yine "Geçmiş"teydi. localStorage'ın `kutuphane.availability` anahtarına kopya sayıları yazılmıştı. Sayfa yenilendiğinde kayıtların ve kopya sayılarının korunması (K11) gerçek tarayıcıda da çalışıyor.

## Testler

Testler `KutuphaneOdunc.Tests/Pages/MyLoansPageTests.cs` dosyasında. bUnit ile yazıldı. `/books` sayfasının testlerindeki gibi (#14) `LibraryState` gerçek, kullandığı servisler sahte:

```csharp
public MyLoansPageTests()
{
    Services.AddSingleton<IBookService>(new FakeBookService(OrnekKitaplar()));
    Services.AddSingleton<ILocalStorageService>(_storage);
    Services.AddSingleton<TimeProvider>(_saat);
    Services.AddScoped<LibraryState>();
}
```

Servisler test sınıfının **constructor**'ında kaydediliyor. xUnit her test için sınıfın yeni bir nesnesini oluşturduğu için her test temiz bir ortamla başlıyor. `_storage` ve `_saat` alanlarda tutuluyor. Testler sayfayı açmadan önce storage'a kayıt yazabiliyor ve saati ileri alabiliyor.

```csharp
// Sayfa açılmadan önce localStorage'a kayıt yazar; sayfa bunları yükleyecek.
private void KayitlariYaz(params Loan[] kayitlar) =>
    _storage.SetAsync(LibraryState.LoansKey, kayitlar.ToList()).Wait();
```

Testler kayıtları `LibraryState` üzerinden değil, doğrudan sahte localStorage'a yazarak hazırlıyor. Böylece gecikmiş ya da iade edilmiş bir kayıt, günlerce beklemeden ya da önce ödünç alıp sonra iade etmeden kurulabiliyor. Tarayıcıdaki denemede yapılan da aynısı. `params`, metoda istenen sayıda kayıt verilebilmesini sağlıyor: `KayitlariYaz(kayit1, kayit2, kayit3)`.

### Issue'daki test: İade sonrası Geçmiş

```csharp
[Fact]
public void Iade_sonrasi_kayit_Gecmis_bolumune_gecmeli()
{
    KayitlariYaz(Kayit("LIB-2026-101", "B001", teslim: Bugun.AddDays(5)));
    var cut = SayfayiAc();

    cut.Find(".current .return-button").Click();

    cut.WaitForAssertion(() =>
        Assert.Equal(new[] { "Yazılım Tasarımına Giriş" }, Basliklar(cut, "history")));
    Assert.Empty(Basliklar(cut, "current"));
    Assert.Equal("İade edildi", cut.Find(".history .badge-state").TextContent);
    Assert.Equal("Kitap iade edildi.", cut.Find(".feedback").TextContent.Trim());
    Assert.Contains("alert-success", cut.Find(".feedback").ClassList);
}
```

- `.current .return-button`: "Güncel kayıtlar" bölümündeki İade Et butonu.
- `Basliklar(cut, "history")`: "Geçmiş" bölümündeki kartların başlıkları, yani kitap adları.
- **`WaitForAssertion(...)`:** İade asenkron yapılıyor, sayfa hemen değil kısa bir süre sonra güncelleniyor. Bu metot içindeki kontrolü geçene kadar tekrar deniyor (#14).

Test, kaydın sadece Geçmiş'te göründüğünü değil, Güncel'den çıktığını, etiketinin değiştiğini ve başarı mesajının çıktığını da kontrol ediyor.

### Örnek: Aboneliğin bırakılması

```csharp
[Fact]
public async Task Sayfa_kapaninca_OnChange_aboneligi_birakilmali()
{
    var cut = SayfayiAc();
    Assert.NotNull(AboneListesi());

    await DisposeComponentsAsync();

    Assert.Null(AboneListesi());
}

// OnChange event'inin arkasındaki alan: abone yoksa null.
private Delegate? AboneListesi() =>
    (Delegate?)typeof(LibraryState)
        .GetField(nameof(LibraryState.OnChange), BindingFlags.Instance | BindingFlags.NonPublic)!
        .GetValue(Library);
```

Bir event'e kaç abone olduğu dışarıdan sorulamıyor. C# event'in arkasında abonelerin listesini tutan, event'le aynı adlı gizli (private) bir alan oluşturuyor. Hiç abone yoksa bu alan `null`. Test bu alana **reflection** ile bakıyor. Reflection, bir sınıfın normalde erişilemeyen üyelerine çalışma sırasında adıyla ulaşmanın yolu. Uygulama kodunda kullanılmaz ama burada başka bir yolu olmadığı için testte kullanıldı.

- Sayfa açıkken alan dolu: sayfa abone olmuş.
- **`DisposeComponentsAsync()`:** bUnit'te çizilmiş bütün bileşenleri kaldırıyor. Bu, kullanıcının başka bir sayfaya geçmesinin karşılığı. Bileşenlerin `Dispose()` metodu çağrılıyor.
- Sonra alan `null`: abonelik bırakılmış.

### Bütün testler

| Test | Kontrol ettiği |
|---|---|
| `Kayit_yoksa_bos_mesaj_ve_kitaplar_linki_gorunmeli` | "Henüz ödünç kaydınız yok." yazısı ve `books` adresine giden link. Hiç kart yok. |
| `Aktif_ve_gecikmis_kayitlar_ustte_iade_edilenler_Gecmiste_listelenmeli` | Aktif ve gecikmiş kayıt "Güncel kayıtlar"da, gecikmiş olan önce. İade edilmiş kayıt "Geçmiş"te. |
| `Iade_edilmis_kayit_yoksa_Gecmis_bolumu_gorunmemeli` | Sadece aktif kayıt varken "Geçmiş" bölümü çizilmiyor. |
| `Iade_sonrasi_kayit_Gecmis_bolumune_gecmeli` | Yukarıdaki örnek. |
| `Uzatma_sonrasi_basari_mesaji_ve_Uzatildi_etiketi_gorunmeli` | Uzatınca mesajda yeni teslim tarihi (22.11.2026) var, "Uzatıldı" etiketi çıkıyor, uzat butonu pasif oluyor. |
| `Islem_reddedilirse_hata_mesaji_gorunmeli` | Sayfa açıldıktan sonra saat 6 gün ileri alınıyor. Henüz yeniden çizilmemiş uzat butonuna tıklanınca kırmızı kutuda "Teslim tarihi geçmiş bir kaydın süresi uzatılamaz." çıkıyor ve kutunun `role`'ü `alert`. |
| `Baska_yerde_yapilan_degisiklik_sayfaya_yansimali` | Sayfa boşken `LibraryState` üzerinden bir kitap ödünç alınıyor (detay sayfasında alınmış gibi). Sayfa `OnChange` sayesinde kendini yeniden çiziyor ve kayıt görünüyor. |
| `Sayfa_kapaninca_OnChange_aboneligi_birakilmali` | Yukarıdaki örnek. |

Testler çalıştırıldı:

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:   131, Atlanan:     0, Toplam:   131
```

8 yeni test eklendi, toplam 131 testin hepsi geçti. PR'da CI (`build-test`) da aynı testleri çalıştırdı ve geçti.
