# 11 - BookDetails Bileşeni

İlgili issue: #11 · PR: #33

Bu sayfada bir kitabın ayrıntılarını gösteren ve "Ödünç Al" butonunu barındıran `BookDetails` bileşenini anlatıyoruz. Dosyalar `KutuphaneOdunc/Components/BookDetails.razor` ve `BookDetails.razor.css`. Bileşeni kullanan `/books/{id}` sayfası #15'te yapılacak, uygulamanın ekran görüntüleri o sayfada.

## Ne gösteriyor?

- Kapak görseli
- Kitap adı (sayfanın ana başlığı, `<h1>`), yazar ve kategori etiketi
- Ödevin detay sayfası için istediği bilgiler: yayınevi, basım yılı, toplam kopya, ödünç alınabilir kopya
- "Ödünç Al" butonu ve buton pasifse sebebi

Bilgiler bir **tanım listesiyle** (`<dl>`) gösteriliyor:

```razor
<dl class="facts">
    <dt>Yayınevi</dt>
    <dd>@Book.Publisher</dd>
    <dt>Basım yılı</dt>
    <dd>@Book.PublicationYear</dd>
    <dt>Toplam kopya</dt>
    <dd>@Book.TotalCopies</dd>
    <dt>Ödünç alınabilir</dt>
    <dd><span class="available @(Book.AvailableCopies == 0 ? "none" : "")">@Book.AvailableCopies</span></dd>
</dl>
```

`<dl>` (description list), "başlık – değer" çiftleri için HTML'in kendi elemanı. `<dt>` başlık, `<dd>` değer. Aynı görüntü `<div>`'lerle de yapılabilirdi. Ama `<dl>` kullanınca ekran okuyucu her değeri başlığıyla birlikte okuyor, örneğin "Yayınevi: Örnek Yayınları".

Ödünç alınabilir kopya sayısı 0 ise `none` sınıfı ekleniyor ve sayı kırmızı görünüyor. Değilse yeşil. `@(koşul ? "none" : "")` Razor'da koşula göre sınıf adı yazmanın kısa yolu.

## Parametreler

```csharp
[Parameter, EditorRequired]
public Book Book { get; set; } = default!;

[Parameter]
public bool HasActiveLoan { get; set; }

[Parameter]
public EventCallback OnBorrowClick { get; set; }
```

