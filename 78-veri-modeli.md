# 78 - Veri Modeli ve EF Core

İlgili issue: #78 · PR: #93

Final ödevi kalıcı kayıtların veritabanında tutulmasını ve **kayıtların hangi kullanıcıya ait olduğunun veritabanı modelinde görünmesini** istiyor. Vizede `Book` ve `Loan` sınıfları JSON ve localStorage için yazılmıştı; ödünç alanın adı ve e-postası kayda metin olarak yazılıyordu, bir kullanıcıya bağlantı yoktu. Bu işte tabloları, ilişkileri ve kısıtları kurduk.

Bu PR'dan sonra tablolar var ama içleri boş. Örnek veri #79'da, ekranların veritabanını kullanması #81 ve sonrasında geliyor. Vize ekranları şimdilik localStorage ile çalışmaya devam ediyor.

## Tablolar

```mermaid
erDiagram
    Categories ||--o{ Books : "kategorisi"
    Books ||--o{ Loans : "ödünç kayıtları"
    AspNetUsers ||--o{ Loans : "üyenin kayıtları (MemberId)"
    AspNetUsers |o--o{ Loans : "iadeyi onaylayan görevli"

    Categories {
        int Id PK
        string Name UK
    }
    Books {
        string Id PK "B001"
        string Title
        string Author
        int CategoryId FK
        int TotalCopies
        int AvailableCopies
    }
    Loans {
        int Id PK
        string Code UK "LIB-2026-101"
        string BookId FK
        string MemberId FK
        datetime BorrowedAt
        datetime DueAt
        bool IsExtended
        datetime ReturnedAt
        string ReturnedByStaffId FK
    }
    AspNetUsers {
        string Id PK
        string Email
        string FullName
    }
```

