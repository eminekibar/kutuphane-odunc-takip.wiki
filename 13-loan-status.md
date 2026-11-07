# 13 - LoanStatus Bileşeni

İlgili issue: #13 · PR: #34

Bu sayfada tek bir ödünç kaydını gösteren `LoanStatus` bileşenini anlatıyoruz. Bileşen kaydın bilgilerini, durumunu renkli bir etiketle ve "Süreyi Uzat" / "İade Et" butonlarını gösteriyor. Dosyalar `KutuphaneOdunc/Components/LoanStatus.razor` ve `LoanStatus.razor.css`. Bileşeni kullanan `/my-loans` sayfası #16'da yapılacak. O sayfa her kayıt için bir `LoanStatus` çizecek.

## Ne gösteriyor?

K10, `/my-loans` sayfasında her kayıt için şunların görünmesini istiyor: kitap adı, ödünç kodu, ödünç tarihi, son teslim tarihi ve kalan gün. Kayıtlar durumuna göre (Aktif / Gecikmiş / İade edildi) farklı renkte bir etiketle gösterilmeli. `LoanStatus` bunların hepsini tek bir kart içinde gösteriyor:

- Kitap adı (kartın başlığı, `<h3>`)
- Durum etiketi: **Aktif** (yeşil), **Gecikmiş** (kırmızı), **İade edildi** (gri)
- Süresi uzatılmış kayıtta ayrıca **Uzatıldı** etiketi
- Ödünç kodu, ödünç tarihi, son teslim tarihi
- Kalan gün. İade edilmiş kayıtta bunun yerine iade tarihi.
- "Süreyi Uzat (+7 gün)" ve "İade Et" butonları

## Parametreler

```razor
@code {
    [Parameter, EditorRequired]
    public Loan Loan { get; set; } = default!;

    [Parameter, EditorRequired]
    public string BookTitle { get; set; } = "";

    [Parameter, EditorRequired]
    public DateTime Today { get; set; }

    [Parameter]
    public EventCallback<string> OnExtend { get; set; }

    [Parameter]
    public EventCallback<string> OnReturn { get; set; }
}
```

**`[Parameter]`**, özelliğin bileşeni kullanan yerden verileceğini söylüyor. `/my-loans` sayfası bileşeni şöyle kullanacak:

```razor
<LoanStatus Loan="kayit" BookTitle="kitapAdi" Today="bugun" OnExtend="UzatAsync" OnReturn="IadeEtAsync" />
```

**`EditorRequired`**: Bu parametre verilmeden bileşen kullanılırsa derleyici uyarı veriyor. `Loan`, `BookTitle` ve `Today` olmadan bileşen bir şey gösteremez. Callback'ler zorunlu değil.

Parametrelerin neden böyle seçildiğini açıklayalım:

- **`BookTitle` ayrı bir parametre.** `Loan` sınıfında kitabın adı değil, sadece id'si (`BookId`) var. Kitabın adını bulmak için kitap listesine bakmak gerekiyor. Bileşen bu işi kendisi yapsaydı `LibraryState`'e bağımlı olurdu. Adı sayfa bulup bileşene veriyor, bileşen sadece gösteriyor.
- **`Today` bir parametre.** Bileşen bugünün tarihini kendisi okumuyor. Kalan gün ve durum hesabı bu tarihe göre yapılıyor. Testlerde "bugün 18 Kasım olsaydı" diyebilmek için tarih dışarıdan veriliyor. Uygulamada sayfa bu tarihi `TimeProvider`'dan alıp verecek (#6).
- **Butonlar işlemi kendisi yapmıyor.** "İade Et"e tıklanınca bileşen kaydı iade etmiyor, sadece **EventCallback** ile "bu kayıt için iade istendi" diye üst bileşene haber veriyor. `EventCallback<string>`, Blazor'un bileşenden üst bileşene olay gönderme yolu. `<string>` olayla birlikte bir metin gönderildiğini gösteriyor. Burada gönderilen metin kaydın kodu (`LIB-2026-101`). İadeyi sayfa `LibraryState.ReturnAsync(kod)` ile yapacak.

