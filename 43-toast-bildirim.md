# 43 - Bildirim (Toast) Sistemi

İlgili issue: #43 · PR: #58

Bu sayfada işlem sonuçlarını ekranın köşesinde kısa süreli gösteren bildirim sistemini anlatıyoruz. Bu tür kısa süreli bildirimlere **toast** deniyor: ekranın kenarından çıkıp birkaç saniye sonra kendiliğinden kayboluyorlar.

Ödevin tasarım bölümü "uygun durum etiketleri ve geri bildirimler" istiyor. Sayfaların içindeki sonuç mesajları zaten vardı. Bildirimler bunlara ek olarak çalışıyor ve sayfadaki mesajların hiçbiri kaldırılmadı.

Yeni dosyalar:
- `KutuphaneOdunc/Services/ToastService.cs`
- `KutuphaneOdunc/Components/ToastHost.razor` ve `.css`

Değişen dosyalar:
- `Program.cs`
- `Layout/MainLayout.razor`
- `Pages/BookDetail.razor`, `Pages/MyLoans.razor`, `Pages/Profile.razor`

## Neden iki parça?

Bildirimi gösteren yer ile bildirimi oluşturan yer farklı. Bildirimi ödünç alma, iade ya da profil sayfası oluşturuyor, ama bildirim her sayfada aynı köşede görünmeli. Bu yüzden iş ikiye ayrıldı:

- **`ToastService`**: Ekranda o an hangi bildirimlerin olduğunu tutan bir servis. Sayfalar buna "şu mesajı göster" diyor.
- **`ToastHost`**: Bu listeyi ekrana çizen bileşen. Layout'ta duruyor, yani her sayfada var.

Aralarındaki bağlantı, projede `LibraryState` ve `ProfileService`'te de kullanılan yöntemle kuruluyor. Servis listesi değişince `OnChange` olayını tetikliyor, bileşen de bu olayı dinleyip kendini yeniden çiziyor.

## ToastService

```csharp
public enum ToastKind
{
    Success,
    Error,
    Info
}

public sealed record ToastMessage(Guid Id, string Text, ToastKind Kind);
```

- **`enum`**: Sabit seçeneklerden oluşan bir tip. Bildirimin türü sadece bu üç değerden biri olabiliyor: başarı, hata, bilgi.
- **`record`**: Sadece veri taşıyan sınıfları kısa yazmanın yolu. Bu tek satır; `Id`, `Text` ve `Kind` özellikleri olan, oluşturulduktan sonra değişmeyen bir sınıf tanımlıyor.
- **`Guid`**: Rastgele üretilen, çakışma ihtimali pratikte olmayan bir kimlik. Aynı metinli iki bildirim olsa bile kapatılırken hangisinin kastedildiği karışmıyor.

```csharp
public ToastMessage Show(string message, ToastKind kind)
{
    var toast = new ToastMessage(Guid.NewGuid(), message, kind);
    _messages.Add(toast);

    if (_messages.Count > MaxMessages)
        _messages.RemoveAt(0);

    OnChange?.Invoke();
    return toast;
}

public void Dismiss(Guid id)
{
    if (_messages.RemoveAll(m => m.Id == id) > 0)
        OnChange?.Invoke();
}
```

- **`Show`**: Yeni bir bildirim ekliyor ve haber veriyor.
- **En fazla 3 bildirim:** Ekranda aynı anda en fazla üç bildirim kalıyor (`MaxMessages = 3`). Kullanıcı art arda birkaç işlem yaparsa bildirimler ekranı kaplamıyor, en eskisi kalkıyor.
- **`Dismiss`**: Kimliği verilen bildirimi siliyor. Böyle bir bildirim yoksa (örneğin kullanıcı "×"a basıp zaten kapatmışsa) `OnChange` boşuna tetiklenmiyor.
- **`?.Invoke()`**: Olayı dinleyen kimse yoksa `OnChange` `null` oluyor. `?.` bu durumda hata vermeden geçiyor.

Ödünç alma, uzatma ve iade işlemlerinin sonucu #7'den beri bir `ActionResult` nesnesi: başarılı mı, mesajı ne? Bu sonucu doğrudan bildirime çeviren ikinci bir `Show` yazıldı:

```csharp
public ToastMessage Show(ActionResult result) =>
    Show(result.Message, result.Success ? ToastKind.Success : ToastKind.Error);
```

Aynı adlı ama farklı parametre alan iki metot tanımlamaya **overload** deniyor. Sayfalarda tek satır yetiyor:

```csharp
feedback = await Library.ReturnAsync(loanId);
Toasts.Show(feedback);
```

