# 8 - LibraryState İmplementasyonu

İlgili issue: #8 · PR: #32

#7'de `LibraryState`'in metot imzaları ve bu metotların nasıl davranması gerektiğini anlatan testler yazılmıştı. Testler `Skip` ile kapalıydı. Bu sayfada metotların içini nasıl yazdığımızı ve testleri açtığımızı anlatıyoruz. Ödünç alma, süre uzatma ve iade kurallarının (K4, K6–K9) ve verilerin yenilemede kaybolmamasının (K11) asıl uygulandığı yer bu sınıf.

## Sabitler ve alanlar

```csharp
public const string LoansKey = "kutuphane.loans";
public const string AvailabilityKey = "kutuphane.availability";

private const int LoanDays = 14;
private const int ExtensionDays = 7;
private const int FirstSequence = 101;

private List<Book> _books = new();
private List<Loan> _loans = new();
private Task? _initializeTask;
```

Ödevdeki sayılar (14 günlük süre, 7 günlük uzatma, 101'den başlayan sıra) kodun içine tek tek yazılmadı, adı olan sabitler olarak tanımlandı. Kodu okuyan biri `AddDays(14)` yerine `AddDays(LoanDays)` görüyor ve sayının ne anlama geldiğini anlıyor. Bir sayı değişirse tek bir yerden değiştiriliyor.

Kitaplar ve kayıtlar sınıfın içinde normal `List` olarak tutuluyor. Dışarıya #7'de belirlediğimiz gibi sadece okunabilen `IReadOnlyList` olarak açılıyor:

```csharp
public IReadOnlyList<Book> Books => _books;
public IReadOnlyList<Loan> Loans => _loans;
```

`=>` ile yazılan özellik her okunduğunda sağdaki ifadeyi döndürüyor. Yani `Books` her zaman `_books` listesinin güncel halini gösteriyor.

### Bugünün tarihi

```csharp
private DateTime Today => _time.GetLocalNow().Date;
```

Bugünün tarihi her zaman `TimeProvider`'dan alınıyor. `GetLocalNow()` kullanıcının saat dilimindeki şu anı veriyor, `.Date` de saat kısmını atıyor. Ödünç tarihi, teslim tarihi ve iade tarihi bu yüzden hep gece yarısı (00:00) olarak kaydediliyor. Kayıtlarda saatin bir anlamı yok, sadece gün önemli. #5'teki `LoanRules` da tarihleri gün olarak karşılaştırıyor.

## InitializeAsync

```csharp
public Task InitializeAsync()
{
    _initializeTask ??= LoadAsync();
    return _initializeTask;
}
```

Issue, yüklemenin sadece ilk çağrıda yapılmasını istiyor. `LibraryState` scoped bir servis, yani bütün sayfalar aynı nesneyi kullanıyor. Her sayfa açılırken `InitializeAsync()`'i çağıracak. Yükleme her seferinde yapılsaydı iki sorun çıkardı:

- `books.json` her sayfa geçişinde tekrar indirilirdi.
- Daha önemlisi, bellekteki güncel durum diskteki durumla değiştirilirdi. İkisi normalde aynı ama gereksiz bir risk.

`??=` operatörü, sol taraftaki değişken `null`'sa sağ taraftaki değeri atıyor, değilse hiçbir şey yapmıyor. İlk çağrıda `_initializeTask` `null` olduğu için `LoadAsync()` başlatılıyor ve dönen `Task` saklanıyor. Sonraki çağrılarda aynı `Task` döndürülüyor.

Burada "yüklendi mi" diye bir `bool` tutmak yerine `Task`'ın kendisini saklamamızın bir sebebi var. İki bileşen neredeyse aynı anda `InitializeAsync()`'i çağırırsa ve `bool` kullanılsaydı, birinci çağrı yüklemeyi bitirip `bool`'u true yapmadan ikinci çağrı da yüklemeye başlardı. `Task` saklayınca ikinci çağrı yeni bir yükleme başlatmıyor, birinci çağrının başlattığı yüklemenin bitmesini bekliyor. Bitmiş bir `Task`'ı beklemek de hemen tamamlanıyor.

```csharp
private async Task LoadAsync()
{
    _books = await _bookService.GetBooksAsync();

    var availability = await _storage.GetAsync<Dictionary<string, int>>(AvailabilityKey);
    if (availability is not null)
    {
        foreach (var book in _books)
        {
            if (availability.TryGetValue(book.Id, out var copies))
                book.AvailableCopies = Math.Clamp(copies, 0, book.TotalCopies);
        }
    }

    _loans = await _storage.GetAsync<List<Loan>>(LoansKey) ?? new List<Loan>();
}
```

Yükleme üç adımda yapılıyor:

1. **Kitaplar `books.json`'dan okunuyor.** `AvailableCopies` bu noktada dosyadaki değer.
2. **localStorage'daki kopya sayıları kitaplara uygulanıyor.** `kutuphane.availability` anahtarında `{"B001":2,"B002":0,...}` gibi bir sözlük duruyor. Sözlükte olan her kitabın kopya sayısı bu değerle değiştiriliyor. Uygulama ilk kez açılıyorsa sözlük yok (`null`), kitaplar dosyadaki değerlerle kalıyor.
3. **Kayıtlar localStorage'dan okunuyor.** Kayıt yoksa boş liste kullanılıyor.

`books.json`'daki kopya sayısı her zaman "başlangıç durumu". localStorage ise kullanıcının yaptığı işlemlerden sonraki durumu tutuyor. Sayfa yenilendiğinde K11'in sağlanması bu ikinci adım sayesinde oluyor.

- `TryGetValue(..., out var copies)`: Sözlükte o anahtar varsa true döndürüyor ve değeri `copies` değişkenine yazıyor. Yoksa false döndürüyor. `books.json`'a sonradan eklenen bir kitap sözlükte olmayacak, o kitap dosyadaki değeriyle kalacak.
- `Math.Clamp(copies, 0, book.TotalCopies)`: Değeri verilen aralığa sığdırıyor. 0'dan küçükse 0, toplam kopyadan büyükse toplam kopya oluyor. localStorage tarayıcının geliştirici araçlarından elle değiştirilebiliyor. Bu satır, böyle bir durumda da K6 ("hiçbir zaman 0'ın altına inmez") ve K8'in ("hiçbir zaman toplam kopyayı geçmez") bozulmamasını sağlıyor.

## BorrowAsync

```csharp
public async Task<ActionResult> BorrowAsync(string bookId, BorrowFormModel form)
{
    var book = _books.FirstOrDefault(b => b.Id == bookId);
    if (book is null)
        return ActionResult.Fail("Kitap bulunamadı.");

    if (HasActiveLoan(bookId))
        return ActionResult.Fail("Bu kitap için iade edilmemiş bir ödünç kaydınız var.");

    if (book.AvailableCopies <= 0)
        return ActionResult.Fail("Bu kitabın şu anda ödünç alınabilir kopyası yok.");

    var today = Today;
    var loan = new Loan
    {
        Id = $"LIB-{today.Year}-{NextSequence()}",
        BookId = book.Id,
        BorrowerName = form.FullName.Trim(),
        Email = form.Email.Trim(),
        BorrowDate = today,
        DueDate = today.AddDays(LoanDays)
    };

    _loans.Add(loan);
    book.AvailableCopies = Math.Max(0, book.AvailableCopies - 1);

    await SaveAsync();
    return ActionResult.Ok($"Kitap ödünç alındı. Ödünç kodunuz: {loan.Id}", loan);
}
```

Metot önce bütün kuralları kontrol ediyor, hepsi geçerse kaydı oluşturuyor. Bir kural bozulursa metot hiçbir şeyi değiştirmeden `Fail` ile dönüyor. Bu yapıya **guard clause** (koruma koşulu) deniyor: Geçersiz durumlar metodun başında elenince asıl iş iç içe `if`'ler olmadan, düz bir şekilde yazılabiliyor.

Kontrollerin sırası:

1. **Kitap var mı?** `FirstOrDefault`, şartı sağlayan ilk elemanı döndürüyor. Bulamazsa `null` döndürüyor. Adres çubuğuna `/books/B999` yazılırsa bu durum oluşabilir.
2. **K4: Kitabın iade edilmemiş bir kaydı var mı?**
3. **K6: Rafta kopya var mı?**

K4'ün kopya kontrolünden önce yapılmasının sebebi mesaj. Kullanıcı bir kitabın tek kopyasını ödünç aldıysa kitap hem "kopyası yok" hem de "zaten sende" durumunda. Kullanıcı için anlamlı olan ikinci mesaj.

Kontroller geçerse:

- **Kod:** `$"LIB-{today.Year}-{NextSequence()}"`. Başında `$` olan metinde `{ }` içine yazılan ifadeler hesaplanıp metne yerleştiriliyor (**string interpolation**). Sonuç `LIB-2026-101` gibi bir metin oluyor.
- **Ad ve e-posta:** `Trim()` baştaki ve sondaki boşlukları siliyor. Formda yanlışlıkla bırakılan boşluk kayda geçmiyor.
- **Tarihler:** Ödünç tarihi bugün, teslim tarihi bugün + 14 gün (K6).
- **Kopya sayısı:** `Math.Max(0, ...)` iki sayıdan büyüğünü döndürüyor. Yukarıda kopya sayısının 0'dan büyük olduğunu zaten kontrol ettik. Bu satır, K6'daki "hiçbir zaman 0'ın altına inmez" kuralının ikinci bir güvencesi.

### Sıra numarası

```csharp
private int NextSequence()
{
    var max = FirstSequence - 1;
    foreach (var loan in _loans)
    {
        var parts = loan.Id.Split('-');
        if (parts.Length == 3 && int.TryParse(parts[2], out var sequence) && sequence > max)
            max = sequence;
    }
    return max + 1;
}
```

K6, sıranın 101'den başlamasını ve sonraki kaydın en büyük sıranın 1 fazlası olmasını istiyor.

- `max` 100'den başlıyor. Hiç kayıt yoksa döngü hiçbir şey yapmıyor ve sonuç 101 oluyor.
- Her kaydın kodu `-` işaretlerinden bölünüyor: `LIB-2026-105` → `["LIB", "2026", "105"]`. Üçüncü parça sayıya çevriliyor ve en büyüğü bulunuyor.
- `int.TryParse`: Metni sayıya çevirmeyi deniyor. Çeviremezse hata fırlatmıyor, false döndürüyor. localStorage'da biçimi bozuk bir kod varsa o kayıt hesaba katılmıyor ve uygulama çökmüyor.

Kayıt sayısına bakıp "kayıt sayısı + 101" yapmak daha kısa olurdu ama yanlış olurdu. Kayıtlar silinmiyor ama ileride silinmesi gerekirse ya da localStorage'daki liste elle değiştirilirse aynı kod iki kez üretilebilirdi. En büyük sıraya bakmak, yeni kodun her zaman mevcut kodların hepsinden büyük olmasını sağlıyor.

Sıra yıldan bağımsız. 2026'da son kod `LIB-2026-130` ise 2027'deki ilk kayıt `LIB-2027-131` oluyor. K6 sıranın her yıl baştan başlamasını istemiyor ve bu yolla kodlar hiçbir zaman çakışmıyor.

## ExtendAsync

```csharp
public async Task<ActionResult> ExtendAsync(string loanId)
{
    var loan = _loans.FirstOrDefault(l => l.Id == loanId);
    if (loan is null)
        return ActionResult.Fail("Ödünç kaydı bulunamadı.");

    var today = Today;
    if (!LoanRules.CanExtend(loan, today))
    {
        var message = LoanRules.GetState(loan, today) switch
        {
            LoanState.Returned => "İade edilmiş bir kaydın süresi uzatılamaz.",
            LoanState.Overdue => "Teslim tarihi geçmiş bir kaydın süresi uzatılamaz.",
            _ => "Bu kaydın süresi daha önce uzatıldı. Süre yalnızca bir kez uzatılabilir."
        };
        return ActionResult.Fail(message);
    }

    loan.DueDate = loan.DueDate.AddDays(ExtensionDays);
    loan.IsExtended = true;

    await SaveAsync();
    return ActionResult.Ok($"Süre 7 gün uzatıldı. Yeni teslim tarihi: {loan.DueDate:dd.MM.yyyy}", loan);
}
```

Uzatılabilir mi kararını #5'te yazdığımız `LoanRules.CanExtend` veriyor (K7, K9). Kural tek yerde duruyor: `/my-loans` sayfası butonu aktif mi gösterecek diye aynı metodu kullanacak, `LibraryState` de aynı metotla işlemi kabul edip etmeyeceğine karar veriyor. Buton ile işlem birbirinden farklı karar veremiyor.

Uzatma reddedilince kullanıcıya sebebi söyleniyor. Sebebi bulmak için kaydın durumuna bakılıyor:

- **`switch` ifadesi:** Soldaki değeri sırayla her satırla karşılaştırıyor ve eşleşen satırın sağındaki değeri döndürüyor. `_` "diğer bütün durumlar" demek.
- İade edilmiş ya da gecikmiş değilse kayıt aktif demek. Aktif bir kaydın uzatılamamasının tek sebebi daha önce uzatılmış olması.

Uzatma, teslim tarihine 7 gün ekliyor. Bugüne değil, teslim tarihine. Kullanıcı süresi dolmadan 3 gün önce uzatırsa toplam süre 21 gün oluyor.

`{loan.DueDate:dd.MM.yyyy}`: İki noktadan sonraki kısım tarihin nasıl yazılacağını belirliyor. Sonuç `01.12.2026` gibi bir metin.

## ReturnAsync

```csharp
public async Task<ActionResult> ReturnAsync(string loanId)
{
    var loan = _loans.FirstOrDefault(l => l.Id == loanId);
    if (loan is null)
        return ActionResult.Fail("Ödünç kaydı bulunamadı.");

    if (loan.ReturnedAt is not null)
        return ActionResult.Fail("Bu kayıt zaten iade edildi.");

    loan.ReturnedAt = Today;

    var book = _books.FirstOrDefault(b => b.Id == loan.BookId);
    if (book is not null)
        book.AvailableCopies = Math.Min(book.TotalCopies, book.AvailableCopies + 1);

    await SaveAsync();
    return ActionResult.Ok("Kitap iade edildi.", loan);
}
```

- **K9:** `ReturnedAt` doluysa kayıt zaten iade edilmiş. İkinci iade reddediliyor. Bu kontrol olmasaydı aynı kayıt iki kez iade edilip kopya sayısı iki kez artırılabilirdi.
- **K8:** `ReturnedAt` bugün yapılıyor. `Loan` sınıfında ayrı bir "iade edildi" alanı yok. `ReturnedAt`'in dolu olması kaydın iade edildiği anlamına geliyor.
- **K8:** Kopya 1 artıyor. `Math.Min` iki sayıdan küçüğünü döndürüyor, kopya sayısı toplam kopyayı geçemiyor.

Gecikmiş bir kayıt da iade edilebiliyor. Ödev, gecikmiş kayıtlarda iadeyi engellemiyor. Engelleseydi kitap hiçbir zaman rafa dönemezdi.

`book is not null` kontrolü olağan dışı bir durum için var: Kayıt localStorage'da duruyor ama kitap `books.json`'dan çıkarılmış. Bu durumda da kayıt iade edilebiliyor, sadece kopya sayısı güncellenmiyor.

## HasActiveLoan

```csharp
public bool HasActiveLoan(string bookId)
{
    return _loans.Any(l => l.BookId == bookId && l.ReturnedAt is null);
}
```

`Any`, listede şartı sağlayan en az bir eleman varsa true döndürüyor. Şart: Kayıt bu kitaba ait ve iade edilmemiş. Gecikmiş kayıtlar da iade edilmediği için aktif sayılıyor. Kitabı geç getiren kullanıcı, kitabı iade etmeden aynı kitabı tekrar ödünç alamıyor (K4).

## Kaydetme ve OnChange

```csharp
private async Task SaveAsync()
{
    await _storage.SetAsync(LoansKey, _loans);
    await _storage.SetAsync(AvailabilityKey, _books.ToDictionary(b => b.Id, b => b.AvailableCopies));
    NotifyStateChanged();
}

private void NotifyStateChanged() => OnChange?.Invoke();
```

Her başarılı işlemden sonra iki anahtar da localStorage'a yazılıyor:

- `kutuphane.loans`: Bütün kayıtların listesi.
- `kutuphane.availability`: Kitap id'sinden kopya sayısına bir sözlük. `ToDictionary` listeyi sözlüğe çeviriyor: Birinci parametre anahtarı (kitap id'si), ikinci parametre değeri (kopya sayısı) seçiyor.

