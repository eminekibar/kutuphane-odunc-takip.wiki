# 42 - Ödünç Kayıtlarında Kişi Bilgisi ve "Sadece Benim Kayıtlarım" Filtresi

İlgili issue: #42 · PR: #57

Bu sayfada ödünç kayıtları sayfasına eklenen iki şeyi anlatıyoruz:
- Her kayıt kartında kitabı kimin ödünç aldığı görünüyor.
- Profil kaydedilmişse kayıtlar profildeki e-postaya göre süzülebiliyor.

Değişen dosyalar:
- `KutuphaneOdunc/Components/LoanStatus.razor` ve `.css`
- `KutuphaneOdunc/Pages/MyLoans.razor` ve `.css`

Bu iş #39'daki profile dayanıyor.

## Neden?

Uygulamada giriş sistemi yok. Aynı tarayıcıdan farklı adlarla ödünç alınabiliyor, örneğin bir aile bilgisayarında iki kişi. Önceden "Ödünç Kayıtlarım" sayfasında bütün kayıtlar aynı görünüyordu ve hangisinin kime ait olduğu anlaşılmıyordu. Ödünç alırken girilen ad ve e-posta zaten kaydın içinde tutuluyordu (`Loan.BorrowerName`, `Loan.Email`), sadece ekranda gösterilmiyordu.

Ödevin K4 kuralı ("aynı kullanıcı aynı kitabı aktif olarak ikinci kez ödünç alamaz") bu işte değişmedi. Kural yine tarayıcı bazında çalışıyor.

## Kayıt kartında kişi bilgisi

`LoanStatus.razor`'da başlığın hemen altına bir satır eklendi:

```razor
@* Eski kayıtlarda ad olmayabilir; o zaman satır hiç gösterilmez. *@
@if (!string.IsNullOrWhiteSpace(Loan.BorrowerName))
{
    <p class="borrower">@BorrowerText</p>
}
```

```csharp
private string BorrowerText => string.IsNullOrWhiteSpace(Loan.Email)
    ? $"Ödünç alan: {Loan.BorrowerName}"
    : $"Ödünç alan: {Loan.BorrowerName} ({Loan.Email})";
```

Kartta "Ödünç alan: Ayşe Yılmaz (ayse@ornek.com)" yazıyor.

- **`string.IsNullOrWhiteSpace`**: Metin `null`, boş ya da sadece boşluksa `true` döndürüyor. localStorage'daki eski ya da elle değiştirilmiş bir kayıtta ad olmayabilir. O zaman "Ödünç alan: " diye yarım bir satır çıkmıyor, satır hiç görünmüyor.
- **Ayrı bir `<p>` elemanı:** Satır, kod ve tarihlerin durduğu `.facts` listesine eklenmedi. O listeye bakan bUnit ve uçtan uca testler sırayla dört değer bekliyor (kod, ödünç tarihi, son teslim tarihi, kalan gün). Araya beşinci bir değer girseydi bu testler değişmek zorunda kalırdı. Ayrıca kişi bilgisi kaydın bir özelliği değil, kaydın sahibi. Başlığın altında durması daha okunur.

CSS'te `overflow-wrap: anywhere` verildi. Uzun bir e-posta adresinin içinde boşluk olmadığı için tarayıcı onu normalde bölmüyor ve dar ekranda kartın dışına taşıyor. Bu kural gerekirse adresin herhangi bir yerinden alt satıra geçilmesine izin veriyor.

## Filtre

`MyLoans.razor`'a `ProfileService` eklendi ve sayfa açılırken profil de yükleniyor:

```razor
@inject ProfileService Profiles
```

```csharp
await Library.InitializeAsync();
await Profiles.InitializeAsync();
```

Filtre sadece profil varsa görünüyor. "Benim kayıtlarım" ancak profilde bir e-posta kayıtlıysa anlam taşıyor:

```razor
@if (Profiles.Profile is not null)
{
    <div class="filter" role="group" aria-label="Kayıtları filtrele">
        <button type="button" class="filter-option filter-all @(onlyMine ? "" : "selected")"
                aria-pressed="@(onlyMine ? "false" : "true")" @onclick="() => onlyMine = false">
            Tüm kayıtlar
        </button>
        <button type="button" class="filter-option filter-mine @(onlyMine ? "selected" : "")"
                aria-pressed="@(onlyMine ? "true" : "false")" @onclick="() => onlyMine = true">
            Sadece benim kayıtlarım
        </button>
    </div>
}
```

- **`onlyMine`**: Hangi seçeneğin seçili olduğunu tutan bir `bool`. Başlangıç değeri `false`, yani sayfa "Tüm kayıtlar" ile açılıyor. Butona basılınca değişiyor ve Blazor sayfayı yeniden çiziyor.
- **`@onclick="() => onlyMine = false"`**: Tıklanınca çalışan kısa bir **lambda**. Ayrı bir metot yazmaya gerek kalmadan değişkeni değiştiriyor.
- **`aria-pressed`**: Ekran okuyucuya butonun basılı olup olmadığını söylüyor. Ekran okuyucu "Sadece benim kayıtlarım, basılı" gibi okuyor.
- **`role="group"` ve `aria-label`**: İki butonun birlikte tek bir filtre olduğunu belirtiyor.
- **Neden buton?** Açılır liste (`<select>`) yerine iki buton seçildi. Sadece iki seçenek var ve ikisi de tek bakışta görünüyor.

Filtre bir liste üzerinden çalışıyor:

```csharp
private List<Loan> VisibleLoans => onlyMine && Profiles.Profile is { } profile
    ? Library.Loans
        .Where(l => string.Equals(l.Email?.Trim(), profile.Email.Trim(), StringComparison.OrdinalIgnoreCase))
        .ToList()
    : Library.Loans.ToList();
```

- **`Profiles.Profile is { } profile`**: Bir **pattern matching** ifadesi. "Profil `null` değilse onu `profile` adlı bir değişkene al" anlamına geliyor. Kontrol ve değişken tanımı tek satırda yapılıyor.
- **`StringComparison.OrdinalIgnoreCase`**: İki metni büyük/küçük harfe bakmadan karşılaştırıyor. E-posta adreslerinde harf büyüklüğü fark etmiyor. Profilde `AYSE@ornek.com`, kayıtta `ayse@ornek.com` yazıyorsa ikisi aynı kişi.
- **`?.Trim()`**: Bozuk bir kayıtta e-posta `null` olsa bile hata vermiyor.

Sayfadaki "Güncel kayıtlar" ve "Geçmiş" listeleri artık doğrudan `Library.Loans`'tan değil, `VisibleLoans`'tan üretiliyor:

```csharp
private List<Loan> CurrentLoans => VisibleLoans
    .Where(l => l.ReturnedAt is null)
    .OrderBy(l => l.DueDate)
    .ToList();
```

Böylece filtre iki bölüme birden uygulanıyor. Sıralama ve "gecikmiş olan en üstte" kuralı aynı kaldı.

Filtreden sonra hiç kayıt kalmazsa iki bölüm yerine bir mesaj görünüyor:

```razor
@if (VisibleLoans.Count == 0)
{
    <p class="filter-empty">Bu e-postayla alınmış kayıt yok.</p>
}
```

Bu mesaj, hiç kayıt olmadığında çıkan "Henüz ödünç kaydınız yok." mesajından farklı. O durumda tarayıcıda hiç kayıt yok ve filtre de görünmüyor. Burada kayıtlar var ama hiçbiri bu e-postayla alınmamış. Filtre görünmeye devam ediyor, kullanıcı "Tüm kayıtlar"a dönebiliyor.

Seçili filtre localStorage'a yazılmıyor. Sayfa her açıldığında "Tüm kayıtlar" ile başlıyor.

## Tasarım (scoped CSS)

Filtre, kenarlıkları birleşik iki butondan oluşan bir düğme grubu:
- **Çerçeve:** Grubun dışında ana renkte (`--renk-ana`) bir çerçeve var. Butonların arasında da aynı renkte bir çizgi var.
- **Seçili buton:** Ana renkle dolu, yazısı beyaz.
- **Seçili olmayan buton:** Beyaz zemin üzerinde ana renk yazı. Üzerine gelince açık mavi oluyor.
- **Klavye odağı:** Klavyeyle gezilirken odaklanılan butonun içinde bir halka çıkıyor (`:focus-visible`). Fareyle tıklanınca çıkmıyor.

