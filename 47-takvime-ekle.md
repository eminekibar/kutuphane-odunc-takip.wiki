# 47 - Takvime Ekle (.ics)

İlgili issue: #47 · PR: #63

Bu sayfada `/my-loans`'taki kayıt kartlarına eklenen "Takvime ekle" butonunu anlatıyoruz. Butona basınca kitabın son teslim günü için bir takvim dosyası (`.ics`) iniyor. Kullanıcı bu dosyayı Google Takvim, Outlook ya da telefonunun takvimine aktarıp teslim gününü takviminde görebiliyor.

Değişiklik üç parçadan oluşuyor:
- `Services/CalendarFileBuilder.cs`: Takvim dosyasının içeriğini üreten C# sınıfı.
- `wwwroot/js/download.js`: Bu içeriği tarayıcıda dosya olarak indiren küçük bir JavaScript fonksiyonu.
- `Components/LoanStatus.razor`: Butonun kendisi (#13).

## .ics dosyası nedir?

**iCalendar**, takvim etkinliklerini taşımak için kullanılan bir metin biçimi. Standardı RFC 5545 belgesinde tanımlı. Dosyaların uzantısı `.ics`. Neredeyse bütün takvim uygulamaları bu dosyayı açabiliyor. E-postayla gelen toplantı davetleri de arka planda bu biçimi kullanıyor.

Dosya düz metin. Her satır `AD:DEĞER` biçiminde. Uygulamanın ürettiği bir dosya şöyle görünüyor:

```
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Kutuphane Odunc Takip//TR
CALSCALE:GREGORIAN
METHOD:PUBLISH
BEGIN:VEVENT
UID:LIB-2026-101@kutuphane-odunc-takip
DTSTAMP:20261107T163354Z
DTSTART;VALUE=DATE:20261121
DTEND;VALUE=DATE:20261122
SUMMARY:Kitap iadesi: Kış Bahçesinde Unutulan Şarkılar ve Uzun Bir Yol
 culuğun Hikâyesi
DESCRIPTION:Ödünç kodu: LIB-2026-101
END:VEVENT
END:VCALENDAR
```

| Satır | Anlamı |
|---|---|
| `BEGIN:VCALENDAR` / `END:VCALENDAR` | Takvim dosyasının başı ve sonu. |
| `VERSION:2.0` | Biçimin sürümü. Standart bunu zorunlu tutuyor. |
| `PRODID` | Dosyayı hangi programın ürettiği. Zorunlu, değeri serbest. |
| `CALSCALE:GREGORIAN` | Miladi takvim. |
| `METHOD:PUBLISH` | Dosya bir davet değil, sadece bilgi veriyor. |
| `BEGIN:VEVENT` / `END:VEVENT` | Bir etkinliğin başı ve sonu. Dosyada tek etkinlik var. |
| `UID` | Etkinliğin benzersiz kimliği. |
| `DTSTAMP` | Dosyanın oluşturulma anı. |
| `DTSTART` / `DTEND` | Etkinliğin başlangıcı ve bitişi. |
| `SUMMARY` | Takvimde görünen başlık. |
| `DESCRIPTION` | Etkinliğin açıklaması. |

## CalendarFileBuilder

```csharp
public static class CalendarFileBuilder
{
    private const string LineBreak = "\r\n";

    public static string FileName(Loan loan) => $"{loan.Id}.ics";

    // now: dosyanın oluşturulma anı (DTSTAMP). UTC değilse UTC'ye çevrilir.
    public static string Build(Loan loan, string bookTitle, DateTime now)
    {
        var stamp = now.Kind == DateTimeKind.Local ? now.ToUniversalTime() : now;

        var lines = new[]
        {
            "BEGIN:VCALENDAR",
            "VERSION:2.0",
            "PRODID:-//Kutuphane Odunc Takip//TR",
            "CALSCALE:GREGORIAN",
            "METHOD:PUBLISH",
            "BEGIN:VEVENT",
            $"UID:{loan.Id}@kutuphane-odunc-takip",
            $"DTSTAMP:{stamp.ToString("yyyyMMdd'T'HHmmss'Z'", CultureInfo.InvariantCulture)}",
            $"DTSTART;VALUE=DATE:{Date(loan.DueDate)}",
            $"DTEND;VALUE=DATE:{Date(loan.DueDate.AddDays(1))}",
            $"SUMMARY:{Escape($"Kitap iadesi: {bookTitle}")}",
            $"DESCRIPTION:{Escape($"Ödünç kodu: {loan.Id}")}",
            "END:VEVENT",
            "END:VCALENDAR"
        };

        var builder = new StringBuilder();
        foreach (var line in lines)
            builder.Append(Fold(line)).Append(LineBreak);
        return builder.ToString();
    }
}
```

Sınıf `static`. `LoanRules` (#5) gibi bir veri tutmuyor, aldığı kayıttan bir metin üretiyor. Blazor'a, tarayıcıya ya da bir servise bağlı olmadığı için düz xUnit testleriyle denenebiliyor.

`now` parametresi `LoanRules`'taki `today` ile aynı sebepten dışarıdan veriliyor: Testlerde dosyanın oluşturulma anı sabitlenebiliyor. Uygulamada bu değer `TimeProvider`'dan geliyor (aşağıda).

### Tüm gün etkinliği

```
DTSTART;VALUE=DATE:20261121
DTEND;VALUE=DATE:20261122
```

Teslim tarihi bir gün, saati yok. Etkinlik de "21 Kasım, 09:00–10:00" gibi bir saat aralığı değil, 21 Kasım günün tamamı olmalı. Takvimlerde günün en üstünde ayrı bir şerit olarak görünen tüm gün etkinlikleri böyle.

- **`;VALUE=DATE`:** Değerin saatsiz bir tarih olduğunu söylüyor. Bu olmadan takvim değeri tarih ve saat olarak okumaya çalışır.
- **Bitiş ertesi gün:** Standartta `DTEND` etkinliğe dahil değil. "21 Kasım'dan 22 Kasım'a kadar" demek "sadece 21 Kasım" demek. Bitiş 21 Kasım yazılsaydı etkinlik sıfır gün sürerdi.
- **`AddDays(1)`:** Ertesi günü C#'ın tarih hesabıyla buluyor. 30 Kasım'ın ertesi günü 31 Kasım değil 1 Aralık oluyor. Testlerde bu durum ayrıca deneniyor.

### UID ve DTSTAMP

```
UID:LIB-2026-101@kutuphane-odunc-takip
DTSTAMP:20261107T163354Z
```

- **`UID`:** Etkinliğin kimliği. Ödünç koduyla oluşturuluyor. Kullanıcı süreyi uzattıktan sonra dosyayı tekrar indirip takvimine eklerse, takvim aynı `UID`'yi görüyor. Çoğu takvim uygulaması bu durumda yeni bir etkinlik eklemek yerine var olanı güncelliyor. Bu davranış takvim uygulamasına bağlı, biz denemedik. `@kutuphane-odunc-takip` eki, standardın önerdiği gibi kimliği başka uygulamaların kimlikleriyle karışmayacak hale getiriyor.
- **`DTSTAMP`:** Dosyanın oluşturulma anı, UTC olarak. Sondaki `Z` saatin UTC olduğunu gösteriyor. `T` tarih ile saati ayırıyor.

### Tarihler dil ayarından bağımsız

```csharp
private static string Date(DateTime date) => date.ToString("yyyyMMdd", CultureInfo.InvariantCulture);
```

`ToString` tarihi o anki dil ayarına göre yazıyor. Türkçede ve İngilizcede `yyyyMMdd` aynı sonucu veriyor. Ama örneğin Tay dilinde varsayılan takvim Budist takvimi ve 2026 yılı "2569" olarak yazılıyor. Bazı dillerde rakamlar da farklı karakterlerle yazılıyor. Takvim dosyası her zaman `20261121` gibi Latin rakamlarıyla ve miladi takvimle yazılmalı.

**`CultureInfo.InvariantCulture`**, belirli bir dile bağlı olmayan sabit bir dil ayarı. Tarih hangi tarayıcıda üretilirse üretilsin aynı yazılıyor.

### Özel karakterler

```csharp
// Metin değerlerinde \ ; , ve satır sonu özel anlam taşıyor, önlerine \ konur.
private static string Escape(string text) => text
    .Replace("\\", "\\\\")
    .Replace(";", "\\;")
    .Replace(",", "\\,")
    .Replace("\r\n", "\\n")
    .Replace("\n", "\\n");
```

iCalendar'da bazı karakterlerin özel anlamı var: Virgül birden fazla değeri ayırıyor, noktalı virgül parametreleri ayırıyor. Kitap adında bu karakterler geçerse takvim adı yanlış okuyabilir. Bu yüzden önlerine `\` konuyor (**escape**). "Bilim, Felsefe" adı dosyaya `Bilim\, Felsefe` olarak yazılıyor ve takvimde yine "Bilim, Felsefe" görünüyor.

`\` karakterinin kendisi de önce çiftleniyor. Bu adım en başta yapılıyor. Sonra yapılsaydı, virgülün önüne eklenen `\` de çiftlenirdi.

### Satır sonları ve uzun satırlar

Standart iki kural koyuyor:

1. **Satırlar `\r\n` ile bitmeli.** `\r\n` (CRLF) Windows'un satır sonu. Linux ve macOS'ta satır sonu sadece `\n`. Bazı takvim uygulamaları sadece `\n` ile biten dosyaları da okuyor ama standart CRLF istiyor. Satırlar bu yüzden `Append("\r\n")` ile birleştiriliyor, ortama göre değişen `AppendLine` kullanılmadı.

2. **Bir satır en fazla 75 bayt olabilir.** Daha uzun satır bölünüyor ve devam satırı bir boşlukla başlıyor. Takvim uygulaması dosyayı okurken satır sonu ve boşluğu siliyor, iki parçayı birleştiriyor (**folding**).

```csharp
// Standart bir satırın en fazla 75 bayt olmasını istiyor; uzun satır bölünür ve devam satırı
// bir boşlukla başlar. Türkçe harfler UTF-8'de 2 bayt olduğu için karakter değil bayt sayılır.
private static string Fold(string line)
{
    const int maxBytes = 75;
    var result = new StringBuilder();
    var bytes = 0;

    foreach (var c in line)
    {
        var size = Encoding.UTF8.GetByteCount(c.ToString());
        if (bytes + size > maxBytes)
        {
            result.Append(LineBreak).Append(' ');
            bytes = 1; // devam satırının başındaki boşluk
        }
        result.Append(c);
        bytes += size;
    }
    return result.ToString();
}
```

Sınır karakter değil **bayt**. Dosya **UTF-8** ile kaydediliyor. UTF-8'de İngilizce harfler 1 bayt, "ş", "ğ", "ı", "ö" gibi Türkçe harfler 2 bayt yer kaplıyor. Karakter sayılsaydı, Türkçe harfi çok olan bir satır 75 karakteri geçmeden 75 baytı geçebilirdi.

Kod her karakterin bayt sayısını `Encoding.UTF8.GetByteCount` ile hesaplıyor. Sıradaki karakter satırı 75 baytın üstüne çıkaracaksa önce satırı bölüyor. Bölme bir harfin ortasından değil, iki harfin arasından yapılıyor. Böylece 2 baytlık bir Türkçe harf iki satıra ayrılıp bozulmuyor.

Yukarıdaki örnekte en uzun adlı kitap (B011) bu yüzden iki satıra bölündü: `...Uzun Bir Yol` ve ` culuğun Hikâyesi`. Takvimde başlık tek parça görünüyor.

## download.js

C#, tarayıcıda doğrudan dosya indiremiyor. Bunun için küçük bir JavaScript fonksiyonu yazıldı:

```js
window.kutuphane = window.kutuphane || {};

window.kutuphane.downloadFile = function (fileName, content, mimeType) {
    // Blob, metni UTF-8 olarak saklar; Türkçe karakterler bozulmaz.
    const blob = new Blob([content], { type: mimeType });
    const url = URL.createObjectURL(blob);

    // Görünmeyen bir link oluşturulup tıklanır; "download" niteliği tarayıcıya dosyayı açmak yerine indirmesini söyler.
    const link = document.createElement("a");
    link.href = url;
    link.download = fileName;
    document.body.appendChild(link);
    link.click();
    link.remove();

    // Geçici adres bellekte kalmasın.
    setTimeout(() => URL.revokeObjectURL(url), 0);
};
```

- **`window.kutuphane`:** Fonksiyon doğrudan `window`'a değil, `kutuphane` adlı bir nesnenin içine konuyor. Tarayıcının ya da başka bir kütüphanenin `downloadFile` adlı bir fonksiyonuyla çakışmasın diye.
- **`Blob`:** Tarayıcıda bellekte duran bir dosya. İçeriği C#'tan gelen metin.
- **`URL.createObjectURL`:** Bu bellekteki dosya için geçici bir adres oluşturuyor (`blob:http://localhost/...`).
- **`download` niteliği:** Normal bir link tıklanınca tarayıcı adresi açıyor. `download` niteliği taşıyan link ise adresteki dosyayı verilen adla indiriyor.
- **`revokeObjectURL`:** İndirme başladıktan sonra geçici adresi siliyor. Silinmezse dosya sayfa kapanana kadar bellekte kalır.

`index.html`'e Blazor'un kendi script'inden önce eklendi:

```html
<script src="js/download.js"></script>
<script src="_framework/blazor.webassembly.js"></script>
```

## LoanStatus: Takvime ekle butonu

```razor
@if (State != LoanState.Returned)
{
    <button type="button" class="btn btn-outline-secondary calendar-button"
            aria-describedby="@TitleId" @onclick="AddToCalendarAsync">
        Takvime ekle
    </button>
}
```

```csharp
[Inject]
private IJSRuntime JS { get; set; } = default!;

[Inject]
private TimeProvider Time { get; set; } = default!;

// Dosya her tıklamada o anki teslim tarihiyle üretilir; süre uzatıldıysa yeni tarih gelir.
private async Task AddToCalendarAsync()
{
    var content = CalendarFileBuilder.Build(Loan, BookTitle, Time.GetUtcNow().UtcDateTime);
    await JS.InvokeVoidAsync("kutuphane.downloadFile",
        CalendarFileBuilder.FileName(Loan), content, "text/calendar;charset=utf-8");
}
```

- **Sadece iade edilmemiş kayıtlarda:** Aktif ve gecikmiş kayıtlarda buton var. İade edilmiş bir kitabın teslim gününü takvime eklemenin anlamı yok, o kayıtlarda buton hiç çizilmiyor. Gecikmiş kayıtta da var, çünkü kullanıcı kitabı hâlâ getirmemiş.
- **`[Inject]`:** `@inject` ile aynı işi `@code` bölümünde yapıyor: Servisi Blazor'un servis kapsayıcısından alıyor.
- **`IJSRuntime`:** C#'tan JavaScript fonksiyonu çağırmanın yolu (#6'da localStorage için de kullanıldı). `InvokeVoidAsync("kutuphane.downloadFile", ...)` yukarıdaki fonksiyonu dosya adı, içerik ve dosya türüyle çağırıyor.
- **`text/calendar;charset=utf-8`:** Dosyanın türü. Tarayıcıya ve işletim sistemine bunun bir takvim dosyası olduğunu ve UTF-8 ile kaydedildiğini söylüyor.
- **Dosya adı:** `LIB-2026-101.ics`. Kullanıcı birden fazla kitabın dosyasını indirirse dosyalar birbirinin üzerine yazılmıyor.
- **Her tıklamada yeni dosya:** Dosya kayıtta saklanmıyor, butona her basıldığında o anki teslim tarihiyle yeniden üretiliyor. Kullanıcı süreyi uzattıktan sonra butona tekrar basarsa yeni tarihli dosya iniyor.
- **`aria-describedby`:** Diğer iki buton gibi kitabın başlığına bağlı (#13). Ekran okuyucu "Takvime ekle" ile birlikte hangi kitabın dosyası olduğunu da okuyor.

Buton kartın diğer butonlarından (Süreyi Uzat, İade Et) daha az dikkat çeken bir renkte (`btn-outline-secondary`, gri çerçeveli). Ödünç kaydının asıl işlemi değil, ek bir kolaylık.

### Butonların yerleşimi

```css
@media (min-width: 576px) {
    /* Üç buton dar kartta tek satıra sığmazsa alt satıra geçsin. */
    .actions {
        flex-direction: row;
        flex-wrap: wrap;
    }
}
```

#13'te kartta iki buton vardı ve geniş ekranda yan yana duruyorlardı. Artık üç buton var. Geniş ekranda kayıtlar iki sütun halinde gösteriliyor (#16) ve kartlar dar. Üç buton tek satıra sığmayınca kartın dışına taşmasın diye `flex-wrap: wrap` eklendi. Sığmayan buton alt satıra geçiyor. Telefonda butonlar zaten alt alta.

## Tarayıcıda deneme

`/my-loans`'ta aktif bir kayıt için "Takvime ekle"ye basıldı. Dosyanın içeriğini görebilmek için tarayıcının geliştirici araçlarında `URL.createObjectURL` geçici olarak dinlendi ve oluşan dosya yakalandı:

- Dosya adı `LIB-2026-101.ics`, türü `text/calendar;charset=utf-8`.
- 15 satırın hepsi `\r\n` ile bitiyordu, tek başına `\n` yoktu.
- `DTSTART;VALUE=DATE:20261121` ve `DTEND;VALUE=DATE:20261122`, yani kaydın son teslim günü olan 21 Kasım.
- Başlıktaki "ş", "ğ", "ı", "â" harfleri bozulmamıştı. Uzun başlık iki satıra bölünmüştü ve iki satır da 75 baytın altındaydı.

Dosya bir takvim uygulamasına aktarılıp denenmedi.

## Testler

### CalendarFileBuilderTests

Sınıf Blazor'a bağlı olmadığı için testler düz xUnit ile yazıldı. Bütün testler sabit bir kayıtla ve sabit bir zamanla çalışıyor: ödünç kodu `LIB-2026-104`, son teslim 24 Kasım 2026, oluşturulma anı 10 Kasım 2026 09:30 UTC.

```csharp
// Uzun satırlar bölünmüş olabilir; okurken devam satırları birleştirilir (standarttaki "unfold").
private static List<string> Satirlar(string ics) =>
    ics.Replace("\r\n ", "").Split("\r\n", StringSplitOptions.RemoveEmptyEntries).ToList();
```

Testler dosyayı satırlara ayırmadan önce, bir takvim uygulamasının yapacağı gibi bölünmüş satırları birleştiriyor: "satır sonu + boşluk" siliniyor. Böylece başlık uzun olsa bile `SUMMARY:...` satırı tek parça kontrol edilebiliyor.

| Test | Kontrol ettiği |
|---|---|
| `Takvim_basi_ve_sonu_olmali` | **Issue'daki test.** İlk satır `BEGIN:VCALENDAR`, son satır `END:VCALENDAR`. Arada `BEGIN:VEVENT` ve `END:VEVENT` var. |
| `Teslim_tarihi_tum_gun_etkinligi_olmali` | **Issue'daki test.** `DTSTART;VALUE=DATE:20261124` ve `DTEND;VALUE=DATE:20261125`. |
| `Baslikta_kitap_adi_aciklamada_odunc_kodu_olmali` | **Issue'daki test.** `SUMMARY:Kitap iadesi: Yazılım Tasarımına Giriş` ve `DESCRIPTION:Ödünç kodu: LIB-2026-104`. |
| `UID_odunc_koduna_gore_DTSTAMP_verilen_zamandan_olmali` | **Issue'daki test.** `UID:LIB-2026-104@kutuphane-odunc-takip` ve `DTSTAMP:20261110T093000Z`. |
| `Satirlar_CRLF_ile_ayrilmali` | **Issue'daki test.** Dosya `\r\n` ile bitiyor ve içindeki her `\n`'in önünde `\r` var. |
| `Ay_sonundaki_teslimde_bitis_ertesi_ayin_ilk_gunu_olmali` | 30 Kasım teslimde bitiş `20261201`. |
| `Ozel_karakterler_kacirilmali` | "Bilim, Felsefe; ve Sanat" adı `Bilim\, Felsefe\; ve Sanat` olarak yazılıyor. |
| `Uzun_satirlar_75_bayttan_uzun_olmamali` | B011'in adıyla üretilen dosyada hiçbir satır 75 baytı geçmiyor. Birleştirilince başlık bozulmadan geri geliyor. |
| `Tarih_dil_ayarindan_bagimsiz_yazilmali` | Dil ayarı Tayca (`th-TH`) yapılınca da tarih `20261124` yazılıyor, Budist takvimindeki `25691124` değil. |
| `Dosya_adi_odunc_kodu_olmali` | Dosya adı `LIB-2026-104.ics`. |

### LoanStatusTests

`LoanStatus` artık `TimeProvider` kullandığı için #13'teki testlerin kurulumuna sabit bir saat eklendi:

```csharp
// "Takvime ekle" (#47) dosyanın oluşturulma anını TimeProvider'dan alıyor.
public LoanStatusTests()
{
    Services.AddSingleton<TimeProvider>(new FixedTimeProvider(new DateTime(2026, 11, 10, 9, 30, 0)));
}
```

Butonun JavaScript çağrısı, bUnit'in sahte JavaScript ortamıyla kontrol ediliyor (#6):

```csharp
[Fact]
public void Takvime_ekle_dosyayi_odunc_koduyla_indirmeli()
{
    JSInterop.SetupVoid("kutuphane.downloadFile", _ => true).SetVoidResult();
    var cut = Ciz(OrnekKayit(), AktifGun);

    cut.Find(".calendar-button").Click();

    var cagri = JSInterop.VerifyInvoke("kutuphane.downloadFile");
    Assert.Equal("LIB-2026-101.ics", cagri.Arguments[0]);
    var icerik = (string)cagri.Arguments[1]!;
    Assert.Contains("DTSTART;VALUE=DATE:20261115", icerik);
    Assert.Contains("SUMMARY:Kitap iadesi: Yazılım Tasarımına Giriş", icerik);
    Assert.Equal("text/calendar;charset=utf-8", cagri.Arguments[2]);
}
```

- **`SetupVoid(...)`:** Sahte ortama `kutuphane.downloadFile`'ın çağrılabileceğini söylüyor. bUnit katı modda çalışıyor: Ayarlanmamış bir JavaScript fonksiyonu çağrılırsa test hata veriyor.
- **`VerifyInvoke(...)`:** Fonksiyonun çağrıldığını kontrol ediyor ve çağrının argümanlarını döndürüyor. Test dosya adını, içeriği ve dosya türünü kontrol ediyor.

| Test | Kontrol ettiği |
|---|---|
| `Iade_edilmis_kayitta_Takvime_ekle_butonu_olmamali` | **Issue'daki test.** İade edilmiş kayıtta buton yok. |
| `Takvime_ekle_dosyayi_odunc_koduyla_indirmeli` | **Issue'daki test.** Yukarıdaki örnek. |
| `Iade_edilmemis_kayitta_Takvime_ekle_butonu_olmali` | Aktif ve gecikmiş kayıtta buton var. |
| `Sure_uzatildiktan_sonra_yeni_teslim_tarihiyle_indirilmeli` | Kaydın teslim tarihi 7 gün ileri alınıp kart yeniden çiziliyor. Butona basınca dosyada yeni tarih (`20261122`) var. |

Testler çalıştırıldı:

```powershell
dotnet test KutuphaneOdunc.Tests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   250, Atlanan:     0, Toplam:   250
```

```powershell
dotnet test KutuphaneOdunc.E2ETests
```

```
Başarılı!  - Başarısız:     0, Başarılı:    43, Atlanan:     0, Toplam:    43
```

14 yeni test eklendi (10 `CalendarFileBuilder`, 4 `LoanStatus`), toplam 250 testin hepsi geçti. Playwright testlerinin 43'ü de geçti. PR'da CI'daki iki iş de yeşil geçti.