Kitapların tamamı değil, sadece kopya sayıları kaydediliyor. Kitap bilgileri (ad, yazar, ...) zaten `books.json`'da. Hepsi kaydedilseydi `books.json`'da bir kitabın adı düzeltildiğinde kullanıcı eski adı görmeye devam ederdi.

Yazma bittikten sonra `OnChange` tetikleniyor. Bu event'e abone olan bileşenler kendini yeniden çiziyor. Örneğin kitap iade edilince `/my-loans`'daki etiket "İade edildi" oluyor.

`SaveAsync` sadece işlem başarılı olduğunda çağrılıyor. Reddedilen işlemlerde hiçbir şey değişmediği için localStorage'a yazılmıyor ve `OnChange` tetiklenmiyor.

## Program.cs

```csharp
builder.Services.AddScoped<LibraryState>();
```

`LibraryState` servis kapsayıcısına kaydedildi. Bu satır issue'da yoktu ama sayfaların (#14–#16) `@inject LibraryState State` ile bu nesneyi alabilmesi için gerekiyor.

#6'daki servislerden farklı olarak burada bir interface yok, sınıfın kendisi kaydediliyor. `LibraryState`'in yerine testlerde sahtesinin verilmesine gerek yok. Testler gerçek `LibraryState`'i, onun kullandığı servislerin sahteleriyle çalıştırıyor.

