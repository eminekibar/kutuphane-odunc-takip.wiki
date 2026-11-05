# 3 - books.json Verisi

İlgili issue: #3 · Branch: `feature/3-books-json` · PR: #25

Bu sayfada uygulamanın kitap verisini (`books.json`) nasıl hazırladığımızı ve bu dosyanın kurallara uyduğunu otomatik kontrol eden testleri anlatıyoruz.

## Ödev ne istiyor?

Ödev metnine göre kitap bilgileri statik bir JSON dosyasından (`books.json`) okunmalı. Dosyada en az 15 kitap ve en az 4 farklı kategori olmalı. Verinin yapay olarak, örneğin yapay zeka desteğiyle üretilmesine izin veriliyor. Her kitabın alanları da ödevde örnek olarak verilmiş:

| Alan | Tür | Açıklama |
|---|---|---|
| `id` | metin | Kitabın benzersiz kodu (`B001`, `B002`, ...) |
| `title` | metin | Kitap adı |
| `author` | metin | Yazar |
| `category` | metin | Kategori |
| `publisher` | metin | Yayınevi |
| `publicationYear` | sayı | Basım yılı |
| `coverUrl` | metin | Kapak görselinin yolu |
| `totalCopies` | sayı | Kütüphanedeki toplam kopya |
| `availableCopies` | sayı | Şu an ödünç alınabilir kopya |

**JSON (JavaScript Object Notation)**, veriyi metin olarak saklamanın yaygın bir yolu. `[ ]` bir listeyi, `{ }` bir nesneyi gösteriyor. Nesnenin içinde `"alan": değer` çiftleri var. Bizim dosyamız, her biri bir kitap olan nesnelerden oluşan bir liste.

## Veriyi nereden aldık?

İnternette Goodreads ve Open Library gibi hazır kitap veri setleri var. İki sebeple kullanmadık:

1. Alanları ödevdekilerle uyuşmuyor. `totalCopies`, `availableCopies` ve Türkçe kategori adları yok. Yine de dönüştürüp eksik alanları uydurmak gerekecekti.
2. Gerçek kitapların kapak görselleri yayınevlerine ait. Repo GitHub'da duracağı için bunları kullanmak istemedik.

Bu yüzden uydurma kitaplardan oluşan bir liste hazırladık. Ödevdeki örnek de böyle ("Yazılım Tasarımına Giriş – Ayşe Yılmaz"). Kitap, yazar ve yayınevi adları gerçek değil.

