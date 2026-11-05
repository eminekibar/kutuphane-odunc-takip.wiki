# 4 - Kapak Görselleri

İlgili issue: #4 · PR: #26

`books.json`'daki her kitabın `coverUrl` alanı `images/B001.svg` gibi bir dosyayı gösteriyor. Bu sayfada bu görselleri nasıl ürettiğimizi ve varlıklarını kontrol eden testleri anlatıyoruz.

<img width="1700" height="500" alt="4-kapaklar-onizleme" src="https://github.com/user-attachments/assets/8c44b9f9-01e0-4f59-8714-5cd841288b50" />

## Görseller neden bir scriptle üretiliyor?

Kitaplar uydurma olduğu için gerçek kapakları yok. Gerçek bir kitabın kapağını kullanmak da telif sorunu yaratır. Üç seçenek vardı:

1. Her kapağı bir çizim programında elle tasarlamak: 18 dosya demek. Yeni bir kitap eklendiğinde yeniden çizmek gerekir ve tasarımlar birbirinden farklı çıkar.
2. Yapay zekayla resim üretmek: Her resim farklı bir tarzda çıkar, dosyalar büyük olur ve kitap adını doğru yazdırmak zor.
3. Veriden otomatik üretmek: Bir script `books.json`'u okuyup her kitap için aynı şablonda bir görsel üretir.

Üçüncüsünü seçtik. Gerçek görselin olmadığı durumlarda yer tutucu (placeholder) görseller sektörde de genelde böyle hazırlanıyor. Bu yolun faydaları şunlar:

- Bütün kapaklar aynı tasarım dilinde oluyor.
- `books.json`'a kitap eklenince script tekrar çalıştırılıyor ve yeni kapak kendiliğinden oluşuyor.
- Script repoda durduğu için görsellerin nasıl üretildiği belli ve herkes aynı sonucu alıyor.

## Neden SVG?

**SVG (Scalable Vector Graphics)**, resmi pikseller yerine şekil ve yazı olarak tarif eden, XML formatında bir metin dosyası. Örneğin "şu koordinatta şu renkte bir dikdörtgen, şu noktada şu yazı" gibi. Bunun bize sağladığı şeyler:

- **Her boyutta net görünüyor.** Kitap kartında küçük, detay sayfasında büyük gösterilse de bulanıklaşmıyor.
- **Küçük.** Her dosya 1 KB civarında.
- **Kitap adı gerçek metin olarak duruyor.** Türkçe karakterler doğru görünüyor.
- **Metin dosyası olduğu için** git'te değişiklikleri satır satır izlenebiliyor.

## Tasarım

Her kapak 300×450 boyutunda, yani klasik kitap oranında (2:3). Üç bölümden oluşuyor:

- **Üst bant:** Kategori adı.
- **Orta alan:** İnce bir çerçevenin içinde kitap adı.
- **Alt bant:** Yazar adı.

Zemin rengi kategoriye göre değişiyor. Kitap listesinde aynı kategorideki kitaplar bir bakışta ayırt ediliyor:

| Kategori | Zemin | Bant |
|---|---|---|
| Bilgisayar Bilimleri | `#1E4D8C` lacivert | `#163A69` |
| Bilim | `#1F7A5C` yeşil | `#175C45` |
| Edebiyat | `#8C2F4B` bordo | `#6A2338` |
| Tarih | `#8A5A1E` kahverengi | `#684417` |
| Felsefe | `#4B3F8C` mor | `#382F69` |
| Listede olmayan kategori / varsayılan | `#5A6270` gri | `#444A55` |

Bütün renkler koyu tonda seçildi, üzerlerindeki beyaz yazı rahat okunuyor.

