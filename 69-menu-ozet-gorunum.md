# 69 - Menüdeki Rozet ve Telefonda Özet Kutuları (Hata)

İlgili issue: #69 · PR: #70

Bu sayfada #45 ve #46'da kalan iki görünüm hatasını ve düzeltmelerini anlatıyoruz. İkisi de README için canlı sitenin ekran görüntüleri alınırken fark edildi.

Değişen dosyalar:
- `KutuphaneOdunc/Layout/NavMenu.razor.css`
- `KutuphaneOdunc/Components/LoanSummary.razor.css`
- `KutuphaneOdunc.E2ETests/MenuTestleri.cs`
- `KutuphaneOdunc.E2ETests/OduncKayitlariTestleri.cs`

## Hata 1: Rozet gelince "Ödünç Kayıtlarım" iki satıra bölünüyordu

#45'te rozet linkin içine, yazının sağına konmuştu. Menü masaüstünde 240 piksel genişlikte. İkon, "Ödünç Kayıtlarım" yazısı ve rozet bu genişliğe sığmadı ve yazı iki satıra bölündü. Menü linklerinde satır yüksekliği `3rem` olduğu için iki satır arasında çok büyük bir boşluk kaldı ve link dağınık göründü.

### İlk düzeltme ve CI'ın yakaladığı sorun

İlk denemede yazının bölünmesi `white-space: nowrap` ile engellendi. İkon ve yazı arasındaki boşluk biraz daraltıldı. Testler Windows'ta geçti, ama GitHub Actions'taki `e2e` job'ında yeni eklenen test başarısız oldu:

```
Rozetli_menu_linki_tek_satirda_kalmali_ve_rozet_linkin_icinde_olmali [FAIL]
  Rozet linkin dışına taşıyor.
```

Sebep yazı tipi. `app.css`'te yazı tipi sistemden alınıyor:

```css
--yazi-tipi: "Segoe UI", system-ui, -apple-system, Roboto, "Helvetica Neue", Arial, sans-serif;
```

Liste soldan sağa deneniyor ve bilgisayarda kurulu olan ilk yazı tipi kullanılıyor:
- Windows'ta Segoe UI var.
- GitHub'ın Linux makinesinde bunların hiçbiri yok, en sondaki `sans-serif` yerine DejaVu Sans kullanılıyor.

DejaVu Sans daha geniş bir yazı tipi. "Ödünç Kayıtlarım" + rozet Linux'ta 240 piksele sığmadı ve rozet linkin dışına taştı.

Yani test, sadece CI'da değil, Linux ve bazı macOS kullanıcılarında da görülecek gerçek bir hatayı yakaladı. Çözüm testi gevşetmek değil, düzeltmeyi yazı tipinden bağımsız hale getirmekti.

### Düzeltme: rozet ikonun köşesinde

Rozet yazının yanından alındı ve ikonun sağ üst köşesine, telefonlardaki bildirim sayıları gibi konuldu. Böylece yazının yerini hiç kaplamıyor:

```css
.nav-item ::deep a {
    position: relative;
    ...
    white-space: nowrap;
}

.loan-badge {
    position: absolute;
    top: 0.3rem;
    right: calc(100% - 2.5rem);
    min-width: 1.15rem;
    padding: 0 0.3rem;
    font-size: 0.7rem;
    font-weight: 700;
    line-height: 1.15rem;
    ...
    box-shadow: 0 0 0 2px var(--renk-yan-menu);
}
```

- **`position: absolute`**: Rozeti sayfa akışından çıkarıyor. Rozet artık yazının yanında yer kaplamıyor, belirtilen konuma yerleşiyor.
- **`position: relative` (linkte)**: `absolute` bir eleman, `position` değeri verilmiş en yakın üst elemana göre konumlanıyor. Bu satır rozetin sayfaya değil, kendi linkine göre konumlanmasını sağlıyor.
- **`right: calc(100% - 2.5rem)`**: Rozetin sağ kenarını linkin solundan 2.5rem uzağa, yani ikonun sağ kenarına sabitliyor.
  - `calc` CSS'te hesap yapmayı sağlıyor.
  - Sağ kenar sabit olduğu için sayı iki haneli olunca ("12") rozet sağa, yazıya doğru değil, sola, ikonun üstüne doğru büyüyor.
- **`box-shadow: 0 0 0 2px`**: Gölge değil, rozetin etrafında menü renginde 2 piksellik bir çerçeve çiziyor. Rozet ikonun üstünde dururken ikondan ayrı görünüyor.
- **`white-space: nowrap`**: Menü yazılarının hiçbir durumda iki satıra bölünmemesi için kaldı.