Bu yapı #10'daki `BookCard` ile aynı: Veri üstten parametreyle iniyor, olay alttan EventCallback ile çıkıyor. Bileşen hiçbir servise bağlı olmadığı için test etmesi de kolay. Testlerde `LibraryState` ya da localStorage gerekmiyor.

## Hesaplamalar

```csharp
private LoanState State => LoanRules.GetState(Loan, Today);
private int RemainingDays => LoanRules.RemainingDays(Loan, Today);
private bool CanExtend => LoanRules.CanExtend(Loan, Today);
```

Durum, kalan gün ve uzatılabilirlik #5'te yazdığımız `LoanRules` ile hesaplanıyor. Bileşende ayrıca bir tarih hesabı yok. Bunun iki faydası var:

- **Kurallar tek yerde.** `LibraryState` uzatma isteğini kabul edip etmeyeceğine de `LoanRules.CanExtend` ile karar veriyor (#8). Buton ile işlem aynı metodu kullandığı için ikisi farklı karar veremiyor. Buton aktif görünüp işlem reddedilemiyor.
- **Testler zaten var.** "Son teslim günü hâlâ aktif mi", "saat hesaba katılıyor mu" gibi ayrıntılar #5'te test edildi. Burada sadece sonuçların doğru gösterildiği test ediliyor.

Bu üç özellik `=>` ile yazıldığı için her okunduklarında yeniden hesaplanıyor. Sayfa `Today` ya da `Loan` parametresini değiştirirse bileşen yeniden çizilince değerler de güncel oluyor. Örneğin uzatmadan sonra yeni teslim tarihi ve kalan gün kendiliğinden doğru görünüyor.

### Etiket ve kalan gün metni

```csharp
private string StateClass => State switch
{
    LoanState.Overdue => "overdue",
    LoanState.Returned => "returned",
    _ => "active"
};

private string StateText => State switch
{
    LoanState.Overdue => "Gecikmiş",
    LoanState.Returned => "İade edildi",
    _ => "Aktif"
};

private string RemainingText =>
    State == LoanState.Overdue ? $"{-RemainingDays} gün gecikti"
    : RemainingDays == 0 ? "Bugün son gün"
    : $"{RemainingDays} gün";
```

- **`switch` ifadesi:** Soldaki değeri her satırla sırayla karşılaştırıyor ve eşleşen satırın sağındaki değeri döndürüyor. `_` "diğer bütün durumlar" demek.
- **`StateClass`:** Kartın CSS sınıfı. Renkler bu sınıfa göre seçiliyor (aşağıda).
- **`StateText`:** Etikette yazan metin.
- **`RemainingText`:** Kalan gün satırında yazan metin. `LoanRules.RemainingDays` gecikmiş kayıtta negatif bir sayı döndürüyor (#5). 3 gün gecikmiş bir kayıt için -3. Bu sayı eksiyle çarpılıp "3 gün gecikti" yazılıyor. Son teslim günü "0 gün" yerine "Bugün son gün" yazıyor. "0 gün" kullanıcıya süre bitmiş gibi görünebilirdi, oysa kitap o gün hâlâ teslim edilebiliyor.

Gecikmiş kayıt iki yerde belirtiliyor: Etikette "Gecikmiş", kalan gün satırında kırmızı "3 gün gecikti". Etiket durumu bir bakışta gösteriyor, satır da ne kadar geciktiğini söylüyor.

## HTML yapısı

```razor
<article class="loan-status @StateClass" aria-labelledby="@TitleId">
    <header class="head">
        <h3 id="@TitleId" class="title">@BookTitle</h3>
        <div class="badges">
            <span class="badge-state">@StateText</span>
            @if (Loan.IsExtended)
            {
                <span class="badge-extended">Uzatıldı</span>
            }
        </div>
    </header>

    <dl class="facts">
        <dt>Ödünç kodu</dt>
        <dd class="code">@Loan.Id</dd>
        <dt>Ödünç tarihi</dt>
        <dd>@Loan.BorrowDate.ToString(DateFormat)</dd>
        <dt>Son teslim tarihi</dt>
        <dd>@Loan.DueDate.ToString(DateFormat)</dd>
        @if (State == LoanState.Returned)
        {
            <dt>İade tarihi</dt>
            <dd>@Loan.ReturnedAt?.ToString(DateFormat)</dd>
        }
        else
        {
            <dt>Kalan gün</dt>
            <dd class="remaining">@RemainingText</dd>
        }
    </dl>

    <div class="actions">
        <!-- butonlar, aşağıda -->
    </div>
</article>
```

- **`<article>`:** Kendi başına anlamı olan bir içerik parçası. Her kayıt ayrı bir `<article>`. Ekran okuyucular sayfadaki kayıtları bu sayede ayrı ayrı gezebiliyor. `aria-labelledby`, bu bölümün adının başlıktaki metin (kitap adı) olduğunu söylüyor.
- **`<h3>`:** `/my-loans` sayfasının ana başlığı `<h1>` olacak. Kayıtlar o sayfanın alt parçaları olduğu için başlıkları daha alt seviyede.
- **`@if`:** Razor'da HTML'in bir kısmını koşula göre göstermenin yolu. "Uzatıldı" etiketi sadece `IsExtended` true ise çiziliyor.
- **`<dl>`, `<dt>`, `<dd>`:** Tanım listesi. `<dt>` bilginin adı ("Ödünç kodu"), `<dd>` değeri ("LIB-2026-101"). #11'deki `BookDetails` da kitap bilgilerini aynı yapıyla gösteriyor.
- **`ToString("dd.MM.yyyy")`:** Tarihi `15.11.2026` biçiminde yazıyor. Biçim dosyanın başında `DateFormat` sabiti olarak tanımlı.
- **İade edilmiş kayıtta** kalan günün bir anlamı olmadığı için o satırın yerine iade tarihi gösteriliyor. `ReturnedAt?.ToString(...)`: `?.`, değer `null` ise metodu çağırmadan `null` döndürüyor. İade edilmiş kayıtta `ReturnedAt` hiçbir zaman `null` olmuyor ama derleyici bunu bilemiyor.

## Butonlar

```razor
<button type="button" class="btn btn-outline-primary extend-button" disabled="@(!CanExtend)"
        aria-describedby="@TitleId" @onclick="ExtendAsync">
    Süreyi Uzat (+7 gün)
</button>
<button type="button" class="btn btn-primary return-button" disabled="@(State == LoanState.Returned)"
        aria-describedby="@TitleId" @onclick="ReturnAsync">
    İade Et
</button>
```

```csharp
private Task ExtendAsync() => OnExtend.InvokeAsync(Loan.Id);

private Task ReturnAsync() => OnReturn.InvokeAsync(Loan.Id);
```

- **`disabled="@(...)"`:** Parantez içindeki ifade true ise buton pasif oluyor. Pasif buton tıklanamıyor. Blazor, değer false olduğunda `disabled` niteliğini HTML'e hiç yazmıyor.
- **Uzat butonu** `CanExtend` false ise pasif. `LoanRules.CanExtend`, kayıt iade edilmişse (K9), süresi geçmişse ya da daha önce uzatılmışsa (K7) false döndürüyor.
- **İade butonu** sadece kayıt iade edilmişse pasif (K9). Gecikmiş bir kayıt iade edilebiliyor. Ödev gecikmiş kayıtta iadeyi engellemiyor, engelleseydi kitap hiçbir zaman rafa dönemezdi.
- **`@onclick`:** Butona tıklanınca çağrılacak metot. Metot `OnExtend.InvokeAsync(Loan.Id)` ile kaydın kodunu üst bileşene gönderiyor.
- **`type="button"`:** Buton bir formun içine konursa formu göndermesin diye. HTML'de `type` verilmemiş buton varsayılan olarak formu gönderiyor.

Buton durumları:

| Kayıt | Süreyi Uzat | İade Et |
|---|---|---|
| Aktif, uzatılmamış | Aktif | Aktif |
| Aktif, uzatılmış | Pasif (K7) | Aktif |
| Gecikmiş | Pasif (K7) | Aktif |
| İade edildi | Pasif (K9) | Pasif (K9) |

### Ekran okuyucu için

`/my-loans` sayfasında her kayıtta bir "İade Et" butonu olacak. Ekranı göremeyen bir kullanıcı sayfadaki butonları gezerken art arda "İade Et, İade Et, İade Et" duyar ve hangisinin hangi kitaba ait olduğunu anlayamaz.

```csharp
// Sayfada birden fazla kayıt olacağı için başlık id'si kayıt koduna göre üretilir.
private string TitleId => $"loan-{Loan.Id}";
```

Her kartın başlığına kayıt koduna göre bir id veriliyor: `loan-LIB-2026-101`. İki butonun `aria-describedby` niteliği bu başlığa bağlı. `aria-describedby`, ekran okuyucuya "bu elemanın açıklaması şu elemandaki metin" diyor. Ekran okuyucu butona gelince "İade Et" ile birlikte kitabın adını da okuyor. Kodlar benzersiz olduğu için id'ler de sayfada çakışmıyor.

Butonun kendi metni (`İade Et`) değiştirilmedi. Ekranda görünen yazı ile ekran okuyucunun okuduğu ad aynı kalıyor. Sesli komutla bilgisayar kullanan biri "İade Et'e tıkla" dediğinde buton bulunabiliyor.

## Tasarım (scoped CSS)

Stil dosyası `LoanStatus.razor.css`. **Scoped CSS**'te bir `.razor.css` dosyasındaki kurallar sadece o bileşenin elemanlarına uygulanıyor (#10'da anlatıldı). Burada `.title` ya da `.facts` adlarını başka bileşenlerle çakışma kaygısı olmadan kullanabiliyoruz. Renkler #9'da `app.css`'te tanımlanan değişkenlerden geliyor.

### Durum renkleri

```css
.loan-status {
    padding: 1rem 1.25rem;
    background-color: #FFFFFF;
    border: 1px solid var(--renk-kenar);
    border-left: 6px solid var(--renk-basari);
    border-radius: 8px;
}

    .loan-status.overdue {
        border-left-color: var(--renk-tehlike);
    }

    .loan-status.returned {
        border-left-color: var(--renk-yazi-soluk);
    }

/* Etiket renkleri: Aktif yeşil, Gecikmiş kırmızı, İade edildi gri. */
.badge-state {
    color: var(--renk-basari);
    background-color: #E6F4EA;
}

.overdue .badge-state {
    color: var(--renk-tehlike);
    background-color: #FDECEA;
}

.returned .badge-state {
    color: var(--renk-yazi-soluk);
    background-color: #EEF0F3;
}
```

Durum rengi iki yerde kullanılıyor:

- **Kartın sol kenarı:** 6 piksel kalınlığında renkli bir şerit. Kayıt listesine bakınca hangi kaydın gecikmiş olduğu yazıyı okumadan da görülüyor.
- **Etiket:** Açık renkli zemin üzerinde koyu renkli yazı. Yazı rengi ile zemin arasındaki fark yüksek tutuldu, etiketler rahat okunuyor.

Varsayılan renk yeşil. `.loan-status.overdue` gibi kurallar, kart `overdue` sınıfını da taşıyorsa rengi değiştiriyor. Bu sınıf bileşendeki `StateClass`'tan geliyor: `<article class="loan-status @StateClass">`.

Durum sadece renkle değil, etiketteki yazıyla da belirtiliyor. Renkleri ayırt edemeyen bir kullanıcı da "Gecikmiş" yazısını okuyabiliyor.

"Uzatıldı" etiketi uygulamanın ana renginde (mavi), #11'deki kategori etiketiyle aynı tonda.

### Mobilde butonlar alt alta

```css
/* Mobilde butonlar alt alta ve tam genişlikte. */
.actions {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
}

    .actions .btn {
        width: 100%;
    }

@media (min-width: 576px) {
    .actions {
        flex-direction: row;
    }

        .actions .btn {
            width: auto;
        }
}
```

- **`display: flex`:** İçindeki elemanları bir sıraya diziyor. `flex-direction: column` bu sırayı dikey yapıyor, yani butonlar alt alta.
- **`width: 100%`:** Mobilde butonlar kartın tam genişliğinde. Telefonda parmakla dokunması kolay oluyor.
- **`@media (min-width: 576px)`:** İçindeki kurallar sadece ekran en az 576 piksel genişse uygulanıyor. Geniş ekranda butonlar yan yana diziliyor ve kendi yazılarının genişliğinde kalıyor.

Kurallar önce mobil için yazıldı, geniş ekran için sonradan değiştirildi. Buna **mobile-first** deniyor. #11'deki `BookDetails` da böyle yazılmıştı.

Pasif butonlar gri ve yarı saydam (`opacity: 0.7`). `BookDetails`'teki pasif "Ödünç Al" butonuyla aynı görünüyor.

## Testler

Testler `KutuphaneOdunc.Tests/Components/LoanStatusTests.cs` dosyasında. **bUnit** ile yazıldı: Bileşen tarayıcı açılmadan bellekte çiziliyor ve çıkan HTML kontrol ediliyor. Test sınıfı `BunitContext`'ten türetildiği için `Render<LoanStatus>(...)` doğrudan kullanılabiliyor.

### Test verisi

```csharp
// Ödünç 1 Kasım, son teslim 15 Kasım.
private static readonly DateTime BorrowDate = new(2026, 11, 1);
private static readonly DateTime DueDate = new(2026, 11, 15);

private static readonly DateTime AktifGun = new(2026, 11, 10);
private static readonly DateTime GecikmisGun = new(2026, 11, 18);
```

Bütün testler aynı kayıtla çalışıyor. Durum, `Today` parametresine verilen tarihle değiştiriliyor: 10 Kasım'da kayıt aktif (5 gün kaldı), 18 Kasım'da gecikmiş (3 gün gecikti). İade edilmiş ya da uzatılmış kayıt için `OrnekKayit(iadeTarihi: ...)` ve `OrnekKayit(uzatildi: true)` kullanılıyor.

```csharp
private IRenderedComponent<LoanStatus> Ciz(Loan kayit, DateTime bugun,
    Action<string>? onExtend = null, Action<string>? onReturn = null) =>
    Render<LoanStatus>(p => p
        .Add(x => x.Loan, kayit)
        .Add(x => x.BookTitle, "Yazılım Tasarımına Giriş")
        .Add(x => x.Today, bugun)
        .Add(x => x.OnExtend, onExtend ?? (_ => { }))
        .Add(x => x.OnReturn, onReturn ?? (_ => { })));
```

`Ciz`, bileşeni verilen kayıt ve tarihle çiziyor. `.Add(x => x.Loan, kayit)` bir parametreye değer veriyor. Callback testlerinde `onExtend` ve `onReturn` olarak bir metot veriliyor. Diğer testlerde hiçbir şey yapmayan boş bir metot (`_ => { }`) kullanılıyor.

### Örnek: Callback

```csharp
[Fact]
public void Iade_butonu_OnReturn_u_kayit_koduyla_cagirmali()
{
    string? gelenKod = null;
    var cut = Ciz(OrnekKayit(), AktifGun, onReturn: kod => gelenKod = kod);

    cut.Find(".return-button").Click();

    Assert.Equal("LIB-2026-101", gelenKod);
}
```

- **`cut`:** "Component under test", yani test edilen bileşen. bUnit'te çizilen bileşen için yaygın kullanılan ad.
- **`cut.Find(".return-button")`:** Çizilen HTML'de CSS seçicisine uyan ilk elemanı buluyor.
- **`.Click()`:** Elemana tıklanmış gibi yapıyor. Blazor `@onclick` metodunu çalıştırıyor.
- Callback olarak verilen metot gelen kodu `gelenKod` değişkenine yazıyor. Test bu değerin kaydın kodu olduğunu kontrol ediyor. Sayfa (#16) iadeyi bu kodla yapacağı için yanlış bir değer gitseydi yanlış kayıt iade edilirdi.

### Örnek: Buton durumu

```csharp
[Fact]
public void Iade_edilmis_kayitta_iki_buton_da_pasif_olmali()
{
    var cut = Ciz(OrnekKayit(iadeTarihi: new DateTime(2026, 11, 8)), AktifGun);

    Assert.True(Pasif(cut, ".extend-button"));
    Assert.True(Pasif(cut, ".return-button"));
}
```

`Pasif` yardımcısı butonun `disabled` niteliğini taşıyıp taşımadığına bakıyor: `cut.Find(selector).HasAttribute("disabled")`.

### Bütün testler

| Test | Kontrol ettiği |
|---|---|
| `Kitap_adi_kod_ve_tarihler_gosterilmeli` | Başlıkta kitap adı. Bilgi listesinde sırasıyla `LIB-2026-101`, `01.11.2026`, `15.11.2026`, `5 gün`. |
| `Aktif_kayitta_Aktif_etiketi_gorunmeli` | Etikette "Aktif", kartta `active` sınıfı. |
| `Gecikmis_kayitta_Gecikmis_etiketi_ve_gecikme_gunu_gorunmeli` | Etikette "Gecikmiş", kartta `overdue` sınıfı, kalan gün satırında "3 gün gecikti". |
| `Iade_edilmis_kayitta_Iade_edildi_etiketi_ve_iade_tarihi_gorunmeli` | Etikette "İade edildi", kartta `returned` sınıfı, iade tarihi `08.11.2026` görünüyor, kalan gün satırı yok. |
| `Son_teslim_gunu_Bugun_son_gun_yazmali` | 15 Kasım'da etiket "Aktif", kalan gün "Bugün son gün". |
| `Uzatilmis_kayitta_Uzatildi_etiketi_gorunmeli` | "Uzatıldı" etiketi var. |
| `Uzatilmamis_kayitta_Uzatildi_etiketi_gorunmemeli` | "Uzatıldı" etiketi yok. |
| `Aktif_ve_uzatilmamis_kayitta_iki_buton_da_aktif_olmali` | İki buton da aktif. |
| `Uzatilmis_kayitta_uzat_butonu_pasif_olmali` | Uzat pasif, iade aktif (K7). |
| `Gecikmis_kayitta_uzat_butonu_pasif_iade_butonu_aktif_olmali` | Uzat pasif, iade aktif (K7). |
| `Iade_edilmis_kayitta_iki_buton_da_pasif_olmali` | İki buton da pasif (K9). |
| `Uzat_butonu_OnExtend_i_kayit_koduyla_cagirmali` | Uzat butonu `OnExtend`'i `LIB-2026-101` ile çağırıyor. |
| `Iade_butonu_OnReturn_u_kayit_koduyla_cagirmali` | İade butonu `OnReturn`'ü `LIB-2026-101` ile çağırıyor. |
| `Butonlar_kitap_basligina_baglanmali` | Başlığın id'si `loan-LIB-2026-101`, iki butonun `aria-describedby`'ı da bu id. |

Renk testlerinde rengin kendisine değil, kartın CSS sınıfına bakılıyor. bUnit CSS dosyalarını yüklemiyor, sadece HTML'i çiziyor. Rengin sınıfa göre doğru seçildiği tarayıcıda gözle kontrol edildi.

Testler çalıştırıldı:

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:   111, Atlanan:     0, Toplam:   111
```

14 yeni test eklendi, toplam 111 testin hepsi geçti. PR'da CI (`build-test`) da aynı testleri çalıştırdı ve geçti.

Bileşeni henüz hiçbir sayfa kullanmıyor. Uygulamanın içindeki görünümü ve ekran görüntüleri #16'daki `/my-loans` sayfasında olacak.
