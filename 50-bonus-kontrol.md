# 50 - Bonus Özellikler İçin Uçtan Uca, Responsive ve Erişilebilirlik Kontrolü

İlgili issue: #50 · PR: #74

#39–#49 arasında ödevin istediklerine ek olarak bonus özellikler yapıldı: profil, menüdeki profil alanı ve ödünç rozeti, bildirimler, özet kutuları, kayıtlarda kişi filtresi, "Teslimi yaklaşıyor" etiketi, takvime ekle, benzer kitaplar ve sıralama. #17 ve #18'de uygulamanın ilk hali ekran genişlikleri, klavye ve erişilebilirlik açısından kontrol edilmişti. Bu issue, aynı kontrolleri yeni özellikler için tekrarlıyor.

#17'de kontroller elle yapılmıştı: tarayıcıda ekran boyutu değiştirilip bakıldı, Tab'a basılıp odak izlendi. Bu sefer kontroller **tekrar çalıştırılabilir otomatik testler** olarak yazıldı. Testler #18'de kurulan Playwright projesinde (`KutuphaneOdunc.E2ETests`) duruyor ve her PR'da CI'da çalışıyor. Biri ileride bir sayfayı bozarsa testler bunu yakalıyor.

Testler iki gerçek erişilebilirlik hatası buldu. İkisi de kendi `hata` issue'sunda düzeltildi: #67 ve #71.

## Ne kontrol edildi?