Mesaj metinleri `LibraryState`'teki metinlerle aynı. "Kitap iade edildi.", "Süre 7 gün uzatıldı. Yeni teslim tarihi: ..." ya da kural ihlalinde "Teslim tarihi geçmiş bir kaydın süresi uzatılamaz." gibi. Bildirim için yeni metin yazılmadı.

`Program.cs`'te servis diğerleri gibi scoped kaydedildi:

```csharp
builder.Services.AddScoped<ToastService>();
```

Blazor WebAssembly'de scoped servisten uygulama boyunca tek bir tane oluyor. Bildirimi oluşturan sayfa ile gösteren `ToastHost` aynı nesneyi kullanıyor.

## ToastHost

`MainLayout.razor`'a eklendi:

```razor
    </main>

    @* Bildirimler her sayfada görünsün diye layout'ta duruyor. *@
    <ToastHost />
</div>
```

Bileşenin HTML'i:

```razor
<div class="toast-host" role="status" aria-live="polite">
    @foreach (var toast in Toasts.Messages)
    {
        <div @key="toast.Id" class="toast-item @KindClass(toast.Kind)">
            <span class="toast-icon" aria-hidden="true">@Icon(toast.Kind)</span>
            <p class="toast-text"><span class="visually-hidden">@Label(toast.Kind): </span>@toast.Text</p>
            <button type="button" class="toast-close" aria-label="Bildirimi kapat" @onclick="() => Toasts.Dismiss(toast.Id)">×</button>
        </div>
    }
</div>
```

- **`aria-live="polite"`**: Bu alana yeni bir metin eklenince ekran okuyucu onu kendiliğinden okuyor. `polite`, ekran okuyucunun o an okuduğu şeyi kesmeden, sırası gelince okuması demek. `role="status"` de alanın bir durum bilgisi olduğunu söylüyor.
- **Kapsayıcı boşken de duruyor:** Bazı ekran okuyucular canlı alanı ancak içine bir şey eklenmeden önce sayfada varsa takip ediyor. Kapsayıcı bildirim olmasa da sayfada durduğu için ilk bildirim de okunuyor.
- **`@key="toast.Id"`**: Blazor'a her bildirimi kimliğiyle tanımasını söylüyor. Ortadaki bir bildirim kapanınca Blazor doğru elemanı kaldırıyor, diğerlerini yeniden oluşturmuyor.
- **Tür sadece renkle anlatılmıyor:** Renk körlüğü olan biri ya da siyah beyaz bir ekran için her türün ayrıca bir ikonu var (başarıda ✓, hatada !, bilgide i). Ekran okuyucu için de görünmeyen bir metin var ("Başarılı:", "Hata:", "Bilgi:").
  - **`visually-hidden`**: Bootstrap'in sınıfı. Metni ekrandan gizliyor ama ekran okuyucu okumaya devam ediyor.
  - **`aria-hidden="true"`**: İkonu ekran okuyucudan gizliyor. Yoksa "onay işareti" gibi anlamsız bir şey okunurdu.
- **Kapatma butonu:** Üzerinde sadece "×" yazıyor. Ekran okuyucu bunu "çarpı" diye okuyacağı için `aria-label="Bildirimi kapat"` verildi.

### Kendiliğinden kapanma

```csharp
[Parameter]
public TimeSpan Duration { get; set; } = TimeSpan.FromSeconds(4);

private readonly HashSet<Guid> scheduled = new();
private readonly CancellationTokenSource disposing = new();

private void ScheduleNew()
{
    foreach (var toast in Toasts.Messages)
    {
        if (scheduled.Add(toast.Id))
            _ = DismissLaterAsync(toast.Id);
    }
}

private async Task DismissLaterAsync(Guid id)
{
    try
    {
        await Task.Delay(Duration, disposing.Token);
    }
    catch (TaskCanceledException)
    {
        return;
    }

    await InvokeAsync(() =>
    {
        scheduled.Remove(id);
        Toasts.Dismiss(id);
    });
}
```

Servis her değiştiğinde `ScheduleNew` çalışıyor ve yeni gelen her bildirim için bir zamanlayıcı başlatıyor:

- **`Task.Delay(Duration)`**: 4 saniye bekleyen bir görev. `await` ile beklendiği için bu sürede tarayıcı donmuyor. Süre dolunca bildirim servisten siliniyor, servis `OnChange`'i tetikliyor ve bileşen bildirimi ekrandan kaldırıyor.
- **`HashSet<Guid> scheduled`**: Zamanlayıcısı kurulmuş bildirimlerin kimlikleri. `OnChange` her değişiklikte tetikleniyor. Bu liste olmasaydı her yeni bildirimde eski bildirimlere de yeni bir zamanlayıcı kurulurdu. `HashSet.Add`, kimlik zaten listedeyse `false` döndürüyor ve ikinci zamanlayıcı kurulmuyor.
- **`_ = DismissLaterAsync(...)`**: Görevi başlatıp beklemeden devam ediyor. `_` "sonucu bilerek kullanmıyorum" demek.
- **`CancellationTokenSource`**: Başlatılmış görevleri iptal etmenin yolu. Bileşen kaldırılırken (`Dispose`) `disposing.Cancel()` çağrılıyor. O an bekleyen zamanlayıcılar `TaskCanceledException` ile sonlanıyor ve artık var olmayan bir bileşeni güncellemeye çalışmıyor.
- **`InvokeAsync`**: Zamanlayıcı bittiğinde kod Blazor'un normal çizim akışının dışında çalışıyor. `InvokeAsync` işi Blazor'un kendi akışına alıyor. `MyLoans` sayfasındaki `OnChange` aboneliğinde de aynı sebeple kullanılıyor.
- **`Duration` parametre:** Gerçek uygulamada hep 4 saniye. Parametre olması testte süreyi 50 milisaniyeye indirip "kendiliğinden kapanıyor mu?" sorusunu 4 saniye beklemeden test etmeyi sağlıyor.

## Kullanıldığı yerler

| Sayfa | İşlem | Bildirim |
|---|---|---|
| Kitap detayı | Ödünç alma | Başarıda yeşil "Kitap ödünç alındı. Ödünç kodunuz: LIB-...", kural ihlalinde kırmızı |
| Ödünç kayıtlarım | Süre uzatma, iade | Başarıda yeşil, kural ihlalinde kırmızı |
| Profil | Kaydetme | Yeşil "Profiliniz kaydedildi." |
| Profil | Silme | Lacivert "Profiliniz silindi." |

Profil silme bir hata değil ama bir başarı da sayılmıyor, bu yüzden bilgi türünde.

Sayfaların içindeki mesajlar olduğu gibi duruyor. Detay sayfasındaki ödünç kodu, son teslim tarihi ve "Ödünç kayıtlarıma git" linki bildirimden sonra da sayfada kalıyor. Bildirim 4 saniye sonra kaybolduğu için bu bilgilerin tek yeri olamaz.

## Tasarım (scoped CSS)

- **Konum:**
  - Masaüstünde bildirimler sağ altta, en fazla 360 piksel genişlikte, alt alta duruyor.
  - Ekran 576 pikselden darsa (telefon) ekranın altında tam genişlikte görünüyor.
  - `position: fixed` sayesinde sayfa kaydırılsa da yerinden oynamıyor.
- **Tıklamayı engellememe:** Kapsayıcıya `pointer-events: none` verildi. Kapsayıcı görünmez bir kutu olarak sağ altta duruyor ve bu ayar olmasa altındaki butonlara tıklanamazdı. Bildirimlerin kendisine `pointer-events: auto` verildi, "×" butonu tıklanabiliyor.
- **Renkler:** Başarıda yeşil (`--renk-basari`), hatada kırmızı (`--renk-tehlike`), bilgide lacivert (`--renk-ana`). Renk hem sol kenardaki kalın çizgide hem ikonun yuvarlağında kullanılıyor.
- **Animasyon:**
  - Bildirim 0,2 saniyede aşağıdan kayarak ve belirerek geliyor (`@keyframes toast-in`).
  - Bazı kullanıcılar işletim sisteminde "hareketi azalt" ayarını açıyor, çünkü ekrandaki hareketler başlarını döndürebiliyor. `prefers-reduced-motion: reduce` medya sorgusu bu ayarı okuyor; ayar açıksa animasyon hiç çalışmıyor.
- **Bootstrap ile çakışma:** Bootstrap'te `.toast` adlı hazır bir sınıf var. Onunla karışmasın diye sınıf adları `toast-host`, `toast-item`, `toast-close` gibi seçildi.

## Testler

`KutuphaneOdunc.Tests/Services/ToastServiceTests.cs` dosyasında 6 test var:

