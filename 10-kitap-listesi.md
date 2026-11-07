# 10 - BookCard ve BookList Bileşenleri

İlgili issue: #10 · PR: #31

Bu sayfada kitapların kart olarak listelendiği iki bileşeni anlatıyoruz:

- **`BookCard`:** Tek bir kitabın kartı.
- **`BookList`:** Arama kutusu, kategori filtresi ve kartlardan oluşan ızgara.

İkisi de `KutuphaneOdunc/Components/` klasöründe duruyor. `_Imports.razor`'a `@using KutuphaneOdunc.Components` satırı eklendi. Böylece bütün sayfalar bu bileşenleri ayrıca `using` yazmadan kullanabiliyor.

Bu işte sadece bileşenler yazıldı. Onları kullanan `/books` sayfası #14'te yapılacak, uygulamanın ekran görüntüleri o sayfada.

## Bileşen nedir, neden ayrı?

Blazor'da arayüz **bileşenlerden** (Razor component) oluşuyor. Bileşen, kendi HTML'i, C# kodu ve stili olan, tekrar kullanılabilir bir parça. `.razor` uzantılı her dosya bir bileşen. `@page` satırı olan bileşenler bir adresle açılan **sayfalar**. `@page` satırı olmayanlar başka bileşenlerin içine yerleştiriliyor.

Kitap kartını ve listeyi sayfadan ayrı bileşenler olarak yazdık. Sebepleri:

- **Sayfa kısa kalıyor.** `/books` sayfası sadece veriyi yükleyip listeye veriyor. Arama ve kart mantığı bileşenlerin içinde duruyor.
- **Her bileşen tek başına test edilebiliyor.** Sayfa yazılmadan önce bile.
- **Ödev bunu istiyor.** Değerlendirmede "uygulamanın bağımsız Razor bileşenlerine ayrılması, `[Parameter]` ve `EventCallback` kullanımı" 15 puan.

Bileşenler arasındaki veri akışı:

```
/books sayfası (#14)
   │  Books="kitaplar"                         (veri aşağı iner: [Parameter])
   ▼
BookList
   │  Book="kitap"  (her kitap için bir kart)
   ▼
BookCard
   │  tıklanınca OnSelect(kitap)               (olay yukarı çıkar: EventCallback)
   ▲
BookList → OnBookSelected(kitap) → sayfa → /books/{id} adresine gider
```

Veri üst bileşenden alt bileşene **parametreyle** iniyor. Kullanıcının yaptığı bir şey alt bileşenden üst bileşene **EventCallback** ile bildiriliyor. Alt bileşen, kendisine verilen veriyi kendisi değiştirmiyor, sadece "bu kitap seçildi" diye haber veriyor. Ne yapılacağına üst bileşen karar veriyor.

## BookCard

```razor
<button type="button" class="book-card" @onclick="SelectAsync">
    <img class="cover" src="@CoverSrc" alt="@($"{Book.Title} kitabının kapağı")" @onerror="ShowDefaultCover" />
    <span class="info">
        <span class="title">@Book.Title</span>
        <span class="author">@Book.Author</span>
        <span class="category">@Book.Category</span>
        <span class="stock">
            <span>Mevcut kopya: @Book.AvailableCopies</span>
            @if (Book.AvailableCopies == 0)
            {
                <span class="out-of-stock">Stokta yok</span>
            }
        </span>
    </span>
</button>
```

Kartta ödevin istediği (K1) bütün bilgiler var: kapak, ad, yazar, kategori ve mevcut kopya sayısı. Kopya 0 ise yanında kırmızı bir "Stokta yok" etiketi çıkıyor. `@if` Razor'da koşula göre HTML üretmenin yolu. Koşul sağlanmazsa etiket HTML'e hiç yazılmıyor.

