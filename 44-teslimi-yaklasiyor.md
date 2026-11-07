# 44 - "Teslimi Yaklaşıyor" Etiketi

İlgili issue: #44 · PR: #60

Bu sayfada, teslimine az kalan ödünç kayıtlarının kartında çıkan turuncu "Teslimi yaklaşıyor" etiketini anlatıyoruz.

Değişen dosyalar:
- `KutuphaneOdunc.Models/LoanRules.cs`
- `KutuphaneOdunc/Components/LoanStatus.razor` ve `.css`

## Neden?

#13'teki kayıt kartı üç durumu gösteriyordu: yeşil "Aktif", kırmızı "Gecikmiş" ve gri "İade edildi". Teslimine 14 gün kalan bir kayıtla yarın teslim edilmesi gereken bir kayıt aynı yeşil etiketle görünüyordu. Kullanıcı gecikmeyi ancak kayıt kırmızıya döndüğünde, yani iş işten geçtikten sonra fark ediyordu.

Yeni etiket kullanıcıyı gecikmeden önce uyarıyor. Teslime 3 gün ya da daha az kalınca "Aktif" etiketinin yanında turuncu bir "Teslimi yaklaşıyor" etiketi çıkıyor ve kalan gün yazısı da turuncu oluyor.

## Kural: LoanRules.IsDueSoon