| Test | Ne kontrol ediyor |
|---|---|
| `Show_mesaj_eklemeli_ve_OnChange_tetiklemeli` | Mesaj listeye ekleniyor, metni ve türü doğru, `OnChange` bir kez tetikleniyor |
| `Dismiss_dogru_mesaji_silmeli` | İki mesajdan sadece kimliği verilen siliniyor |
| `Olmayan_mesaj_icin_Dismiss_OnChange_tetiklememeli` | Olmayan bir kimlikle `Dismiss` hiçbir şeyi değiştirmiyor |
| `Ayni_anda_en_fazla_uc_mesaj_olmali_ve_en_eskisi_kalkmali` | Dördüncü mesajda ilk mesaj kalkıyor |
| `Islem_sonucu_basariya_gore_dogru_turle_gosterilmeli` (2 kez) | Başarılı `ActionResult` yeşil, başarısız olan kırmızı bildirime dönüşüyor |

`KutuphaneOdunc.Tests/Components/ToastHostTests.cs` dosyasında 6 bUnit testi var. Testlerde bildirim, servis üzerinden sayfadan gelmiş gibi ekleniyor:

```csharp
cut.InvokeAsync(() => toasts.Show(metin, tur)).Wait();
```

| Test | Ne kontrol ediyor |
|---|---|
| `Bos_kapsayici_canli_bolge_olarak_hazir_durmali` | Bildirim yokken de kapsayıcı var, `role="status"` ve `aria-live="polite"` |
| `Mesaj_turune_gore_sinif_ve_metinle_gorunmeli` (3 kez) | Her tür doğru sınıfla (`success`, `error`, `info`) ve ekran okuyucu metniyle ("Başarılı:", "Hata:", "Bilgi:") görünüyor. İkon ekran okuyucudan gizli |
| `Kapat_butonu_mesaji_kaldirmali` | "×" butonunun etiketi "Bildirimi kapat". Basınca sadece o bildirim kalkıyor, diğeri duruyor |
| `Mesaj_sure_dolunca_kendiliginden_kapanmali` | `Duration` 50 milisaniye verilince bildirim kendiliğinden kalkıyor |

Sayfa testlerine eklenenler:

| Dosya | Test | Ne kontrol ediyor |
|---|---|---|
| `BookDetailPageTests` | `Odunc_alininca_basari_bildirimi_gosterilmeli` | Ödünç alınınca servis ödünç kodlu bir başarı mesajı alıyor, sayfadaki sonuç kutusu da duruyor |
| `MyLoansPageTests` | `Basarili_iadeden_sonra_basari_bildirimi_gosterilmeli` | İadeden sonra "Kitap iade edildi." başarı mesajı |
| `MyLoansPageTests` | `Reddedilen_islemde_hata_bildirimi_gosterilmeli` | Süresi geçmiş kaydı uzatmaya çalışınca hata mesajı |
| `ProfilePageTests` | `Kaydedince_basari_bildirimi_gosterilmeli` | Profil kaydedilince başarı mesajı |
| `ProfilePageTests` | `Silince_bilgi_bildirimi_gosterilmeli` | Profil silinince bilgi mesajı |
| `LayoutTests` | `Layoutta_bildirim_alani_olmali` | `MainLayout`'ta bildirim alanı var |

Bu sayfalar artık `ToastService` istediği için üç sayfa test dosyasının kurulumuna `Services.AddScoped<ToastService>();` satırı eklendi. Eklenmeseydi bUnit sayfayı oluştururken servisi bulamaz ve o dosyalardaki bütün testler hata verirdi.

Uçtan uca testlere (`OduncAlmaTestleri`) 1 test eklendi:

```csharp
[Fact]
public async Task Odunc_alininca_bildirim_gorunmeli_ve_kapatilabilmeli()
{
    var kod = await OduncAlAsync("B001");

    var bildirim = Page.Locator(".toast-item.success");
    await Expect(bildirim).ToContainTextAsync($"Kitap ödünç alındı. Ödünç kodunuz: {kod}");

    await bildirim.Locator(".toast-close").ClickAsync();
    await Expect(bildirim).ToHaveCountAsync(0);
}
```

Gerçek tarayıcıda bildirimin göründüğünü ve "×" ile kapandığını kontrol ediyor.

Bildirim sağ altta sabit durduğu için bazen altında kalan bir butonun önüne geçebiliyor. Playwright tıklamadan önce butonun gerçekten tıklanabilir olmasını bekliyor; bildirim 4 saniyede kapandığı için mevcut testlerin hiçbiri bozulmadı. Toplam süre 1 dakika 5 saniyeden 1 dakika 13 saniyeye çıktı.

```powershell
dotnet test KutuphaneOdunc.Tests
dotnet test KutuphaneOdunc.E2ETests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   204, Atlanan:     0, Toplam:   204, Süre: 990 ms
Başarılı!  - Başarısız:     0, Başarılı:    40, Atlanan:     0, Toplam:    40, Süre: 1 m 13 s
```