**Kartın kendisi bir `<button>`.** Tıklanabilen her şey klavyeyle de kullanılabilmeli. `<div>`'e tıklama olayı bağlansaydı fareyle çalışırdı ama Tab tuşu karta hiç gelmezdi. `<button>` ise tarayıcıda zaten Tab ile odaklanabiliyor ve Enter/Boşluk ile tıklanabiliyor. Ekran okuyucu da onu "düğme" olarak tanıtıyor. Butonun içine sadece satır içi (inline) elemanlar konabildiği için bilgiler `<div>` değil `<span>` içinde. Alt alta dizilmeleri CSS ile sağlanıyor.

**`alt` metni:** `"Yazılım Tasarımına Giriş kitabının kapağı"`. Görseli göremeyen kullanıcılar için ekran okuyucu bu metni okuyor. Görsel yüklenemezse de yerinde bu metin görünüyor.

### Parametreler

```csharp
[Parameter, EditorRequired]
public Book Book { get; set; } = default!;

[Parameter]
public EventCallback<Book> OnSelect { get; set; }
```

- **`[Parameter]`:** Bu özelliğin bileşeni kullanan yerden verileceğini söylüyor. Kullanımı: `<BookCard Book="kitap" OnSelect="..." />`.
- **`EditorRequired`:** Bu parametre verilmezse Visual Studio uyarı veriyor. Kitabı olmayan bir kartın anlamı yok.
- **`= default!`:** Derleyiciye "bu değer null kalmayacak, Blazor dolduracak" diyor. Yoksa null uyarısı veriyor.
- **`EventCallback<Book>`:** Blazor'un bileşenler arası olay tipi. Kart tıklanınca `OnSelect.InvokeAsync(Book)` ile tıklanan kitabı üst bileşene gönderiyor. Normal bir C# `Action` yerine `EventCallback` kullanılmasının sebebi şu: olay bittikten sonra Blazor üst bileşeni kendiliğinden yeniden çiziyor. `Action` ile bu elle yapılmak zorunda kalırdı.

### Kapak yüklenemezse

```csharp
private const string DefaultCover = "images/default.svg";
private bool coverFailed;

private string CoverSrc =>
    coverFailed || string.IsNullOrWhiteSpace(Book.CoverUrl) ? DefaultCover : Book.CoverUrl;

private void ShowDefaultCover()
{
    coverFailed = true;
}
```

- `<img>`'deki `@onerror="ShowDefaultCover"`, tarayıcı görseli yükleyemediğinde (dosya yoksa ya da bozuksa) C# metodunu çağırıyor. Metot `coverFailed` değerini `true` yapıyor. Blazor kartı yeniden çiziyor ve `CoverSrc` artık yedek kapağı (#4'teki `default.svg`) döndürüyor.
- Kitabın `CoverUrl` alanı hiç yoksa yedek kapak baştan gösteriliyor.

## BookList

### Arama ve kategori

```razor
<input id="book-search" type="search" class="form-control" placeholder="Örn. İstanbul, Ayşe Yılmaz"
       @bind="searchText" @bind:event="oninput" />

<select id="book-category" class="form-select" @bind="selectedCategory">
    <option value="">Tüm kategoriler</option>
    @foreach (var category in Categories)
    {
        <option value="@category">@category</option>
    }
</select>
```

**`@bind`** Blazor'un **veri bağlama** (data binding) özelliği. Input'taki değeri bir C# alanına (`searchText`) bağlıyor. Kullanıcı yazınca alan güncelleniyor, alan değişince input güncelleniyor. Bu yüzden elle olay yazmak gerekmiyor.

- **`@bind:event="oninput"`:** Varsayılan olarak `@bind`, kullanıcı kutudan çıkınca (`onchange`) güncelleniyor. `oninput` ile her tuşa basıldığında güncelleniyor, liste yazdıkça daralıyor.
- **`<select>`'te bunu yapmaya gerek yok.** Seçim yapıldığı anda zaten `onchange` tetikleniyor.
- **`type="search"`:** Tarayıcı kutunun sağına bir temizleme (×) butonu koyuyor.

