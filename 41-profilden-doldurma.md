# 41 - Ödünç Formunun Profilden Dolması

İlgili issue: #41 · PR: #56

#39'da bu tarayıcıya ait bir profil (ad soyad ve e-posta) tutmaya başladık. Bu sayfada, profil varsa ödünç alma formunun bu bilgilerle dolu açılmasını anlatıyoruz. Kullanıcı her kitapta adını ve e-postasını tekrar yazmak zorunda kalmıyor.

Değişiklik iki yerde:
- `BorrowForm` bileşeni (#12): Dışarıdan başlangıç değerleri alabiliyor.
- `/books/{id}` sayfası (#15): Profil varsa bu değerleri profilden veriyor, profil yoksa kullanıcıya profil oluşturabileceğini söylüyor.

## Ödevin form şartı bozulmuyor

Ödev, ödünç formunda ad soyad ve e-postanın zorunlu olmasını ve `EditForm`, `DataAnnotationsValidator`, `ValidationMessage` ile doğrulanmasını istiyor (K5, değerlendirmede 15 puan). Bu iş formu atlamıyor:

- Form her zaman açılıyor ve kullanıcı her zaman "Ödünç Al"a basıyor. Sadece alanlar boş değil, dolu geliyor.
- Kullanıcı doldurulan bilgileri değiştirebiliyor. Örneğin kitabı başkası adına alıyorsa adı silip başka bir ad yazabiliyor.
- Doğrulama olduğu gibi çalışıyor. Dolu gelen e-posta silinir ya da bozulursa aynı hata mesajları çıkıyor.

## BorrowForm: Initial parametresi

```razor
@code {
    [Parameter]
    public EventCallback<BorrowFormModel> OnSubmit { get; set; }

    [Parameter]
    public EventCallback OnCancel { get; set; }

    // Verilirse form bu bilgilerle dolu açılır (ör. profilden). Kullanıcı yine değiştirebilir.
    [Parameter]
    public BorrowFormModel? Initial { get; set; }

    private readonly BorrowFormModel model = new();

    // Değerler formun kendi modeline kopyalanır; verilen nesne formda yazılanlarla değişmez.
    // Sadece form ilk açılırken yapılır, sonradan gelen parametre kullanıcının yazdıklarını silmesin.
    protected override void OnInitialized()
    {
        if (Initial is not null)
        {
            model.FullName = Initial.FullName;
            model.Email = Initial.Email;
        }
    }

    private Task SubmitAsync() => OnSubmit.InvokeAsync(model);
}
```

- **`BorrowFormModel? Initial`:** Formun başlangıç değerleri. `?` verilmeyebileceğini gösteriyor. Verilmezse form eskisi gibi boş açılıyor. Bu yüzden `BorrowForm`'u kullanan başka bir yer olsaydı, o da değişmeden çalışmaya devam ederdi.
- **Yeni bir parametre tipi açılmadı.** Başlangıç değerleri formun kendi model tipiyle (`BorrowFormModel`) veriliyor. Bileşen `UserProfile`'ı bilmek zorunda değil. Bileşen hâlâ sadece "bir ad ve bir e-posta ile açılabilen bir form". Bu değerlerin profilden mi, başka bir yerden mi geldiğini bilmiyor.

### Neden kopyalanıyor?

Formun alanları `@bind-Value="model.FullName"` ile formun kendi `model` nesnesine bağlı. Kullanıcı bir harf yazdıkça bu nesne değişiyor.

`Initial` nesnesi doğrudan form modeli yapılsaydı, kullanıcının yazdığı her harf o nesneyi de değiştirirdi. Sayfa ileride bu nesneyi başka bir yerde de kullanırsa (ör. profili göstermek için), kullanıcı formda yazarken orası da değişirdi. Değerler formun kendi modeline kopyalanınca `Initial` nesnesine hiç dokunulmuyor.

### Neden OnInitialized?

Blazor'da bir bileşenin iki yaşam döngüsü metodu bu iş için kullanılabilirdi:

- **`OnInitialized`:** Bileşen ilk oluşturulduğunda bir kez çalışıyor.
- **`OnParametersSet`:** İlk açılışta ve sonra her parametre değişiminde çalışıyor.

`OnParametersSet` kullanılsaydı bir sorun çıkardı. Üstteki sayfa her yeniden çizildiğinde `BorrowForm`'a parametreleri tekrar veriyor. Sayfa `Initial`'ı her seferinde yeni bir nesne olarak oluşturduğu için Blazor bunu "parametre değişti" diye görüyor. Kullanıcı bir alanı değiştirdikten sonra sayfa herhangi bir sebeple yeniden çizilirse, `OnParametersSet` profildeki değerleri tekrar yazar ve kullanıcının yazdıkları silinirdi.

`OnInitialized` ise sadece form açılırken çalışıyor. Form her "Ödünç Al"a basılışta yeniden oluşturulduğu için (#15) her açılışta güncel profil bilgileri geliyor.

## BookDetail: Profilden doldurma

```razor
@page "/books/{Id}"
@inject LibraryState Library
@inject ProfileService Profiles
```

```csharp
// Profil varsa ödünç formu bu bilgilerle dolu açılır (#41).
private BorrowFormModel? ProfileAsForm => Profiles.Profile is { } p
    ? new BorrowFormModel { FullName = p.FullName, Email = p.Email }
    : null;

protected override async Task OnInitializedAsync()
{
    try
    {
        await Library.InitializeAsync();
        await Profiles.InitializeAsync();
        loaded = true;
    }
    // ...
}
```

- **`@inject ProfileService Profiles`:** #39'daki profil servisini sayfaya alıyor.
- **`Profiles.InitializeAsync()`:** Profili localStorage'dan yüklüyor. Kullanıcı uygulamayı doğrudan bir kitabın adresinden açmış olabilir, o zaman profil henüz yüklenmemiş oluyor. Profil sayfası daha önce açıldıysa yükleme zaten yapılmış oluyor ve bu çağrı hemen bitiyor (#39).
- **`ProfileAsForm`:** Profil varsa ad ve e-postayı yeni bir `BorrowFormModel`'e koyuyor, yoksa `null` döndürüyor. `Profiles.Profile is { } p` ifadesi "profil `null` değilse onu `p` adıyla kullan" demek.

```razor
@if (showForm)
{
    @if (Profiles.Profile is null)
    {
        <p class="profile-hint">
            Bilgilerinizin otomatik dolması için <a href="profile">profil oluşturabilirsiniz</a>.
        </p>
    }
    <BorrowForm Initial="ProfileAsForm" OnSubmit="BorrowAsync" OnCancel="CloseForm" />
}
```

- **Profil varsa:** `Initial` profilin bilgileriyle veriliyor, form dolu açılıyor. Not gösterilmiyor.
- **Profil yoksa:** `Initial` `null`, form boş açılıyor. Formun üstünde kullanıcıya profil oluşturabileceği söyleniyor. Link, #39'daki `/profile` sayfasına gidiyor.

Not sadece form açıkken görünüyor. Kullanıcı "Ödünç Al"a basmadan önce, ya da kitap zaten ödünç alınmışsa, not ekranda yer kaplamıyor.

Not stili `BookDetail.razor.css`'te: küçük ve soluk renkli bir yazı, genişliği formla aynı (520 piksel). Formun kendisinden daha az dikkat çekiyor, çünkü kullanıcının yapması gereken bir şey değil, bir öneri.

## Tarayıcıda deneme

1. localStorage temizlendi, yani profil yoktu. `/books/B003` açılıp "Ödünç Al"a basıldı. Formun üstünde "Bilgilerinizin otomatik dolması için profil oluşturabilirsiniz." notu göründü. "profil oluşturabilirsiniz" kısmı bir link ve `/profile`'a gidiyor. Form alanları boştu.
2. Ayşe Yılmaz adına bir profil kaydedildi ve sayfa yenilendi. "Ödünç Al"a basıldı. Not görünmedi. Ad soyad alanında "Ayşe Yılmaz", e-posta alanında "ayse@ornek.com" yazıyordu.

## Testler

### BorrowFormTests

Bileşen testleri bUnit ile yazıldı. #12'deki testlere 5 test eklendi.

```csharp
[Fact]
public void Doldurulan_alan_degistirilince_OnSubmit_yeni_degerle_cagrilmali()
{
    BorrowFormModel? gelen = null;
    var cut = Render<BorrowForm>(p => p
        .Add(x => x.Initial, new BorrowFormModel { FullName = "Ayşe Yılmaz", Email = "ayse@ornek.com" })
        .Add(x => x.OnSubmit, (BorrowFormModel m) => gelen = m));

    cut.Find("#borrow-email").Change("ayse.yilmaz@ornek.com");
    cut.Find("form").Submit();

    Assert.Equal("Ayşe Yılmaz", gelen!.FullName);
    Assert.Equal("ayse.yilmaz@ornek.com", gelen.Email);
}
```

Form profille dolu açılıyor, kullanıcı sadece e-postayı değiştirip gönderiyor. `OnSubmit`'e giden modelde ad profildeki gibi, e-posta ise yeni yazılan değer.

| Test | Kontrol ettiği |
|---|---|
| `Initial_verilince_alanlar_dolu_acilmali` | **Issue'daki test.** İki alan da verilen değerlerle dolu. |
| `Doldurulan_alan_degistirilince_OnSubmit_yeni_degerle_cagrilmali` | **Issue'daki test.** Yukarıdaki örnek. |
| `Initial_yokken_alanlar_bos_olmali` | **Issue'daki test.** `Initial` verilmezse iki alan da boş. #12'deki testler de değişmeden geçiyor. |
| `Initial_olarak_verilen_nesne_degismemeli` | Formda ad değiştirilince `Initial` olarak verilen nesnedeki ad aynı kalıyor. |
| `Initial_ile_dolu_formda_da_dogrulama_calismali` | Dolu gelen e-posta "ayse" yapılınca "Geçerli bir e-posta adresi girin." mesajı çıkıyor ve `OnSubmit` çağrılmıyor (K5). |

### BookDetailPageTests

Sayfa artık `ProfileService` istediği için #15'teki testlerin servis kurulumuna bu servis eklendi. Testlerin profil hazırlayabilmesi için sahte localStorage bir alana alındı:

```csharp
private readonly FakeLocalStorage _storage = new();

private void ServisleriKaydet(IBookService? bookService = null)
{
    Services.AddSingleton(bookService ?? new FakeBookService(OrnekKitaplar()));
    Services.AddSingleton<ILocalStorageService>(_storage);
    Services.AddSingleton<TimeProvider>(new FixedTimeProvider(new DateTime(2026, 11, 10)));
    Services.AddScoped<LibraryState>();
    Services.AddScoped<ProfileService>();
}

// Sayfa açılmadan önce localStorage'a profil yazar; sayfa açılınca ProfileService bunu yükler.
private void ProfilYaz(string adSoyad, string eposta) =>
    _storage.SetAsync(ProfileService.StorageKey, new UserProfile { FullName = adSoyad, Email = eposta }).Wait();
```

Profil, testler sayfayı açmadan önce doğrudan localStorage'a yazılıyor. Tarayıcıdaki denemede de aynısı yapıldı: profil kaydedildi, sonra sayfa açıldı.

| Test | Kontrol ettiği |
|---|---|
| `Profil_yokken_not_ve_profil_linki_gorunmeli` | **Issue'daki test.** Not görünüyor, link `profile` adresine gidiyor, form boş. |
| `Profil_varken_not_gorunmemeli_ve_form_profille_dolu_acilmali` | **Issue'daki test.** Not yok, alanlar profildeki ad ve e-postayla dolu. |
| `Profille_dolu_form_dogrudan_gonderilince_kayit_profil_bilgileriyle_olusmali` | Dolu form hiç değiştirilmeden gönderiliyor. Oluşan ödünç kaydındaki ad ve e-posta profildekilerle aynı. |

Son test, iki parçanın birlikte çalıştığını kontrol ediyor: profil → form → `LibraryState` → kayıt.

Testler çalıştırıldı:

```powershell
dotnet test KutuphaneOdunc.Tests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   180, Atlanan:     0, Toplam:   180
```

8 yeni test eklendi, toplam 180 testin hepsi geçti.

#55'te eklenen Playwright uçtan uca testleri de çalıştırıldı. Bu testler uygulamayı gerçek bir tarayıcıda açıyor ve profil olmadan başlıyor. Ödünç formunun boş açılıp doğrulandığını kontrol eden testler bu değişiklikten etkilenmedi:

```powershell
dotnet test KutuphaneOdunc.E2ETests
```

```
Başarılı!  - Başarısız:     0, Başarılı:    38, Atlanan:     0, Toplam:    38
```

PR'da CI'daki iki iş de (`build-test` ve `e2e`) aynı testleri çalıştırdı ve geçti.