Bütün alanlar ve kısıtlar repodaki [`docs/veritabani.md`](https://github.com/eminekibar/kutuphane-odunc-takip/blob/main/docs/veritabani.md) dosyasında. Burada neden böyle kurduğumuzu anlatıyoruz.

| Tablo | Sınıf | Not |
|---|---|---|
| `Categories` | `Category` | Vizede kategori kitabın içinde metin olarak duruyordu. Artık ayrı tablo; görevli kategori seçerek kitap ekleyecek (#86). |
| `Books` | `Book` | `CategoryId` ile kategoriye bağlı. |
| `Loans` | `Loan` | `MemberId` ile üyeye, `BookId` ile kitaba bağlı. |
| `AspNetUsers` | `ApplicationUser` | Identity'nin kullanıcı tablosu. `FullName` alanını biz ekledik. |

## Kayıt kime ait?

Vizedeki `Loan`'da `BorrowerName` ve `Email` vardı; "Kayıtlarım" sayfası e-postayı karşılaştırarak kayıtları buluyordu. Aynı e-postayı yazan herkes başkasının kaydını görebilirdi.

Artık her kayıtta `MemberId` var ve bu alan `AspNetUsers` tablosuna yabancı anahtar. Boş bırakılamıyor; veritabanında sahibi olmayan bir kayıt oluşamıyor. Ad ve e-posta kayıtta tekrar yazılmıyor, `Member` üzerinden geliyor.

İadeyi onaylayan görevli de `ReturnedByStaffId` olarak tutuluyor. Ödev "görevli iadeyi onaylar" diyor; kimin onayladığı da kayıtta görünsün istedik.

## Kitap kimliği neden metin?

`Book.Id` sayı değil, `"B001"` gibi bir metin. Vizeden beri adresler `/books/B001` biçiminde; README'de, ekran görüntülerinde ve testlerde bu adresler geçiyor. Kimliği sayıya çevirseydik hepsi değişecekti. Metin anahtar SQLite'ta da sorunsuz çalışıyor.

Ödünç kaydında ise iki ayrı alan var: veritabanının kendi verdiği sayı `Id`, kullanıcıya gösterilen `Code` (`LIB-2026-101`). Kod tekil indeksle korunuyor.

## Aynı kitap için ikinci açık kayıt

Kural: bir üye aynı kitabı iade etmeden tekrar ödünç alamaz. Bunu sadece kodda kontrol etmek yetmiyor; aynı anda gelen iki istek kontrolü birlikte geçebilir. Veritabanına bir **filtreli tekil indeks** ekledik:

```csharp
loan.HasIndex(l => new { l.BookId, l.MemberId })
    .IsUnique()
    .HasFilter("\"ReturnedAt\" IS NULL");
```

İndeks sadece iade edilmemiş satırları kapsıyor. Sonuçları:

- Aynı üye ile aynı kitabın iki açık kaydı olamaz; ikincisini eklemeye çalışınca veritabanı hata veriyor.
- İade edilmiş kayıtlar indekse girmiyor; kitap iade edildikten sonra tekrar ödünç alınabiliyor.
- Farklı üyeler aynı kitabı aynı anda alabiliyor (kopya varsa).

## `AvailableCopies` neden saklanıyor?

Kullanılabilir kopya sayısı her seferinde açık kayıtlar sayılarak hesaplanabilirdi. Bunun yerine kitabın satırında saklıyoruz ve şu kural her zaman doğru kalmalı:

```
AvailableCopies = TotalCopies - (iade edilmemiş kayıt sayısı)
```

Sebebi son kopya sorunu (#82). İki üye son kopyayı aynı anda istediğinde ikisi de "1 kopya var" görürse kitap eksiye düşer. Sayı satırda durduğu için ödünç alma tek bir koşullu güncellemeyle yapılabilecek:

```sql
UPDATE Books SET AvailableCopies = AvailableCopies - 1
WHERE Id = @id AND AvailableCopies > 0
```

Veritabanı bu komutu tek seferde çalıştırıyor; iki istekten sadece biri satırı güncelleyebiliyor.

Bir de güvenlik ağı olarak **check constraint** ekledik: `AvailableCopies` 0'ın altına inemez ve `TotalCopies`'i geçemez. Uygulamada bir hata olsa bile veritabanı böyle bir değeri kaydetmiyor.

## Silme davranışı

Bütün yabancı anahtarlar `Restrict`. Kaydı olan bir kitap, kitabı olan bir kategori ya da kaydı olan bir kullanıcı silinemiyor. EF Core'un varsayılanı bazı ilişkilerde `Cascade` (bağlı satırları da silmek); bir kitabı silince geçmiş ödünç kayıtlarının da gitmesini istemedik.

## `LoanDates` ve `LoanRules`

Ödev metninde örnek olarak şöyle bir kayıt veriliyor:

```csharp
public record LoanDates(DateTime BorrowedAt, DateTime DueAt, bool IsExtended, DateTime? ReturnedAt);
```

Bunu modele aynen ekledik. Vizedeki `LoanRules` (durum, kalan gün, teslimi yaklaşıyor mu, uzatılabilir mi) artık bütün `Loan` yerine sadece bu kaydı alıyor:

```csharp
LoanRules.GetState(loan.Dates, today)
```

`Loan.Dates` veritabanına yazılmayan (`[NotMapped]`) bir özellik; kaydın tarih alanlarından bir `LoanDates` oluşturuyor. Böylece kurallar veritabanından, Identity'den ve arayüzden bağımsız kaldı; testleri sadece tarihlerle yazılabiliyor. Kuralların kendisi değişmedi, vizedeki bütün kural testleri aynen geçiyor.

Alan adlarını da ödev metnine göre değiştirdik: `BorrowDate` → `BorrowedAt`, `DueDate` → `DueAt`.

## Roller

```csharp
public static class Roles
{
    public const string Member = "Uye";
    public const string Staff = "Gorevli";
}
```

Rol adları kodun her yerinde bu sabitlerden okunacak. `"Gorevli"` metnini on yerde elle yazarsak bir yerde yanlış yazmak kolay ve derleyici bunu yakalamaz. Rollerin kullanılması #80'de.

## `IDbContextFactory` neden gerekli?

Blazor Server'da her kullanıcının sunucuda uzun yaşayan bir bağlantısı (circuit) var. Scoped servisler bu bağlantı boyunca tek bir kez oluşuyor. `DbContext`'i scoped kaydedip servislere verseydik:

- Context dakikalarca açık kalır, takip ettiği nesneler birikir, eski veri göstermeye başlar.
- Kullanıcı iki butona hızlıca basarsa aynı context'te iki sorgu aynı anda çalışır; EF Core buna izin vermiyor ve hata atıyor.

Bu yüzden `AddDbContextFactory` kullandık. Servisler her işlemde yeni, kısa ömürlü bir context açıp işi bitince kapatacak:

```csharp
await using var db = await _factory.CreateDbContextAsync();
```

`AddDbContextFactory` aynı zamanda Identity'nin kullandığı scoped `ApplicationDbContext` kaydını da yapıyor; giriş ve kayıt sayfaları değişmeden çalışıyor.

## Migration

Şablondan gelen migration'ı (sadece Identity tabloları) sildik, yerine bütün şemayı içeren tek bir `Baslangic` migration'ı ürettik. Projede henüz yayında bir veritabanı olmadığı için eski migration'ı korumamıza gerek yoktu; teslim edilen projede tek ve okunur bir başlangıç migration'ı olması daha temiz.

`dotnet-ef` aracını global değil, repoya yerel araç olarak ekledik (`.config/dotnet-tools.json`). Projeyi açan herkes aynı sürümü `dotnet tool restore` ile kuruyor:

```powershell
dotnet tool restore
dotnet ef migrations add <Ad> -p KutuphaneOdunc -o Data/Migrations
```

## Vize ekranları ne oldu?

Ekranlar hâlâ localStorage kullanıyor ve davranışları değişmedi. İki küçük ara katman ekledik:

- **`StoredLoan`**: Kayıtların localStorage'daki biçimi, vizedeki alan adlarıyla aynı. `LibraryState` kayıtları kaydederken bu biçime çeviriyor, okurken `Loan`'a geri çeviriyor. Tarayıcıda vizeden kalan kayıtlar da okunuyor. Kayıtlar veritabanına taşınınca (#81, #84) bu sınıf kalkacak.
- **`BookService`**: `books.json`'da kategori sadece ad olarak duruyor. Servis aynı adlı kitaplara aynı `Category` nesnesini veriyor. "Benzer kitaplar" artık kategori kimliğine (`CategoryId`) göre eşleşiyor.

## Nasıl test edildi

Yeni `Data/ModelTests.cs` testleri gerçek SQLite üzerinde çalışıyor. Veritabanı bellekte (`DataSource=:memory:`) ve uygulamanın kendi migration'ı ile kuruluyor; yani test edilen şema, uygulamanın kullandığının aynısı.

| Test | Beklenen |
|---|---|
| Aynı kodla ikinci kayıt | Hata |
| Aynı üye, aynı kitap, iki açık kayıt | Hata |
| İlk kayıt iade edilmişse aynı kitap tekrar | Eklenir |
| Farklı üyeler aynı kitabı aynı anda | Eklenir |
| `AvailableCopies = -1` ya da `> TotalCopies` | Hata |
| `TotalCopies = -1` | Hata |
| Aynı adla ikinci kategori | Hata |
| Teslim tarihi ödünç tarihinden önce | Hata |
| Kaydı olan kitabı, kitabı olan kategoriyi silmek | Hata |
| Olmayan bir kullanıcıya kayıt | Hata |
| Üyenin kayıtlarını ve iadeyi onaylayan görevliyi okumak | İlişkiler doğru yükleniyor |
| `Loan.Dates` | Tarih alanlarından doğru `LoanDates` |

| Ne | Sonuç |
|---|---|
| `dotnet build -c Release` | 0 uyarı, 0 hata |
| `dotnet test KutuphaneOdunc.Tests` | 292 test geçti (277 eski + 15 yeni) |
| `dotnet test KutuphaneOdunc.E2ETests` | 84 test geçti, vize davranışı bozulmamış |
| `dotnet ef database update` boş klasörde | `kutuphane.db` oluşuyor |