**Kategoriler** elle yazılmadı, kitaplardan hesaplanıyor:

```csharp
private IEnumerable<string> Categories =>
    Books.Select(b => b.Category).Distinct().OrderBy(c => c);
```

`Select` her kitabın kategorisini alıyor, `Distinct` tekrarları atıyor, `OrderBy` alfabetik sıralıyor. books.json'a yeni bir kategori eklenirse listede kendiliğinden görünüyor.

**Erişilebilirlik:** Her alanın bir `<label for="...">`'ı var ve `for` değeri alanın `id`'siyle aynı. Ekran okuyucu alana gelince etiketi okuyor. Etikete tıklanınca da imleç alana geçiyor.

### Filtreleme

```csharp
private List<Book> FilteredBooks => Books.Where(Matches).ToList();

private bool Matches(Book book)
{
    if (selectedCategory != "" && book.Category != selectedCategory)
        return false;

    var term = Normalize(searchText.Trim());
    if (term == "")
        return true;

    return Normalize(book.Title).Contains(term) || Normalize(book.Author).Contains(term);
}
```

Her kitap için iki kontrol yapılıyor:

1. **Kategori:** Bir kategori seçiliyse kitabın kategorisi o olmalı. "Tüm kategoriler" seçiliyse değer boş (`""`) ve bu kontrol atlanıyor.
2. **Arama:** Arama kutusu boşsa kitap geçiyor. Doluysa kitabın adında **veya** yazarında aranan metin geçmeli.

İki kontrol art arda uygulandığı için arama ve kategori birlikte çalışıyor (K2). `FilteredBooks` bir alan değil, her okunduğunda yeniden hesaplanan bir özellik (`=>`). Kullanıcı yazdıkça ya da kategori değiştikçe Blazor bileşeni yeniden çiziyor ve liste kendiliğinden güncelleniyor.

### Türkçe büyük-küçük harf

```csharp
private static string Normalize(string text) =>
    text.Replace('I', 'ı').Replace('İ', 'i').ToLowerInvariant();
```

Aramada büyük-küçük harf farkı gözetilmemeli: "istanbul" yazan kişi "İstanbul'da Son Vapur"u bulmalı. Bunun için hem aranan metin hem kitap bilgisi küçük harfe çevrilip karşılaştırılıyor.

Burada Türkçeye özgü bir sorun var:
- İngilizcede "I"nın küçüğü "i".
- Türkçede "I"nın küçüğü "ı", "İ"nin küçüğü "i".

C#'ın `ToLower()` metodu bu farkı ancak çalıştığı ortamın dili Türkçe olduğunda biliyor. Blazor WebAssembly tarayıcıda çalışıyor ve dil ayarı kullanıcının tarayıcısına bağlı. İngilizce bir tarayıcıda "İstanbul" küçük harfe doğru çevrilmeyebilirdi. Bu yüzden iki Türkçe harf önce elle dönüştürülüyor. Geri kalanı dilden bağımsız çalışan `ToLowerInvariant()` ile küçültülüyor. Böylece arama tarayıcının dilinden bağımsız olarak aynı sonucu veriyor.

### Sonuç sayısı ve boş liste

```razor
<p class="result-count" aria-live="polite">@FilteredBooks.Count kitap listeleniyor</p>

@if (FilteredBooks.Count == 0)
{
    <p class="empty">Kitap bulunamadı. Aramayı ya da kategoriyi değiştirmeyi deneyin.</p>
}
else
{
    <div class="book-grid">
        @foreach (var book in FilteredBooks)
        {
            <BookCard @key="book.Id" Book="book" OnSelect="OnBookSelected" />
        }
    </div>
}
```

