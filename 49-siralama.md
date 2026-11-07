# 49 - Kitap Listesinde Sıralama ve "Sadece Ödünç Alınabilir Olanlar"

İlgili issue: #49 · PR: #64, #72 (ters yönler)

Bu sayfada kitap listesine eklenen sıralama seçimini ve "Sadece ödünç alınabilir olanlar" onay kutusunu anlatıyoruz.

Değişen dosyalar:
- `KutuphaneOdunc/Components/BookList.razor` ve `.css`

## Neden?

#10'daki kitap listesinde arama ve kategori filtresi vardı. Kitaplar ise `books.json`'daki sırayla, yani kitap koduna göre diziliyordu. Kullanıcı açısından bu sıranın bir anlamı yoktu. Şimdi kullanıcı:
- Kitapları ada, yazara, basım yılına ya da mevcut kopya sayısına göre, iki yönde de sıralayabiliyor.

Issue'da her ölçüt için tek yön yazıyordu (A → Z, yeniden eskiye, çoktan aza). İlk PR'dan sonra ters yönler de eklendi: Z → A, eskiden yeniye, azdan çoğa.
- Tek tıkla stokta olmayan kitapları gizleyip sadece hemen ödünç alabileceği kitaplara bakabiliyor.

## Yeni alanlar

```razor
<div class="filter">
    <label for="book-sort">Sıralama</label>
    <select id="book-sort" class="form-select" @bind="sortOrder">
        <option value="@SortTitle">Ada göre (A → Z)</option>
        <option value="@SortTitleDesc">Ada göre (Z → A)</option>
        <option value="@SortAuthor">Yazara göre (A → Z)</option>
        <option value="@SortAuthorDesc">Yazara göre (Z → A)</option>
        <option value="@SortYear">Basım yılına göre (yeniden eskiye)</option>
        <option value="@SortYearAsc">Basım yılına göre (eskiden yeniye)</option>
        <option value="@SortAvailable">Mevcut kopyaya göre (çoktan aza)</option>
        <option value="@SortAvailableAsc">Mevcut kopyaya göre (azdan çoğa)</option>
    </select>
</div>
<div class="filter available-only form-check">
    <input id="book-available-only" type="checkbox" class="form-check-input" @bind="availableOnly" />
    <label for="book-available-only" class="form-check-label">Sadece ödünç alınabilir olanlar</label>
</div>
```

```csharp
private const string SortTitle = "title";
private const string SortTitleDesc = "title-desc";
private const string SortAuthor = "author";
private const string SortAuthorDesc = "author-desc";
private const string SortYear = "year";
private const string SortYearAsc = "year-asc";
private const string SortAvailable = "available";
private const string SortAvailableAsc = "available-asc";

private string sortOrder = SortTitle;
private bool availableOnly;
```

- **`@bind="sortOrder"`**: Seçim kutusunu `sortOrder` değişkenine bağlıyor. Kullanıcı başka bir seçenek seçince değişken değişiyor ve Blazor listeyi yeniden çiziyor. Kategori seçimi de #10'dan beri aynı şekilde çalışıyor.
- **Seçenek değerleri:** Kodun içinde `"title"`, `"year"` gibi metinler dağınık yazılmasın diye sabitlere (`const`) konuldu. Bir değeri yanlış yazmak derleme hatası veriyor, sessizce yanlış çalışmıyor.
- **`@bind="availableOnly"`**: Onay kutusu bir `bool` değişkene bağlanıyor. İşaretlenince `true`, işaret kaldırılınca `false` oluyor.
- **Etiketler:** Her alanın `for` değeri alanın `id`'siyle aynı olan bir `<label>`'ı var. Ekran okuyucu alana gelince etiketi okuyor, etikete tıklanınca da alan seçiliyor. Onay kutusunda bu sayede küçük kutuya değil, yazının üstüne tıklamak da yetiyor.

## Varsayılan sıra

Sayfa "Ada göre (A → Z)" seçili açılıyor ve liste baştan ada göre sıralı geliyor.

Seçim kutusunda "Ada göre" yazarken listenin hâlâ `books.json` sırasıyla gelmesi tutarsız olurdu. Ayrıca "sırasız" diye ayrı bir seçenek eklemek istemedik.

Bunun bir sonucu oldu: kart sırasına bakan iki eski test değişmek zorunda kaldı. Testler ayrıntılı olarak aşağıda.

## Süzme ve sıralama

