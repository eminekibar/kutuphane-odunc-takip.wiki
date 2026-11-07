# 5 - Modeller ve Doğrulama

İlgili issue: #5 · PR: #27

Bu sayfada uygulamanın veri sınıflarını, ödünç alma formunun doğrulama kurallarını ve ödünç kayıtlarının durumunu hesaplayan `LoanRules` sınıfını anlatıyoruz. Bütün dosyalar `KutuphaneOdunc.Models` projesinde duruyor.

`KutuphaneOdunc.Models` bir **class library**, yani kendi başına çalışmayan, sadece sınıf barındıran bir proje. Modelleri Blazor uygulamasından ayrı tutmamızın sebebi, test projesinin bu sınıfları tarayıcıya ya da Blazor'a ihtiyaç duymadan kullanabilmesi.

## Book ve Loan

İki sınıf da ödev metnindeki veri modeliyle birebir aynı.

```csharp
public class Book
{
    public string Id { get; set; } = "";
    public string Title { get; set; } = "";
    public string Author { get; set; } = "";
    public string Category { get; set; } = "";
    public string Publisher { get; set; } = "";
    public int PublicationYear { get; set; }
    public string? CoverUrl { get; set; }
    public int TotalCopies { get; set; }
    public int AvailableCopies { get; set; }
}
```

`Book`, `books.json`'daki bir kitabın karşılığı. JSON'daki `title` alanı C#'taki `Title` özelliğine, `totalCopies` alanı `TotalCopies` özelliğine denk geliyor. JSON okunurken bu eşleştirme kendiliğinden yapılacak (#6).

- `= ""`: Metin alanlarına başlangıç değeri olarak boş metin veriyor. Proje `Nullable` açık derleniyor. Bu ayar açıkken başlangıç değeri olmayan bir `string` alanı için derleyici "bu alan null kalabilir" uyarısı veriyor.
- `string?`: Soru işareti, alanın boş (`null`) olabileceğini söylüyor. Kapak görseli olmayan bir kitap olabileceği için `CoverUrl` böyle tanımlı.

```csharp
public class Loan
{
    public string Id { get; set; } = "";
    public string BookId { get; set; } = "";
    public string BorrowerName { get; set; } = "";
    public string Email { get; set; } = "";
    public DateTime BorrowDate { get; set; }
    public DateTime DueDate { get; set; }
    public DateTime? ReturnedAt { get; set; }
    public bool IsExtended { get; set; }
}
```

`Loan` bir ödünç kaydı. `Id` alanında `LIB-2026-101` gibi bir ödünç kodu tutulacak (K6).

- `BookId`: Kaydın hangi kitaba ait olduğu. Kitabın kendisi değil, sadece id'si tutuluyor. Kitap bilgisi gerektiğinde bu id ile kitap listesinden bulunuyor.
- `ReturnedAt`: İade tarihi. `DateTime?` olduğu için boş olabiliyor. Boşsa kitap henüz iade edilmemiş demek. Bu yüzden ayrı bir "iade edildi mi" alanına ihtiyaç yok.
- `IsExtended`: Sürenin daha önce uzatılıp uzatılmadığı. K7'deki "yalnızca bir kez" kuralı bu alana bakıyor.

## BorrowFormModel