Kural, ödünç kurallarının toplandığı `LoanRules` sınıfına eklendi (#5):

```csharp
// "Teslimi yaklaşıyor" için kalan gün sınırı.
public const int DueSoonDays = 3;

// Aktif kayıtta teslime 3 gün ya da daha az kaldıysa true. Son teslim günü de dahil (0 gün kaldı).
// Gecikmiş ve iade edilmiş kayıtlar yaklaşan sayılmaz; LoanState'e yeni bir durum eklenmez.
public static bool IsDueSoon(Loan loan, DateTime today)
{
    return GetState(loan, today) == LoanState.Active && RemainingDays(loan, today) <= DueSoonDays;
}
```

Yeni metot, sınıftaki iki eski metodu birleştiriyor:
- **`GetState`**: Kaydın durumunu veriyor: `Active`, `Overdue` ya da `Returned`. Sadece `Active` kayıtlar yaklaşan sayılıyor. Gecikmiş bir kaydın zaten kırmızı etiketi var. İade edilmiş bir kayıtta ise yaklaşan bir teslim yok.
- **`RemainingDays`**: Son teslim tarihine kaç gün kaldığını veriyor. Saat dikkate alınmıyor, sadece tarih. Son teslim gününde 0 dönüyor. Kayıt o gün hâlâ aktif olduğu için 0 da "yaklaşıyor" sayılıyor.

| Teslime kalan | Durum | `IsDueSoon` |
|---|---|---|
| 4 gün ve üstü | Aktif | `false` |
| 3, 2, 1 gün | Aktif | `true` |
| 0 gün (son gün) | Aktif | `true` |
| Son gün geçti | Gecikmiş | `false` |
| İade edildi | İade edildi | `false` |

- **`const int DueSoonDays = 3`**: Sınır sayısı kodun içine gömülmek yerine adı olan bir sabit yapıldı. Sınır değişirse tek bir yerden değişiyor ve kodu okuyan "3 ne?" diye sormuyor.

**Neden `LoanState`'e yeni bir değer eklenmedi?** `LoanState` enum'unda `DueSoon` diye dördüncü bir durum açmak da mümkündü. Ama "teslimi yaklaşıyor" ayrı bir durum değil, aktif bir kaydın ek bir özelliği. Kayıt yaklaşırken de aktif, uzatılabiliyor ve iade edilebiliyor.
- Yeni bir durum açılsaydı `GetState`'e bakan her yerin değişmesi gerekirdi: K7 uzatma kuralı (`CanExtend` "sadece Active ise uzatılabilir" diyor), etiket metinleri, sayfadaki güncel/geçmiş ayrımı.
- Mevcut durum testlerinin bir kısmı da bozulurdu.

Ayrı bir metot olması, ödevin istediği kuralları hiç değiştirmeden üzerine bilgi eklemeyi sağlıyor.

## Kayıt kartında gösterilmesi

`LoanStatus.razor`'da etiket "Aktif" etiketinin hemen yanına geldi:

```razor
<span class="badge-state">@StateText</span>
@if (IsDueSoon)
{
    <span class="badge-due-soon">Teslimi yaklaşıyor</span>
}
```

```csharp
private bool IsDueSoon => LoanRules.IsDueSoon(Loan, Today);
```

Bileşen kuralı kendisi hesaplamıyor, `LoanRules`'a soruyor. `State`, `RemainingDays` ve `CanExtend` da aynı şekilde yazılmıştı. Kural tek yerde duruyor; bileşen sadece sonucu gösteriyor.

Kartın kendisine de bir sınıf eklendi:

```razor
<article class="loan-status @StateClass @(IsDueSoon ? "due-soon" : "")" aria-labelledby="@TitleId">
```

- **`@(... ? ... : ...)`**: **Koşul operatörü**. Koşul doğruysa ilk değeri, değilse ikincisini veriyor. Kayıt yaklaşıyorsa karta `due-soon` sınıfı ekleniyor, değilse hiçbir şey eklenmiyor.
- **Neden ayrı sınıf?** CSS bu sınıf sayesinde kalan gün yazısını turuncuya boyayabiliyor. Gecikmiş kayıtta `overdue` sınıfıyla kırmızı yapılan şeyin aynısı.

Kalan gün yazısı da değişti:

```csharp
private string RemainingText =>
    State == LoanState.Overdue ? $"{-RemainingDays} gün gecikti"
    : RemainingDays == 0 ? "Bugün son gün"
    : IsDueSoon ? $"{RemainingDays} gün kaldı"
    : $"{RemainingDays} gün";
```

| Kalan | Yazı |
|---|---|
| 14 gün | 14 gün |
| 4 gün | 4 gün |
| 3 gün | 3 gün kaldı |
| 1 gün | 1 gün kaldı |
| 0 gün | Bugün son gün |
| 3 gün geçti | 3 gün gecikti |

"kaldı" kelimesi sadece yaklaşan kayıtlarda ekleniyor. Böylece normal kayıtlarda yazı #13'teki gibi kalıyor; "14 gün" yazısına bakan mevcut testler ve uçtan uca testler değişmedi.

## Tasarım (scoped CSS)

```css
.badge-due-soon {
    color: var(--renk-uyari);
    background-color: #FDF1E0;
}

.due-soon .remaining {
    font-weight: 600;
    color: var(--renk-uyari);
}
```

- **Renk:** Uyarı rengi `--renk-uyari` (#9A5B00) #9'da `app.css`'te tanımlanmıştı ve ilk kez burada kullanılıyor. Koyu bir turuncu; etiketin zemini açık bir turuncu (#FDF1E0). Diğer etiketlerde de aynı düzen var: koyu yazı rengi, aynı rengin açık bir tonu zemin.
- **Görünüm:** Etiket, diğer etiketlerle aynı hap şeklinde. `.badge-state` ve `.badge-extended` kuralına `.badge-due-soon` de eklendi; boşluk, yazı boyutu ve yuvarlak köşe ortak.
- **Renk tek başına değil:** Kayıt sadece renkle işaretlenmiyor, etiketin kendisi "Teslimi yaklaşıyor" diye yazıyor, kalan gün yazısında da "kaldı" kelimesi var. Turuncuyu ayırt edemeyen biri de durumu anlıyor.

## Testler

`KutuphaneOdunc.Tests/Models/LoanRulesTests.cs` dosyasına 6 test eklendi:

```csharp
[Theory]
[InlineData(4, false)]
[InlineData(3, true)]
[InlineData(1, true)]
[InlineData(0, true)]
public void Teslime_3_gun_ya_da_daha_az_kalinca_yaklasiyor_olmali(int kalanGun, bool beklenen)
{
    Assert.Equal(beklenen, LoanRules.IsDueSoon(NewLoan(), DueDate.AddDays(-kalanGun)));
}
```

`[Theory]` ve `[InlineData]` aynı testi farklı değerlerle çalıştırıyor. Bu test 4 kez çalışıyor: 4 gün kala yaklaşmıyor, 3 ve 1 gün kala yaklaşıyor, son gün yaklaşıyor. "Bugün" değeri son teslim tarihinden geriye sayılarak bulunuyor (`DueDate.AddDays(-kalanGun)`).

| Test | Ne kontrol ediyor |
|---|---|
| `Teslime_3_gun_ya_da_daha_az_kalinca_yaklasiyor_olmali` (4 kez) | Sınırın iki yanı: 4 gün `false`; 3 gün, 1 gün ve son gün `true` |
| `Gecikmis_kayit_yaklasiyor_sayilmamali` | Son günden bir gün sonra `false` |
| `Iade_edilmis_kayit_yaklasiyor_sayilmamali` | Teslime 1 gün kalmış ama iade edilmiş kayıtta `false` |

`KutuphaneOdunc.Tests/Components/LoanStatusTests.cs` dosyasına 5 bUnit testi eklendi:

| Test | Ne kontrol ediyor |
|---|---|
| `Teslimi_yaklasan_kayitta_etiket_ve_kalan_gun_yazisi_gorunmeli` (3 kez) | 3 gün, 1 gün ve son gün için "Aktif" etiketi duruyor, yanında "Teslimi yaklaşıyor" var, kartta `due-soon` sınıfı var ve kalan gün "3 gün kaldı", "1 gün kaldı", "Bugün son gün" yazıyor |
| `Teslimine_4_gun_kalan_kayitta_yaklasiyor_etiketi_gorunmemeli` | 4 gün kala etiket ve sınıf yok, yazı "4 gün" |
| `Gecikmis_ve_iade_edilmis_kayitta_yaklasiyor_etiketi_gorunmemeli` | Gecikmiş ve iade edilmiş kayıtlarda etiket yok |

Mevcut durum testlerinin hiçbiri değişmedi. "Aktif", "Gecikmiş", "İade edildi", "Bugün son gün" ve "5 gün" testleri olduğu gibi geçiyor.

Uçtan uca testlere (`OduncKayitlariTestleri`) 1 test eklendi. Test bir kitabı ödünç alıyor, localStorage'da teslim tarihini 2 gün sonraya çekiyor ve "Ödünç Kayıtlarım" sayfasında "Aktif" ile "Teslimi yaklaşıyor" etiketlerinin ve "2 gün kaldı" yazısının göründüğünü kontrol ediyor. Teslim tarihinin değiştirilmesi, #18'deki gecikmiş kayıt testindeki yöntemle aynı.

```powershell
dotnet test KutuphaneOdunc.Tests
dotnet test KutuphaneOdunc.E2ETests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   197, Atlanan:     0, Toplam:   197, Süre: 399 ms
Başarılı!  - Başarısız:     0, Başarılı:    40, Atlanan:     0, Toplam:    40, Süre: 53 s
```

Bu iş #43 ile aynı anda, ayrı bir branch'te yapıldı. #43'ün testleri bu branch'te olmadığı için sayılar ondan düşük.