```csharp
private List<Book> FilteredBooks
{
    get
    {
        var books = Books.Where(Matches);

        var sorted = sortOrder switch
        {
            SortTitleDesc => books.OrderByDescending(b => b.Title, TurkishComparer),
            SortAuthor => books.OrderBy(b => b.Author, TurkishComparer),
            SortAuthorDesc => books.OrderByDescending(b => b.Author, TurkishComparer),
            SortYear => books.OrderByDescending(b => b.PublicationYear),
            SortYearAsc => books.OrderBy(b => b.PublicationYear),
            SortAvailable => books.OrderByDescending(b => b.AvailableCopies),
            SortAvailableAsc => books.OrderBy(b => b.AvailableCopies),
            _ => books.OrderBy(b => b.Title, TurkishComparer)
        };

        return sorted.ThenBy(b => b.Title, TurkishComparer).ToList();
    }
}
```

**Çalışma sırası:**
1. Önce `Matches` ile süzülüyor: arama, kategori ve onay kutusu.
2. Sonra seçilen sıralama uygulanıyor.

"N kitap listeleniyor" satırı ve "Kitap bulunamadı" mesajı #10'dan beri `FilteredBooks.Count`'a bakıyor. Bu yüzden onay kutusu işaretlenince sayı da kendiliğinden güncelleniyor.

**Kullanılan araçlar:**
- **`switch` ifadesi:** `sortOrder`'ın değerine göre sekiz sıralamadan birini seçiyor. `_` "diğer bütün durumlar" demek; ada göre sıralama hem birinci seçenek hem de beklenmeyen bir değer gelirse kullanılan sıra.
- **`OrderBy` / `OrderByDescending`**: LINQ'in sıralama metotları. `OrderBy` küçükten büyüğe (A → Z, eskiden yeniye, azdan çoğa), `OrderByDescending` büyükten küçüğe sıralıyor. Ters yönlerde de aynı Türkçe karşılaştırma kullanılıyor.
- **`ThenBy`**: Eşitlik olursa ikinci bir sıralama uyguluyor. Aynı yazarın iki kitabı, aynı yıl basılmış iki kitap ya da aynı sayıda kopyası olan iki kitap kendi aralarında ada göre diziliyor. Bu olmasaydı eşit kitapların sırası belirsiz kalırdı: bazen biri, bazen öbürü önde. Hem kullanıcı hem testler için sıranın her seferinde aynı olması gerekiyor.

Onay kutusu `Matches` metodunun başına eklendi:

```csharp
if (availableOnly && book.AvailableCopies == 0)
    return false;
```

Kutu işaretliyse mevcut kopyası 0 olan kitap listeye alınmıyor. #10'daki "Stokta yok" etiketi de aynı değere bakıyor.

## Türkçe alfabe sırası

C#'ta metinleri karşılaştırmanın hazır yolu kültüre bağlı karşılaştırmadır. Örneğin `"tr-TR"` kültürüyle Ç, C'den sonra gelir. Ama Blazor WebAssembly uygulaması kullanıcının tarayıcısında çalışıyor ve kültür tarayıcının dil ayarından geliyor. Tarayıcı İngilizceyse Ç ile C aynı harf sayılıyor, Ş ile S de öyle.

Kitap listesinin her tarayıcıda aynı sırada gelmesi için Türk alfabesi elle uygulandı:

```csharp
private const string Alphabet = "abcçdefgğhıijklmnoöpqrsştuüvwxyz";

private static readonly IComparer<string> TurkishComparer = Comparer<string>.Create(CompareTurkish);

private static int CompareTurkish(string? x, string? y)
{
    var a = Normalize(x ?? "");
    var b = Normalize(y ?? "");

    for (var i = 0; i < Math.Min(a.Length, b.Length); i++)
    {
        var result = Rank(a[i]).CompareTo(Rank(b[i]));
        if (result != 0)
            return result;
    }

    // Biri diğerinin başıysa kısa olan önce: "Su" < "Sular".
    return a.Length.CompareTo(b.Length);
}

private static int Rank(char c)
{
    c = c switch
    {
        'â' => 'a',
        'î' => 'i',
        'û' => 'u',
        _ => c
    };

    var index = Alphabet.IndexOf(c);
    return index >= 0 ? 1000 + index : c;
}
```