`LibraryState`'in constructor'ı `IBookService`, `ILocalStorageService` ve `TimeProvider` istiyor. Üçü de #6'da kaydedildiği için kapsayıcı `LibraryState`'i oluştururken bunları kendisi buluyor.

## Testler

`LibraryStateTests.cs`'teki bütün `[Fact(Skip = Skip)]` satırları `[Fact]` yapıldı. Artık kullanılmayan `Skip` sabiti ve "testler kapalı" yorumu silindi. #7'de yazılan 19 testin hepsi geçti. Testlerin hiçbirinde değişiklik gerekmedi.

Bunlara 5 test eklendi:

| Test | Kontrol ettiği |
|---|---|
| `InitializeAsync_sadece_ilk_cagrida_yukleme_yapmali` | `InitializeAsync` iki kez çağrılınca kitaplar bir kez okunuyor. Aradaki ödünç kaydı ve kopya sayısı kaybolmuyor. |
| `Bos_storage_ile_kitaplar_json_daki_kopya_sayilariyla_gelmeli` | localStorage boşsa (uygulamanın ilk açılışı) kitaplar dosyadaki kopya sayılarıyla geliyor ve kayıt listesi boş. |
| `Basarisiz_islemde_OnChange_tetiklenmemeli` | Stokta olmayan kitabı ödünç alma denemesi reddediliyor ve `OnChange` tetiklenmiyor. |
| `Olmayan_kitap_odunc_alinamaz` | `B999` id'li kitap reddediliyor, kayıt oluşmuyor. |
| `Olmayan_kayit_uzatilamaz_ve_iade_edilemez` | Olmayan bir kod ile uzatma ve iade reddediliyor. |