Bir de **`default.svg`** var: gri zeminde "Kapak görseli yok" yazan yedek kapak. Bir görsel herhangi bir sebeple yüklenemezse kitap kartı (#10) bunun yerine bu dosyayı gösterecek.

## Script: `tools/generate-covers.ps1`

Script PowerShell ile yazıldı. Windows'ta hazır geliyor, ek bir şey kurmak gerekmiyor. `tools` klasörü uygulamanın parçası değil, geliştirme sırasında kullanılan yardımcı araçlar için.

Script şunları yapıyor:

**1. Dosya yollarını buluyor.**

```powershell
$root      = Split-Path -Parent $PSScriptRoot
$booksPath = Join-Path $root "KutuphaneOdunc\wwwroot\data\books.json"
$imagesDir = Join-Path $root "KutuphaneOdunc\wwwroot\images"
```

`$PSScriptRoot`, scriptin bulunduğu klasör (`tools`). `Split-Path -Parent` bir üst klasöre, yani repo köküne çıkıyor. Yollar buradan hesaplandığı için script hangi klasörden çalıştırılırsa çalıştırılsın doğru dosyaları buluyor.

**2. Kategori renklerini tanımlıyor.** Yukarıdaki tablo, kodda bir `@{ }` sözlüğü (hashtable) olarak duruyor. Kategori adı anahtar, renk çifti değer.

**3. Kitap adını satırlara bölüyor.** SVG'de yazı kendiliğinden alt satıra geçmiyor. Uzun bir ad tek satırda kapağın dışına taşar. `Split-Lines` fonksiyonu adı kelime kelime dolaşıyor ve satıra sığmayan kelimeyi yeni satıra alıyor. Bir satır en fazla 16 karakter oluyor ve kelimeler ortadan bölünmüyor. Ad 4 satırdan uzunsa yazı boyutu 26'dan 22'ye düşüyor. Örneğin B011 (*Kış Bahçesinde Unutulan Şarkılar ve Uzun Bir Yolculuğun Hikâyesi*) 5 satıra bölünüyor.

**4. Satırları dikeyde ortalıyor.** Satır sayısına göre ilk satırın yüksekliği hesaplanıyor, böylece yazı bloğu kapağın ortasında duruyor. Hesaplanan koordinatlar tam sayıya yuvarlanıyor:

```powershell
$y = [int][math]::Round($firstY + $i * $lineHeight)
```

Bu yuvarlamanın bir sebebi var: Türkçe Windows'ta ondalık ayraç virgül. Ondalıklı bir sayı metne çevrilince `225.5` değil `225,5` yazılıyor ve SVG bunu okuyamıyor.

**5. Özel karakterleri kaçırıyor (escape).** SVG bir XML dosyası. Kitap adında `&`, `<`, `>` gibi XML'de özel anlamı olan bir karakter geçerse dosya bozulur. `Escape-Xml` fonksiyonu bunları XML'in anlayacağı karşılıklarına (`&amp;`, `&lt;`, ...) çeviriyor. Örneğin *İstanbul'da Son Vapur* adındaki kesme işareti `&apos;` olarak yazılıyor ve ekranda yine `'` görünüyor.

**6. Her kitap için SVG yazıyor.** `books.json` okunuyor. Her kitap için şablon dolduruluyor ve `images\<id>.svg` olarak kaydediliyor. En sonda `default.svg` yazılıyor.

```powershell
$books = Get-Content -Raw -Encoding UTF8 $booksPath | ConvertFrom-Json
```

`-Encoding UTF8` olmadan Windows PowerShell dosyayı farklı bir kodlamayla okuyor ve Türkçe harfler bozuluyor. Dosyalar da aynı sebeple açıkça UTF-8 olarak yazılıyor.

Script dosyasının kendisi de **BOM'lu UTF-8** olarak kaydedildi. BOM, dosyanın başına konan ve "bu dosya UTF-8" diyen görünmez bir işaret. Windows PowerShell 5.1 bu işaret olmadan scriptin içindeki Türkçe kategori adlarını yanlış okuyor ve renkler eşleşmiyor.

### Çalıştırma

Repo kök klasöründe:

```powershell
powershell -ExecutionPolicy Bypass -File tools\generate-covers.ps1
```

`-ExecutionPolicy Bypass`, Windows'un varsayılan olarak imzasız scriptleri engelleyen ayarını sadece bu komut için devre dışı bırakıyor. Kalıcı bir ayar değişikliği yapmıyor.

Çıktı:

```
18 kapak ve default.svg üretildi: C:\...\KutuphaneOdunc\wwwroot\images
```

`KutuphaneOdunc\wwwroot\images\` klasöründe 19 SVG dosyası oluştu. Bir SVG dosyası tarayıcıya sürüklenince doğrudan açılıyor, kontrol etmek için yeterli.

`books.json`'a kitap eklendiğinde ya da bir kitabın adı değiştiğinde bu komut tekrar çalıştırılıyor. Var olan dosyaların üzerine yazılıyor.

## Testler

#3'te `books.json`'u kontrol eden testler yazmıştık. Bunlara iki test eklendi:

```csharp
[Fact]
public void Her_kitabin_kapak_dosyasi_olmali()
{
    foreach (var book in LoadBooks())
    {
        var id = book.GetProperty("id").GetString();
        var coverUrl = book.GetProperty("coverUrl").GetString();

        Assert.False(string.IsNullOrWhiteSpace(coverUrl), $"{id}: coverUrl boş.");
        Assert.True(File.Exists(Path.Combine(AppContext.BaseDirectory, "TestData", coverUrl!)),
            $"{id}: {coverUrl} dosyası bulunamadı.");
    }
}

[Fact]
public void Varsayilan_kapak_dosyasi_olmali()
{
    Assert.True(File.Exists(Path.Combine(AppContext.BaseDirectory, "TestData", "images", "default.svg")));
}
```

- **İlk test:** Her kitabın `coverUrl` alanı dolu olmalı ve gösterdiği dosya gerçekten var olmalı. Biri `books.json`'a kitap ekleyip scripti çalıştırmayı unutursa bu test başarısız oluyor ve hangi kitabın kapağının eksik olduğunu yazıyor.
- **İkinci test:** Yedek kapağın varlığını kontrol ediyor.
- `coverUrl!` içindeki `!`: Derleyiciye "bu değer burada null değil" diyor. Bir önceki satırda boş olmadığını zaten kontrol ettik.

Testlerin görselleri bulabilmesi için `KutuphaneOdunc.Tests.csproj`'da, #3'te eklenen `books.json` satırının altına şu satır eklendi:

```xml
<None Include="..\KutuphaneOdunc\wwwroot\images\*.svg" Link="TestData\images\%(Filename)%(Extension)" CopyToOutputDirectory="PreserveNewest" />
```

Bu satır `books.json` satırıyla aynı işi yapıyor: uygulamadaki dosyalara bağlantı veriyor ve derlemede onları test çıktısına kopyalıyor. Farklı olan iki şey var:

- `*.svg` → klasördeki bütün SVG dosyalarını tek seferde alıyor.
- `%(Filename)%(Extension)` → her dosyayı kendi adıyla (`B001.svg`, `B002.svg`, ...) `TestData\images\` altına koyuyor.

Testler çalıştırıldı:

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:    14, Atlanan:     0, Toplam:    14
```

#3'teki 12 teste 2 yeni test eklendi, toplam 14.