- **"N kitap listeleniyor" satırı** kullanıcıya filtrenin sonucunu hemen gösteriyor. `aria-live="polite"` sayesinde bu satır değişince ekran okuyucu yeni sayıyı okuyor. Görme engelli bir kullanıcı da yazdıkça kaç sonuç kaldığını duyuyor.
- **Sonuç yoksa** boş bir alan yerine ne yapılabileceğini söyleyen bir mesaj çıkıyor.
- **`@key="book.Id"`:** Blazor liste yeniden çizilirken hangi kartın hangi kitaba ait olduğunu bu anahtarla takip ediyor. Anahtar olmadan Blazor kartları sırayla yeniden kullanırdı. Örneğin bir kartın "kapak yüklenemedi" durumu filtreden sonra başka bir kitabın kartına geçebilirdi.
- **`OnSelect="OnBookSelected"`:** Kartın olayı doğrudan listenin kendi `OnBookSelected` parametresine bağlanıyor. Kart tıklanınca olay listeden geçip sayfaya ulaşıyor.

## Tasarım (scoped CSS)

Her bileşenin kendi `.razor.css` dosyası var (`BookCard.razor.css`, `BookList.razor.css`). **Scoped CSS** şöyle çalışıyor: Blazor derleme sırasında bileşenin HTML elemanlarına özel bir nitelik (örneğin `b-x7k2m`) ekliyor ve CSS kurallarını sadece bu niteliği taşıyan elemanlara uygulanacak şekilde yeniden yazıyor. Bu yüzden `BookCard.razor.css`'teki `.title` kuralı başka bir bileşendeki `.title`'ı etkilemiyor. Renkler #9'da `app.css`'te tanımlanan değişkenlerden geliyor (`var(--renk-ana)`, `var(--renk-tehlike)` ...).

**Izgara (responsive):**

| Ekran genişliği | Sütun |
|---|---|
| 576 pikselden dar (telefon) | 1 |
| 576 piksel ve üstü (tablet) | 2 |
| 992 piksel ve üstü | 3 |
| 1200 piksel ve üstü (masaüstü) | 4 |

```css
.book-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
}

@media (min-width: 576px) {
    .book-grid {
        grid-template-columns: repeat(2, 1fr);
    }
}
```

`display: grid` elemanları satır ve sütunlara diziyor. `repeat(2, 1fr)` iki eşit genişlikte sütun demek. Her `@media` bloğu belli bir genişlikten itibaren sütun sayısını artırıyor. Issue'da "tablette 2, masaüstünde 4" yazıyordu. Ama 992 ile 1200 piksel arasında sol menüyle birlikte 4 sütun çok sıkıştığı için araya 3 sütun eklendi.

**Kartın telefonda ve geniş ekranda farklı görünmesi:** Telefonda kart yatay duruyor: kapak solda 96 piksel genişliğinde, bilgiler sağda. Tek sütunda kartlar dikey olsaydı her kapak neredeyse bütün ekranı kaplardı. 576 pikselden itibaren kart dikey oluyor ve kapak üstte tam genişlikte görünüyor:

```css
.book-card {
    display: flex;
    flex-direction: row;
}

@media (min-width: 576px) {
    .book-card {
        flex-direction: column;
    }
}
```

**Diğer ayrıntılar:**

- **Kapak oranı:** `aspect-ratio: 2 / 3` ile kapaklar kitap oranında duruyor. `object-fit: cover` görseli bu kutuya sığdırıyor.
- **Uzun kitap adları:** `-webkit-line-clamp: 2` ile en fazla 2 satır gösteriliyor, devamı "..." ile kesiliyor. Ekran okuyucu yine tam adı okuyor.
- **Üzerine gelme ve odak:** Kart fareyle üzerine gelince hafif yükseliyor ve gölge alıyor (`:hover`). Klavyeyle odaklanınca etrafına lacivert bir çerçeve çiziliyor (`:focus-visible`).
- **`prefers-reduced-motion`:** İşletim sisteminde "animasyonları azalt" ayarı açık olan kullanıcılarda kartın yükselme hareketi kapatılıyor.

## Testler

