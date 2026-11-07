# 71 - Vazgeç Butonunun Kontrastı

İlgili issue: #71 · PR: #73

Bu sayfada profil sayfasındaki (#39) silme sorusunun "Vazgeç" butonunun renk kontrastı hatasını ve düzeltmesini anlatıyoruz. Hatayı #50'de yazılan otomatik erişilebilirlik testleri buldu. Değişen tek dosya `KutuphaneOdunc/Pages/Profile.razor.css`.

## Hata

"Profili sil"e basınca formun altında açık pembe bir kutuda "Emin misiniz? Evet / Vazgeç" sorusu çıkıyor. #50'deki axe taraması, soru açıkken şu ihlali buldu:

```
- color-contrast (serious): Elements must meet minimum color contrast ratio thresholds
    .btn-outline-secondary
```

**Kontrast oranı**, yazının rengi ile arkasındaki zeminin rengi arasındaki parlaklık farkı. 1:1 (aynı renk) ile 21:1 (beyaz üstüne siyah) arasında bir sayı. **WCAG 1.4.3 Kontrast (Asgari)** kuralı (AA düzeyi), normal boyuttaki yazı için en az **4,5:1** istiyor. Görme zorluğu olan biri, açık zeminde açık renkli bir yazıyı okuyamayabilir.

| | Renk |
|---|---|
| Soru kutusunun zemini | `#FDECEA` (açık pembe) |
| "Vazgeç" butonunun zemini | Saydam, yani kutunun pembesi görünüyor |
| "Vazgeç" yazısı | `#6c757d` (Bootstrap'in grisi) |
| Oran | Yaklaşık **4,1:1** |

"Vazgeç" butonu Bootstrap'in `btn-outline-secondary` sınıfını kullanıyor: gri çerçeveli, gri yazılı ve zemini saydam. Beyaz bir sayfada bu gri 4,7:1 ile kurala uyuyor. Pembe kutunun içine konunca zemin biraz koyulaştığı için oran 4,5'in altına düştü.

### Neden daha önce görünmedi?

#50'deki `Profil_sayfasi_bos_dolu_ve_silme_sorusuyla_WCAG_ihlali_icermemeli` testi profil sayfasını üç kez tarıyor: profil boşken, profil kayıtlıyken ve silme sorusu açıkken. İlk çalıştırmada test ikinci taramada #67'deki hata (menüdeki profil linkinin adı) yüzünden başarısız oldu ve üçüncü taramaya hiç gelmedi. #67 düzeltilince test üçüncü taramaya geldi ve bu hata ortaya çıktı. Test üç kez çalıştırıldı, üçünde de aynı yerde başarısız oldu. Yani rastlantı değil.

## Düzeltme

```css
/* "Vazgeç" butonu saydam zeminliydi; gri yazı pembe kutuda 4,1:1 kalıyordu (WCAG AA 4,5:1, #71).
   Beyaz zeminde 4,7:1. Üstüne gelince Bootstrap zemini griye, yazıyı beyaza çeviriyor; beyaz zemin o an
   da zorlanırsa yazı görünmez olurdu, bu yüzden :not(:hover). */
.confirm-no:not(:hover) {
    background-color: #FFFFFF;
}
```

Butona beyaz bir zemin verildi. Aynı gri yazı beyaz zeminde 4,7:1 oluyor. Buton, sayfadaki diğer gri çerçeveli butonlar gibi görünüyor.

Bu kural iki denemede yazıldı:

1. **İlk deneme:** `.confirm-no { --bs-btn-bg: #FFFFFF; }`. Bootstrap'in yeni sürümleri butonların zeminini `--bs-btn-bg` adlı bir CSS değişkeninden alıyor. Bu yol, Bootstrap'in diğer buton durumlarını bozmadan zemini değiştirmenin önerilen yolu. Ama test yine başarısız oldu. Sebep: Projedeki Bootstrap **5.1** sürümü. Butonlar için bu değişkenler **5.2**'de geldi. 5.1'de `--bs-btn-bg` hiçbir şey yapmıyor.
2. **İkinci deneme:** Zemin doğrudan `background-color` ile verildi. Ama burada dikkat edilmesi gereken bir şey vardı. Bootstrap, fareyle butonun üstüne gelince (`:hover`) zemini griye, yazıyı beyaza çeviriyor. Beyaz zemin o an da zorlansaydı, yazı beyaz zeminde beyaz kalır ve görünmez olurdu.

**`:not(:hover)`**: "Fare üstünde değilken" demek. Beyaz zemin sadece normal halde uygulanıyor. Fare üstüne gelince Bootstrap'in kendi kuralı devreye giriyor.

Scoped CSS (#10) burada işe yarıyor. Kural sadece profil sayfasındaki `.confirm-no` sınıflı butona uygulanıyor. Uygulamadaki diğer `btn-outline-secondary` butonları, örneğin ödünç formundaki "Vazgeç", etkilenmiyor.

## Doğrulama

Hatayı bulan axe testleri #50'nin branch'inde duruyordu ve henüz `main`'de değildi. #67'de olduğu gibi, testler düzeltme branch'ine geçici olarak getirildi ve çalıştırıldı. Commit'e eklenmediler.

```
Başarılı!  - Başarısız:     0, Başarılı:     8, Atlanan:     0, Toplam:     8
```

8 erişilebilirlik testinin hepsi geçti. Bu düzeltmeyle uygulamanın taranan hiçbir sayfasında WCAG ihlali kalmadı.

Tarayıcıda butonun rengi iki halde ölçüldü:

| Durum | Zemin | Yazı |
|---|---|---|
| Normal | `rgb(255, 255, 255)` beyaz | `rgb(108, 117, 125)` gri |
| Fare üstünde | `rgb(108, 117, 125)` gri | `rgb(255, 255, 255)` beyaz |

Fare üstündeki ölçüm yapılırken butonun gerçekten `:hover` durumunda olduğu ayrıca kontrol edildi.

### Neden bUnit testi yok?

Bu bir CSS değişikliği. bUnit bileşenleri bellekte çiziyor ama CSS dosyalarını yüklemiyor. Bir elemanın gerçek rengini ölçemiyor. Hatayı yakalayan test #50'deki axe testi: uygulamayı gerçek bir tarayıcıda açıyor ve renkleri tarayıcının hesapladığı haliyle ölçüyor. O testin geçmesi bu düzeltmenin testi. #50 merge edildiği için test artık her PR'da CI'da çalışıyor. Biri ileride bu kutunun ya da butonun rengini değiştirip kontrastı bozarsa CI kırmızıya döner.

Birim ve bileşen testleri de çalıştırıldı:

```powershell
dotnet test KutuphaneOdunc.Tests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   273, Atlanan:     0, Toplam:   273
```

Bu düzeltmeyle hiçbir C# kodu değişmediği için sayı aynı kaldı. PR'da CI'daki iki iş de (`build-test` ve `e2e`) yeşil geçti.