- **`Alphabet`**: Harflerin sırası. Bir harfin bu metindeki yeri (`IndexOf`) onun sıra numarası. ç, c'den hemen sonra; ş, s'den; ı, i'den önce geliyor.
- **q, w ve x:** Türk alfabesinde yok, ama "Web Uygulamalarında..." gibi kitap adlarında geçiyor. Alfabede olmasalardı aşağıdaki "harf olmayan" kuralına düşer ve bu kitap listenin en başına çıkardı. Latin alfabesindeki yerlerine eklendiler: q, p ile r arasında; w ve x, v ile y arasında.
- **`Normalize`**: #10'daki aramada kullanılan metot. Büyük harfleri Türkçe kurallarla küçültüyor: "I" → "ı", "İ" → "i". Karşılaştırma büyük/küçük harften etkilenmiyor ve "Irmak" ile "İnci" doğru harflerle karşılaştırılıyor.
- **Karşılaştırma:** İki ad harf harf karşılaştırılıyor. İlk farklı harfte, hangi harfin sıra numarası küçükse o ad önce geliyor. Bir ad diğerinin başıysa ("Su" ve "Sular"), kısa olan önce.
- **Harf olmayanlar:** Boşluk, kesme işareti ve rakam gibi karakterler alfabede yok. Bunlar karakter kodlarıyla sıralanıyor ve harflerden önce geliyor; harflerin numarasına 1000 eklenmesi bunu sağlıyor. "Sessiz Kasaba" ile "Sessizlik" gibi iki ad olsaydı boşluk harften önce geldiği için "Sessiz Kasaba" önde olurdu.
- **Şapkalı harfler:** "Rüzgârın" adındaki â, a ile aynı sırada sayılıyor. î ve û da şapkasız halleriyle aynı.
- **`Comparer<string>.Create`**: Yazdığımız karşılaştırma metodunu, `OrderBy` ve `ThenBy`'nin kabul ettiği `IComparer<string>` tipine çeviriyor.

Örnekler:

| Karışık | Sıralı |
|---|---|
| Çiçek, Cam, Şeker, Su | Cam, Çiçek, Su, Şeker |
| İnci, Irmak, Ilık | Ilık, Irmak, İnci |
| Anadolu'da İpek Yolu..., Ağ Güvenliğinin Temelleri | Ağ Güvenliğinin Temelleri, Anadolu'da İpek Yolu... (ğ, n'den önce) |

## Tasarım (scoped CSS)

Alanların ekran genişliğine göre dizilişi:

| Genişlik | Düzen |
|---|---|
| 576 pikselden dar (telefon) | Dört alan alt alta |
| 576–991 piksel (tablet) | Arama tek satırda; altında kategori ve sıralama yan yana; en altta onay kutusu |
| 992 piksel ve üstü | Arama, kategori ve sıralama aynı satırda; altında onay kutusu |

```css
@media (min-width: 576px) {
    .filters {
        grid-template-columns: 1fr 1fr;
    }

        .filters .filter:first-child,
        .filters .available-only {
            grid-column: 1 / -1;
        }
}

@media (min-width: 992px) {
    .filters {
        grid-template-columns: 2fr 1fr 1fr;
    }

        .filters .filter:first-child {
            grid-column: auto;
        }
}
```

- **`grid-column: 1 / -1`**: Elemanı ilk sütun çizgisinden son sütun çizgisine kadar yayıyor, yani satırın tamamını kaplatıyor. Tablette arama kutusu ve onay kutusu böyle tek başına bir satır alıyor.
- **Geniş ekranda arama:** Arama kutusu tekrar normal (`auto`) genişliğe dönüyor ve `2fr 1fr 1fr` ile satırın yarısını alıyor. Kategori ve sıralama dörtte birer yer kaplıyor.
- **Onay kutusu:** Bootstrap'in `form-check` sınıfı kutuyu yazının soluna, negatif bir boşlukla yerleştiriyor. Bu, bizim grid düzenimizle uyuşmadı. Kutuyla yazı `display: flex` ile yan yana konuldu ve Bootstrap'in kenar boşlukları sıfırlandı. Etiket, diğer alanların kalın etiketlerinden farklı olarak normal kalınlıkta, çünkü bir başlık değil, kutunun kendi yazısı.

## Testler

`KutuphaneOdunc.Tests/Components/BookListTests.cs` dosyasına 15 bUnit testi eklendi (ters yönlerin 4'ü sonradan). Örnek kitaplara basım yılları eklendi; mevcut testler bundan etkilenmedi.

| Test | Ne kontrol ediyor |
|---|---|
| `Varsayilan_siralama_ada_gore_olmali` | Hiçbir şey seçilmeden liste ada göre, Türk alfabesiyle sıralı: İstanbul'da, Sessiz, Web, Yazılım |
| `Her_siralama_secenegi_dogru_sirayi_vermeli` (8 kez) | Sekiz seçeneğin her biri için beklenen sıra. Aynı yazarın ve aynı kopya sayısının kitapları, ters yönlerde de, kendi aralarında ada göre A → Z |
| `Turkce_alfabe_sirasi_uygulanmali` | "Çiçek, Cam, Şeker, Su" → "Cam, Çiçek, Su, Şeker" |
| `Noktasiz_I_noktali_I_dan_once_gelmeli` | "İnci, Irmak, Ilık" → "Ilık, Irmak, İnci" |
| `Sadece_odunc_alinabilir_olanlar_stokta_olmayanlari_gizlemeli` | İşaretlenince kopyası 0 olan kitap gidiyor, "3 kitap listeleniyor" yazıyor; işaret kaldırılınca geri geliyor |
| `Arama_kategori_siralama_ve_onay_kutusu_birlikte_calismali` | Kategori + yıl sıralaması, üstüne onay kutusu, sonra kategori kaldırılıp yazara göre arama; her adımda doğru kitaplar doğru sırada |
| `Yeni_alanlarin_etiketi_olmali` (2 kez) | Sıralama ve onay kutusunun doğru `label`'ı var |

Sıralama testi her seçenek için ayrı çalışıyor. Beklenen sıra `params` ile veriliyor:

```csharp
[Theory]
[InlineData("title", "İstanbul'da Son Vapur", "Sessiz Kasaba", "Web Uygulamalarında Bileşen Mimarisi", "Yazılım Tasarımına Giriş")]
[InlineData("author", "Web Uygulamalarında Bileşen Mimarisi", "Yazılım Tasarımına Giriş", "İstanbul'da Son Vapur", "Sessiz Kasaba")]
...
public void Her_siralama_secenegi_dogru_sirayi_vermeli(string secenek, params string[] beklenen)
```

**`params`**: Metodun son parametresi olarak istenilen sayıda değer almayı sağlıyor. Testte ilk değer seçenek, kalanlar beklenen kitap adları oluyor.

Liste artık ada göre sıralı geldiği için kart sırasına bakan iki eski test güncellendi:
- **`BookListTests`**: `Secilen_kitap_OnBookSelected_ile_bildirilmeli` üçüncü karta tıklıyordu. O kart B010'du; şimdi o sırada başka bir kitap var.
- **`BooksPageTests`**: `Kitap_secilince_detay_sayfasina_gidilmeli` ilk karta tıklıyordu.

İkisi de kartı artık adıyla buluyor:

```csharp
cut.FindAll(".book-card").Single(k => k.QuerySelector(".title")!.TextContent == "İstanbul'da Son Vapur").Click();
```

Kontrol ettikleri şey aynı kaldı: karta tıklanınca doğru kitap bildiriliyor ve doğru sayfaya gidiliyor. Sadece kartı bulma yolu değişti. Kartı sırasıyla değil adıyla bulmak, ileride sıra yine değişirse testlerin bozulmamasını da sağlıyor. Uçtan uca testler kartları zaten adıyla bulduğu için hiçbiri değişmedi.

Uçtan uca testlere (`KatalogTestleri`) 1 test eklendi. Gerçek 18 kitapla şunları kontrol ediyor:
- Varsayılan sırada ilk kitap "Ağ Güvenliğinin Temelleri". ğ, n'den önce geldiği için "Anadolu'da..."dan önde.
- Eskiden yeniye sıralamada ilk kitap 2016'da basılmış "Sessiz Kasaba", son kitap 2024'te basılmış "Web Uygulamalarında Bileşen Mimarisi". Yeniden eskiye sıralamada tam tersi.
- Onay kutusu işaretlenince kopyası 0 olan 3 kitap gidiyor ve 15 kitap kalıyor. "Sessiz Kasaba"nın kopyası 0 olduğu için son kitap artık 2017'de basılmış "Rüzgârın Getirdiği Mektuplar".

```powershell
dotnet test KutuphaneOdunc.Tests
dotnet test KutuphaneOdunc.E2ETests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   247, Atlanan:     0, Toplam:   247, Süre: 2 s
Başarılı!  - Başarısız:     0, Başarılı:    44, Atlanan:     0, Toplam:    44, Süre: 1 m 39 s
```