Ödünç alma formunun (#12) arkasındaki sınıf. Formdaki her kutu bu sınıfın bir alanına bağlanacak.

```csharp
using System.ComponentModel.DataAnnotations;

public class BorrowFormModel
{
    [Required(ErrorMessage = "Ad soyad zorunludur.")]
    [StringLength(60, MinimumLength = 3, ErrorMessage = "Ad soyad 3 ile 60 karakter arasında olmalıdır.")]
    public string FullName { get; set; } = "";

    [Required(ErrorMessage = "E-posta zorunludur.")]
    [EmailAddress(ErrorMessage = "Geçerli bir e-posta adresi girin.")]
    public string Email { get; set; } = "";
}
```

Köşeli parantez içindeki ifadeler **öznitelik (attribute)**. Bir alanın üstüne yazılıyor ve o alan hakkında ek bilgi veriyor. Buradakiler `System.ComponentModel.DataAnnotations` kütüphanesinden geliyor ve **doğrulama kuralı** tanımlıyor. Bu kütüphane .NET'in içinde hazır geliyor, ek paket kurmak gerekmiyor.

- `[Required]`: Alan boş bırakılamaz. Sadece boşluklardan oluşan bir metin de (`"   "`) boş sayılıyor.
- `[StringLength(60, MinimumLength = 3)]`: Metin en az 3, en fazla 60 karakter olabilir. 3 karakterden kısa bir ad soyad büyük ihtimalle yanlış girilmiştir. 60 karakter de iki-üç isim ve soyisim için yeterli.
- `[EmailAddress]`: Metin e-posta biçiminde olmalı.
- `ErrorMessage`: Kural bozulduğunda gösterilecek mesaj. Verilmezse .NET İngilizce bir mesaj gösteriyor (ör. *The FullName field is required.*). Arayüz Türkçe olduğu için hepsine Türkçe mesaj yazdık.

Formda `DataAnnotationsValidator` bileşeni kullanılınca Blazor bu öznitelikleri okuyacak, hatalı alanın altında `ValidationMessage` ile bu mesajları gösterecek (K5). Kuralları formun içine değil modele yazmamızın sebebi bu: Kural tek yerde duruyor ve hem form hem testler aynı kuralı kullanıyor.

`[EmailAddress]` kontrolü basit tutulmuş bir kontrol. Metinde tek bir `@` olmasına, `@`'in başta ya da sonda olmamasına bakıyor. Yani `ayse@ornek` geçerli sayılıyor. Adresin gerçekten var olup olmadığını kontrol etmiyor. Bu uygulama için yeterli.

## LoanState

```csharp
public enum LoanState
{
    Active,
    Overdue,
    Returned
}
```

**Enum**, değeri belirli seçeneklerden biri olabilen bir tür. Bir kaydın durumu bu üçünden biri: Aktif, Gecikmiş, İade edildi. `/my-loans` sayfasındaki renkli etiketler (K10) bu değere göre seçilecek.

Durumu `"Aktif"` gibi bir metin olarak tutmak da mümkündü. Enum kullanınca yanlış yazılmış bir değer (ör. `"Aktf"`) derleme sırasında hata veriyor. Metinde bu hata ancak uygulama çalışırken fark edilirdi.

Durum `Loan` sınıfında saklanmıyor, her seferinde hesaplanıyor. Aktif bir kayıt, hiçbir şey yapılmadan bir gün sonra gecikmiş hale gelebiliyor. Durum saklansaydı her gün güncellenmesi gerekirdi.

## LoanRules

Bir kaydın durumunu, kalan gününü ve uzatılıp uzatılamayacağını hesaplayan sınıf.

Sınıf `static`. Yani nesnesi oluşturulmuyor, metotları doğrudan `LoanRules.GetState(...)` şeklinde çağrılıyor. Sınıf hiçbir veri tutmuyor. Aldığı kayda ve tarihe bakıp bir sonuç döndürüyor. Aynı girdiye her zaman aynı sonucu veriyor.

Bütün metotlar bugünün tarihini `today` parametresi olarak alıyor, `DateTime.Now`'u kendi içinde okumuyor. Böylece testlerde "bugün 20 Kasım olsaydı" gibi istediğimiz tarihi verebiliyoruz. Uygulamada bu tarih `TimeProvider` üzerinden gelecek (#8).

### GetState

```csharp
public static LoanState GetState(Loan loan, DateTime today)
{
    if (loan.ReturnedAt is not null)
        return LoanState.Returned;

    return today.Date > loan.DueDate.Date ? LoanState.Overdue : LoanState.Active;
}
```

- Kayıt iade edilmişse, süresi geçmiş olsa bile durum **İade edildi**.
- İade edilmemişse ve bugün son teslim gününden sonraysa durum **Gecikmiş**.
- Diğer durumlarda **Aktif**.

`.Date`, tarihin saat kısmını atıp sadece günü bırakıyor. Teslim tarihi 15 Kasım ise 15 Kasım saat 23:00'te de kayıt hâlâ aktif. Kitap son teslim günü getirilebiliyor, gecikme ertesi gün başlıyor.

### RemainingDays

```csharp
public static int RemainingDays(Loan loan, DateTime today)
{
    if (loan.ReturnedAt is not null)
        return 0;

    return (loan.DueDate.Date - today.Date).Days;
}
```

İki tarihin farkı alınıyor ve gün olarak döndürülüyor. Ödünç alındığı gün sonuç 14, son teslim günü 0 oluyor. Süresi geçmiş kayıtta sonuç negatif çıkıyor: -3, "3 gün gecikti" demek. Bunu ekranda nasıl yazacağımıza `LoanStatus` bileşeninde (#13) karar vereceğiz. İade edilmiş bir kayıtta kalan günün bir anlamı olmadığı için 0 dönüyor.

### CanExtend

```csharp
public static bool CanExtend(Loan loan, DateTime today)
{
    return GetState(loan, today) == LoanState.Active && !loan.IsExtended;
}
```

K7 ve K9'u tek satırda topluyor: Kayıt aktifse ve daha önce uzatılmamışsa uzatılabilir.

- İade edilmiş kayıt **İade edildi** durumunda olduğu için uzatılamıyor (K9).
- Süresi geçmiş kayıt **Gecikmiş** durumunda olduğu için uzatılamıyor (K7).
- Daha önce uzatılmış kayıtta `IsExtended` true olduğu için uzatılamıyor (K7).

Son teslim günü kayıt hâlâ aktif olduğu için o gün uzatma yapılabiliyor. Bu metot sadece "uzatılabilir mi" sorusunu cevaplıyor. Uzatmanın kendisini (teslim tarihine 7 gün eklemek, `IsExtended`'i true yapmak) `LibraryState` yapacak (#8). `/my-loans` sayfası da "Süreyi Uzat" butonunu aktif mi pasif mi göstereceğine bu metotla karar verecek.

## Testler

Testler `KutuphaneOdunc.Tests\Models\` klasöründe, iki dosyada. İkisi de **xUnit** ile yazıldı. xUnit bir test kütüphanesi: `[Fact]` ile işaretlenen her metot bir test. `[Theory]` ile işaretlenen metot, `[InlineData]` satırlarındaki her değer için ayrı ayrı çalışıyor. Böylece aynı testi farklı girdilerle tekrar yazmak gerekmiyor.

### BorrowFormModelTests

Formu arayüz olmadan doğrulamak için .NET'in `Validator.TryValidateObject` metodunu kullandık. Bu metot bir nesnenin özniteliklerini okuyup kuralları kontrol ediyor. Blazor'daki `DataAnnotationsValidator` da arka planda aynı öznitelikleri kullanıyor.

```csharp
private static List<ValidationResult> Validate(BorrowFormModel model)
{
    var results = new List<ValidationResult>();
    Validator.TryValidateObject(model, new ValidationContext(model), results, validateAllProperties: true);
    return results;
}
```

- `results`: Bulunan hatalar bu listeye yazılıyor. Her hatada mesaj ve hatanın hangi alanda olduğu (`MemberNames`) var.
- `validateAllProperties: true`: Bu verilmezse metot sadece `[Required]` kurallarına bakıyor, `[StringLength]` ve `[EmailAddress]` kurallarını atlıyor. Bu parametre unutulursa kısa ad testleri yanlışlıkla geçmiş gibi görünürdü.

Örnek bir test:

```csharp
[Theory]
[InlineData("ayseornek.com")]
[InlineData("ayse@")]
[InlineData("@ornek.com")]
public void Hatali_e_posta_kabul_edilmemeli(string email)
{
    var model = new BorrowFormModel { FullName = "Ayşe Yılmaz", Email = email };

    var errors = ErrorsFor(Validate(model), nameof(BorrowFormModel.Email));

    Assert.Contains("Geçerli bir e-posta adresi girin.", errors);
}
```

`ErrorsFor`, sonuçlar arasından sadece istenen alana ait hata mesajlarını seçiyor. Test hem hatanın doğru alanda çıktığını hem de mesajın Türkçe olduğunu kontrol ediyor. `nameof(BorrowFormModel.Email)` sonuç olarak `"Email"` metnini veriyor. Alanın adı ileride değişirse derleyici burayı da hata olarak gösteriyor.

Denenen durumlar:

| Test | Girdi | Beklenen |
|---|---|---|
| `Gecerli_form_hatasiz_olmali` | `Ayşe Yılmaz`, `ayse@ornek.com` | Hata yok |
| `Bos_ad_soyad_kabul_edilmemeli` | `""` ve `"   "` | Ad soyad zorunludur. |
| `Uc_karakterden_kisa_ad_soyad_kabul_edilmemeli` | `Al` | 3 ile 60 karakter... |
| `Altmis_karakterden_uzun_ad_soyad_kabul_edilmemeli` | 61 karakter | 3 ile 60 karakter... |
| `Sinir_uzunluktaki_ad_soyad_kabul_edilmeli` | 3 ve 60 karakter | Hata yok |
| `Bos_e_posta_kabul_edilmemeli` | `""` | E-posta zorunludur. |
| `Hatali_e_posta_kabul_edilmemeli` | `ayseornek.com`, `ayse@`, `@ornek.com` | Geçerli bir e-posta adresi girin. |

3 ve 60 karakterlik sınır değerleri ayrıca denedik. "En az 3" ile "3'ten fazla" karıştırılırsa hata tam bu sınırlarda çıkıyor.

### LoanRulesTests

Bütün testler sabit bir kayıtla çalışıyor: 1 Kasım 2026'da ödünç alınmış, son teslim tarihi 15 Kasım 2026 (14 gün sonrası). Testler bugünün tarihine bağlı olmadığı için hangi gün çalıştırılırsa çalıştırılsın aynı sonucu veriyor.

```csharp
private static readonly DateTime BorrowDate = new(2026, 11, 1);
private static readonly DateTime DueDate = new(2026, 11, 15);

private static Loan NewLoan(DateTime? returnedAt = null, bool isExtended = false) => new()
{
    Id = "LIB-2026-101",
    BookId = "B001",
    BorrowDate = BorrowDate,
    DueDate = DueDate,
    ReturnedAt = returnedAt,
    IsExtended = isExtended
    // ...
};
```

`NewLoan` her testte yeni bir kayıt oluşturuyor. Varsayılan olarak kayıt iade edilmemiş ve uzatılmamış. Bir test iade edilmiş kayıt istiyorsa `NewLoan(returnedAt: ...)` diye çağırıyor.

| Metot | Test | "Bugün" | Beklenen |
|---|---|---|---|
| `GetState` | `Suresi_gecmemis_kayit_aktif_olmali` | 10 Kasım | Aktif |
| | `Son_teslim_gunundeki_kayit_hala_aktif_olmali` | 15 Kasım | Aktif |
| | `Son_teslim_gununun_aksami_da_aktif_olmali` | 15 Kasım 23:00 | Aktif |
| | `Son_teslim_gununden_sonra_kayit_gecikmis_olmali` | 16 Kasım | Gecikmiş |
| | `Iade_edilmis_kayit_suresi_gecse_de_iade_edildi_olmali` | 25 Kasım, iade 20 Kasım | İade edildi |
| `RemainingDays` | `Odunc_gunu_kalan_gun_14_olmali` | 1 Kasım | 14 |
| | `Son_teslim_gunu_kalan_gun_0_olmali` | 15 Kasım | 0 |
| | `Gecikmis_kayitta_kalan_gun_negatif_olmali` | 18 Kasım | -3 |
| | `Kalan_gun_hesabinda_saat_dikkate_alinmamali` | 10 Kasım 22:30 | 5 |
| | `Iade_edilmis_kayitta_kalan_gun_0_olmali` | 8 Kasım, iade 5 Kasım | 0 |
| `CanExtend` | `Aktif_ve_uzatilmamis_kayit_uzatilabilmeli` | 10 Kasım | Evet |
| | `Son_teslim_gunu_kayit_uzatilabilmeli` | 15 Kasım | Evet |
| | `Daha_once_uzatilmis_kayit_tekrar_uzatilamaz` | 10 Kasım, uzatılmış | Hayır (K7) |
| | `Suresi_gecmis_kayit_uzatilamaz` | 16 Kasım | Hayır (K7) |
| | `Iade_edilmis_kayit_uzatilamaz` | 8 Kasım, iade 5 Kasım | Hayır (K9) |

Testler çalıştırıldı:

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:    40, Atlanan:     0, Toplam:    40
```

#4'e kadar 14 test vardı. Form için 11, `LoanRules` için 15 test eklendi, toplam 40. `[Theory]` testlerinde her `[InlineData]` satırı ayrı bir test olarak sayılıyor. PR'da CI (`build-test`) da aynı testleri çalıştırdı ve geçti.
