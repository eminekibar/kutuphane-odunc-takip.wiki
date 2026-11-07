# 39 - Profil Sayfası

İlgili issue: #39 · PR: #54

Bu sayfada bu tarayıcıya ait bir kullanıcı profili tutan `ProfileService`'i, profil bilgilerini taşıyan `UserProfile` modelini ve `/profile` sayfasını anlatıyoruz. Menüye de "Profilim" linki eklendi.

## Neden giriş sistemi değil de profil?

Ödev uygulamayı "tek tarayıcıda çalışan bir eğitim prototipi" olarak tanımlıyor. Uygulamanın bir sunucusu ve veritabanı yok, her şey tarayıcıda çalışıyor ve localStorage'da saklanıyor.

Şifreli bir giriş sistemi bu yapıda güvenli olamaz:

- localStorage'daki her şey tarayıcının geliştirici araçlarından okunabiliyor ve değiştirilebiliyor. Bir şifre burada saklanırsa herkes görebilir.
- Şifreyi kontrol edecek bir sunucu yok. Kontrol tarayıcıda yapılırsa, kontrol eden kod da değiştirilebilir.

Bu yüzden şifre yok. Sadece "bu tarayıcıyı kullanan kişi" için bir ad soyad ve e-posta tutuluyor. Sayfanın üstündeki bilgi notu da bunu kullanıcıya söylüyor:

> Bu uygulama tek tarayıcıda çalışan bir prototiptir. Profil bilgileriniz sadece bu tarayıcıda saklanır.

K4 (aynı kitap için iade edilmemiş kayıt varsa yeni ödünç alınamaz) değişmedi. Kural kişiye göre değil, tarayıcıya göre çalışmaya devam ediyor.

## UserProfile

Dosya: `KutuphaneOdunc.Models/UserProfile.cs`.

```csharp
public class UserProfile
{
    [Required(ErrorMessage = "Ad soyad zorunludur.")]
    [StringLength(60, MinimumLength = 3, ErrorMessage = "Ad soyad 3 ile 60 karakter arasında olmalıdır.")]
    public string FullName { get; set; } = "";

    [Required(ErrorMessage = "E-posta zorunludur.")]
    [EmailAddress(ErrorMessage = "Geçerli bir e-posta adresi girin.")]
    public string Email { get; set; } = "";

    [JsonIgnore]
    public string Initials { get { /* aşağıda */ } }
}
```

