# 45 - Menüde Ödünç Rozeti

İlgili issue: #45 · PR: #62

> **Sonradan düzeltildi (#69):** Rozet yazının yanında dururken Linux'taki daha geniş yazı tipinde menüye sığmadı ve yazı iki satıra bölündü. Rozet ikonun sağ üst köşesine taşındı. Ayrıntılar: [[69 - Menüdeki Rozet ve Özet Kutuları|69-menu-ozet-gorunum]].

Bu sayfada sol menüde "Ödünç Kayıtlarım" linkinin yanında çıkan, iade edilmemiş kayıt sayısını gösteren rozeti anlatıyoruz.

Değişen dosyalar:
- `KutuphaneOdunc/Layout/NavMenu.razor` ve `.css`

Bu iş #40'a bağlıydı, çünkü ikisi de `NavMenu.razor`'a dokunuyor. #40 merge edildikten sonra yapıldı.

## Neden?

Kullanıcı hangi sayfada olursa olsun elinde kaç kitap olduğunu ve geciktirdiği bir kitap olup olmadığını menüden görebiliyor. "Ödünç Kayıtlarım" sayfasına girmesine gerek kalmıyor.

İşin asıl önemli tarafı ödevin "durum yönetimi" maddesiyle ilgili. Ödev, uygulama genelinde paylaşılan bir scoped servis istiyor. #8'deki `LibraryState` bu servis.
- Şimdiye kadar onu kullanan bileşenlerin hepsi sayfalardı ve aynı anda ekranda tek bir sayfa oluyordu.
- Menü ise her sayfada sayfayla birlikte ekranda duruyor.

Kitap detay sayfasında ödünç alındığında ya da kayıtlar sayfasında iade yapıldığında, aynı anda ekranda olan menü de aynı servis sayesinde kendiliğinden güncelleniyor. Aynı servisin birbirinden habersiz iki bileşeni birlikte güncellemesinin en görünür örneği bu.

## Rozet

`NavMenu.razor`'da "Ödünç Kayıtlarım" linkinin içine eklendi:

```razor
<NavLink class="nav-link" href="my-loans">
    <span class="bi bi-list-nested-nav-menu" aria-hidden="true"></span> Ödünç Kayıtlarım
    @if (OpenCount > 0)
    {
        @* Sayı ekran okuyucuya rozetten değil, yanındaki görünmeyen metinden okunur. *@
        <span class="loan-badge @(OverdueCount > 0 ? "overdue" : "")" aria-hidden="true">@OpenCount</span>
        <span class="visually-hidden">@BadgeText</span>
    }
</NavLink>
```

```csharp
private DateTime Today => Time.GetLocalNow().Date;

private int OpenCount => Library.Loans.Count(l => l.ReturnedAt is null);

private int OverdueCount => Library.Loans.Count(l => LoanRules.GetState(l, Today) == LoanState.Overdue);

private string BadgeText => OverdueCount > 0
    ? $"({OpenCount} iade edilmemiş kayıt, {OverdueCount} gecikmiş)"
    : $"({OpenCount} iade edilmemiş kayıt)";
```

- **Sayı:** İade edilmemiş kayıtlar, yani aktif ve gecikmiş kayıtların toplamı. Bunlar kullanıcının elinde olan kitaplar. İade edilmiş kayıtlar sayılmıyor.
- **Sayı 0 ise:** Rozet hiç çizilmiyor (`@if (OpenCount > 0)`). İçinde "0" yazan bir rozet kullanıcıya bir şey söylemezdi.
- **Gecikmiş kayıt varsa:** Rozete `overdue` sınıfı ekleniyor ve rozet kırmızı oluyor. Gecikme, kayıt kartlarındaki "Gecikmiş" etiketiyle aynı kuralla (`LoanRules.GetState`) hesaplanıyor.
- **Bugünün tarihi:** `TimeProvider`'dan alınıyor (#6). Testlerde tarih sabitlenebiliyor.
- **Ekran okuyucu:**
  - Rozetteki tek başına "2" ekran okuyucuda anlamsız olurdu ("Ödünç Kayıtlarım 2"). Bu yüzden rozet `aria-hidden="true"` ile ekran okuyucudan gizlendi.
  - Yanına Bootstrap'in `visually-hidden` sınıfıyla ekranda görünmeyen bir metin kondu.
  - Ekran okuyucu linki "Ödünç Kayıtlarım (2 iade edilmemiş kayıt, 1 gecikmiş)" diye okuyor. Gecikmeyi görenler kırmızı renkten, ekran okuyucu kullananlar metinden anlıyor.

Rozet, `NavLink`'in içine yazılmasına rağmen `NavMenu`'nun scoped CSS'iyle stilleniyor. `NavLink`'e verilen içerik (**ChildContent**) `NavMenu.razor`'da yazıldığı için `NavMenu`'nun scope niteliğini alıyor. #52'deki sorun bunun tersiydi: orada `<form>` etiketini `EditForm` kendisi üretiyordu.

## LibraryState'e abone olma

```razor
@implements IDisposable
@inject LibraryState Library
@inject TimeProvider Time
```

```csharp
protected override async Task OnInitializedAsync()
{
    Library.OnChange += HandleStateChanged;

    try
    {
        // Yükleme bir kez yapılır; sayfa da aynı çağrıyı yapsa dosya ikinci kez okunmaz.
        await Library.InitializeAsync();
    }
    catch (Exception)
    {
        // Yükleme hatasını sayfa kendi mesajıyla gösteriyor; menü rozetsiz kalır.
    }
}

private void HandleStateChanged() => InvokeAsync(StateHasChanged);

public void Dispose()
{
    Library.OnChange -= HandleStateChanged;
}
```

- **`InitializeAsync`**: Menü, kullanıcı hangi sayfadan girerse girsin kayıtların yüklü olmasını istiyor. #8'de anlatıldığı gibi `InitializeAsync` yüklemeyi ilk çağrıda başlatıyor ve görevi saklıyor. Menü ve sayfa aynı anda çağırsa da `books.json` bir kez okunuyor, localStorage bir kez okunuyor.
- **`try`/`catch`**: Yükleme hata verirse (örneğin `books.json` okunamazsa) açık olan sayfa zaten kendi hata mesajını gösteriyor. Menü ikinci bir hata göstermiyor, sadece rozetsiz kalıyor. `catch` olmasaydı hata menüde yakalanmaz ve bütün uygulama çökerdi.
- **`Library.OnChange += HandleStateChanged`**: `LibraryState` her ödünç alma, uzatma ve iadeden sonra `OnChange` olayını tetikliyor. Menü bu olaya abone oluyor ve her tetiklenişte kendini yeniden çiziyor. Rozetin sayısı da yeniden hesaplanıyor. Sayfaların menüye "güncellen" demesine gerek yok; ikisi birbirini tanımıyor, sadece aynı servisi tanıyor.
- **`InvokeAsync(StateHasChanged)`**: Olay başka bir bileşenin içinden (örneğin kayıtlar sayfasındaki "İade Et" butonundan) tetikleniyor. `InvokeAsync` yeniden çizimi Blazor'un kendi akışına alıyor. "Ödünç Kayıtlarım" sayfası da aynı yöntemi kullanıyor.
- **`IDisposable` ve `Dispose`**: Bileşen kaldırılırken abonelik bırakılıyor. Bırakılmasaydı servis, artık var olmayan bir bileşene haber vermeye çalışırdı. Menü uygulama boyunca durduğu için pratikte bu hiç olmuyor. Ama abone olan her bileşenin aboneliğini bırakması, projede tutarlı uyguladığımız bir kural.

## Tasarım (scoped CSS)

```css
.loan-badge {
    margin-left: auto;
    min-width: 1.5rem;
    padding: 0 0.45rem;
    font-size: 0.8rem;
    font-weight: 700;
    line-height: 1.5rem;
    text-align: center;
    color: var(--renk-ana);
    background-color: #FFFFFF;
    border-radius: 999px;
}

    .loan-badge.overdue {
        color: #FFFFFF;
        background-color: var(--renk-tehlike);
    }
```

- **Konum:** Menü linkleri zaten `display: flex` ile diziliyor. `margin-left: auto` rozeti linkin sağ ucuna itiyor.
- **Boyut:** `min-width` ve `text-align: center` sayesinde tek haneli sayıda rozet yuvarlak, iki haneli sayıda yatay bir hap oluyor.
- **Renk:** Normalde beyaz zemin üzerinde lacivert (`--renk-ana`), koyu menü zemininde belirgin. Gecikmiş kayıt varsa kırmızı (`--renk-tehlike`) zemin üzerinde beyaz.

## Testler

`KutuphaneOdunc.Tests/Layout/LayoutTests.cs` dosyasına 6 bUnit testi eklendi.

Menü artık `LibraryState` kullandığı için test sınıfının kurulumuna sahte kitap servisi, sabit tarih ve `LibraryState` eklendi. Sahte localStorage bir alana alındı; testler menüyü açmadan önce oraya kayıt yazabiliyor:

```csharp
private readonly FakeLocalStorage _storage = new();

public LayoutTests()
{
    Services.AddSingleton<ILocalStorageService>(_storage);
    Services.AddScoped<ProfileService>();
    Services.AddSingleton<IBookService>(new FakeBookService(new[] { ... }));
    Services.AddSingleton<TimeProvider>(new FixedTimeProvider(Bugun));
    Services.AddScoped<LibraryState>();
}
```

Bu kurulum olmasaydı bUnit menüyü oluştururken `LibraryState`'i bulamaz ve bu dosyadaki menü ve layout testlerinin hepsi hata verirdi.

| Test | Ne kontrol ediyor |
|---|---|
| `Kayit_yokken_rozet_olmamali` | Hiç kayıt yokken rozet yok |
| `Iki_aktif_kayitta_rozet_2_olmali` | İki aktif kayıtta rozet "2", kırmızı değil, ekran okuyucudan gizli; görünmeyen metin "(2 iade edilmemiş kayıt)" |
| `Gecikmis_kayit_varken_rozet_kirmizi_olmali` | Bir aktif, bir gecikmiş ve bir iade edilmiş kayıtta rozet "2" (iade edilmiş sayılmıyor), kırmızı; metin "(2 iade edilmemiş kayıt, 1 gecikmiş)" |
| `Iade_yapilinca_rozet_azalmali_ve_son_iadede_kaybolmali` | `LibraryState` üzerinden iade yapılınca rozet 2'den 1'e iniyor, ikinci iadede kayboluyor |
| `Odunc_alininca_rozet_gorunmeli` | `LibraryState` üzerinden ödünç alınınca rozet "1" ile çıkıyor |
| `Menu_kapaninca_OnChange_aboneligi_birakilmali` | Menü kaldırılınca `LibraryState`'te abone kalmıyor |

İade ve ödünç alma testlerinde işlem bir sayfanın butonuyla değil, doğrudan `LibraryState` üzerinden yapılıyor:

```csharp
await cut.InvokeAsync(() => Library.ReturnAsync("LIB-2026-101"));
cut.WaitForAssertion(() => Assert.Equal("1", cut.Find(".loan-badge").TextContent));
```

Bu testler `async`: `InvokeAsync`'in döndürdüğü görev `await` ile bekleniyor. İlk denemede `.Wait()` ile beklenmişti, xUnit'in kod analizcisi derlemede `xUnit1031` uyarısı verdi: test içinde bir görevi `.Wait()` ile bloklayarak beklemek kilitlenmeye (deadlock) yol açabiliyor. Testler `async` yapılınca uyarı gitti.

Testte sadece menü çiziliyor, ekranda başka bileşen yok. Rozetin güncellenmesi, işlemin hangi sayfadan yapıldığından bağımsız olarak servisteki olayla gerçekleşiyor; test tam da bunu kontrol ediyor.

Son test, abone listesine C#'ın **reflection** özelliğiyle bakıyor. Reflection, bir sınıfın normalde dışarıdan görünmeyen alanlarını çalışırken okumayı sağlıyor. Aynı yöntem `MyLoansPageTests`'teki abonelik testinde de kullanılıyor.

Uçtan uca testler için yeni bir dosya açıldı: `KutuphaneOdunc.E2ETests/MenuTestleri.cs`. İçindeki test gerçek tarayıcıda şunları yapıyor:
1. Kitaplar sayfasında rozetin olmadığını kontrol ediyor.
2. Bir kitap ödünç alıyor. Sayfa yenilenmeden menüdeki rozetin "1" olduğunu kontrol ediyor.
3. İkinci bir kitap alınca rozetin "2" olduğunu kontrol ediyor.
4. Kayıtlar sayfasında birini iade edince rozetin "1"e indiğini kontrol ediyor.

```powershell
dotnet test KutuphaneOdunc.Tests
dotnet test KutuphaneOdunc.E2ETests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   228, Atlanan:     0, Toplam:   228, Süre: 413 ms
Başarılı!  - Başarısız:     0, Başarılı:    42, Atlanan:     0, Toplam:    42, Süre: 51 s
```