Rozetin rengi ve ekran okuyucu metni #45'teki gibi.

Düzeltme canlı sitede iki yazı tipiyle (DejaVu Sans ve Inter) ve iki rozetle (1 ve 12) denendi:

| Yazı tipi | Rozet | Rozetin sağ kenarı | Yazının başladığı yer | Yazının satır sayısı |
|---|---|---|---|---|
| DejaVu Sans | 1 ve 12 | 59 piksel | 67 piksel | 1 |
| Inter | 1 ve 12 | 59 piksel | 67 piksel | 1 |

## Hata 2: Özet kutuları telefonda 2+1 diziliyordu

#46'nın wiki sayfasında özet kutularının üçü yan yana duracak şekilde anlatılmıştı (`repeat(3, 1fr)`). Ama `LoanSummary.razor.css`'te ilk yazılan hal kalmıştı:

```css
grid-template-columns: repeat(auto-fit, minmax(7rem, 1fr));
```

Bu kural her kutunun en az 7rem genişlikte olmasını istiyor. 390 piksellik bir telefonda üç kutu bu genişlikte yan yana sığmadı ve üçüncü kutu alt satıra indi. Sonuç 2+1'lik dengesiz bir dizilim oldu.

#46 yapılırken dosyalar bir aralar yeniden üretilmiş, düzeltilmiş CSS bu sırada eski haline dönmüştü. Wiki sayfası doğru hali, kod ise eski hali gösteriyordu.

Dosya, #46'nın wiki sayfasında anlatılan hale getirildi:

```css
.loan-summary {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    ...
}

@media (max-width: 359.98px) {
    .loan-summary {
        grid-template-columns: 1fr;
    }
}
```

Üç kutu her zaman yan yana duruyor. Sadece 360 pikselden dar ekranlarda alt alta iniyor.

## Testler

İki hata için birer uçtan uca test eklendi. İkisi de hatalı kodla başarısız oluyor, düzeltmeyle geçiyor. Bu, canlı sitede düzeltme sayfaya sonradan eklenerek önceden denendi.

**`MenuTestleri.Rozetli_menu_linki_tek_satirda_kalmali_ve_rozet_yaziya_binmemeli`**

Bir kitap ödünç alıyor, sonra menüdeki linkte üç şeyi kontrol ediyor:
- Yazının tek satırda kaldığını
- Rozetin sağ kenarının yazının başladığı yerden önce olduğunu
- Rozetin linkin dışına taşmadığını

```csharp
var yazi = await link.EvaluateAsync<float[]>("""
    a => {
        const metin = [...a.childNodes].find(n => n.nodeType === Node.TEXT_NODE && n.textContent.includes('Ödünç'));
        const aralik = document.createRange();
        aralik.selectNodeContents(metin);
        const satirlar = [...aralik.getClientRects()].filter(r => r.width > 0);
        return [satirlar.length, Math.min(...satirlar.map(r => r.left)), a.getBoundingClientRect().right];
    }
    """);
```

- **`Range` (aralık)**: Sayfadaki bir metnin bir parçasını temsil eden tarayıcı nesnesi.
- **`getClientRects()`**: Bu metnin ekranda kapladığı kutuları satır satır veriyor. Metin tek satırdaysa bir kutu, iki satıra bölünmüşse iki kutu dönüyor. Satır sayısını ölçmenin en doğrudan yolu bu.
- **Yazının başladığı yer:** Aynı kutuların en soldaki kenarı. Rozetin sağ kenarı bundan önce olmalı.

**`OduncKayitlariTestleri.Telefonda_uc_ozet_kutusu_ayni_satirda_olmali`**

Ekranı 390 piksel genişliğe getiriyor (`Page.SetViewportSizeAsync(390, 844)`), sonra üç özet kutusunun üst kenarının aynı yükseklikte olduğunu kontrol ediyor. Kutulardan biri alt satıra inmişse onun üst kenarı daha aşağıda olur ve test başarısız olur.

Bu iki hatayı bUnit testleri yakalayamazdı, çünkü bUnit CSS uygulamıyor ve sayfayı çizmiyor. #52'deki gibi, görünüm hataları gerçek tarayıcıda çalışan uçtan uca testlerle kontrol ediliyor.

Bu iş, CI'ın neden sadece bir bilgisayarda değil, farklı bir işletim sisteminde de test çalıştırdığının iyi bir örneği oldu: Windows'ta geçen test Linux'ta başarısız oldu ve kullanıcıların bir kısmının göreceği bir hatayı ortaya çıkardı.
