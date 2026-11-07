# 46 - Ödünç Kayıtları Özeti

İlgili issue: #46 · PR: #61

> **Sonradan düzeltildi (#69):** Bu sayfadaki CSS (`repeat(3, 1fr)`) koda ilk seferde girmemişti, telefonda kutular 2+1 diziliyordu. Ayrıntılar: [[69 - Menüdeki Rozet ve Özet Kutuları|69-menu-ozet-gorunum]].

Bu sayfada "Ödünç Kayıtlarım" sayfasının üstüne eklenen üç kutuluk özeti anlatıyoruz: kaç kayıt aktif, kaç kayıt gecikmiş, kaç kayıt iade edilmiş.

Yeni dosyalar:
- `KutuphaneOdunc/Components/LoanSummary.razor` ve `.css`

Değişen dosya:
- `KutuphaneOdunc/Pages/MyLoans.razor`

Bu iş #42'ye bağlıydı. İkisi de `MyLoans.razor`'a dokunuyor ve özet, #42'deki filtreyle birlikte çalışıyor. #42 merge edildikten sonra yapıldı.

## Neden?

Kayıtlar çoğaldığında kullanıcı durumu ancak bütün kartlara tek tek bakarak anlayabiliyordu. Özet, sayfa açılır açılmaz şu soruların cevabını veriyor:
- Şu an kaç kitap bende?
- Geciktirdiğim kitap var mı?
- Şimdiye kadar kaç kitap iade ettim?

Gecikmiş kayıt varsa o kutu kırmızı oluyor ve aşağıya inmeden fark ediliyor.

## LoanSummary bileşeni

```razor
<ul class="loan-summary" aria-label="Kayıt özeti">
    <li class="summary-box active">
        <span class="count">@ActiveCount</span>
        <span class="label">Aktif</span>
    </li>
    <li class="summary-box overdue @(OverdueCount > 0 ? "highlight" : "")">
        <span class="count">@OverdueCount</span>
        <span class="label">Gecikmiş</span>
    </li>
    <li class="summary-box returned">
        <span class="count">@ReturnedCount</span>
        <span class="label">İade edilen</span>
    </li>
</ul>
```

- **`<ul>` ve `<li>`**: Üç kutu bir liste olarak yazıldı. Ekran okuyucu "Kayıt özeti, liste, 3 öğe" diye başlıyor, sonra her kutuyu "2 Aktif", "1 Gecikmiş" diye okuyor. Üç ayrı `<div>` olsaydı aralarındaki bağ anlaşılmazdı.
- **`aria-label`**: Listeye ekran okuyucunun okuyacağı bir ad veriyor. Görünen bir başlık eklemeye gerek kalmıyor.
- **`highlight` sınıfı**: Gecikmiş sayısı 0'dan büyükse kutuya ekleniyor. Kırmızı renk bu sınıfa bağlı.

```csharp
[Parameter, EditorRequired]
public IReadOnlyList<Loan> Loans { get; set; } = Array.Empty<Loan>();

[Parameter, EditorRequired]
public DateTime Today { get; set; }

private int ActiveCount => Count(LoanState.Active);
private int OverdueCount => Count(LoanState.Overdue);
private int ReturnedCount => Count(LoanState.Returned);

private int Count(LoanState state) => Loans.Count(l => LoanRules.GetState(l, Today) == state);
```

- **Parametreler:** Bileşen kayıtları kendisi yüklemiyor, `LibraryState`'i hiç tanımıyor. Sayılacak kayıt listesini ve bugünün tarihini parametre olarak alıyor. Bu sayede:
  - Sayfa ona istediği listeyi verebiliyor (aşağıda filtre bölümünde anlatılıyor).
  - Testlerde servis kurmaya gerek kalmıyor. Bileşen elle hazırlanmış kayıtlarla çiziliyor.
- **`EditorRequired`**: Bu parametre verilmeden bileşen kullanılırsa Visual Studio uyarı veriyor. `LoanStatus`'ta da aynı şekilde kullanılmıştı (#13).
- **`IReadOnlyList<Loan>`**: Bileşenin listeyi sadece okuyacağını, değiştirmeyeceğini belirtiyor.
- **Sayım:** `Count(...)` LINQ'in koşula uyan elemanları sayan metodu. Her kaydın durumu `LoanRules.GetState` ile bulunuyor. Kayıt kartlarındaki "Aktif", "Gecikmiş" ve "İade edildi" etiketleri de aynı metotla hesaplanıyor. Özet ile kartlar hiçbir zaman birbirini tutmayan sayılar göstermiyor.
  - Son teslim günündeki kayıt aktif sayılıyor.
  - Süresi geçmiş ama iade edilmiş kayıt "iade edilen" sayılıyor, gecikmiş değil.
  - Bu kurallar #5'te `GetState` için yazılmıştı.
- **`Today` parametre:** Bileşen bugünü kendisi `DateTime.Now` ile almıyor, sayfadan alıyor. Sayfa da bugünü `TimeProvider`'dan alıyor. Testlerde tarih sabitlenebiliyor; kartlar ve özet aynı "bugün"e göre hesaplanıyor.

## Sayfada kullanılması

`MyLoans.razor`'da özet, kayıt bölümlerinin hemen üstüne geldi:

```razor
else
{
    @* Özet, filtre uygulanmış listeyi sayar: "Sadece benim kayıtlarım" seçiliyse sadece onlar. *@
    <LoanSummary Loans="VisibleLoans" Today="Today" />

    <section class="loan-section current" aria-labelledby="current-heading">
```

**Filtreyle ilişkisi:** Özete `Library.Loans` değil, #42'deki `VisibleLoans` veriliyor. "Sadece benim kayıtlarım" seçiliyse özet de sadece o e-postayla alınmış kayıtları sayıyor. Sayfadaki kartlar ile üstteki sayılar her zaman aynı listeye ait oluyor.

**Ne zaman görünmüyor?** Özet, `VisibleLoans` boş değilse çizilen `else` bloğunun içinde duruyor. Bu yüzden iki durumda görünmüyor:
- Hiç kayıt yokken: "Henüz ödünç kaydınız yok." mesajı var.
- Filtre sonrasında kayıt kalmayınca: "Bu e-postayla alınmış kayıt yok." mesajı var.

Bu durumlarda üç tane "0" göstermek mesajın söylediğini tekrar ederdi.

**Güncellenme:** Uzatma ya da iade yapılınca sayfa yeniden çiziliyor ve `VisibleLoans` yeniden hesaplanıyor. Özet de yeni listeyle yeniden çiziliyor; ayrı bir güncelleme kodu gerekmedi. Örneğin gecikmiş bir kayıt iade edilince "Gecikmiş" 1'den 0'a düşüyor, kutunun kırmızısı gidiyor ve "İade edilen" bir artıyor.

## Tasarım (scoped CSS)

```css
.loan-summary {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 0.75rem;
    ...
}

@media (max-width: 359.98px) {
    .loan-summary {
        grid-template-columns: 1fr;
    }
}
```

- **`display: grid` ve `repeat(3, 1fr)`**: Kutular üç eşit sütuna diziliyor. `1fr` "kalan genişliğin bir payı" demek; üç kutu da aynı genişlikte.
- **Dar ekran:** Yaygın telefon genişliklerinde (360–430 piksel) üç kutu yan yana sığıyor. Daha dar ekranlarda sütun sayısı bire iniyor ve kutular alt alta diziliyor. "İade edilen" gibi uzun bir etiket kutuya sığmazsa kutunun içinde iki satıra bölünüyor, kutu taşmıyor.
- **Kutular:** Beyaz zemin, ince gri kenarlık, yuvarlak köşe. Kayıt kartlarıyla (#13) aynı görünüm. Sayı büyük ve kalın, altındaki etiket soluk renkte.
- **Vurgu:** `highlight` sınıfı olan kutunun zemini açık kırmızı, kenarlığı, sayısı ve etiketi kırmızı (`--renk-tehlike`). Kayıt kartındaki "Gecikmiş" etiketiyle aynı renkler.

## Testler

`KutuphaneOdunc.Tests/Components/LoanSummaryTests.cs` dosyasında 5 bUnit testi var. Testlerde "bugün" 10 Kasım 2026 olarak sabit; kayıtlar bu tarihe göre hazırlanıyor:

```csharp
var cut = Ciz(
    Kayit("LIB-2026-101", teslim: Bugun.AddDays(5)),
    Kayit("LIB-2026-102", teslim: Bugun),                    // son gün: hâlâ aktif
    Kayit("LIB-2026-103", teslim: Bugun.AddDays(-2)),        // gecikmiş
    Kayit("LIB-2026-104", teslim: Bugun.AddDays(-4), iade: Bugun.AddDays(-6)),
    Kayit("LIB-2026-105", teslim: Bugun.AddDays(-1), iade: Bugun)); // süresi geçmiş ama iade edilmiş
```

| Test | Ne kontrol ediyor |
|---|---|
| `Karisik_kayitlarla_uc_sayi_dogru_olmali` | Yukarıdaki beş kayıtta Aktif 2, Gecikmiş 1, İade edilen 2. Son gündeki kayıt aktif, süresi geçmiş ama iade edilmiş kayıt iade edilen sayılıyor |
| `Kayit_yokken_uc_sayi_da_sifir_olmali` | Boş listede üç sayı da 0 |
| `Gecikmis_kayit_varsa_kutu_vurgulu_olmali` | Gecikmiş kayıt varken kutuda `highlight` sınıfı var |
| `Gecikmis_kayit_yoksa_kutu_vurgusuz_olmali` | Gecikmiş kayıt yokken `highlight` sınıfı yok |
| `Kutu_etiketleri_dogru_olmali` | Etiketler sırasıyla "Aktif", "Gecikmiş", "İade edilen"; listenin ekran okuyucu adı "Kayıt özeti" |

`MyLoansPageTests`'e 3 test eklendi:

| Test | Ne kontrol ediyor |
|---|---|
| `Kayit_yokken_ozet_gorunmemeli` | Hiç kayıt yokken özet yok |
| `Ozet_kayit_sayilarini_gostermeli_ve_iadeden_sonra_guncellenmeli` | Bir aktif ve bir gecikmiş kayıtla özet 1/1/0 ve Gecikmiş kutusu kırmızı. Gecikmiş kayıt iade edilince özet 1/0/1 oluyor ve kırmızı vurgu gidiyor |
| `Ozet_filtre_uygulanmis_listeyi_saymali` | İki farklı kişinin kaydında özet 1/1/0. "Sadece benim kayıtlarım"a basınca sadece profildeki e-postanın kaydı sayılıyor: 1/0/0 |

Sayfa testinde üç sayı tek seferde bir **tuple** olarak karşılaştırılıyor:

```csharp
private static (string Aktif, string Gecikmis, string Iade) Ozet(IRenderedComponent<MyLoans> cut) =>
    (cut.Find(".loan-summary .active .count").TextContent,
     cut.Find(".loan-summary .overdue .count").TextContent,
     cut.Find(".loan-summary .returned .count").TextContent);

Assert.Equal(("1", "0", "1"), Ozet(cut));
```

Tuple, birden fazla değeri ayrı bir sınıf yazmadan tek bir değer gibi taşımayı sağlıyor. Test başarısız olursa hata mesajı üç sayıyı birden gösteriyor, hangisinin tutmadığı hemen görünüyor.

Uçtan uca testlere (`OduncKayitlariTestleri`) 1 test eklendi. Test iki kitap ödünç alıyor ve özetin 2/0/0 olduğunu kontrol ediyor. Sonra kitaplardan birini iade edip özetin 1/0/1 olduğunu kontrol ediyor.

```powershell
dotnet test KutuphaneOdunc.Tests
dotnet test KutuphaneOdunc.E2ETests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   219, Atlanan:     0, Toplam:   219, Süre: 396 ms
Başarılı!  - Başarısız:     0, Başarılı:    41, Atlanan:     0, Toplam:    41, Süre: 52 s
```