İlk test için `FakeBookService`'e servisin kaç kez çağrıldığını sayan bir özellik eklendi:

```csharp
public int CallCount { get; private set; }

public Task<List<Book>> GetBooksAsync()
{
    CallCount++;
    // ...
}
```

```csharp
[Fact]
public async Task InitializeAsync_sadece_ilk_cagrida_yukleme_yapmali()
{
    var bookService = new FakeBookService(SampleBooks());
    var state = new LibraryState(bookService, new FakeLocalStorage(), new FixedTimeProvider(Today));

    await state.InitializeAsync();
    await state.BorrowAsync("B001", Form);
    await state.InitializeAsync();

    Assert.Equal(1, bookService.CallCount);
    Assert.Single(state.Loans);
    Assert.Equal(1, BookById(state, "B001").AvailableCopies);
}
```

Sadece kaydın ve kopya sayısının korunduğuna bakmak yetmezdi. Yükleme tekrar yapılsaydı da localStorage'dan aynı değerler okunacağı için o kontroller yine geçerdi. Yüklemenin gerçekten tekrar yapılmadığını `CallCount` gösteriyor.

Testler çalıştırıldı:

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:    89, Atlanan:     0, Toplam:    89
```

#7'den sonra 69 test vardı (19'u atlanıyordu). Arada #31 (BookCard ve BookList) 15 test ekledi. Bu issue'da 5 test eklendi ve atlanan 19 test açıldı. Toplam 89 testin hepsi geçti, atlanan test kalmadı. PR'da CI (`build-test`) da aynı testleri çalıştırdı ve geçti.

`LibraryState`'i henüz hiçbir sayfa kullanmıyor. Tarayıcıdaki gerçek localStorage ile çalıştığını #14 (`/books`) ve #16 (`/my-loans`) ile göreceğiz.
