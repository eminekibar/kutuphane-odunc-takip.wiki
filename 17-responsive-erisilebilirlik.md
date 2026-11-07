# 17 - Responsive ve Erişilebilirlik Kontrolü

İlgili issue: #17 · PR: #51

Bütün sayfalar bittikten sonra uygulamayı farklı ekran genişliklerinde ve sadece klavyeyle baştan sona denedik, Chrome Lighthouse ile erişilebilirlik ölçümü yaptık. Bu sayfada neleri nasıl kontrol ettiğimizi, bulduğumuz iki sorunu ve nasıl düzelttiğimizi anlatıyoruz.

Ödevin değerlendirme kriterlerinden biri (20 puan) "anlaşılır, erişilebilir ve responsive kullanıcı arayüzü". **Responsive**, sayfanın telefonda, tablette ve bilgisayarda ekrana uyacak şekilde düzenini değiştirmesi demek. **Erişilebilirlik** (accessibility), uygulamanın fare kullanamayan, ekranı göremeyen ya da renkleri ayırt edemeyen kullanıcılar tarafından da kullanılabilmesi demek.

## Neler kontrol edildi?

| Kontrol | Sonuç |
|---|---|
| 375px, 768px ve 1280px genişlikte bütün sayfalar | 768px'te kitap detay sayfası yana taşıyordu. Düzeltildi. |
| Sadece klavyeyle (Tab / Enter) bütün akış | İşlemden sonra odak kayboluyordu. Düzeltildi. |
| Chrome Lighthouse Accessibility skoru | Üç sayfada da 100. |
| Durum etiketleri sadece renge dayanmamalı | Sorun yok, bütün etiketlerde metin var. |

## Ekran genişlikleri

Üç genişlik seçildi:

- **375px:** Yaygın bir telefon genişliği.
- **768px:** Tablet. Uygulamanın düzeni bu genişlikte değişiyor: 641 pikselden geniş ekranlarda menü yukarıdan sola geçiyor (#9).
- **1280px:** Dizüstü bilgisayar.

Her genişlikte şu sayfalar açıldı: `/books`, `/books/B003` (ödünç alma formu açıkken), `/books/B999` (bulunamayan kitap) ve `/my-loans` (aktif, gecikmiş, uzatılmış ve iade edilmiş kayıtlarla). Bunlara ek olarak 375px'te `/books/B011` açıldı. B011, adı en uzun kitap. Uzun bir başlığın taşma ihtimali en dar ekranda en yüksek.

Taşmayı gözle aramak yerine tarayıcının geliştirici araçlarında şu kontrol çalıştırıldı:

```js
document.documentElement.scrollWidth > document.documentElement.clientWidth
```

`clientWidth` sayfanın görünen genişliği, `scrollWidth` içeriğin gerçek genişliği. İçerik görünen alandan genişse sayfa yana kayıyor demek. Bu kontrol, 768px'teki kitap detay sayfası dışında hepsinde temiz çıktı.

### Sorun: 768px'te detay sayfası taşıyordu

768px'te `/books/{id}` sayfasında görünen genişlik 753 piksel, içeriğin genişliği 797 pikseldi. Sayfa yana 44 piksel kayıyordu.

Sebep şuydu: 768px'te soldaki menü 240 piksel yer kaplıyor. İçeriğe, kaydırma çubuğu ve kenar boşlukları da çıkınca yaklaşık 450 piksel kalıyor. `BookDetails` bileşeni (#11) ise 768 pikselden itibaren kapağı ve bilgileri yan yana diziyordu:

```css
@media (min-width: 768px) {
    .book-details {
        grid-template-columns: 220px 1fr;
        /* ... */
    }
}
```

`@media (min-width: 768px)` ekranın genişliğine bakıyor, içeriğe kalan alana değil. Ekran 768 piksel olunca kural uygulanıyordu ama menü yüzünden içeriğe o kadar yer kalmıyordu. 220 piksellik kapak, aradaki boşluk ve bilgilerin en dar hali (en uzun kelime ve "Ödünç alınabilir" etiketi) en az 494 piksel istiyordu.

İkinci bir sebep daha vardı. Sayfanın düzeni bir **flex** düzeni: menü ve içerik (`main`) yan yana duruyor ve `main` kalan alanı dolduruyor (`flex: 1`). Ama flex düzenindeki bir öğe varsayılan olarak içeriğinden daha dar olamıyor. İçerik 494 piksel isteyince `main` da 494 piksele genişliyor ve ekranın dışına taşıyordu.

İki yerde düzeltme yapıldı:

**`BookDetails.razor.css`:**

```css
/* 768px'te yan menüyle birlikte kapak ve bilgiler yan yana sığmıyor; bu yüzden 992px. */
@media (min-width: 992px) {
    .book-details {
        grid-template-columns: 220px minmax(0, 1fr);
        /* ... */
    }
}
```

- Kapak ve bilgiler artık 992 pikselden itibaren yan yana. 992px'te içeriğe yaklaşık 690 piksel kalıyor ve ikisi rahat sığıyor. 768px'te kapak üstte, bilgiler altta duruyor, tıpkı telefondaki gibi.
- `1fr` yerine `minmax(0, 1fr)`: Grid sütunu da flex öğesi gibi varsayılan olarak içeriğinden dar olamıyor. `minmax(0, 1fr)` "en az 0, en fazla kalan alanın tamamı" demek. Sütun gerekirse daralabiliyor, içindeki uzun yazılar alt satıra geçiyor.

**`MainLayout.razor.css`:**

```css
main {
    flex: 1;
    /* Flex öğesi varsayılan olarak içeriğinden dar olamaz; geniş içerik sayfayı yatay kaydırıyordu. */
    min-width: 0;
}
```

`min-width: 0`, `main`'in içeriğinden dar olabilmesine izin veriyor. Bu satır sadece bu sayfa için değil, bütün sayfalar için bir güvence. İleride bir sayfada geniş bir içerik olsa bile sayfanın tamamı yana kaymıyor.

Bu iki dosya #9 ve #11'de yazılmıştı. Düzeltmeden sonra detay sayfası 375px, 768px ve 1280px'te tekrar kontrol edildi, üçünde de taşma yoktu.

## Klavyeyle kullanım

Fare kullanamayan kullanıcılar (ve ekran okuyucu kullananlar) sayfada **Tab** ile ilerliyor, **Shift + Tab** ile geri gidiyor, **Enter** ile buton ve linkleri çalıştırıyor. O an Tab ile seçili olan elemana **odak** (focus) deniyor.

Bütün akış sadece klavyeyle denendi: `/books`'ta bir kitap seçmek, ödünç almak, kayıtlara gitmek, süreyi uzatmak ve iade etmek.

Kontrol edilenler:

- **Her şeye klavyeyle ulaşılıyor mu?** Arama kutusu, kategori listesi, kitap kartları, Ödünç Al, form alanları, Uzat ve İade Et butonlarının hepsine Tab ile geliniyor. Kitap kartları `<button>` olarak yazıldığı için (#10) Enter ile açılıyor.
- **Sıra mantıklı mı?** Tab sırası ekrandaki sırayla aynı: `/books`'ta başlık, arama, kategori, sonra kartlar soldan sağa.
- **Odak görünüyor mu?** Odaklanan elemanın etrafında bir çerçeve görünüyor. Klavye kullanan biri nerede olduğunu görebiliyor.
- **Sayfa değişince odak nereye gidiyor?** `App.razor`'daki `FocusOnNavigate` sayesinde odak yeni sayfanın `<h1>` başlığına geçiyor (#9). Ekran okuyucu yeni sayfanın adını hemen okuyor.

### Sorun: İşlemden sonra odak kayboluyordu

Detay sayfasında form doldurulup Enter'a basılınca ödünç alma çalışıyordu. Ama sonra Tab'a basınca odak sayfanın en başına, menüdeki "Kütüphane Ödünç Takip" yazısına gidiyordu. "Ödünç kayıtlarıma git" linkine ulaşmak için menüyü, geri linkini ve kitap bilgilerini tek tek geçmek gerekiyordu.

Sebep: Odak, formun içindeki e-posta alanındaydı. Form gönderilince sayfa formu kaldırıp yerine sonuç kutusunu koyuyor. Odaklanan eleman ekrandan kalkınca tarayıcı odağı sayfanın kendisine (`<body>`) veriyor. Bir sonraki Tab da sayfanın en başından başlıyor.

`/my-loans`'ta da aynı şey oluyordu:

- "İade Et"e basılınca kart "Geçmiş" bölümüne taşınıyor. Odaklanan buton ekrandan kalkıyor.
- "Süreyi Uzat"a basılınca buton pasif oluyor. Tarayıcı pasif bir elemanda odağı tutmuyor.

Düzeltme, işlemden sonra odağı sonuç mesajına taşımak. Kitap detay sayfasında (`BookDetail.razor`):

```razor
@* tabindex="-1": kutu Tab sırasına girmez ama koddan odaklanabilir. *@
<div @ref="resultBox" tabindex="-1"
     class="alert @(result.Success ? "alert-success" : "alert-danger") result"
     role="@(result.Success ? "status" : "alert")">
    <!-- ... -->
</div>
```

```csharp
private async Task BorrowAsync(BorrowFormModel form)
{
    result = await Library.BorrowAsync(book!.Id, form);
    showForm = false;
    focusResult = true;
}

private ElementReference resultBox;
private bool focusResult;

protected override async Task OnAfterRenderAsync(bool firstRender)
{
    if (focusResult)
    {
        focusResult = false;
        await resultBox.FocusAsync();
    }
}
```

- **`@ref="resultBox"`:** Blazor'da bir HTML elemanına koddan ulaşmanın yolu. `resultBox` değişkeni bu `<div>`'i gösteren bir **`ElementReference`** oluyor.
- **`tabindex="-1"`:** Normalde `<div>` odaklanamıyor, sadece buton, link ve form alanları odaklanabiliyor. `tabindex="-1"` elemanı koddan odaklanabilir yapıyor ama Tab sırasına eklemiyor. Kullanıcı Tab'la gezerken bu kutuda durmuyor.
- **`FocusAsync()`:** Odağı elemana taşıyor.
- **Neden `OnAfterRenderAsync`?** Sonuç kutusu, `BorrowAsync` çalışırken henüz ekranda yok. Blazor sayfayı yeniden çizdikten sonra oluşuyor. `OnAfterRenderAsync`, Blazor her çizimi bitirdiğinde çalışan yaşam döngüsü metodu. `focusResult` değişkeni "bir sonraki çizimden sonra odağı taşı" diye not bırakıyor. Odak taşındıktan sonra not siliniyor. Böylece sonraki çizimlerde odak tekrar taşınmıyor.

Artık form gönderilince odak sonuç kutusuna geliyor. Ekran okuyucu kutudaki "Kitap ödünç alındı. Ödünç kodu ..." metnini okuyor. Bir sonraki Tab doğrudan "Ödünç kayıtlarıma git" linkine gidiyor.

`/my-loans`'ta (`MyLoans.razor`) da aynı yöntemle, uzatma ya da iadeden sonra odak mesaj kutusuna ("Süre 7 gün uzatıldı...", "Kitap iade edildi.") taşınıyor.

Düzeltmeden sonra akış baştan sona denendi:

1. `/books`'ta Tab ile bir kitap kartına gelinip Enter'a basıldı. Detay sayfası açıldı, odak kitabın adındaydı.
2. Tab ile "Ödünç Al"a gelinip Enter'a basıldı. Form açıldı.
3. Tab ile ad soyad alanına geçilip yazıldı. Tab ile e-postaya geçilip yazıldı. Enter'a basıldı.
4. Odak yeşil sonuç kutusundaydı. Tab ile "Ödünç kayıtlarıma git" linkine gelinip Enter'a basıldı.
5. `/my-loans` açıldı, odak başlıktaydı. Tab ile "Süreyi Uzat"a gelinip Enter'a basıldı. Odak "Süre 7 gün uzatıldı" mesajına geldi.
6. Tab ile "İade Et"e gelinip Enter'a basıldı. Odak "Kitap iade edildi." mesajına geldi ve kayıt "Geçmiş" bölümüne geçti.

## Lighthouse

**Lighthouse**, Chrome'un geliştirici araçlarında (F12) gelen bir ölçüm aracı. Accessibility kategorisi sayfayı otomatik kontrol ediyor ve 0–100 arası bir skor veriyor. Kontrol ettiklerinden bazıları:

- Yazı ile zemin rengi arasındaki **kontrast** yeterli mi? Açık gri zemin üzerinde açık gri yazı okunmaz.
- Görsellerin `alt` metni var mı?
- Butonların ve linklerin bir adı var mı?
- Form alanlarının etiketi (`<label>`) var mı?
- Sayfanın dili (`<html lang="tr">`) belirtilmiş mi?
- Başlıklar sırayla mı (`h1`, sonra `h2`, sonra `h3`)?

Ölçüm Chrome'da, Navigation modunda, sadece Accessibility kategorisiyle yapıldı. `/my-loans` boşken kayıt kartları ölçüme girmeyeceği için önce iki kitap ödünç alındı ve biri iade edildi.

| Sayfa | Accessibility |
|---|---|
| `/books` | 100 |
| `/books/B001` | 100 |
| `/my-loans` | 100 |

Issue, skor 90'ın altındaysa uyarıların düzeltilmesini istiyordu. Üç sayfa da 100 aldığı için Lighthouse'a göre ek bir düzeltme gerekmedi.

Lighthouse skorunun altında "Additional items to manually check" diye 10 madde listeleniyor. Bunlar otomatik ölçülemeyen ve elle kontrol edilmesi gereken şeyler: odağın görünmesi, Tab sırasının mantıklı olması, odağın bir yerde sıkışıp kalmaması, yeni içerik çıkınca odağın oraya gitmesi gibi. Bunların önemli kısmı yukarıdaki klavye denemesinde kontrol edildi. "Yeni içerik çıkınca odağın oraya gitmesi" maddesi, bu işte düzeltilen sorunun ta kendisi.

Lighthouse'un 100 vermesi uygulamanın tamamen erişilebilir olduğunu göstermiyor. Lighthouse'un kendisi de sayfanın üstünde otomatik kontrollerin sorunların bir kısmını bulabildiğini yazıyor. Klavye denemesi bu yüzden ayrıca yapıldı.

## Durum etiketleri

Issue, durum etiketlerinin sadece renge dayanmamasını istiyordu. Renkleri ayırt edemeyen bir kullanıcı (renk körlüğü) kırmızı ile yeşili aynı görebilir. Durum sadece renkle gösterilseydi bu kullanıcı gecikmiş kaydı aktif kayıttan ayıramazdı.

Uygulamadaki bütün durum bilgileri renkle birlikte metinle de yazıyor:

| Nerede | Durum | Metin |
|---|---|---|
| Kayıt kartı (#13) | Yeşil | "Aktif" |
| Kayıt kartı | Kırmızı | "Gecikmiş" ve "X gün gecikti" |
| Kayıt kartı | Gri | "İade edildi" |
| Kayıt kartı | Mavi | "Uzatıldı" |
| Kitap kartı (#10) | Kırmızı | "Stokta yok" |
| Kitap detayı (#11) | Kırmızı kopya sayısı | Sayının kendisi ("0") ve butonun altında sebebi ("Şu an ödünç alınabilir kopya yok.") |
| İşlem sonrası mesaj (#15, #16) | Yeşil / kırmızı kutu | Mesajın kendisi |

Bu yüzden bu madde için kodda bir değişiklik gerekmedi.

## Testler

Odak düzeltmesi için iki bUnit testi eklendi.

```csharp
[Fact]
public void Odunc_sonrasi_odak_sonuc_kutusuna_tasinmali()
{
    ServisleriKaydet();
    var cut = SayfayiAc("B001");

    cut.Find(".borrow-button").Click();
    FormuDoldurVeGonder(cut);

    // FocusAsync'in hangi elemana çağrıldığı, elemanın bUnit'in verdiği referans kimliğiyle karşılaştırılıyor.
    cut.WaitForAssertion(() =>
    {
        var focus = JSInterop.VerifyFocusAsyncInvoke();
        var reference = (Microsoft.AspNetCore.Components.ElementReference)focus.Arguments[0]!;
        Assert.Equal(reference.Id, cut.Find(".result").GetAttribute("blazor:elementreference"));
    });
    Assert.Equal("-1", cut.Find(".result").GetAttribute("tabindex"));
}
```

`FocusAsync()` arka planda tarayıcıya bir JavaScript çağrısı yapıyor. bUnit'te gerçek tarayıcı olmadığı için bu çağrı bUnit'in sahte JavaScript ortamına gidiyor (#6) ve orada kaydediliyor.

- **`JSInterop.VerifyFocusAsyncInvoke()`:** `FocusAsync`'in çağrıldığını kontrol ediyor ve çağrının bilgisini döndürüyor. Hiç çağrılmadıysa test başarısız oluyor.
- **`focus.Arguments[0]`:** Odağın taşındığı elemanın `ElementReference`'ı.
- **`blazor:elementreference`:** bUnit, `@ref` verilen her elemana bu nitelikle bir kimlik yazıyor. Test, odağın taşındığı elemanın kimliği ile sonuç kutusunun kimliğini karşılaştırıyor. İkisi aynıysa odak gerçekten sonuç kutusuna taşınmış demek, başka bir elemana değil.

`/my-loans` için `Iade_sonrasi_odak_mesaj_kutusuna_tasinmali` testi aynı şekilde, iadeden sonra odağın mesaj kutusuna taşındığını kontrol ediyor.

Bir testte de küçük bir değişiklik yapıldı. Sonuç kutusunun HTML'i değiştiği için mesaj metninin etrafında boşluk oluşabiliyordu. `Odunc_reddedilirse_donen_mesaj_gorunmeli` testi metni birebir karşılaştırıyordu, oraya `.Trim()` eklendi. `Trim()` metnin başındaki ve sonundaki boşlukları siliyor.

Responsive düzeltme CSS'te olduğu için bUnit ile test edilemiyor. bUnit CSS dosyalarını yüklemiyor, sadece HTML'i çiziyor. O düzeltme yukarıda anlatıldığı gibi tarayıcıda üç genişlikte kontrol edildi.

Testler çalıştırıldı:

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:   143, Atlanan:     0, Toplam:   143
```

2 yeni test eklendi, toplam 143 testin hepsi geçti. PR'da CI (`build-test`) da aynı testleri çalıştırdı ve geçti.