İki test dosyası var: `KutuphaneOdunc.Tests/Components/BookCardTests.cs` ve `BookListTests.cs`. İkisi de bUnit ile yazıldı. Bileşenler tarayıcı açılmadan bellekte çizilip kontrol ediliyor.

Bileşene parametre verme ve olay tetikleme şöyle yapılıyor:

```csharp
var kitap = OrnekKitap();
Book? secilen = null;
var cut = Render<BookCard>(p => p
    .Add(x => x.Book, kitap)
    .Add(x => x.OnSelect, (Book b) => secilen = b));

cut.Find("button").Click();

Assert.Same(kitap, secilen);
```

- `.Add(x => x.Book, kitap)`: `Book` parametresine değer veriyor.
- `.Add(x => x.OnSelect, ...)`: `OnSelect` olayına bir metot bağlıyor. Burada metot sadece gelen kitabı `secilen` değişkenine yazıyor.
- `.Click()`: Butona tıklamayı taklit ediyor.
- `Assert.Same(kitap, secilen)`: Olayla gelen kitabın, karta verilen kitabın kendisi olduğunu kontrol ediyor.

Arama kutusuna yazmak `.Input("istanbul")`, kategori seçmek `.Change("Edebiyat")` ile yapılıyor. Görselin yüklenememesi `.TriggerEvent("onerror", ...)` ile taklit ediliyor.

**BookCardTests (6 test):**

| Test | Ne kontrol ediyor |
|---|---|
| `Kart_kitabin_bilgilerini_gostermeli` | Ad, yazar, kategori, mevcut kopya, kapak adresi ve `alt` metni |
| `Kopya_sifirsa_stokta_yok_etiketi_gorunmeli` | Kopya 0 iken "Stokta yok" etiketi |
| `Kopya_varsa_stokta_yok_etiketi_gorunmemeli` | Kopya varken etiketin hiç olmaması |
| `Karta_tiklayinca_OnSelect_kitapla_cagrilmali` | Tıklamada olayın doğru kitapla çağrılması |
| `Gorsel_yuklenemezse_varsayilan_kapak_gosterilmeli` | Görsel hatasında `default.svg`'ye geçilmesi |
| `Kapak_adresi_bossa_varsayilan_kapak_gosterilmeli` | `CoverUrl` yoksa baştan `default.svg` |

**BookListTests (9 test):** Testlerde 4 kitaplık küçük bir liste kullanılıyor. Liste books.json'dan değil, testin kendi içinden geliyor. Böylece books.json değişse de bu testler etkilenmiyor.

| Test | Ne kontrol ediyor |
|---|---|
| `Baslangicta_butun_kitaplar_listelenmeli` | Filtre yokken 4 kart ve "4 kitap listeleniyor" |
| `Kategori_listesi_kitaplardaki_kategorilerden_olusmali` | Seçeneklerin "Tüm kategoriler" ve iki kategoriden oluşması |
| `Kitap_adina_gore_arama_yapilabilmeli` | "vapur" → 1 kitap |
| `Yazara_gore_arama_yapilabilmeli` | "kayacan" → yazarın 2 kitabı |
| `Aramada_turkce_buyuk_kucuk_harf_dikkate_alinmamali` | "istanbul" → "İstanbul'da Son Vapur" |
| `Kategoriye_gore_filtrelenebilmeli` | "Edebiyat" → 2 kitap |
| `Arama_ve_kategori_birlikte_calismali` | "Bilgisayar Bilimleri" + "web" → 1 kitap |
| `Sonuc_yoksa_kitap_bulunamadi_yazmali` | Kart yok, mesaj var, "0 kitap listeleniyor" |
| `Secilen_kitap_OnBookSelected_ile_bildirilmeli` | Karta tıklanınca olayın listeden dışarı doğru kitapla çıkması |

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:    65, Atlanan:     0, Toplam:    65
```

Önceki 50 teste 15 yeni test eklendi.