"Bu e-postayla alınmış kayıt yok." mesajı, boş kayıt mesajıyla aynı görünümde: beyaz zemin, kesikli kenarlık, ortalanmış soluk yazı.

## Testler

`LoanStatusTests`'e 2 test eklendi:

| Test | Ne kontrol ediyor |
|---|---|
| `Odunc_alan_kisi_ve_e_posta_gorunmeli` | Kartta "Ödünç alan: Ayşe Yılmaz (ayse@ornek.com)" yazıyor |
| `Ad_kayitli_degilse_odunc_alan_satiri_gorunmemeli` | Adı boş bir kayıtta satır hiç yok |

`MyLoansPageTests`'e 4 test eklendi. Testlerde profil, sayfa açılmadan önce sahte localStorage'a yazılıyor:

```csharp
private void ProfilYaz(string adSoyad, string eposta) =>
    _storage.SetAsync(ProfileService.StorageKey, new UserProfile { FullName = adSoyad, Email = eposta }).Wait();
```

| Test | Ne kontrol ediyor |
|---|---|
| `Profil_yoksa_filtre_gorunmemeli` | Profil yokken filtre yok |
| `Profil_varsa_filtre_gorunmeli_ve_Tum_kayitlar_secili_olmali` | Profil varken filtre var, "Tüm kayıtlar" basılı ve iki farklı kişinin kayıtları görünüyor |
| `Sadece_benim_kayitlarim_profil_e_postasina_gore_suzmeli` | Profilde `AYSE@ornek.com` var. Filtreye basınca `ayse@ornek.com` ve `Ayse@Ornek.com` kayıtları kalıyor, `mehmet@ornek.com` kaydı gidiyor. Filtre güncel kayıtlara ve geçmişe birlikte uygulanıyor. "Tüm kayıtlar"a dönünce hepsi geri geliyor |
| `Eslesen_kayit_yoksa_mesaj_gorunmeli` | Eşleşen kayıt yoksa "Bu e-postayla alınmış kayıt yok." çıkıyor, kart yok, filtre hâlâ görünüyor |

Sayfa artık `ProfileService` istediği için bu dosyadaki testlerin kurulumuna o servis de eklendi:

```csharp
Services.AddScoped<ProfileService>();
```

Bu satır olmasaydı bUnit sayfayı oluştururken servisi bulamaz ve dosyadaki eski testlerin hepsi de hata verirdi. Testlerdeki örnek kayıt metodu `Kayit(...)` da ad ve e-posta alacak şekilde genişletildi. E-posta için varsayılan değer verildiği için eski testlerin çağrıları değişmedi.

`OduncKayitlariTestleri`'ne 1 uçtan uca test eklendi:

```csharp
[Fact]
public async Task Kayitta_odunc_alan_kisi_gorunmeli_ve_profil_e_postasiyla_suzulebilmeli()
```

Bu test gerçek tarayıcıda şunları yapıyor:
1. Bir kitabı Ayşe Yılmaz, bir kitabı Mehmet Demir adıyla ödünç alıyor.
2. Kartlarda doğru kişilerin göründüğünü ve profil yokken filtrenin olmadığını kontrol ediyor.
3. localStorage'a büyük harfli e-postayla bir profil yazıp sayfayı yeniliyor.
4. "Sadece benim kayıtlarım"a basınca kart sayısının 2'den 1'e indiğini, "Tüm kayıtlar"a basınca tekrar 2 olduğunu kontrol ediyor.

```powershell
dotnet test KutuphaneOdunc.Tests
dotnet test KutuphaneOdunc.E2ETests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   178, Atlanan:     0, Toplam:   178, Süre: 1 s
Başarılı!  - Başarısız:     0, Başarılı:    39, Atlanan:     0, Toplam:    39, Süre: 1 m 5 s
```