Sektörde bu tür örnek veriye **mock veri** ya da **seed verisi** deniyor. Çok sayıda kayıt gerekiyorsa veri bir kütüphaneyle otomatik üretiliyor (.NET'te bunun için Bogus kullanılıyor). Az sayıda kayıt gerekiyorsa veri elle hazırlanıyor. Bizim gibi az kayıtlı durumlarda önemli olan şu: her kayıt rastgele değil, uygulamanın belli bir davranışını gösterecek şekilde seçiliyor.

## Veriyi neye göre seçtik?

18 kitap ve 5 kategori var: Bilgisayar Bilimleri (4), Bilim (4), Edebiyat (4), Tarih (3), Felsefe (3). İlk iki kitap (B001, B002) ödevdeki örneklerle aynı.

Kitapların bir kısmı, ödevdeki kuralların arayüzde denenebilmesi için bilerek özel değerlerle seçildi:

| Durum | Kitaplar | Ne için |
|---|---|---|
| `availableCopies: 0` | B002, B008, B012 | Stokta olmayan kitapta "Ödünç Al" butonunun pasif olduğu görülsün |
| Tek kopya (`totalCopies: 1`, `availableCopies: 1`) | B005 | Ödünç alınınca kopya sayısının 0'a düştüğü ve butonun pasifleştiği gösterilebilsin |
| `availableCopies == totalCopies` | B003, B005, B007, B010 | İadede kopya sayısının toplamı geçmediği kontrol edilebilsin |
| Aynı yazarın birden fazla kitabı | Ayşe Yılmaz, Murat Demir, Oğuz Kayacan, Hakan Tunçbilek, Cemre Uğurlu | Yazara göre arama birden fazla sonuç döndürsün |
| Türkçe harfler (İ, ı, ş, ğ) | B010 *İstanbul'da Son Vapur*, B011 yazarı *Defne Işıkhan* | Aramada büyük-küçük harf dönüşümü denensin. Örneğin "istanbul" araması "İstanbul"u bulmalı |
| Uzun kitap adı (64 karakter) | B011 | Kitap kartında uzun adın taşmadığı görülsün |

`coverUrl` alanı her kitap için `images/<id>.svg` şeklinde. Bu görseller #4'te hazırlanacak. O zamana kadar uygulamada kapaklar kırık görünüyor.

## 1. Branch açma

```powershell
cd C:\Users\eminekibar\Desktop\ileri-web\kutuphane-odunc-takip
git checkout main
git pull
git checkout -b feature/3-books-json
```

`main` zaten günceldi ("Already up to date"). Branch güncel `main`'in üzerinden açıldı.

## 2. Klasörleri oluşturma ve dosyaları yerleştirme

```powershell
mkdir KutuphaneOdunc\wwwroot\data, KutuphaneOdunc.Tests\Data
```

İki klasör oluşturuldu:

- `KutuphaneOdunc\wwwroot\data`: Uygulamanın veri dosyası burada duracak. `wwwroot` içindeki dosyalar tarayıcıya olduğu gibi gönderiliyor. Uygulama çalışırken dosyaya `data/books.json` adresinden erişilebilecek. #6'da yazılacak `BookService`, dosyayı HttpClient ile bu adresten okuyacak.
- `KutuphaneOdunc.Tests\Data`: Veriyle ilgili testler burada duracak.

```powershell
Copy-Item ..\taslak\3-books-json\books.json KutuphaneOdunc\wwwroot\data\
Copy-Item ..\taslak\3-books-json\BooksJsonTests.cs KutuphaneOdunc.Tests\Data\
```

Hazırlanan iki dosya ilgili klasörlere kopyalandı. `..` bir üst klasör demek. Taslaklar repo klasörünün dışında, `ileri-web\taslak\` altında duruyordu.

## 3. Test projesinin books.json'u görmesi

Testler `books.json`'u okuyabilmek için dosyanın nerede olduğunu bilmeli. Ama testler çalışırken bulunulan klasör `KutuphaneOdunc.Tests\bin\Debug\net8.0\`. Burası uygulamanın klasöründen çok uzakta.

Bunun için `KutuphaneOdunc.Tests.csproj` dosyasına, son `</Project>` satırının üstüne şu eklendi:

```xml
  <ItemGroup>
    <None Include="..\KutuphaneOdunc\wwwroot\data\books.json" Link="TestData\books.json" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>
```

- `Include`: Hangi dosyanın kullanılacağı. Uygulamadaki asıl `books.json`.
- `Link`: Dosyanın test projesinde hangi adla görüneceği. Dosya kopyalanmıyor, test projesi asıl dosyaya bir bağlantı tutuyor. Visual Studio'da test projesinin altında `TestData\books.json` olarak görünüyor.
- `CopyToOutputDirectory="PreserveNewest"`: Her derlemede dosya, değiştiyse, test çıktı klasörüne (`bin\Debug\net8.0\TestData\`) kopyalanıyor.

Böylece verinin tek bir kopyası var. `books.json` değiştiğinde testler bir sonraki derlemede otomatik olarak yeni halini kontrol ediyor.

## 4. Doğrulama testleri

`KutuphaneOdunc.Tests\Data\BooksJsonTests.cs` dosyası, `books.json`'un ödevin kurallarına uyduğunu kontrol ediyor. Biri dosyayı yanlışlıkla bozarsa, örneğin bir kitabı silip sayıyı 15'in altına düşürürse ya da mevcut kopyayı toplamdan büyük yazarsa, test başarısız oluyor. CI her PR'da testleri çalıştırdığı için hata `main`'e girmeden yakalanıyor.

Dosyanın başı:

```csharp
using System.Text.Json;

namespace KutuphaneOdunc.Tests.Data;

public class BooksJsonTests
{
    private static readonly string BooksPath =
        Path.Combine(AppContext.BaseDirectory, "TestData", "books.json");

    private static List<JsonElement> LoadBooks()
    {
        using var doc = JsonDocument.Parse(File.ReadAllText(BooksPath));
        return doc.RootElement.EnumerateArray().Select(e => e.Clone()).ToList();
    }
```

- `System.Text.Json`: .NET'in hazır JSON kütüphanesi.
- `namespace`: Sınıfın ait olduğu ad alanı. Klasör yapısıyla aynı tutuluyor.
- `BooksPath`: Dosyanın tam yolu. `AppContext.BaseDirectory`, testin çalıştığı klasör (`bin\Debug\net8.0\`). Dosya 3. adımdaki ayar sayesinde buradaki `TestData` klasöründe bulunuyor.
- `LoadBooks()`: Dosyayı okuyup her kitabı bir liste elemanına çeviren yardımcı metot.
  - `JsonDocument.Parse` metni JSON olarak çözümlüyor.
  - `EnumerateArray()` listedeki her elemanı tek tek dolaşıyor.
  - `Clone()` her elemanın bağımsız bir kopyasını alıyor. `using` satırı yüzünden `doc` metottan çıkınca kapanıyor. Kopya alınmasaydı kitaplara metot dışında erişilemezdi.

Burada bilerek bir `Book` sınıfı kullanmadık, alanları adlarıyla okuduk (`GetProperty("title")`). `Book` sınıfı #5'te yazılacak. Bu sayede #3, #5'i beklemeden yapılabildi.

Testler:

| Test | Ne kontrol ediyor |
|---|---|
| `Dosya_bir_kitap_dizisi_olmali` | Dosyanın en dışında bir liste (`[ ]`) olması |
| `En_az_15_kitap_olmali` | Ödevdeki 15 kitap şartı |
| `En_az_4_farkli_kategori_olmali` | Ödevdeki 4 kategori şartı. `Distinct()` tekrar eden kategorileri bir kez sayıyor |
| `Idler_benzersiz_olmali` | İki kitabın aynı `id`'ye sahip olmaması. Ödünç kayıtları kitaba `id` üzerinden bağlanacak, tekrar eden id yanlış kitabın güncellenmesine yol açar |
| `Metin_alanlari_bos_olmamali` | `id`, `title`, `author`, `category`, `publisher` alanlarının boş olmaması |
| `Kopya_sayilari_gecerli_olmali` | Her kitapta toplam kopyanın en az 1 olması ve `0 ≤ availableCopies ≤ totalCopies` |
| `Basim_yili_gecerli_olmali` | Basım yılının 1450 ile bu yıl arasında olması |
| `Stokta_olmayan_en_az_bir_kitap_olmali` | Pasif buton durumunu gösterebilmek için en az bir kitabın stokta olmaması |

Testlerde kullanılan xUnit ifadeleri:

- `[Fact]`: Parametresi olmayan, bir kez çalışan test.
- `[Theory]` ve `[InlineData(...)]`: Aynı testin farklı değerlerle birden fazla kez çalışması. `Metin_alanlari_bos_olmamali` testi 5 alan için 5 kez çalışıyor. Böylece 5 neredeyse aynı test yazmak gerekmiyor.
- `Assert.True(...)`: Verilen ifade doğru değilse test başarısız oluyor.
- `Assert.Equal(beklenen, gerçek)`: İki değer eşit değilse test başarısız oluyor.
- `Assert.InRange(değer, alt, üst)`: Değer aralığın dışındaysa test başarısız oluyor.
- `Assert.Contains(liste, koşul)`: Listede koşula uyan hiçbir eleman yoksa test başarısız oluyor.

`Assert` satırlarındaki ikinci parametre (`$"{id}: totalCopies en az 1 olmalı."`) test başarısız olursa çıktıda görünen mesaj. Hangi kitabın soruna yol açtığı buradan anlaşılıyor.

Test metotlarının adları alt çizgiyle yazılmış bir cümle. Test başarısız olduğunda çıktıda bu ad görünüyor ve neyin bozulduğu doğrudan okunabiliyor.

## 5. Testleri çalıştırma

```powershell
dotnet test
```

Çıktının sonu:

```
Başarılı!  - Başarısız:     0, Başarılı:    12, Atlanan:     0, Toplam:    12, Süre: 44 ms - KutuphaneOdunc.Tests.dll (net8.0)
```

Dosyada 8 test metodu var ama toplam 12 test çalıştı. Sebebi, `[Theory]` olan testin 5 kez çalışması: 7 + 5 = 12.

## 6. Commit, push ve PR

```powershell
git add .
```

Bu komut iki uyarı verdi:

```
warning: in the working copy of '...BooksJsonTests.cs', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of '...books.json', LF will be replaced by CRLF the next time Git touches it
```

Bu bir hata değil. Satır sonları işletim sistemine göre farklı yazılıyor: Windows'ta iki karakter (CRLF), Linux ve macOS'ta tek karakter (LF). Taslak dosyalar LF ile yazılmıştı. Windows'taki git, repoda satır sonlarını tek tip tutmak için bu dosyalar bir sonraki çıkışta CRLF'e çevrileceğini bildiriyor. Dosyaların içeriği değişmiyor.

```powershell
git commit -m "feat: books.json ve veri doğrulama testleri eklendi"
git push -u origin feature/3-books-json
gh pr create --base main --title "books.json verisi" --body "Closes #3"
```

Commit'e 3 dosya girdi: `books.json`, `BooksJsonTests.cs` ve test projesinin `.csproj` dosyası. PR **#25** numarasıyla açıldı.

## 7. Merge

#2'de `main` için koyduğumuz kural (`main-koruma`), PR'ın merge edilmesi için bir onay istiyor. GitHub'da kimse kendi açtığı PR'ı onaylayamıyor. Bu yüzden PR'ı açan kişi tek başına merge edemiyor, diğer ekip üyesinin incelemesi gerekiyor.