- **`Book`:** Gösterilecek kitap.
- **`HasActiveLoan`:** Kullanıcının bu kitap için iade edilmemiş bir kaydı var mı? Bu bilgiyi bileşen kendisi hesaplamıyor, onu kullanan sayfa (#15) `LibraryState.HasActiveLoan(id)` ile hesaplayıp veriyor. Bu sayede bileşen sadece kendisine verileni gösteriyor. `LibraryState`'e bağımlı olmadığı için tek başına test edilebiliyor.
- **`OnBorrowClick`:** Butona tıklanınca çağrılan olay. Burada `EventCallback<T>` değil düz `EventCallback` kullanıldı, çünkü üst bileşene bir veri göndermeye gerek yok. Sayfa hangi kitapta olduğunu zaten biliyor, sadece "tıklandı" bilgisi yeterli. Sayfa bu olayda ödünç alma formunu (#12) açacak.

## Ödünç Al butonu ne zaman pasif?

```csharp
private string? DisabledReason =>
    HasActiveLoan ? "Bu kitabı zaten ödünç aldınız."
    : Book.AvailableCopies == 0 ? "Şu an ödünç alınabilir kopya yok."
    : null;
```

Buton iki durumda pasif oluyor:

| Durum | Kural | Mesaj |
|---|---|---|
| Kullanıcının bu kitap için aktif kaydı var | K4 | "Bu kitabı zaten ödünç aldınız." |
| Ödünç alınabilir kopya 0 | K3 | "Şu an ödünç alınabilir kopya yok." |

`DisabledReason` buton pasifse sebebini, aktifse `null` döndürüyor. Tek bir özellik hem butonun durumunu hem de mesajı belirliyor. Bu yüzden ikisinin birbiriyle çelişmesi mümkün değil.

İki durum aynı anda geçerli olabilir. Örneğin kullanıcı kitabın son kopyasını kendisi almışsa hem kaydı var hem de kopya kalmamış. Bu durumda "zaten ödünç aldınız" mesajı gösteriliyor, çünkü kullanıcıya daha doğru bilgi veriyor. Kopya kalmamasının sebebi kendisi.

`?:` iç içe kullanılmış **koşul operatörü**: `koşul ? doğruysa : yanlışsa`. Önce aktif kayıt kontrol ediliyor, sonra kopya sayısı.

```razor
<button type="button" class="btn btn-primary borrow-button" disabled="@(DisabledReason is not null)"
        aria-describedby="@(DisabledReason is null ? null : "borrow-reason")" @onclick="OnBorrowClick">
    Ödünç Al
</button>
@if (DisabledReason is not null)
{
    <p id="borrow-reason" class="borrow-reason">@DisabledReason</p>
}
```

- **`disabled="@(...)"`:** Değer `true` ise Blazor butona `disabled` niteliğini ekliyor, `false` ise hiç yazmıyor. Pasif buton tıklanamıyor ve klavyeyle de odaklanılamıyor.
- **Sebep mesajı:** Sadece buton pasifken görünüyor (`@if`). Ödev "uygun bir bilgilendirme gösterilmeli" diyor. Kullanıcı butonun neden çalışmadığını tahmin etmek zorunda kalmıyor.
- **`aria-describedby="borrow-reason"`:** Butonu, `id`'si `borrow-reason` olan mesaja bağlıyor. Ekran okuyucu butona gelince "Ödünç Al, düğme, pasif" dedikten sonra mesajı da okuyor. Mesaj yoksa nitelik `null` oluyor ve Blazor onu hiç yazmıyor.
- **`@onclick="OnBorrowClick"`:** Butonun tıklama olayı doğrudan parametre olan `EventCallback`'e bağlanıyor. Arada ayrı bir metot yazmaya gerek kalmıyor.

## Kapak

Kapak gösterimi #10'daki `BookCard` ile aynı. `CoverUrl` boşsa ya da görsel yüklenemezse (`@onerror`) `images/default.svg` gösteriliyor. `alt` metni "<kitap adı> kitabının kapağı".

## Tasarım (scoped CSS)

`BookDetails.razor.css`:

- **Telefon (varsayılan):** Tek sütun. Kapak üstte ortalı ve en fazla 200 piksel genişliğinde. Bilgiler altında.
- **768 piksel ve üstü:** İki sütun. Kapak solda 220 piksel, bilgiler sağda.

```css
.book-details {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1.5rem;
}

@media (min-width: 768px) {
    .book-details {
        grid-template-columns: 220px 1fr;
        gap: 2rem;
    }
}
```

Diğer ayrıntılar:

- **Bilgi listesi:** İki sütunlu bir ızgara. `grid-template-columns: max-content 1fr` ile soldaki başlık sütunu en uzun başlık kadar genişliyor ve değerler aynı hizadan başlıyor.
- **Pasif buton gri:** Bootstrap pasif butonu kendi açık mavisiyle boyuyordu, bu bizim lacivert temamıza uymuyordu. `.borrow-button:disabled` kuralıyla pasif buton gri (`--renk-yazi-soluk`) yapıldı. Böylece "kullanılamaz" olduğu renkten de belli oluyor.
- **Renkler** #9'da `app.css`'te tanımlanan değişkenlerden geliyor. Ödünç alınabilir sayı yeşil (`--renk-basari`) ya da kırmızı (`--renk-tehlike`), sebep mesajı kırmızı.

## Testler

`KutuphaneOdunc.Tests/Components/BookDetailsTests.cs` dosyasında 8 bUnit testi var:

| Test | Ne kontrol ediyor |
|---|---|
| `Kitap_bilgileri_gosterilmeli` | Başlık, yazar ve sırasıyla yayınevi, basım yılı, toplam ve mevcut kopya |
| `Normal_durumda_buton_aktif_olmali_ve_mesaj_olmamali` | Kopya var ve kayıt yokken buton aktif, mesaj yok |
| `Kopya_sifirsa_buton_pasif_olmali_ve_sebebi_yazmali` | K3: buton `disabled`, mesaj "Şu an ödünç alınabilir kopya yok." |
| `Aktif_kayit_varsa_buton_pasif_olmali_ve_sebebi_yazmali` | K4: buton `disabled`, mesaj "Bu kitabı zaten ödünç aldınız." |
| `Hem_kopya_yoksa_hem_aktif_kayit_varsa_aktif_kayit_mesaji_gorunmeli` | İki durum birlikteyken hangi mesajın seçildiği |
| `Pasif_butonun_sebebi_ekran_okuyucuya_baglanmali` | `aria-describedby` ile mesaj arasındaki bağlantı |
| `Butona_tiklayinca_OnBorrowClick_cagrilmali` | Tıklamada olayın çağrılması |
| `Gorsel_yuklenemezse_varsayilan_kapak_gosterilmeli` | Görsel hatasında `default.svg` |

Butonun pasif olup olmadığı `HasAttribute("disabled")` ile kontrol ediliyor:

```csharp
var cut = Render<BookDetails>(p => p
    .Add(x => x.Book, OrnekKitap())
    .Add(x => x.HasActiveLoan, true));

Assert.True(cut.Find("button").HasAttribute("disabled"));
Assert.Equal("Bu kitabı zaten ödünç aldınız.", cut.Find(".borrow-reason").TextContent);
```

Düz `EventCallback`'e bUnit'te parametresiz bir metot bağlanıyor:

```csharp
var cagrildi = false;
var cut = Render<BookDetails>(p => p
    .Add(x => x.Book, OrnekKitap())
    .Add(x => x.OnBorrowClick, () => cagrildi = true));

cut.Find("button").Click();

Assert.True(cagrildi);
```

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:    73, Atlanan:    19, Toplam:    92
```

8 yeni testin hepsi geçti. Atlanan 19 test #7'deki `LibraryState` kural testleri. Bu iş yapılırken #8 henüz merge edilmemişti, o testler #8'de açıldı.