| Kontrol | Test dosyası | Test sayısı |
|---|---|---|
| Uçtan uca senaryo (issue'daki 8 adım) | `BonusSenaryoTestleri.cs` | 2 |
| 375 / 768 / 1280 piksel genişlikte yana taşma | `ResponsiveTestleri.cs` | 18 (6 ekran × 3 genişlik) |
| Sadece klavyeyle akışlar | `KlavyeTestleri.cs` | 8 |
| WCAG 2.0 / 2.1 A ve AA kuralları (axe-core) | `ErisilebilirlikTestleri.cs` | 8 |
| `/profile` için Lighthouse Accessibility skoru | Elle | — |

Testler #18'deki ortak tabanı (`E2ETest`) kullanıyor. Sayfaya gitme, sayfayı yenileme, localStorage'ı değiştirme ve kitap ödünç alma için yazılmış yardımcılar (`GitAsync`, `YenileAsync`, `DepolamayiDegistirAsync`, `OduncAlAsync`, `KayitKarti`) yeniden yazılmadı, aynen kullanıldı. Her test kendi tarayıcı bağlamıyla ve boş bir localStorage'la başlıyor. Testler birbirini etkilemiyor.

## Uçtan uca senaryo

Issue'daki 8 adım tek bir test olarak yazıldı: `Bonus_ozellikler_uctan_uca_birlikte_calismali`. Bu test bonus özelliklerin tek tek değil, birlikte çalıştığını gösteriyor. Örneğin profil, ödünç formunu dolduruyor. Ödünç alma, menüdeki rozeti ve bildirimi tetikliyor. İade, rozeti ve özeti güncelliyor.

Tek bir uzun testin bir zayıflığı var: Bir adım başarısız olursa sonraki adımlar çalışmıyor ve test çıktısından hangi adımda kalındığı hemen anlaşılmıyor. Bunu çözmek için her adım küçük bir yardımcının içinde çalışıyor:

```csharp
// Adım başarısız olursa hangi adımda kalındığı test çıktısında görünsün.
private static async Task Adim(string ad, Func<Task> adim)
{
    try
    {
        await adim();
    }
    catch (Exception ex)
    {
        throw new Exception($"Adım başarısız: {ad}{Environment.NewLine}{ex.Message}", ex);
    }
}
```

```csharp
await Adim("1. Profil oluştur → avatar ve ad menüde görünüyor", async () =>
{
    await GitAsync("/profile");
    // ...
});
```

- **`Func<Task>`:** Parametre olarak verilen, `await` edilebilen bir kod parçası. Her adımın kodu bu şekilde yardımcıya veriliyor.
- **`try` / `catch`:** Adımın içinde bir kontrol başarısız olursa hata yakalanıyor ve mesajın başına adımın adı eklenip tekrar fırlatılıyor. Test çıktısında "Adım başarısız: 5. Teslim tarihi 2 gün sonraya çekilince..." gibi bir satır görünüyor.

| Adım | Ne yapılıyor | Ne kontrol ediliyor |
|---|---|---|
| 1 | `/profile`'da profil kaydediliyor. | "Profiliniz kaydedildi." mesajı. Menüdeki profil alanında "AY" ve "Ayşe Yılmaz". Linkin okunan adı "Profilim: Ayşe Yılmaz". |
| 2 | B001 için "Ödünç Al". | Form profilden dolu (#41), profil notu yok. Gönderince sonuç kutusunda ödünç kodu, başarı bildirimi (#43), menüdeki rozet "1" (#45). |
| 3 | `/my-loans`'ta "Takvime ekle". | Dosya adı ödünç kodu + `.ics`. İçerik `BEGIN:VCALENDAR` ile başlıyor, `END:VCALENDAR` ile bitiyor, kitap adı, teslim tarihi (bugün + 14) ve `UID` doğru (#47). |
| 4 | B003, form değiştirilerek başka bir ad ve e-postayla ödünç alınıyor. | Rozet "2", özette 2 aktif. "Sadece benim kayıtlarım" seçilince 1 kayıt ve özette 1 aktif. "Tüm kayıtlar" ile tekrar 2 (#42, #46). |
| 5 | B001'in teslim tarihi localStorage'da 2 gün sonraya çekiliyor. | B001'de "Teslimi yaklaşıyor" etiketi ve "2 gün kaldı", B003'te etiket yok (#44). |
| 6 | B001 iade ediliyor. | Kayıt "Geçmiş"e geçiyor, rozet "1", özette 1 aktif ve 1 iade edilen. |
| 7 | `/profile`'da profil siliniyor (onay sorusuyla). | "Profiliniz silindi." Menüde "Profil oluştur". Yeni bir ödünç formu boş ve profil notu görünüyor. |
| 8 | `/my-loans` açılıp sayfa yenileniyor (F5). | İki kayıt duruyor, iade edilen "Geçmiş"te, rozet "1". Silinen profil geri gelmiyor, filtre gösterilmiyor (K11). |

### 3. adım: indirilen dosyanın yakalanması

```csharp
var indirme = await Page.RunAndWaitForDownloadAsync(() =>
    KayitKarti(Kitap1).Locator(".calendar-button").ClickAsync());

Assert.Equal($"{kod1}.ics", indirme.SuggestedFilename);
var icerik = await File.ReadAllTextAsync((await indirme.PathAsync())!);
Assert.StartsWith("BEGIN:VCALENDAR\r\n", icerik);
Assert.EndsWith("END:VCALENDAR\r\n", icerik);
Assert.Contains($"SUMMARY:Kitap iadesi: {Kitap1}", icerik);
Assert.Contains($"DTSTART;VALUE=DATE:{Bugun.AddDays(14):yyyyMMdd}", icerik);
```

- **`RunAndWaitForDownloadAsync(...)`:** Verilen işi (butona tıklamayı) yapıyor ve tarayıcının bir dosya indirmesini bekliyor. İndirme olmazsa test belli bir süre sonra başarısız oluyor.
- **`SuggestedFilename`:** Tarayıcıya önerilen dosya adı. #47'deki `download` niteliğinden geliyor.
- **`PathAsync()`:** Playwright indirilen dosyayı geçici bir klasöre kaydediyor. Test dosyayı oradan okuyup içeriğini kontrol ediyor.

#47'nin kendi testleri dosyayı üreten C# sınıfını ve butonun JavaScript çağrısını ayrı ayrı denemişti. Bu adım, gerçek tarayıcıda dosyanın gerçekten indiğini gösteriyor.

### 5. adım: localStorage'ı değiştirmek

Issue bu adımda "DevTools'ta bir kaydın `dueDate`'ini 2 gün sonraya çek" diyordu. Test bunu `DepolamayiDegistirAsync` ile yapıyor. Bu yardımcı sayfada bir JavaScript çalıştırıyor ve sayfayı yeniliyor (#18):

```csharp
await DepolamayiDegistirAsync($$"""
    const loans = JSON.parse(localStorage.getItem('kutuphane.loans'));
    const d = new Date(); d.setDate(d.getDate() + 2);
    const pad = n => String(n).padStart(2, '0');
    loans.find(l => l.Id === '{{kod1}}').DueDate = `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}T00:00:00`;
    localStorage.setItem('kutuphane.loans', JSON.stringify(loans));
    """);
```

- localStorage'daki alan adları büyük harfle başlıyor (`DueDate`, `Id`), çünkü #6'daki `LocalStorageService` C# nesnelerini olduğu gibi JSON'a çeviriyor.
- **`$$"""..."""`:** C#'ın çok satırlı metin yazımı (**raw string literal**). İçindeki `{` ve `}` karakterleri metnin parçası sayılıyor, sadece `{{...}}` C# değişkeni olarak dolduruluyor. Bu sayede JavaScript kodu kaçış karakterlerine boğulmadan yazılabiliyor. Ödünç kodu `{{kod1}}` ile JavaScript'e yerleştiriliyor.

Test bugünün tarihini bilgisayarın saatinden alıyor. Uygulama da gerçek saati kullanıyor (#6). Test gece yarısını geçerken çalışırsa iki taraf farklı günleri "bugün" sayabilir. Kodda bu bir yorumla belirtildi.

Senaryoya ek olarak bir test daha var: `Kaydedilen_profil_yenilemeden_sonra_menude_durmali`. 8. adım silinmiş bir profilin geri gelmediğini kontrol ediyor. Bu test de kayıtlı bir profilin sayfa yenilenince menüde ve formda durduğunu kontrol ediyor.

## Responsive testleri

Altı ekran, üç genişlikte açılıyor:

| Ekran | Ne görünüyor |
|---|---|
| `/books` | Arama, kategori, sıralama ve "Sadece ödünç alınabilir olanlar" (#49) |
| `/books/B011` | Benzer kitaplar (#48). B011 adı en uzun kitap. |
| `/my-loans` | Özet kutuları (#46), filtre (#42), aktif, gecikmiş ve iade edilmiş kayıtlar |
| Menü | Ödünç rozeti (#45) ve profil alanı (#40) |
| `/profile` | Avatar ve form, ayrıca silme sorusu açıkken (#39) |
| Bildirim | Ödünç alma sonrası çıkan bildirim (#43) |

Her ekran 375 (telefon), 768 (tablet) ve 1280 (dizüstü) piksel genişlikte açılıyor. Genişlik xUnit'in **`[Theory]`** ve **`[InlineData]`** özellikleriyle veriliyor. Aynı test her genişlik için ayrı bir test olarak çalışıyor:

```csharp
[Theory]
[InlineData(375)]
[InlineData(768)]
[InlineData(1280)]
public async Task Profil_sayfasi_ve_silme_sorusu_tasmamali(int genislik)
{
    await GenislikAyarlaAsync(genislik);
    // ...
}
```

Her testte, #17'de elle yapılan taşma kontrolü kullanılıyor:

```csharp
var olcu = await Page.EvaluateAsync<int[]>(
    "() => [document.documentElement.scrollWidth, document.documentElement.clientWidth]");

Assert.True(olcu[0] <= olcu[1],
    $"{ekran} ekranı {genislik}px genişlikte yana taşıyor: içerik {olcu[0]}px, görünen alan {olcu[1]}px.");
```

`scrollWidth` içeriğin gerçek genişliği, `clientWidth` görünen alanın genişliği. İçerik görünen alandan genişse sayfa yana kayıyor demek.

Testlerin hepsi için gereken veriyi elle oluşturmak (profil kaydetmek, üç kitap ödünç almak, birini iade etmek) yavaş olurdu. Bu yüzden profil ve üç kayıt doğrudan localStorage'a yazılıyor: biri bu profilin aktif kaydı, biri başka birinin gecikmiş ve uzatılmış kaydı, biri iade edilmiş kayıt. Böylece özet kutularında, etiketlerde ve filtrede her durum aynı anda görünüyor.

**Menü 375 pikselde kapalı.** 640 pikselden dar ekranlarda menü bir butonun arkasında (#9). Menüdeki rozet ve profil alanı kontrol edilmeden önce menü butonuna basılıyor.

**Bildirim testi** taşmaya ek olarak bildirimin ekranın içinde kaldığını da kontrol ediyor. Bildirim sayfanın köşesinde sabit duruyor ve sayfanın kendisi taşmasa da ekranın kenarından dışarı çıkabilirdi:

```csharp
var kutu = await Page.Locator(".toast-item").BoundingBoxAsync();
Assert.True(kutu!.X >= 0 && kutu.X + kutu.Width <= genislik, ...);
```

`BoundingBoxAsync()`, elemanın ekrandaki konumunu ve boyutunu veriyor.

### Ekran görüntüleri

Testler her ekranın her genişlikte ekran görüntüsünü alabiliyor. Ama sadece **`E2E_EKRAN_KLASORU`** ortam değişkeni verilirse:

```csharp
private static readonly string? EkranKlasoru = Environment.GetEnvironmentVariable("E2E_EKRAN_KLASORU");

private async Task EkranGoruntusuAsync(string ekran, int genislik, bool tamSayfa)
{
    if (string.IsNullOrWhiteSpace(EkranKlasoru))
        return;
    // ...
    await Page.ScreenshotAsync(new()
    {
        Path = Path.Combine(EkranKlasoru, $"50-{ekran}-{genislik}.png"),
        FullPage = tamSayfa,
        Animations = ScreenshotAnimations.Disabled
    });
}
```

- **Ortam değişkeni** (environment variable): Programa dışarıdan verilen bir ayar. Testler CI'da da çalışıyor ve orada görüntüleri kaydedecek bir klasör yok. Değişken verilmezse görüntü alınmıyor. Bilgisayarda bir klasör verilerek çalıştırılınca 21 görüntü (7 ekran × 3 genişlik, silme sorusu ayrı sayıldı) o klasöre yazılıyor.
- **`FullPage`:** Sayfanın sadece görünen kısmını değil tamamını çekiyor. Kitap listesi ve menü için kapalı. Bütün kitap listesi 3.600 piksel uzunluğunda bir görüntü yapıyordu, sıralama alanlarını görmek için ekranın üstü yeterli.
- **`Animations = Disabled`:** Bildirimin giriş animasyonu bitmiş haliyle çekiliyor.

## Klavye testleri

Fare kullanılmadan, sadece **Tab** (sonraki eleman), **Shift + Tab** (önceki eleman), **Enter** ve **Boşluk** tuşlarıyla akışlar yapılıyor. Bir elemana tıklamak yerine odak o elemana Tab ile getiriliyor:

```csharp
// Odak hedefe gelene kadar Tab'a basar. Hedefe ulaşılamazsa elemana klavyeyle gidilemiyor demektir.
private async Task TabIleGitAsync(ILocator hedef, int enFazla = 60)
{
    for (var i = 0; i < enFazla; i++)
    {
        if (await hedef.EvaluateAsync<bool>("e => e === document.activeElement"))
            return;
        await Klavye.PressAsync("Tab");
    }
    Assert.Fail($"{hedef} elemanına {enFazla} Tab basışında ulaşılamadı.");
}
```

`document.activeElement` o an odaklanmış eleman. Hedefe 60 Tab basışında ulaşılamazsa test başarısız oluyor. Bu, o elemana klavyeyle gidilemediği anlamına geliyor.

Kritik adımlarda odağın doğru yere gittiği Playwright'ın **`ToBeFocusedAsync()`** kontrolüyle doğrulanıyor. #17, #39 ve #48'de, bir işlemden sonra kaybolan odak için düzeltmeler yapılmıştı. Bu testler o düzeltmelerin çalıştığını otomatik olarak kontrol ediyor.

| Test | Akış | Odak kontrolleri |
|---|---|---|
| `Profil_klavyeyle_olusturulmali` | Tab ile ad alanı, yaz, Tab, e-posta, yaz, Enter | Kaydedince odak "Profiliniz kaydedildi." mesajında |
| `Profil_silme_sorusu_klavyeyle_iptal_edilip_onaylanmali` | "Profili sil"e Enter, "Vazgeç"e Boşluk, tekrar sil, Tab ile "Evet", Enter | Soru açılınca odak soruda, Vazgeç'ten sonra "Profili sil"de, silince mesajda |
| `Kitap_klavyeyle_profilden_dolu_formla_odunc_alinmali` | Tab ile kitap kartı, Enter, "Ödünç Al", Enter, gönder butonu, Enter, Tab, Enter | Gönderince odak sonuç kutusunda, bir Tab sonra "Ödünç kayıtlarıma git" linkinde |
| `Sure_klavyeyle_uzatilip_kitap_iade_edilmeli` | Tab ile "Süreyi Uzat", Enter, Tab ile "İade Et", Enter | İki işlemden sonra da odak mesaj kutusunda |
| `Sadece_benim_kayitlarim_klavyeyle_secilmeli` | Tab ile "Sadece benim kayıtlarım", Boşluk, Shift + Tab, Enter | Shift + Tab ile odak "Tüm kayıtlar"da |
| `Siralama_ve_stok_filtresi_klavyeyle_degistirilmeli` | Tab ile sıralama listesi, aşağı ok, Tab ile onay kutusu, Boşluk | — |
| `Benzer_kitaba_klavyeyle_gecince_odak_yeni_basliga_gitmeli` | Tab ile benzer kitap kartı, Enter, Tab | Odak yeni kitabın başlığında, bir Tab sonra "Ödünç Al"da (#48) |
| `Takvime_ekle_klavyeyle_dosya_indirmeli` | Tab ile "Takvime ekle", Enter | `.ics` dosyası iniyor |

Açılır listeler (`<select>`) klavyeyle aşağı ve yukarı ok tuşlarıyla değiştiriliyor. Playwright'ın `SelectOptionAsync` metodu seçimi doğrudan yaptığı için klavye testi sayılmazdı, kullanılmadı. Onay kutusu ve filtre butonları Boşluk ile, linkler ve diğer butonlar Enter ile çalışıyor. Bu, tarayıcıların standart klavye davranışı.

## Erişilebilirlik taraması (axe-core)

**axe-core**, Deque firmasının geliştirdiği açık kaynaklı bir erişilebilirlik test motoru. Sayfayı tarayıp WCAG kurallarına uymayan yerleri buluyor: yetersiz renk kontrastı, etiketi olmayan form alanları, adı olmayan butonlar, yanlış ARIA kullanımı gibi. Chrome'daki Lighthouse'un Accessibility bölümü de bu motoru kullanıyor.

E2E projesine **`Deque.AxeCore.Playwright`** NuGet paketi (4.14.0) eklendi. Paket axe-core'u Playwright'ın açtığı sayfaya yükleyip çalıştırıyor:

```csharp
// Sadece WCAG 2.0 ve 2.1'in A ve AA kuralları. axe'nin "best practice" kuralları WCAG şartı değil.
private static readonly AxeRunOptions WcagKurallari = new()
{
    RunOnly = new RunOnlyOptions
    {
        Type = "tag",
        Values = new List<string> { "wcag2a", "wcag2aa", "wcag21a", "wcag21aa" }
    }
};
```

- **WCAG** (Web Content Accessibility Guidelines): Web sayfalarının erişilebilirliği için uluslararası kurallar. Kurallar A (en temel), AA ve AAA düzeylerine ayrılıyor. Genelde hedeflenen düzey AA.
- **`RunOnly`:** axe'nin sadece bu etiketleri taşıyan kurallarını çalıştırıyor. axe'nin bir de "best practice" (iyi uygulama) kuralları var. Örneğin "bütün içerik bir bölge (landmark) içinde olmalı". Bunlar WCAG şartı değil, ihlal sayılmaları istenmedi.

```csharp
private async Task TaraAsync()
{
    // Bildirim 0,2 sn'lik bir geçişle (opacity 0 → 1) ekrana giriyor. Geçişin ortasında taranırsa yazı yarı saydam
    // olduğu için kontrast düşük ölçülüyor. Kullanıcının gördüğü durağan hal taransın diye animasyonların bitmesi bekleniyor.
    await Page.WaitForFunctionAsync("() => document.getAnimations().every(a => a.playState !== 'running')");

    var sonuc = await Page.RunAxe(WcagKurallari);

    if (sonuc.Violations.Length == 0)
        return;

    // Test başarısız olursa hangi kuralın, nerede bozulduğu mesajda görünsün.
    var mesaj = new StringBuilder($"{Page.Url} sayfasında {sonuc.Violations.Length} erişilebilirlik ihlali:");
    foreach (var ihlal in sonuc.Violations)
    {
        mesaj.AppendLine().Append($"- {ihlal.Id} ({ihlal.Impact}): {ihlal.Help}");
        foreach (var eleman in ihlal.Nodes)
            mesaj.AppendLine().Append($"    {eleman.Target}");
    }
    Assert.Fail(mesaj.ToString());
}
```

- **`RunAxe(...)`:** Sayfayı tarıyor ve sonuçları döndürüyor. `Violations`, bozulan kuralların listesi.
- **Hata mesajı:** Test başarısız olursa her ihlal için kuralın adı (`color-contrast`), önemi (`serious`), açıklaması ve sorunlu elemanın seçicisi (`.btn-outline-secondary`) yazılıyor. Hata bu mesajdan bulunabiliyor.

### Animasyon beklemesi

İlk çalıştırmada iki testte bildirim metni için `color-contrast` ihlali çıktı. Ama bildirimin kendi taraması geçmişti. Sebep animasyondu: Bildirim ekrana 0,2 saniyelik bir geçişle, saydamdan görünür hale gelerek giriyor (#43). Başarısız olan iki testte tarama, bildirim çıktıktan hemen sonra, yani geçişin ortasında yapılmıştı. O anda yazı yarı saydam olduğu için kontrast düşük ölçüldü.

Kullanıcı bildirimi geçiş bittikten sonra okuyor. WCAG da kontrastı elemanın durağan hali için ölçüyor. Bu bir uygulama hatası değil, taramanın zamanlamasıydı. Bu yüzden taramadan önce sayfadaki animasyonların bitmesi bekleniyor:

- **`document.getAnimations()`:** Sayfadaki bütün CSS animasyonlarının ve geçişlerinin listesi.
- **`playState !== 'running'`:** Animasyon şu an oynamıyor.
- **`WaitForFunctionAsync(...)`:** Verilen JavaScript `true` döndürene kadar bekliyor.

Bu değişiklikten sonra bildirim ihlali kayboldu ama diğer hata (aşağıdaki #67) kaldı. Yani bekleme gerçek bir hatayı gizlemedi.

### Taranan sayfalar

| Test | Taranan durumlar |
|---|---|
| `Kitaplar_sayfasi_WCAG_ihlali_icermemeli` | `/books` |
| `Kitap_detayi_form_acikken_WCAG_ihlali_icermemeli` | `/books/B001`, ödünç formu açık |
| `Kitap_detayi_hatali_form_ve_sonuc_kutusuyla_WCAG_ihlali_icermemeli` | Boş gönderilmiş form (hata mesajları), sonra başarılı ödünç (sonuç kutusu ve bildirim) |
| `Odunc_kayitlari_kayit_profil_ve_filtre_varken_WCAG_ihlali_icermemeli` | `/my-loans`: profil, özet, filtre, aktif ve iade edilmiş kayıtlar, menüde rozet ve profil alanı. Sonra "Sadece benim kayıtlarım" seçiliyken tekrar. |
| `Profil_sayfasi_bos_dolu_ve_silme_sorusuyla_WCAG_ihlali_icermemeli` | `/profile`: boşken, profil kayıtlıyken, silme sorusu açıkken |
| `Bildirim_gorunurken_WCAG_ihlali_icermemeli` | Ödünç alma sonrası bildirim görünürken |
| `Bulunamayan_sayfa_WCAG_ihlali_icermemeli` | `/bu-sayfa-yok` (404) |
| `Bulunamayan_kitap_WCAG_ihlali_icermemeli` | `/books/B999` |

Sayfalar sadece açılış halleriyle değil, kullanıcının bir işlem yaptıktan sonra gördüğü halleriyle de taranıyor: hata mesajları, sonuç kutusu, bildirim, silme sorusu. Lighthouse sayfayı sadece açıldığı anki haliyle ölçüyor. Bu ara durumları göremiyor.

## Bulunan hatalar

| Issue | Hata | Bulan | Düzeltme |
|---|---|---|---|
| #67 | Menüdeki profil linkinin okunan adı, ekranda görünen yazıyı içermiyordu (WCAG 2.5.3). | axe: `label-content-name-mismatch` | PR #68 |
| #71 | Profil silme sorusundaki "Vazgeç" butonunun kontrastı 4,1:1'di (WCAG 1.4.3, en az 4,5:1). | axe: `color-contrast` | PR #73 |
| #69 | Menüde rozetli link iki satıra bölünüyordu, özet kutuları telefonda 2+1 diziliyordu. | Elle, canlı sitede ekran görüntüsü alırken | PR #70 |

Ayrıntılar kendi sayfalarında: [[67 - Profil Linkinin Erişilebilir Adı|67-profil-link-adi]], [[71 - Vazgeç Butonunun Kontrastı|71-vazgec-kontrast]], [[69 - Menüdeki Rozet ve Özet Kutuları|69-menu-ozet-gorunum]].

#71, #67 düzeltilene kadar görünmüyordu. Profil sayfası testi üç tarama yapıyor. Test ikinci taramada #67 yüzünden durduğu için silme sorusunun açık olduğu üçüncü taramaya hiç gelmiyordu.

Proje kuralına göre testler hatayı bulduğunda test değiştirilmedi, hata ayrı bir issue ve ayrı bir `fix/` branch'iyle düzeltildi. Düzeltmeler merge edildikten sonra `main` bu issue'nun branch'ine alındı ve testlerin hepsi geçti. Bu sayede bu PR'da CI yeşil geçebildi.

#67'nin düzeltmesinden sonra senaryo testinde iki satır değişti. Önceden profil linkinin `aria-label` niteliğine bakıyordu, `aria-label` kaldırıldığı için artık tarayıcının hesapladığı okunan adı kontrol ediyor:

```csharp
// Okunan ad aria-label'dan değil linkin içeriğinden geliyor (#67); tarayıcının hesapladığı ad kontrol ediliyor.
await Expect(ProfilAlani.Locator("a")).ToHaveAccessibleNameAsync($"Profilim: {Ad}");
```

### Testlerin yakalayamadığı

#69'daki iki görünüm sorunu bu testlerle yakalanmadı. Responsive testleri sadece sayfanın **yana taşıp taşmadığına** bakıyor. Bir yazının iki satıra bölünmesi ya da kutuların 2+1 dizilmesi taşma değil. Sayfa ekrana sığıyor, sadece düzgün görünmüyor. Bu tür sorunlar ancak gözle ya da ekran görüntüsü karşılaştırmasıyla (**görsel regresyon testi**) bulunabiliyor. #69 bu iki duruma ayrıca test eklenmesini istiyordu.

Otomatik erişilebilirlik testleri de her şeyi bulamıyor. axe'nin kuralları WCAG'ın ölçülebilir kısmını kapsıyor. Örneğin bir alt metnin görseli doğru anlatıp anlatmadığını ya da bir hata mesajının anlaşılır olup olmadığını ölçemiyor. Lighthouse da raporunda bunu söylüyor ve elle kontrol edilecek 10 madde listeliyor. Bu maddelerin bir kısmını (Tab sırası, odağın görünmesi, odağın yeni içeriğe gitmesi) klavye testleri karşılıyor.

## Lighthouse

`/profile` sayfası Chrome'un geliştirici araçlarında (F12) Lighthouse ile ölçüldü. Ayarlar: Navigation modu, Mobile cihaz, sadece Accessibility kategorisi. Ölçüm, #67 ve #71'in düzeltmeleri `main`'e girdikten sonra iki halde yapıldı:

| Durum | Accessibility |
|---|---|
| Profil boşken | 100 |
| Profil kayıtlıyken | 100 |

İkinci ölçüm önemli, çünkü #67'deki hata sadece profil kayıtlıyken çıkıyordu.

![Lighthouse, profil boşken: 100](images/50-lighthouse-profil-bos.webp)

![Lighthouse, profil kayıtlıyken: 100](images/50-lighthouse-profil-dolu.webp)

Lighthouse sayfayı açıldığı haliyle ölçüyor. Silme sorusu o anda kapalı olduğu için #71'deki kontrast hatası Lighthouse ile görülemezdi. axe testleri bu yüzden sayfayı soru açıkken de tarıyor.

## Elle yapılmayan

Issue, indirilen `.ics` dosyasının bir takvim uygulamasında açılmasını da istiyordu. Dosyanın biçimi #47'de ve bu issue'nun 3. adımında otomatik olarak kontrol edildi: başlangıç ve bitiş satırları, tarih, başlık, satır sonları. Ama dosya bir takvim uygulamasına (Google Takvim, Outlook) aktarılıp **denenmedi**.

## Testler

```powershell
dotnet test KutuphaneOdunc.Tests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   277, Atlanan:     0, Toplam:   277
```

```powershell
dotnet test KutuphaneOdunc.E2ETests
```

```
Başarılı!  - Başarısız:     0, Başarılı:    82, Atlanan:     0, Toplam:    82
```

Bu issue'da E2E projesine 36 test eklendi: senaryo 2, responsive 18, klavye 8, erişilebilirlik 8. Toplam 82 sayısına arkadaşımın aynı günlerde #45, #49 ve #69 için eklediği testler de dahil. Sayılar `main` bu issue'nun branch'ine alındıktan sonra, PR açılmadan önce alındı. PR'da CI'daki iki iş de (`build-test` ve `e2e`) yeşil geçti.
