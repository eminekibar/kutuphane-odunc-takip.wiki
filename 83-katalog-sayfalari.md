# 83 - Kitap Sayfalarının Veritabanına Bağlanması

İlgili issue: #83 · PR: #100

Vizede `/books` ve `/books/{id}` sayfaları kitapları `books.json`'dan, ödünç kayıtlarını tarayıcının localStorage'ından okuyordu (`LibraryState`). Bu işte iki sayfa veritabanına geçti. Ödünç alma artık giriş yapan üyenin hesabına bağlanıyor. Bileşenler (`BookList`, `BookCard`, `BookDetails`, `BorrowForm`, `SimilarBooks`) aynı kaldı; değişen, veriyi nereden aldıkları ve hangi parametreleri aldıkları.

## Verinin yolu

```
Books.razor ──────► ICatalogService.GetBooksAsync / GetCategoriesAsync ──► ApplicationDbContext ──► SQLite
BookDetail.razor ─► ICatalogService.GetBookAsync
                 ─► ILoanService.GetMyLoansAsync   (bu kitap için açık kaydım var mı?)
                 ─► ILoanService.BorrowAsync       (ödünç al)
                 ─► ICurrentUser                   (giriş yapılmış mı, rolü ne, adı ve e-postası)
```

Sayfalar `ApplicationDbContext`'i doğrudan kullanmıyor; servisler #81'de Ayça'nın yazdığı `CatalogService` ve `LoanService`. Sayfalara veritabanı nesnesi (`Book`) değil, gösterim için hazırlanmış `BookView` geliyor. `BookView` kategori adını da taşıdığı için bileşenlerin `Book.Category.Name` gibi ilişkili nesnelere ihtiyacı kalmadı.

Kategori listesi de veritabanından geliyor (`GetCategoriesAsync`). Vizede kategoriler kitaplardan toplanıyordu, bu yüzden kitabı olmayan bir kategori listede görünmüyordu. Görevli #86'da yeni bir kategoriye henüz kitap eklemediyse de artık filtrede çıkıyor. Filtre kategoriyi adıyla değil `CategoryId`'siyle eşliyor.

Arama (kitap adı ya da yazar, Türkçe büyük/küçük harf duyarsız), kategori filtresi, sıralama ve "Sadece ödünç alınabilir olanlar" vizedeki gibi `BookList` içinde. Liste zaten bellekte olduğu için her tuşa basışta sunucuya gidilmiyor.

## "Ödünç Al" butonunun durumları

Butonun durumuna sayfa karar veriyor, `BookDetails` bileşeni sadece gösteriyor. Durum bir `enum` olarak parametreyle veriliyor:

```csharp
public enum BorrowAvailability { Available, SignInRequired, StaffAccount, AlreadyBorrowed, NoCopies }
```

| Durum | Ne zaman | Görünen |
|---|---|---|
| `SignInRequired` | Giriş yapılmamış | Buton yok, "Ödünç almak için giriş yapın" linki (`/Account/Login?ReturnUrl=%2Fbooks%2FB001`); girişten sonra aynı kitaba dönülüyor |
| `StaffAccount` | Görevli hesabı | Pasif, "Görevli hesabıyla ödünç alınamaz." |
| `AlreadyBorrowed` | Bu kitap için iade edilmemiş kaydı var | Pasif, "Bu kitabı zaten ödünç aldınız." + "Kaydı görüntüle" (`/my-loans/{kod}`) |
| `NoCopies` | Kullanılabilir kopya 0 | Pasif, "Şu anda ödünç alınabilir kopya yok." |
| `Available` | Diğer durumlar | Aktif |

Kararın sayfada verilmesinin sebebi, bileşenin servislere ve oturuma bağımlı olmaması. `BookDetails` bUnit'te sadece parametre verilerek her durumuyla denenebiliyor.

### Asıl kontrol neden sunucuda?

Butonun pasif olması **sadece kolaylık**. Kullanıcı sayfayı açtıktan sonra durum değişebilir. Başka bir üye son kopyayı alabilir ya da aynı üye kitabı başka bir sekmede ödünç almış olabilir. Ayrıca tarayıcıdaki `disabled` niteliği geliştirici araçlarıyla kaldırılabilir. Bu yüzden `LoanService.BorrowAsync` her istekte bütün kuralları yeniden kontrol ediyor:

- Oturumdaki kullanıcı üye mi? (görevli ya da giriş yapmamış → reddedilir)
- Form geçerli mi? (`Validator.TryValidateObject`; onay kutusu da dahil)
- Bu kitap için açık kaydı var mı?
- Kopya kaldı mı? (son kopya için koşullu `UPDATE`, #82)

Reddedilirse sayfa servisin Türkçe mesajını `role="alert"` ile gösteriyor. Sonra kitabı veritabanından yeniden okuyor. Örneğin form açıkken son kopyayı başka bir üye aldıysa ekranda kopya sayısı 0'a iniyor ve buton "kopya yok" durumuna geçiyor.

## Form profil bilgisini nereden alıyor?

Vizede form boş açılıyordu, profil varsa localStorage'daki profilden dolduruluyordu. Artık ad soyad ve e-posta **oturumdaki kullanıcının hesabından** geliyor:

```csharp
fullName = await CurrentUser.GetFullNameAsync() ?? "";   // #80'deki full_name claim'i
email = await CurrentUser.GetEmailAsync() ?? "";
```

`BorrowForm` bunları `FullName` ve `Email` parametreleriyle alıyor ve alanlar **salt okunur** (`readonly`). Altında "Bilgileriniz yanlışsa Hesabım sayfasından düzeltin" linki var.

Alanları değiştirilebilir bırakmak yanıltıcı olurdu. Kayıt bu alanlarla değil, oturumdaki kullanıcının kimliğiyle (`MemberId`) açılıyor; formda başka bir ad yazmak hiçbir şeyi değiştirmezdi. Alanlar yine de formda duruyor ve doğrulanıyor. Böylece kullanıcı kitabı kimin adına aldığını görüyor, ödevin istediği `EditForm` + `DataAnnotationsValidator` + `ValidationMessage` yapısı da korunuyor.

## Onay kutusu doğrulaması

Forma zorunlu bir onay kutusu eklendi: "Kitabı 14 gün içinde teslim edeceğimi kabul ediyorum."

```csharp
[Range(typeof(bool), "true", "true", ErrorMessage = "Devam etmek için onay kutusunu işaretleyin.")]
public bool AcceptTerms { get; set; }
```

`[Required]` burada işe yaramazdı: `bool` her zaman bir değer taşır (`false` da bir değer), dolayısıyla "zorunlu" kuralı hep geçer. `Range` ile sadece `true` kabul ediliyor. Aynı öznitelik hem tarayıcıda (`DataAnnotationsValidator`) hem sunucuda (`BorrowAsync` içindeki `Validator.TryValidateObject`) kontrol ediliyor.

## Çift tıklama

Gönder butonuna arka arkaya iki kez basılırsa iki istek gitmesin diye `BorrowForm` gönderim sürerken butonu pasif yapıyor ve "Gönderiliyor…" yazıyor. İkinci istek gitse bile veritabanındaki tekil indeks (bir üyenin bir kitap için tek açık kaydı) ikinci kaydı engelliyor (#82). Buton sadece kullanıcıya ne olduğunu gösteriyor.

## Testler

| Test | Ne deniyor |
|---|---|
| `BookDetailsTests` | Beş durumun her biri doğru metni gösteriyor; giriş linkinin `ReturnUrl`'i; açık kayıtta kayda link |
| `BorrowFormTests` | Ad ve e-posta profilden dolu ve salt okunur; onay kutusu işaretsizken gönderilmiyor; gönderim sürerken buton pasif ve ikinci gönderim yok sayılıyor |
| `BookListTests` | Kategoriler parametreden geliyor (kitabı olmayan kategori de var); filtre `CategoryId` ile |
| `BookDetailPageTests` | Sahte `ICatalogService` / `ILoanService` / `ICurrentUser` ile: dört durum, başarıda kod ve tarih, kopya sayısının yeniden okunması, reddedilince servis mesajı ve güncel sayı |
| `LoanServiceTests` | Onay kutusu işaretlenmemiş form elle gönderilse de kayıt oluşmuyor |
| E2E `OduncAlmaTestleri`, `OduncFormuTestleri`, `KitapDetayTestleri`, `KatalogTestleri` | Gerçek veritabanıyla: kopya sayısı azalıyor, aynı kitap ikinci kez alınamıyor, kodlar sırayla artıyor, son kopya, anonimde giriş linki ve geri dönüş, görevlide pasif buton |

### E2E testlerinde veritabanı

Vizede her test kendi tarayıcı bağlamıyla başladığı için localStorage boştu; testler birbirini etkilemiyordu. Artık kayıtlar sunucudaki veritabanında ve bütün testler aynı uygulamaya bağlanıyor. İki şey yapıldı:

1. **Her test sınıfı temiz veritabanıyla başlıyor.** `AppFixture` uygulama ilk açılıp örnek veriyi yükledikten sonra veritabanı dosyasını şablon olarak saklıyor. Bir test sınıfı başlarken uygulama durduruluyor, şablon kopyalanıyor ve uygulama aynı adreste yeniden başlatılıyor (`VeritabaniniSifirlaAsync`). Oturum çerezleri geçerli kalıyor; kullanıcılar şablonda aynı kimlikle duruyor.
2. **Ödünç alan testler yeni bir üyeyle çalışıyor.** Aynı sınıftaki testler veritabanını paylaşıyor. `Hesap => YeniUye` diyen sınıflarda her test kendisi için yeni bir hesap açıyor. Kopya sayıları da sabit bir değerle değil, testin başındaki değerle karşılaştırılıyor.

Menüdeki ödünç rozeti hâlâ localStorage'dan okuyor. Rozet #87'de `ILoanService`'e bağlanacak; o zamana kadar rozeti deneyen üç E2E testi (`MenuTestleri` ikisi, `BonusSenaryoTestleri` biri) `Skip` ile işaretli.
