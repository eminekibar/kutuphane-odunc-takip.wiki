# 7 - LibraryState API'si ve Kural Testleri

İlgili issue: #7 · PR: #30

Bu sayfada uygulamanın merkezindeki `LibraryState` sınıfının dışarıya açık yüzünü (API'sini), işlemlerin sonucunu taşıyan `ActionResult` sınıfını, testlerde kullanılan sahte servisleri ve ödünç kurallarını (K4–K11) kontrol eden testleri anlatıyoruz.

Bu issue'da `LibraryState`'in metotlarının içi yazılmadı. Önce metotların adları, aldıkları parametreler ve döndürdükleri değerler belirlendi. Ardından bu metotların nasıl davranması gerektiğini anlatan testler yazıldı. Testler şimdilik kapalı (`Skip`). Metotların içi #8'de yazılacak ve testler o zaman açılacak.

## Neden önce API ve testler?

İşi iki issue'ya bölmemizin sebepleri şunlar:

- **Bileşen işleri beklemiyor.** `/books`, `/books/{id}` ve `/my-loans` sayfaları `LibraryState`'i kullanacak. Metot adları ve dönüş tipleri artık belli olduğu için bu sayfalar üzerinde #8 bitmeden de çalışılabiliyor.
- **Kurallar koddan önce yazılıyor.** Testler ödev metnindeki kurallardan yazıldı, kod yazılırken akla gelen durumlardan değil. #8'de kod yazılırken hedef belli: bu 19 testin hepsi geçmeli.

Bu yaklaşıma **test-first** (önce test) deniyor. Önce beklenen davranış test olarak yazılıyor, sonra kod bu testleri geçecek şekilde yazılıyor.

## ActionResult

```csharp
public class ActionResult
{
    public bool Success { get; init; }
    public string Message { get; init; } = "";
    public Loan? Loan { get; init; }

    public static ActionResult Ok(string message, Loan? loan = null) =>
        new() { Success = true, Message = message, Loan = loan };

    public static ActionResult Fail(string message) =>
        new() { Success = false, Message = message };
}
```

`LibraryState`'in ödünç alma, uzatma ve iade metotları bu sınıfı döndürüyor.

- `Success`: İşlem yapıldı mı?
- `Message`: Kullanıcıya gösterilecek mesaj. Örneğin "Kitap ödünç alındı." ya da "Bu kitabın rafta kopyası yok."
- `Loan`: İşlem başarılıysa ilgili kayıt. Ödünç alma sonrası sayfa, yeni kaydın kodunu (`LIB-2026-101`) buradan alıp gösterecek.

Kural bozulduğunda (ör. stokta olmayan bir kitabı ödünç almaya çalışmak) metot **exception fırlatmıyor**, `Success = false` olan bir sonuç döndürüyor. Bu durumlar programın hatası değil, kullanıcının yapabileceği normal şeyler. Exception kullansaydık her çağrıyı `try/catch` ile sarmak gerekirdi. Bu yapıda bileşen sadece `Success`'e bakıp mesajı yeşil ya da kırmızı gösteriyor.

- `init`: Özellik sadece nesne oluşturulurken atanabiliyor, sonra değiştirilemiyor. Bir sonuç oluştuktan sonra değişmemeli.
- `Ok(...)` ve `Fail(...)`: Nesne oluşturmayı kısaltan **static** yardımcı metotlar. `new ActionResult { Success = false, Message = "..." }` yerine `ActionResult.Fail("...")` yazılabiliyor.

`ActionResult`, `Loan` sınıfını kullandığı için `KutuphaneOdunc.Models` projesinde duruyor.

## LibraryState

```csharp
public class LibraryState
{
    public const string LoansKey = "kutuphane.loans";
    public const string AvailabilityKey = "kutuphane.availability";

    private readonly IBookService _bookService;
    private readonly ILocalStorageService _storage;
    private readonly TimeProvider _time;

    public LibraryState(IBookService bookService, ILocalStorageService storage, TimeProvider time)
    {
        _bookService = bookService;
        _storage = storage;
        _time = time;
    }

    public IReadOnlyList<Book> Books { get; private set; } = Array.Empty<Book>();
    public IReadOnlyList<Loan> Loans { get; private set; } = Array.Empty<Loan>();

    public event Action? OnChange;

    public Task InitializeAsync() { throw new NotImplementedException(); }
    public Task<ActionResult> BorrowAsync(string bookId, BorrowFormModel form) { throw new NotImplementedException(); }
    public Task<ActionResult> ExtendAsync(string loanId) { throw new NotImplementedException(); }
    public Task<ActionResult> ReturnAsync(string loanId) { throw new NotImplementedException(); }
    public bool HasActiveLoan(string bookId) { throw new NotImplementedException(); }

    private void NotifyStateChanged() => OnChange?.Invoke();
}
```

`LibraryState`, uygulamanın bütün durumunu (kitaplar, kayıtlar, kopya sayıları) tek yerde tutan sınıf. Sayfalar kitap ve kayıt bilgisini birbirinden değil, bu sınıftan alıyor. #8'de `Program.cs`'e scoped olarak kaydedilecek. Bu sayede sekme açık kaldığı sürece bütün sayfalar aynı nesneyi görecek.

### Constructor

`LibraryState` üç şeye ihtiyaç duyuyor ve üçünü de constructor'da istiyor (dependency injection, bkz. #6):

- `IBookService`: Kitapları `books.json`'dan okumak için.
- `ILocalStorageService`: Kayıtları ve kopya sayılarını localStorage'a yazıp okumak için.
- `TimeProvider`: Bugünün tarihini öğrenmek için. `DateTime.Now` kullanılmıyor. Böylece testlerde tarih sabitlenebiliyor.

Üçü de interface ya da değiştirilebilir bir sınıf olduğu için testlerde yerlerine sahteleri veriliyor (aşağıda).

### Özellikler ve metotlar

| Üye | Ne yapacak |
|---|---|
| `Books` | Kitap listesi. Kopya sayıları localStorage'daki değerlerle güncellenmiş halde. |
| `Loans` | Bütün ödünç kayıtları: aktif, gecikmiş ve iade edilmiş. |
| `InitializeAsync()` | Kitapları ve localStorage'daki kayıtları yükleyecek. Uygulama açılınca bir kez çağrılacak. |
| `BorrowAsync(bookId, form)` | Formdaki bilgilerle yeni bir kayıt oluşturacak (K4, K6). |
| `ExtendAsync(loanId)` | Kaydın teslim tarihini 7 gün uzatacak (K7, K9). |
| `ReturnAsync(loanId)` | Kaydı iade edildi olarak işaretleyecek (K8, K9). |
| `HasActiveLoan(bookId)` | Kitabın iade edilmemiş bir kaydı var mı? Detay sayfası "Ödünç Al" butonunu buna göre gösterecek (K4). |
| `OnChange` | Durum her değiştiğinde tetiklenecek event. |

- **`IReadOnlyList<T>`:** Dışarıdan sadece okunabilen bir liste. Bir bileşen `Loans.Add(...)` diyerek kurallara uğramadan kayıt ekleyemiyor. Kayıt eklemenin tek yolu `BorrowAsync` ve kurallar orada kontrol edilecek.
- **`private set`:** Listenin kendisini de sadece `LibraryState` değiştirebiliyor.
- **`Array.Empty<Book>()`:** `InitializeAsync` çağrılmadan önce listeler `null` değil, boş.
- **`LoansKey`, `AvailabilityKey`:** localStorage anahtarları. `const` olarak tanımlandı, testler de aynı sabitleri kullanıyor. Böylece anahtar adı yanlış yazılamıyor.
- **`NotImplementedException`:** "Bu metot henüz yazılmadı" demek. Yanlışlıkla çağrılırsa hata hemen görünüyor.

### OnChange

```csharp
public event Action? OnChange;
```

**Event**, bir şey olduğunda başka kodlara haber vermenin yolu. Bir bileşen `state.OnChange += StateHasChanged;` yazarak bu event'e abone olacak. `LibraryState` her işlemden sonra event'i tetikleyecek ve abone olan bütün bileşenler kendini yeniden çizecek. Örneğin kitap iade edilince hem kayıt listesi hem kopya sayısı ekranda güncellenecek.

`NotifyStateChanged()` bu event'i tetikleyen yardımcı metot. `?.Invoke()`, abone yoksa hiçbir şey yapmıyor. Metodu şimdiden ekledik çünkü event hiç kullanılmadığında derleyici "OnChange hiç kullanılmıyor" uyarısı (CS0067) veriyordu. #8'de her başarılı işlemden sonra bu metot çağrılacak.

## Sahte servisler

`LibraryState`'i test ederken gerçek dosyayı okumak, gerçek localStorage'a yazmak ya da gerçek saati kullanmak istemiyoruz. Bunların yerine geçen üç sahte sınıf yazdık. Hepsi `KutuphaneOdunc.Tests\Fakes\` klasöründe, #6'daki `FakeHttpMessageHandler`'ın yanında.

### FakeBookService

```csharp
public class FakeBookService : IBookService
{
    private readonly List<Book> _books;

    public FakeBookService(IEnumerable<Book> books)
    {
        _books = books.ToList();
    }

    public Task<List<Book>> GetBooksAsync()
    {
        var copies = _books.Select(b => new Book
        {
            Id = b.Id,
            // ... diğer alanlar
            AvailableCopies = b.AvailableCopies
        }).ToList();

        return Task.FromResult(copies);
    }
}
```

`IBookService`'i uyguluyor. Dosya okumak yerine constructor'da verilen kitapları döndürüyor.

Her çağrıda kitapların **yeni kopyalarını** döndürüyor. Gerçek `BookService` de her seferinde dosyayı baştan okuyup yeni nesneler oluşturuyor. Sahte servis aynı nesneleri döndürseydi, K11 testinde bir sorun çıkardı. Birinci `LibraryState` bir kitabın kopya sayısını azalttığında, ikinci `LibraryState` aynı nesneyi gördüğü için de azalmış sayıyı görürdü. O zaman test, localStorage'dan doğru okuma yapılmasa bile geçerdi.

`Task.FromResult(...)`: Beklemeden, hazır bir değerle tamamlanmış bir `Task` oluşturuyor. Interface `Task` döndürmeyi istiyor ama sahte serviste beklenecek bir işlem yok.

### FakeLocalStorage

```csharp
public class FakeLocalStorage : ILocalStorageService
{
    public Dictionary<string, string> Items { get; } = new();

    public Task<T?> GetAsync<T>(string key)
    {
        if (!Items.TryGetValue(key, out var json))
            return Task.FromResult<T?>(default);

        return Task.FromResult(JsonSerializer.Deserialize<T>(json));
    }

    public Task SetAsync<T>(string key, T value)
    {
        Items[key] = JsonSerializer.Serialize(value);
        return Task.CompletedTask;
    }
}
```

Tarayıcının localStorage'ı yerine bellekte bir `Dictionary` (anahtar-değer sözlüğü) tutuyor. Gerçek localStorage gibi değerleri JSON metni olarak saklıyor. Bu da `FakeBookService`'teki kopya meselesiyle aynı sebepten: Her okumada yeni nesne oluşuyor, yazılan nesne ile okunan nesne birbirine bağlı kalmıyor.

### FixedTimeProvider

```csharp
public class FixedTimeProvider : TimeProvider
{
    private DateTimeOffset _now;

    public FixedTimeProvider(DateTime now)
    {
        _now = new DateTimeOffset(DateTime.SpecifyKind(now, DateTimeKind.Unspecified), TimeSpan.Zero);
    }

    public override TimeZoneInfo LocalTimeZone => TimeZoneInfo.Utc;

    public override DateTimeOffset GetUtcNow() => _now;

    public void Advance(TimeSpan time) => _now = _now.Add(time);
}
```

`TimeProvider`'dan türetilmiş, her zaman verilen tarihi döndüren bir saat.

- `override`: Üst sınıftaki bir metodun davranışını değiştiriyor. `GetUtcNow()` gerçek saat yerine `_now`'u döndürüyor.
- `LocalTimeZone => TimeZoneInfo.Utc`: `TimeProvider`, yerel saati UTC'ye saat dilimi farkını ekleyerek hesaplıyor. Türkiye UTC+3 olduğu için saat dilimi verilmeseydi testteki 10:30, 13:30 olarak okunurdu. Gece yarısına yakın bir saatte tarih bile değişebilirdi. Saat dilimini UTC yapınca `GetLocalNow()` tam olarak verilen tarihi döndürüyor.
- `Advance(...)`: Saati ileri alıyor. "Ödünç aldıktan 15 gün sonra" gibi durumlar bununla deneniyor.

## Testler

Testler `KutuphaneOdunc.Tests\Services\LibraryStateTests.cs` dosyasında. Hepsi şöyle işaretli:

```csharp
private const string Skip = "#8 ile açılacak";

[Fact(Skip = Skip)]
public async Task Aktif_kaydi_olan_kitap_tekrar_odunc_alinamaz()
```

`Skip` verilen bir test xUnit tarafından çalıştırılmıyor, sonuçta "Atlanan" olarak görünüyor. Metotlar henüz `NotImplementedException` fırlattığı için bu testler açık olsaydı hepsi başarısız olurdu ve CI kırmızıya dönerdi. #8'de `[Fact(Skip = Skip)]` satırları `[Fact]` yapılacak.

Testler kapalı olsa da derleniyor. Yani metot adları ya da parametreleri değişirse testler derlenmiyor ve hata hemen fark ediliyor.

### Test verisi

```csharp
private static readonly DateTime Today = new(2026, 11, 10, 10, 30, 0);

private static readonly BorrowFormModel Form = new() { FullName = "Ayşe Yılmaz", Email = "ayse@ornek.com" };

// B001: 2 kopya, ikisi de rafta. B002: stokta yok. B003: tek kopya.
private static List<Book> SampleBooks() => new()
{
    new() { Id = "B001", ..., TotalCopies = 2, AvailableCopies = 2 },
    new() { Id = "B002", ..., TotalCopies = 2, AvailableCopies = 0 },
    new() { Id = "B003", ..., TotalCopies = 1, AvailableCopies = 1 }
};
```

Bütün testler 10 Kasım 2026, saat 10:30'da çalışıyormuş gibi davranıyor. Saatin 00:00 değil 10:30 olmasının sebebi, kodun tarihlerde saati doğru atıp atmadığını da görmek. Testler teslim tarihlerini `.Date` ile, yani sadece gün olarak karşılaştırıyor.

Üç kitap, kuralları denemek için seçildi: B001 normal durum, B002 K3/K6'daki "kopya 0" durumu, B003 de tek kopyalı kitapta K8'deki "toplam kopyayı geçmeme" durumu için.

Her test kendi `LibraryState`'ini şu yardımcıyla oluşturuyor:

```csharp
private static async Task<LibraryState> CreateStateAsync(FakeLocalStorage? storage = null, FixedTimeProvider? time = null)
{
    var state = new LibraryState(
        new FakeBookService(SampleBooks()),
        storage ?? new FakeLocalStorage(),
        time ?? new FixedTimeProvider(Today));
    await state.InitializeAsync();
    return state;
}
```

Storage ya da saat verilmezse yenisi oluşturuluyor. K11 testi aynı storage'ı iki `LibraryState`'e veriyor. Süresi geçmiş kayıt testi de saati ileri alabilmek için kendi `FixedTimeProvider`'ını veriyor.

### Örnek: K11

```csharp
[Fact(Skip = Skip)]
public async Task Yeni_LibraryState_ayni_kayitlari_ve_kopya_sayilarini_gormeli()
{
    var storage = new FakeLocalStorage();
    var first = await CreateStateAsync(storage);
    var borrowed = (await first.BorrowAsync("B001", Form)).Loan!;
    await first.BorrowAsync("B003", Form);
    await first.ExtendAsync(borrowed.Id);

    // Sayfa yenilenmiş gibi: aynı storage ile sıfırdan başlayan yeni bir LibraryState.
    var second = await CreateStateAsync(storage);

    Assert.Equal(2, second.Loans.Count);
    Assert.True(second.Loans.Single(l => l.Id == borrowed.Id).IsExtended);
    Assert.Equal(1, BookById(second, "B001").AvailableCopies);
    Assert.Equal(0, BookById(second, "B003").AvailableCopies);
}
```

Sayfa yenilendiğinde tarayıcı bütün C# nesnelerini siler, localStorage ise kalır. Test bunu taklit ediyor. İkinci `LibraryState` sıfırdan oluşturuluyor ve birincisiyle tek ortak noktası storage. İkincisi de iki kaydı, uzatmayı ve azalmış kopya sayılarını görüyorsa veriler localStorage'a doğru yazılmış ve doğru okunmuş demek.

### Örnek: K8, toplam kopya aşılmıyor

```csharp
[Fact(Skip = Skip)]
public async Task Iade_toplam_kopyayi_asmamali()
{
    // Kayıt aktif ama localStorage'daki kopya sayısı zaten toplam kopyaya eşit (tutarsız veri).
    var storage = new FakeLocalStorage();
    await storage.SetAsync(LibraryState.LoansKey, new List<Loan>
    {
        new() { Id = "LIB-2026-101", BookId = "B003", BorrowDate = Today.AddDays(-2), DueDate = Today.AddDays(12) }
    });
    await storage.SetAsync(LibraryState.AvailabilityKey, new Dictionary<string, int> { ["B003"] = 1 });
    var state = await CreateStateAsync(storage);

    await state.ReturnAsync("LIB-2026-101");

    Assert.Equal(1, BookById(state, "B003").AvailableCopies);
}
```

Uygulamanın normal kullanımında bu durum oluşmuyor. Ödünç alınan kitabın kopyası zaten 1 azalıyor, iade edilince 1 artıyor. Kuralın doğru uygulandığını görmek için tutarsız bir başlangıç verisi hazırladık: B003'ün tek kopyası var ve rafta görünüyor, ama aynı zamanda aktif bir kaydı da var. Bu kayıt iade edilince kopya sayısı 2 değil 1 kalmalı. localStorage elle değiştirilirse ya da bir hata yüzünden sayılar kayarsa bu kontrol devreye giriyor.

Test, storage'a önceden veri yazarak başlıyor. K6'daki "sonraki kod en büyük sıranın bir fazlası" testi de aynı yöntemle `LIB-2026-101` ve `LIB-2026-105` kodlu iki eski kayıt hazırlıyor ve yeni kaydın `LIB-2026-106` olmasını bekliyor. Kayıtların sırası karışık yazıldı (önce 105, sonra 101). Kod son kaydın değil, en büyük sıranın bir fazlasını almalı.

### Bütün testler

| Kural | Test | Kontrol ettiği |
|---|---|---|
| K4 | `Aktif_kaydi_olan_kitap_tekrar_odunc_alinamaz` | İkinci ödünç reddediliyor. Kayıt sayısı 1, kopya sayısı 1 kalıyor. |
| K4 | `HasActiveLoan_iade_edilmemis_kayit_varsa_true_olmali` | Ödünçten önce false, ödünçten sonra true, iadeden sonra false. |
| K6 | `Ilk_odunc_kodu_LIB_yil_101_olmali` | İlk kayıt `LIB-2026-101`. |
| K6 | `Sonraki_kod_en_buyuk_siranin_bir_fazlasi_olmali` | 101 ve 105 varken yeni kayıt `LIB-2026-106`. |
| K6 | `Odunc_tarihi_bugun_teslim_tarihi_14_gun_sonra_olmali` | Ödünç tarihi 10 Kasım, teslim tarihi 24 Kasım. Kayıt iade edilmemiş ve uzatılmamış başlıyor. |
| K6 | `Kayit_formdaki_ad_ve_e_posta_ile_olusmali` | Kayıttaki kitap id'si, ad ve e-posta doğru. |
| K6 | `Odunc_alininca_mevcut_kopya_1_azalmali` | B001'in kopya sayısı 2'den 1'e iniyor. |
| K6 | `Kopya_0_iken_odunc_alinamaz` | B002 reddediliyor. Kayıt oluşmuyor, kopya sayısı 0'ın altına inmiyor. |
| K7 | `Ilk_uzatma_teslim_tarihini_7_gun_ileri_almali` | Teslim tarihi 24 Kasım'dan 1 Aralık'a geçiyor, `IsExtended` true oluyor. |
| K7 | `Ikinci_uzatma_reddedilmeli` | İkinci uzatma reddediliyor, teslim tarihi 1 Aralık'ta kalıyor. |
| K7 | `Suresi_gecmis_kayit_uzatilamaz` | Saat 15 gün ileri alınınca uzatma reddediliyor. |
| K8 | `Iade_kaydi_iade_edildi_olarak_isaretlemeli` | `ReturnedAt` bugün oluyor, `LoanRules.GetState` İade edildi döndürüyor. |
| K8 | `Iade_mevcut_kopyayi_1_artirmali` | B001'in kopya sayısı 1'den 2'ye çıkıyor. |
| K8 | `Iade_toplam_kopyayi_asmamali` | Yukarıdaki örnek. |
| K9 | `Iade_edilmis_kayit_tekrar_iade_edilemez` | İkinci iade reddediliyor. Kopya sayısı 2'de kalıyor, 3 olmuyor. |
| K9 | `Iade_edilmis_kayit_uzatilamaz` | Uzatma reddediliyor, teslim tarihi değişmiyor. |
| K11 | `Odunc_sonrasi_localStorage_a_yazilmali` | Ödünçten sonra storage'da 1 kayıt var ve B001'in kopya sayısı 1. |
| K11 | `Yeni_LibraryState_ayni_kayitlari_ve_kopya_sayilarini_gormeli` | Yukarıdaki örnek. |
| — | `Basarili_islemden_sonra_OnChange_tetiklenmeli` | Ödünç alma sonrası `OnChange` bir kez tetikleniyor. |

Reddedilen işlemlerde testler sadece `Success`'in false olduğuna bakmıyor. Durumun değişmediğini de kontrol ediyor: kayıt eklenmemiş, kopya sayısı ve teslim tarihi aynı kalmış. Kod "reddedildi" deyip yine de kopya sayısını azaltsaydı, sadece `Success`'e bakan bir test bunu yakalayamazdı.

Testler mesaj metinlerini kontrol etmiyor. Mesajların tam olarak ne olacağına #8'de karar verilecek.

### Testlerin kendisi doğru mu?

Testler kapalıyken geçip geçmedikleri görülemiyor. Bir testin içinde hata varsa (ör. yanlış beklenen değer), bu ancak #8'de, kod yazıldıktan sonra ortaya çıkardı. Bunu önceden kontrol etmek için repo dışındaki geçici bir kopyada basit bir `LibraryState` yazdık ve testleri `Skip`'siz çalıştırdık. 19 testin hepsi geçti. O deneme kodu repoya eklenmedi, asıl kod #8'de yazılacak.

Testler çalıştırıldı:

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:    50, Atlanan:    19, Toplam:    69
```

Önceki issue'lardan gelen 50 test geçti, yeni 19 test atlandı. PR'da CI (`build-test`) da aynı sonucu verdi ve yeşil geçti. Atlanan testler CI'ı kırmızıya çevirmiyor.
