# 67 - Profil Linkinin Erişilebilir Adı

İlgili issue: #67 · PR: #68

Bu sayfada sol menüdeki profil alanının (#40) bir erişilebilirlik hatasını ve düzeltmesini anlatıyoruz. Hatayı #50'de yazılan otomatik erişilebilirlik testleri buldu. Dosyalar `KutuphaneOdunc/Components/ProfileBadge.razor` ve `KutuphaneOdunc.Tests/Components/ProfileBadgeTests.cs`.

## Hata

Profil kayıtlıyken menünün altındaki link ekranda şöyle görünüyordu:

```
(AY)  Ayşe Yılmaz
```

Linkin kodu şuydu:

```razor
<NavLink href="profile" aria-label="@Label">
    <span class="avatar" aria-hidden="true">AY</span>
    <span class="name">Ayşe Yılmaz</span>
</NavLink>
```

```csharp
private string Label => Profile is null ? "Profil oluştur" : $"Profilim: {Profile.FullName}";
```

- **Erişilebilir ad** (accessible name): Ekran okuyucunun bir link ya da buton için okuduğu ad. Normalde elemanın içindeki yazıdan oluşuyor. **`aria-label`** verilirse içerik yok sayılıyor ve ad olarak `aria-label`'ın değeri kullanılıyor.
- **`aria-hidden="true"`:** Elemanı ekran okuyucudan gizliyor, ama ekranda görünmeye devam ediyor.

#40'ta `aria-label` ile linkin adı "Profilim: Ayşe Yılmaz" yapılmıştı. Amaç, ekran okuyucu kullanan birinin bunun bir profil linki olduğunu anlamasıydı. Avatar da `aria-hidden` ile gizlenmişti, baş harflerin "A, Y" diye okunması gereksizdi.

#50'deki axe taraması profil kayıtlıyken bu linkte bir ihlal buldu:

```
- label-content-name-mismatch (serious): Elements must have their visible text as part of their accessible name
    a[href$="profile"]
```

Profil yokken ("Profil oluştur") ihlal yoktu.

### Kural: Label in Name

**WCAG 2.5.3 Label in Name** (A düzeyi): Bir elemanın üzerinde yazan metin, erişilebilir adının içinde geçmeli.

Bu kural özellikle **sesli komutla** bilgisayar kullananlar için var. Örneğin Windows'taki Sesli Erişim'i ya da Dragon gibi bir programı kullanan biri ekranda gördüğü yazıyı söyleyerek ("Ayşe Yılmaz'a tıkla") linke tıklıyor. Program bu yazıyı linkin erişilebilir adında arıyor. Ekranda görünen yazı adın içinde değilse link bulunamıyor.

### Sebep

İlk tahmin "Profilim:" önekinin sorun çıkardığıydı. Bunu doğrulamak için bir deneme yapıldı: `aria-label` geçici olarak öneksiz, sadece ad yapıldı.

```csharp
private string Label => Profile is null ? "Profil oluştur" : Profile.FullName;
```

Test yine aynı hatayla başarısız oldu. Yani sorun önek değildi.

Asıl sebep görünen "AY" harfleri. axe, linkin **ekranda görünen** yazısını "AY Ayşe Yılmaz" olarak okuyor. `aria-hidden` avatarı ekran okuyucudan gizliyor ama ekrandan gizlemiyor. Bu yüzden axe onu da görünen yazının parçası sayıyor. `aria-label` ise ("Ayşe Yılmaz" ya da "Profilim: Ayşe Yılmaz") "AY"yi içermiyordu.

Profil yokken sorun olmamasının sebebi de bu: O zaman avatarın içinde yazı değil bir ikon var, görünen yazı sadece "Profil oluştur". `aria-label` de "Profil oluştur".

## Düzeltme

Bu kural sadece `aria-label` (ya da `aria-labelledby`) kullanılan elemanlara uygulanıyor. `aria-label` olmayan bir elemanın adı zaten içindeki yazıdan oluştuğu için görünen yazıyla çelişemiyor.

Düzeltme, `aria-label`'ı kaldırıp linkin adını içeriğinden oluşturmak:

```razor
@* aria-label kullanılmıyor: ekranda görünen yazı ("AY Ayşe Yılmaz") okunan adın içinde geçmeliydi (WCAG 2.5.3, #67).
   Okunan ad linkin içeriğinden oluşuyor; avatar aria-hidden olduğu için atlanıyor, "Profilim: " öneki sadece ekran okuyucuya. *@
<NavLink href="profile">
    <span class="avatar @(Profile is null ? "no-profile" : null)" aria-hidden="true">
        ...
    </span>
    @if (Profile is not null)
    {
        <span class="visually-hidden">Profilim: </span>
    }
    <span class="name">@(Profile?.FullName ?? "Profil oluştur")</span>
</NavLink>
```

- **`aria-label` kaldırıldı.** Linkin adı artık içindeki yazıdan oluşuyor.
- **Avatar `aria-hidden` kaldı.** Ad hesaplanırken "AY" atlanıyor.
- **"Profilim: " öneki** linkin içine Bootstrap'in **`visually-hidden`** sınıfıyla eklendi. Bu sınıf yazıyı ekranda göstermiyor ama ekran okuyucu okuyor. Yazı 1 piksellik, kırpılmış bir alana yerleştiriliyor. `display: none` kullanılsaydı ekran okuyucu da okumazdı.
- Önek sadece profil varken ekleniyor. "Profil oluştur" zaten ne olduğunu anlatıyor.

Sonuç:

| | Ekranda | Ekran okuyucu okuyor |
|---|---|---|
| Profil varken | AY Ayşe Yılmaz | Profilim: Ayşe Yılmaz |
| Profil yokken | (ikon) Profil oluştur | Profil oluştur |

Ekran okuyucunun okuduğu ad #40'takiyle aynı. Ekranda değişen bir şey yok. Değişen, adın nereden geldiği: Önceden `aria-label`'dan, şimdi linkin içeriğinden. `Label` özelliği artık kullanılmadığı için silindi.

Görünen "AY" harfleri adın içinde değil, axe neden şikâyet etmiyor? Çünkü kural sadece `aria-label` olan elemanlara uygulanıyor. `aria-label` olmadan elemanın adı içeriğinden hesaplanıyor ve standart, `aria-hidden` olan içeriğin bu hesaba katılmamasını istiyor.

## Testler

### ProfileBadgeTests

#40'taki testler linkin `aria-label` niteliğini kontrol ediyordu. `aria-label` kalktığı için bu kontroller linkin okunan adına göre değişti. Okunan adı bulmak için küçük bir yardımcı yazıldı:

```csharp
// Ekran okuyucunun okuyacağı ad: linkin içindeki yazı, aria-hidden olan kısımlar (avatar) hariç (#67).
private static string OkunanAd(IRenderedComponent<ProfileBadge> cut)
{
    var link = cut.Find("a");
    var parcalar = link.Descendants().OfType<AngleSharp.Dom.IText>()
        .Where(t => t.ParentElement?.Closest("[aria-hidden='true']") is null)
        .Select(t => t.Text);
    return System.Text.RegularExpressions.Regex.Replace(string.Concat(parcalar), @"\s+", " ").Trim();
}
```

- **AngleSharp:** bUnit'in çizilen HTML'i incelemek için kullandığı kütüphane. `cut.Find(...)` bir AngleSharp elemanı döndürüyor.
- **`Descendants().OfType<IText>()`:** Linkin içindeki bütün yazı parçalarını (metin düğümlerini) buluyor.
- **`Closest("[aria-hidden='true']")`:** Yazının kendisinin ya da üstündeki elemanlardan birinin `aria-hidden` olup olmadığına bakıyor. Öyleyse yazı atlanıyor.
- **`Regex.Replace(..., @"\s+", " ")`:** HTML'deki satır sonlarını ve fazla boşlukları tek boşluğa indiriyor.

Bu, tarayıcıların ad hesabının basitleştirilmiş bir hali. Bu bileşen için yeterli: Linkin içinde sadece yazı ve `aria-hidden` bir avatar var.

| Test | Kontrol ettiği |
|---|---|
| `Profil_yokken_Profil_olustur_ve_kisi_ikonu_gorunmeli` | Okunan ad "Profil oluştur". Önceden `aria-label`'a bakıyordu. |
| `Profil_varken_bas_harfler_ve_ad_gorunmeli` | Okunan ad "Profilim: Ayşe Yılmaz". Önceden `aria-label`'a bakıyordu. |
| `Profil_kaydedilince_bilesen_yeniden_cizilmeli` | Kaydedince okunan ad "Profilim: ilker özgür". Önceden `aria-label`'a bakıyordu. |
| `Linkte_aria_label_olmamali_ve_gorunen_ad_okunan_adin_icinde_gecmeli` | **Yeni.** Linkte `aria-label` yok, ekrandaki ad ("Ayşe Yılmaz") okunan adın içinde geçiyor, görünmeyen önek "Profilim: ". |

Son test, biri ileride linke tekrar `aria-label` eklerse başarısız oluyor.

### #50'nin erişilebilirlik testleriyle doğrulama

Hatayı bulan axe testleri #50'nin branch'inde duruyordu ve henüz `main`'de değildi. Düzeltmenin hatayı giderdiğini görmek için bu testler düzeltme branch'ine geçici olarak getirildi ve çalıştırıldı. Commit'e eklenmediler.

1. Düzeltmeden önce: İki test `label-content-name-mismatch` ile başarısız oldu. Hata tekrar görüldü.
2. Öneksiz `aria-label` denemesi: Aynı hata. Sebep önek değil.
3. Düzeltmeden sonra: `label-content-name-mismatch` hiçbir taramada çıkmadı. `Odunc_kayitlari_kayit_profil_ve_filtre_varken_WCAG_ihlali_icermemeli` testi geçti.

`Profil_sayfasi_bos_dolu_ve_silme_sorusuyla_WCAG_ihlali_icermemeli` testi ise bu sefer başka bir yerde takıldı: profil silme sorusundaki "Vazgeç" butonunun kontrastı. Bu test sayfayı üç kez tarıyor: boş profil, kayıtlı profil ve silme sorusu açık. Önceden ikinci taramada bu hata yüzünden durduğu için üçüncü taramaya hiç gelmiyordu. O ayrı bir hata ve bu düzeltmenin konusu değil.

Testler çalıştırıldı:

```powershell
dotnet test KutuphaneOdunc.Tests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   273, Atlanan:     0, Toplam:   273
```

Bir yeni test eklendi ve üç test güncellendi, toplam 273 testin hepsi geçti. PR'da CI'daki iki iş de (`build-test` ve `e2e`) yeşil geçti.
