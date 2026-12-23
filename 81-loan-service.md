# 81 - LoanService ve İş Kuralı Testleri

İlgili issue: #81 · PR: #95

Vizede bütün ödünç kuralları tarayıcıda çalışan `LibraryState` sınıfındaydı. Tarayıcıdaki kod kullanıcının elinde olduğu için kurallar oradan atlatılabilir. Finalde kurallar sunucuda, `LoanService` içinde kontrol ediliyor. Kitap listesini okuyan `CatalogService` de bu işte yazıldı.

Sayfalar bu servisleri henüz kullanmıyor; #83 ve #84'te geçecekler. O zamana kadar `LibraryState` duruyor.

## Kurallar

| Metot | Şart | Sağlanmazsa |
|---|---|---|
| `BorrowAsync` | Kullanıcı üye | "Ödünç almak için üye hesabıyla giriş yapın." |
| | Form geçerli | "Form bilgileri geçersiz." |
| | Kitap var | "Kitap bulunamadı." |
| | Üyenin bu kitapta açık kaydı yok | "Bu kitap için iade edilmemiş bir ödünç kaydınız var." |
| | Kullanılabilir kopya var | "Bu kitabın şu anda ödünç alınabilir kopyası yok." |
| `ExtendAsync` | Kayıt bu üyenin | "Kayıt bulunamadı." |
| | İade edilmemiş | "İade edilmiş kaydın süresi uzatılamaz." |
| | Süresi geçmemiş | "Gecikmiş kaydın süresi uzatılamaz." |
| | Daha önce uzatılmamış | "Bu kaydın süresi daha önce uzatıldı." |
| `ReturnAsync` | Kullanıcı görevli | "Bu işlem için görevli yetkisi gerekir." |
| | Kayıt var | "Kayıt bulunamadı." |
| | Daha önce iade edilmemiş | "Bu kayıt zaten iade edilmiş; kopya sayısı değişmedi." |

Kontroller metotların içinde tablodaki sırayla yapılıyor. Ödünç süresi 14 gün, uzatma 7 gün. Ödünç kodu `LIB-<yıl>-<sıra>` biçiminde; sıra her yıl 101'den başlıyor.

Kimin hangi kaydı görebildiği:

| Metot | Üye | Görevli |
|---|---|---|
| `GetMyLoansAsync` | Sadece kendi kayıtları | Kendi kaydı olmadığı için boş |
| `GetLoanAsync` | Kendi kaydı `Found`, başkasınınki `Forbidden` | Hepsi `Found` |
| `GetAllLoansAsync`, `GetOverdueLoansAsync` | Boş liste | Bütün kayıtlar |

## Kullanıcı kimliği neden parametre değil?

`BorrowAsync(bookId, form)` kimin ödünç aldığını sormuyor. Kimliği parametre olarak alsaydı, sayfadaki bir hata ya da kötü niyetli bir istek başka bir üyenin kimliğini gönderebilirdi. Servis kimliği sadece `ICurrentUser`'dan, yani oturumdan okuyor.

Aynı arayüz testleri de kolaylaştırıyor: testlerde `FakeCurrentUser` ile istediğimiz kullanıcı giriş yapmış gibi davranıyoruz.

## Başkasının kaydında neden "bulunamadı" deniyor?

Bir üye başkasının kaydını uzatmayı denerse "Bu kayıt sizin değil" demek, o kodla bir kayıt olduğunu söylemek olur. Bu yüzden olmayan kayıtla aynı mesaj dönüyor. Sorgu zaten hem koda hem üyeye bakıyor:

```csharp
var loan = await db.Loans.SingleOrDefaultAsync(l => l.Code == code && l.MemberId == userId);
```

`GetLoanAsync` farklı: ödevin "Kayıt erişimi" senaryosunda erişimin reddedildiğinin görünmesi gerekiyor. Orada `Forbidden` dönüyor ama kaydın hiçbir bilgisi dönmüyor.

## `OperationResult`

Kitabın kopyasının kalmaması programın hatası değil, beklenen bir durum. Bu yüzden exception fırlatmıyoruz; servis `Success` ve `Message` taşıyan bir sonuç döndürüyor, sayfa mesajı gösteriyor. Vizedeki adı `ActionResult`'tı. ASP.NET Core'da aynı adlı bir sınıf olduğu için adını değiştirdik.

## `BookView` ve `LoanView`

Servisler sayfalara veritabanı nesnelerini değil, sadece gösterilecek alanları veriyor. Kategori adı ve üye adı tek sorguda geliyor. Durum ve kalan gün saklanmıyor; sayfa bunları `LoanRules` ile hesaplıyor.

## Türkçe sıralama ve arama

SQLite `İ` ile `i`'nin aynı harf olduğunu ve Türk alfabesindeki sırayı bilmiyor. Başlığa göre sıralama ve görevlinin metin araması bu yüzden C# tarafında yapılıyor. Kullanıcıya göre süzme ise her zaman veritabanında; başkasının kaydı belleğe hiç gelmiyor.

## Testler

Testler örnek veri (#79) yüklenmiş gerçek bir SQLite üzerinde çalışıyor. `TestDb` sınıfı her test için bellekte yeni bir veritabanı kuruyor.

| Ne | Sonuç |
|---|---|
| `dotnet test KutuphaneOdunc.Tests` | 337 test geçti (305 eski + 32 yeni) |
| CI `build-test` ve `e2e` | Geçti |

## Bilinen eksik

Bu PR'da iki üye son kopyayı tam aynı anda isterse ikisi de alabiliyordu. #82'de çözüldü.