Doğrulama kuralları ve hata mesajları ödünç formundaki `BorrowFormModel` ile (#5) birebir aynı. Aynı bilgi iki yerde iki farklı kuralla istenseydi kullanıcı bir yerde kabul edilen adın diğer yerde reddedildiğini görebilirdi.

### Baş harfler

Sayfada profilin yanında, içinde baş harflerin yazdığı yuvarlak bir **avatar** gösteriliyor. Baş harfleri `Initials` özelliği hesaplıyor:

```csharp
[JsonIgnore]
public string Initials
{
    get
    {
        var words = FullName.Split(' ', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
        if (words.Length == 0)
            return "";

        var first = ToUpperTurkish(words[0][0]);
        return words.Length == 1 ? $"{first}" : $"{first}{ToUpperTurkish(words[^1][0])}";
    }
}
```

- `Split(' ', ...)`: Adı boşluklardan kelimelere bölüyor. `RemoveEmptyEntries`, art arda iki boşluk olunca araya boş bir kelime koymuyor. "  Ayşe   Yılmaz " de "Ayşe" ve "Yılmaz" olarak bölünüyor.
- `words[0][0]`: İlk kelimenin ilk harfi.
- `words[^1]`: Son kelime. `^1` "sondan birinci" demek.
- Tek kelimeyse tek harf, iki ve daha fazla kelimeyse ilk ve son kelimenin ilk harfi. "Ali Can Demir" → "AD". Ortadaki isimler atlanıyor, avatarda en fazla iki harf oluyor.

| Ad soyad | Baş harfler |
|---|---|
| Ayşe | A |
| Ayşe Yılmaz | AY |
| Ali Can Demir | AD |
| ayşe yılmaz | AY |
| ilker özgür | İÖ |

**`[JsonIgnore]`:** `Initials` ad soyaddan hesaplanıyor, ayrıca bir bilgi değil. Bu nitelik, profil localStorage'a JSON olarak yazılırken bu özelliğin yazılmamasını sağlıyor. Yazılsaydı ad değiştiğinde eski baş harfler de kayıtta kalırdı.

### Türkçe "i" sorunu

```csharp
// char.ToUpper o anki dil ayarına göre çalışır; tarayıcı İngilizceyse "i" → "I" olur.
// Sonuç tarayıcıdan bağımsız olsun diye Türkçe i/ı elle çevrilir.
private static char ToUpperTurkish(char c) => c switch
{
    'i' => 'İ',
    'ı' => 'I',
    _ => char.ToUpperInvariant(c)
};
```

Türkçede iki ayrı "i" harfi var: noktalı "i/İ" ve noktasız "ı/I". İngilizcede ise tek "i" var ve büyüğü "I". C#'taki `char.ToUpper`, o an hangi dil ayarı kullanılıyorsa onun kurallarıyla çalışıyor. Blazor WebAssembly'de bu ayar tarayıcının dilinden geliyor. Tarayıcı İngilizceyse "ilker" adının baş harfi "I" olur, yani yanlış.

Bu yüzden iki "i" harfi elle çevriliyor: "i" → "İ", "ı" → "I". Diğer harfler için `ToUpperInvariant` kullanılıyor. Bu metot dil ayarına bakmıyor ve "ö" → "Ö", "ş" → "Ş" gibi Türkçe harfleri de doğru çeviriyor, çünkü bu harflerin büyükleri her dilde aynı.

## ProfileService

Dosya: `KutuphaneOdunc/Services/ProfileService.cs`.

```csharp
public class ProfileService
{
    public const string StorageKey = "kutuphane.profile";

    private readonly ILocalStorageService _storage;
    private Task? _initializeTask;

    public ProfileService(ILocalStorageService storage)
    {
        _storage = storage;
    }

    public UserProfile? Profile { get; private set; }

    public event Action? OnChange;

    public Task InitializeAsync()
    {
        _initializeTask ??= LoadAsync();
        return _initializeTask;
    }

    private async Task LoadAsync()
    {
        Profile = await _storage.GetAsync<UserProfile>(StorageKey);
    }
    // SaveAsync ve ClearAsync aşağıda
}
```

Yapısı `LibraryState` (#8) ile aynı:

- **`Profile`:** Kayıtlı profil. Profil yoksa `null`.
- **`OnChange`:** Profil kaydedilince ya da silinince tetiklenen event. Şu an profil sadece kendi sayfasında değişiyor, sayfanın abone olmasına gerek yok. Event, ileride profili gösteren başka bir yer (ör. menü) olursa diye var.
- **`InitializeAsync`:** localStorage'dan profili yüklüyor. `_initializeTask ??= LoadAsync()` ile yükleme sadece ilk çağrıda yapılıyor, sonraki çağrılar aynı işi bekliyor (#8'de anlatıldı).
- **`StorageKey`:** localStorage anahtarı `kutuphane.profile`. Diğer anahtarlarla (`kutuphane.loans`, `kutuphane.availability`) aynı önekle başlıyor.

Servis `Program.cs`'te scoped olarak kaydedildi:

```csharp
builder.Services.AddScoped<ProfileService>();
```

### Kaydetme

```csharp
public async Task SaveAsync(UserProfile profile)
{
    // Formun modeli doğrudan saklanmaz; formda yazmaya devam edilirse kayıtlı profil değişmesin.
    var saved = new UserProfile
    {
        FullName = profile.FullName.Trim(),
        Email = profile.Email.Trim()
    };

    await _storage.SetAsync(StorageKey, saved);
    Profile = saved;
    OnChange?.Invoke();
}
```

Servis, kendisine verilen nesneyi saklamıyor, bilgilerini yeni bir `UserProfile`'a kopyalıyor. Sayfadaki form kendi modeline bağlı. Servis o modeli saklasaydı, kullanıcı kaydettikten sonra formda yazmaya devam ettiğinde, "Kaydet"e basmadan kayıtlı profil de değişirdi. Ekrandaki avatar ve ad da kendiliğinden değişirdi.

`Trim()` baştaki ve sondaki boşlukları siliyor.

### Silme

```csharp
public async Task ClearAsync()
{
    // ILocalStorageService'te silme metodu yok; null yazılınca GetAsync de null döndürür.
    await _storage.SetAsync<UserProfile?>(StorageKey, null);
    Profile = null;
    OnChange?.Invoke();
}
```

#6'da yazdığımız `ILocalStorageService`'in sadece `GetAsync` ve `SetAsync` metotları var, silme metodu yok. Silme metodu eklemek o arayüzü, gerçek servisi ve testlerdeki sahte servisi değiştirmeyi gerektirirdi.

Onun yerine anahtara `null` yazılıyor. `null` JSON'a çevrilince `"null"` metni oluyor ve localStorage'a bu yazılıyor. Bir sonraki okumada `GetAsync` bu metni geri çevirince yine `null` oluyor. Yani sonuç, hiç profil yokmuş gibi. Anahtar localStorage'da duruyor ama içi boş.

## /profile sayfası

Dosyalar: `KutuphaneOdunc/Pages/Profile.razor` ve `Profile.razor.css`. Sekme başlığı "Profilim - Kütüphane Ödünç Takip".

### Sayfada ne var?

- **Bilgi notu:** Yukarıdaki alıntı. `role="note"` ile ekran okuyucuya bunun bir not olduğu söyleniyor.
- **Özet:** Profil varsa baş harflerin yazdığı yuvarlak avatar, ad soyad ve e-posta. Avatar `aria-hidden="true"` taşıyor. Hemen yanında ad zaten yazdığı için ekran okuyucu baş harfleri ayrıca okumuyor.
- **Form:** Ad soyad ve e-posta, "Kaydet" butonu. Profil varsa yanında "Profili sil" butonu. Profil kayıtlıysa form o bilgilerle dolu geliyor.

### Form

```razor
<EditForm Model="model" OnValidSubmit="SaveAsync" novalidate>
    <DataAnnotationsValidator />

    <div class="field">
        <label for="profile-fullname">Ad soyad</label>
        <InputText id="profile-fullname" class="form-control" autocomplete="name" @bind-Value="model.FullName" />
        <ValidationMessage For="() => model.FullName" />
    </div>
    <!-- e-posta alanı da aynı şekilde -->
</EditForm>
```

Form, #12'deki `BorrowForm` ile aynı yapıda:

- **`EditForm`:** Blazor'un form bileşeni. `Model`, formun bağlı olduğu nesne.
- **`DataAnnotationsValidator`:** `UserProfile`'daki `[Required]`, `[StringLength]` ve `[EmailAddress]` kurallarını okuyup formu doğruluyor.
- **`ValidationMessage`:** Hatalı alanın altında o alanın hata mesajını gösteriyor.
- **`OnValidSubmit`:** Sadece bütün kurallar geçince `SaveAsync` çağrılıyor. Hatalı e-postayla "Kaydet"e basılırsa mesaj çıkıyor ve hiçbir şey kaydedilmiyor.
- **`novalidate`:** Tarayıcının kendi doğrulama balonlarını kapatıyor. Hata mesajları tarayıcının dilinde değil, bizim Türkçe mesajlarımızla gösteriliyor.
- **`autocomplete="name"` / `"email"`:** Tarayıcıya bu alanlara ne yazılacağını söylüyor. Tarayıcı kayıtlı ad ve e-postayı önerebiliyor.

```csharp
private UserProfile model = new();

protected override async Task OnInitializedAsync()
{
    try
    {
        await Profiles.InitializeAsync();
        model = CopyOf(Profiles.Profile);
        loaded = true;
    }
    catch (Exception)
    {
        errorMessage = "Profil bilgileri yüklenemedi. Sayfayı yenileyip tekrar deneyin.";
    }
}

private async Task SaveAsync()
{
    await Profiles.SaveAsync(model);
    model = CopyOf(Profiles.Profile);
    confirmingDelete = false;
    feedback = "Profiliniz kaydedildi.";
    pendingFocus = nameof(feedbackBox);
}
```

Formun modeli kayıtlı profilin kendisi değil, kopyası (`CopyOf`). Servisteki kopyalamayla aynı sebeple: Kullanıcı formda yazarken kayıtlı profil değişmesin. Profil yoksa model boş bir `UserProfile`.

Kaydedince formun üstünde yeşil kutuda "Profiliniz kaydedildi." mesajı çıkıyor ve avatar yeni baş harflerle güncelleniyor.

### Silme onayı

"Profili sil"e basınca profil hemen silinmiyor. Önce formun altında kırmızı bir kutuda soru çıkıyor:

```razor
@if (confirmingDelete)
{
    <div @ref="confirmBox" tabindex="-1" class="confirm" role="group" aria-labelledby="confirm-text">
        <p id="confirm-text" class="confirm-text">Profiliniz bu tarayıcıdan silinecek. Emin misiniz?</p>
        <div class="buttons">
            <button type="button" class="btn btn-danger confirm-yes" @onclick="DeleteAsync">Evet</button>
            <button type="button" class="btn btn-outline-secondary confirm-no" @onclick="CancelDelete">Vazgeç</button>
        </div>
    </div>
}
```

- **"Vazgeç":** Soru kapanıyor, profil olduğu gibi kalıyor.
- **"Evet":** Profil siliniyor. Avatar kayboluyor, form boşalıyor ve "Profiliniz silindi." mesajı çıkıyor.
- Soru açıkken "Profili sil" butonu gizleniyor. İki kez silme sorusu açılamıyor.

Soru tarayıcının hazır `confirm()` penceresiyle değil, sayfanın içinde gösteriliyor. `confirm()` penceresi tarayıcının kendi görünümünde açılıyor ve uygulamanın tasarımına uymuyor. Butonları tarayıcının dilinde yazıyor (İngilizce bir tarayıcıda "OK / Cancel"). Ayrıca açıkken sayfanın tamamını kilitliyor. Sayfanın içindeki soru ise uygulamanın renkleriyle ve Türkçe butonlarla görünüyor.

- **`role="group"` ve `aria-labelledby="confirm-text"`:** Soru kutusunu bir grup olarak işaretliyor ve grubun adının sorunun metni olduğunu söylüyor. Ekran okuyucu "Evet" butonuna gelince hangi sorunun cevabı olduğunu da okuyabiliyor.
- **Butonların `type="button"` olması:** Soru kutusu formun içinde duruyor. HTML'de `type` verilmemiş bir buton formu gönderiyor. "Evet"e basılınca formun da gönderilip profilin yeniden kaydedilmesi istenmediği için `type="button"`.

### Odak

#17'de işlemden sonra kaybolan odağı düzeltmiştik. Bu sayfada da aynı yöntem kullanıldı. Her işlemde odaklanan buton ekrandan kalkıyor ya da gizleniyor:

| İşlem | Kaybolan | Odağın gittiği yer |
|---|---|---|
| Kaydet | — | "Profiliniz kaydedildi." mesajı |
| Profili sil | "Profili sil" butonu gizleniyor | Soru kutusu |
| Vazgeç | Soru kutusu kapanıyor | "Profili sil" butonu |
| Evet | Soru kutusu ve "Profili sil" butonu | "Profiliniz silindi." mesajı |

```csharp
private string? pendingFocus;

protected override async Task OnAfterRenderAsync(bool firstRender)
{
    var target = pendingFocus switch
    {
        nameof(feedbackBox) => feedbackBox,
        nameof(confirmBox) => confirmBox,
        nameof(deleteButton) => deleteButton,
        _ => (ElementReference?)null
    };
    pendingFocus = null;

    if (target is { } element)
        await element.FocusAsync();
}
```

#17'deki sayfalarda odak tek bir yere gidiyordu. Burada üç farklı yer var. Her işlem odağın gideceği yeri `pendingFocus`'a yazıyor (ör. `nameof(confirmBox)`, yani `"confirmBox"` metni). Blazor çizimi bitirince `OnAfterRenderAsync` bu nota bakıp odağı doğru elemana taşıyor ve notu siliyor.

`nameof(...)`, bir değişkenin adını metin olarak veriyor. Adı elle `"confirmBox"` diye yazmak yerine `nameof` kullanılınca, değişkenin adı değişirse derleyici burayı da hata olarak gösteriyor.

### Tasarım (scoped CSS)

Issue, formun `BorrowForm` ile aynı görünmesini istiyordu: beyaz zeminli, kenarlıklı bir kutu, kalın yazılı etiketler, hatalı alanda kırmızı kenarlık. Stil kuralları `BorrowForm.razor.css`'teki kurallarla aynı.

Burada bir ayrıntıyla karşılaştık:

```razor
@* <form> elemanını EditForm bileşeni çiziyor, scoped CSS ona ulaşmıyor; kutu görünümü bu div'de. *@
<div class="profile-form">
<EditForm Model="model" OnValidSubmit="SaveAsync" novalidate>
    ...
</EditForm>
</div>
```

Scoped CSS'te Blazor, bileşenin kendi çizdiği HTML elemanlarına özel bir nitelik (ör. `b-x7k2m`) ekliyor ve CSS kurallarını sadece bu niteliği taşıyan elemanlara uyguluyor (#10). `<form>` elemanını ise sayfanın kendisi değil, `EditForm` bileşeni çiziyor. Bu yüzden `<form>` sayfanın niteliğini taşımıyor ve sayfanın `.razor.css` dosyasındaki bir kural ona uygulanmıyor.

`BorrowForm`'da kutu görünümü `<form>`'a verilmiş. Tarayıcıda ölçüldü: ödünç formunun kenarlığı ve iç boşluğu 0, zemini saydam, yani kural uygulanmıyor ve form düz görünüyor. Profil sayfasında aynı sorunu yaşamamak için çözüm, formu sayfanın kendi çizdiği bir `<div>`'in içine almak ve kutu stilini bu `<div>`'e vermek. Formun içindeki etiketler ve alanlar sayfanın kendi HTML'i sayıldığı için onlara stil zaten uygulanıyor. Blazor'un çizdiği `InputText` ve `ValidationMessage` elemanlarına ise #12'deki gibi `::deep` ile ulaşılıyor.

Avatar, uygulamanın ana renginde (`--renk-ana`) yuvarlak bir daire. İçindeki beyaz yazı rahat okunuyor. Silme sorusu, `/my-loans`'taki gecikmiş kayıt etiketiyle aynı kırmızı tonlarda (#13).

## Menü linki

Issue'da yoktu ama sayfaya sadece adres çubuğundan `/profile` yazarak gidilebiliyordu. Menüye "Ödünç Kayıtlarım"ın altına bir link eklendi:

```razor
<div class="nav-item px-3">
    <NavLink class="nav-link" href="profile">
        <span class="bi bi-person-nav-menu" aria-hidden="true"></span> Profilim
    </NavLink>
</div>
```

`NavLink`, adres linkin adresiyle eşleşince linke `active` sınıfını ekliyor. `/profile` açıkken menüde "Profilim" seçili görünüyor (#9).

İkon, diğer menü ikonları gibi `NavMenu.razor.css`'te bir SVG olarak duruyor: bir daire (baş) ve altında yarım bir şekil (gövde). `aria-hidden="true"` ile ekran okuyucudan gizleniyor, link zaten "Profilim" yazıyor.

## Tarayıcıda deneme

1. `/profile` açıldı. Sekme başlığı "Profilim - Kütüphane Ödünç Takip". Bilgi notu görünüyordu, form boştu, "Profili sil" butonu yoktu.
2. Ad soyad "ilker özgür", e-posta "ilker" yazıldı ve "Kaydet"e basıldı. E-postanın altında "Geçerli bir e-posta adresi girin." mesajı çıktı ve hiçbir şey kaydedilmedi.
3. E-posta "ilker@ornek.com" yapıldı ve kaydedildi. Avatarda "İÖ" göründü. "Profiliniz kaydedildi." mesajı çıktı ve odak mesaja geldi. localStorage'daki `kutuphane.profile` anahtarında ad ve e-posta vardı, baş harfler yoktu.
4. Sayfa yenilendi. Profil ve avatar yerindeydi.
5. "Profili sil"e basıldı. Formun altında soru kutusu çıktı.
6. "Vazgeç"e basıldı. Soru kapandı, profil yerinde kaldı, odak "Profili sil" butonuna döndü.
7. Tekrar "Profili sil", sonra "Evet"e basıldı. Avatar ve "Profili sil" butonu kayboldu, form boşaldı, "Profiliniz silindi." mesajı çıktı. Sayfa yenilenince de profil yoktu.
8. Menüdeki "Profilim" linkine tıklandı, sayfa açıldı ve link seçili göründü. 375px'te menü butonuyla açılan listede de link vardı ve sayfa yana taşmıyordu.

Bu deneme sırasında bir şey fark edildi: Bir alanda hata mesajı varken alan düzeltilip hemen fareyle "Kaydet"e basılınca tıklama bazen gerçekleşmiyor. Fareye basılınca önce alan odağı kaybediyor ve Blazor alanı yeniden doğruluyor. Hata mesajı ekrandan kalkınca buton yukarı kayıyor ve fare bırakıldığında artık butonun üstünde olmuyor. İkinci basışta kaydediliyor. Bu Blazor formlarının genel bir davranışı, ödünç formunda da aynısı oluyor. Enter ile gönderince yaşanmıyor.

## Testler

29 yeni test eklendi.

### UserProfileTests

```csharp
[Theory]
[InlineData("Ayşe", "A")]
[InlineData("Ayşe Yılmaz", "AY")]
[InlineData("Ali Can Demir", "AD")]
[InlineData("ayşe yılmaz", "AY")]
[InlineData("ilker özgür", "İÖ")]
[InlineData("ırmak işık", "Iİ")]
[InlineData("  Ayşe   Yılmaz  ", "AY")]
[InlineData("", "")]
public void Bas_harfler_dogru_hesaplanmali(string adSoyad, string beklenen)
```

İlk beş satır issue'daki durumlar. Son üçü ek olarak denendi: noktasız "ı" ile başlayan ad, fazla boşluklu ad ve boş ad.

```csharp
[Fact]
public void Bas_harfler_dil_ayarindan_bagimsiz_olmali()
{
    // Tarayıcı İngilizce olsa bile "i" → "İ" olmalı.
    var onceki = System.Globalization.CultureInfo.CurrentCulture;
    try
    {
        System.Globalization.CultureInfo.CurrentCulture = new System.Globalization.CultureInfo("en-US");

        Assert.Equal("İÖ", new UserProfile { FullName = "ilker özgür" }.Initials);
    }
    finally
    {
        System.Globalization.CultureInfo.CurrentCulture = onceki;
    }
}
```

Bu bilgisayarın dil ayarı Türkçe. Türkçe ayarda `char.ToUpper('i')` zaten "İ" verdiği için yukarıdaki test, kod elle çevirme yapmasaydı da geçerdi. Bu test dil ayarını geçici olarak İngilizce yapıp sonucun yine "İÖ" olduğunu kontrol ediyor. `try/finally`, test başarısız olsa bile dil ayarının eski haline dönmesini sağlıyor. Yoksa sonraki testler İngilizce ayarla çalışırdı.

Bunlara ek olarak iki test doğrulama kurallarının `BorrowFormModel` ile aynı mesajları verdiğini ve geçerli bir profilin hatasız olduğunu kontrol ediyor. Toplam 11 test.

### ProfileServiceTests

Servis testleri #7'deki `FakeLocalStorage` ile çalışıyor.

| Test | Kontrol ettiği |
|---|---|
| `Bos_storage_ile_profil_null_olmali` | Hiç kayıt yokken `Profile` `null`. |
| `Kaydedilen_profil_okunabilmeli` | Kaydedilen ad ve e-posta `Profile`'da. |
| `Kaydedilen_profil_localStorage_a_yazilmali` | `kutuphane.profile` anahtarına yazılıyor ve kayıtta `Initials` yok. |
| `Yeni_servis_ayni_storage_ile_profili_gormeli` | Aynı storage ile oluşturulan yeni servis profili görüyor. Sayfa yenilenmesinin karşılığı. |
| `Silinen_profil_null_olmali_ve_yeni_serviste_de_gorunmemeli` | Silince `Profile` `null`. Yeni servis de profil görmüyor. |
| `Kaydetme_ve_silmede_OnChange_tetiklenmeli` | Kaydedince ve silince `OnChange` birer kez tetikleniyor. |
| `Bastaki_ve_sondaki_bosluklar_silinmeli` | "  Ayşe Yılmaz " "Ayşe Yılmaz" olarak kaydediliyor. |
| `Kaydedilen_profil_formun_nesnesinden_bagimsiz_olmali` | Kaydettikten sonra formun nesnesi değişince kayıtlı profil değişmiyor. |

### ProfilePageTests

Sayfa testleri bUnit ile yazıldı. `ProfileService` gerçek, kullandığı localStorage sahte.

| Test | Kontrol ettiği |
|---|---|
| `Bilgi_notu_gorunmeli` | Bilgi notu görünüyor. |
| `Profil_yoksa_form_bos_ve_sil_butonu_gizli_olmali` | Form boş, "Profili sil" ve avatar yok. |
| `Kayitli_profil_formda_ve_avatarda_gorunmeli` | Kayıtlı profil formda, avatarda "AY". |
| `Hatali_e_postada_mesaj_gorunmeli_ve_kaydedilmemeli` | **Issue'daki test.** Mesaj çıkıyor, profil kaydedilmiyor. |
| `Gecerli_formda_profil_kaydedilmeli` | **Issue'daki test.** Mesaj çıkıyor, profil serviste ve localStorage'da, avatar güncel. |
| `Sil_e_basinca_sayfanin_icinde_onay_sorusu_cikmali` | Soru çıkıyor, "Profili sil" gizleniyor, profil henüz silinmemiş. |
| `Silme_onayi_Vazgec_ile_iptal_edilmeli` | **Issue'daki test.** Soru kapanıyor, profil duruyor. |
| `Silme_onayi_Evet_ile_profili_silmeli` | **Issue'daki test.** Profil siliniyor, avatar ve soru kayboluyor, form boşalıyor. |
| `Onay_sorusu_acilinca_odak_soruya_tasinmali` | Odak soru kutusuna taşınıyor (#17'deki yöntemle kontrol). |

### LayoutTests

#9'daki menü testlerine bir test eklendi: `Menude_profilim_linki_olmali`. Menüde `profile` adresine giden ve "Profilim" yazan bir link olduğunu kontrol ediyor.

Testler çalıştırıldı:

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:   172, Atlanan:     0, Toplam:   172
```

29 yeni test eklendi (model 11, servis 8, sayfa 9, menü 1), toplam 172 testin hepsi geçti. PR'da CI (`build-test`) da aynı testleri çalıştırdı ve geçti.
