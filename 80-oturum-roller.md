# 80 - Oturum Açma ve Rol Bazlı Erişim

İlgili issue: #80 · PR: #97

Ödev oturum açmayı ve rol bazlı erişimi istiyor. Ayrıca kullanıcının yalnızca kendi kayıtlarını okuyup değiştirebilmesinin **sunucuda** denetlenmesi gerekiyor. Bu işte giriş, kayıt, çıkış ve hesap sayfalarını Türkçeleştirdik, menüyü role göre değiştirdik, sayfalara yetki koyduk ve ad soyadı oturum bilgisine ekledik.

Kayıt seviyesindeki sahiplik kontrolü (üyenin başkasının kaydını görememesi) Ayça'nın #81'deki `LoanService`'inde. Bu sayfada ikisinin farkını da anlatıyoruz.

## Identity ne yapıyor?

ASP.NET Core Identity, #77'de şablonla geldi. Bizim yerimize şunları yapıyor:

| İş | Nasıl |
|---|---|
| Şifreyi saklamak | Şifre veritabanına düz metin olarak yazılmıyor. `AspNetUsers.PasswordHash` sütununda tuzlanmış bir özet (PBKDF2) duruyor. Girişte yazılan şifrenin özeti alınıp bununla karşılaştırılıyor. |
| Oturumu hatırlamak | Giriş başarılı olunca tarayıcıya şifrelenmiş bir **çerez** yazılıyor. Sonraki her istekte sunucu bu çerezi çözüp kullanıcının kim olduğunu ve rollerini okuyor. Çerezin içeriği tarayıcıda değiştirilemiyor; değiştirilirse çözülemiyor ve geçersiz sayılıyor. |
| Roller | `AspNetRoles` (Uye, Gorevli) ve `AspNetUserRoles` tabloları. Roller ve deneme hesapları #79'daki örnek veriyle ekleniyor. |

Kullanıcı hakkındaki bilgiler oturumda **claim** olarak duruyor: kullanıcı kimliği, e-posta, roller. Bunlar çerezin içinde.

## Ad soyad neden claim olarak eklendi?

Menüde giriş yapan kişinin adı görünüyor; ödünç formu da ad soyadı profilden dolduracak (#83). Ad soyad (`FullName`) Identity'nin değil, bizim `ApplicationUser`'a eklediğimiz bir alan, bu yüzden varsayılan olarak oturuma girmiyor. Her sayfada veritabanından okumak yerine girişte oturuma ekliyoruz:

```csharp
public class AppClaimsPrincipalFactory(...) : UserClaimsPrincipalFactory<ApplicationUser, IdentityRole>(...)
{
    protected override async Task<ClaimsIdentity> GenerateClaimsAsync(ApplicationUser user)
    {
        var identity = await base.GenerateClaimsAsync(user);
        identity.AddClaim(new Claim(CurrentUser.FullNameClaim, user.FullName));
        return identity;
    }
}
```

`Program.cs`'te `.AddClaimsPrincipalFactory<AppClaimsPrincipalFactory>()` ile kaydediliyor. Claim'in adı (`full_name`) Ayça'nın #81'de yazdığı `CurrentUser.FullNameClaim` sabitinden geliyor; iki taraf aynı adı kullanıyor.

Kullanıcı Hesabım sayfasında adını değiştirince çerezdeki eski ad kalmasın diye `SignInManager.RefreshSignInAsync` çağrılıyor; çerez yeni bilgilerle yeniden yazılıyor ve menüdeki ad hemen değişiyor.

## Blazor kullanıcıyı nereden biliyor?

Interactive Server modunda sayfa bir SignalR bağlantısı üzerinden çalışıyor ve bağlantı açıkken her tıklamada yeni bir HTTP isteği gitmiyor. Kullanıcı bilgisi bağlantı kurulurken çerezden okunuyor ve `AuthenticationStateProvider` üzerinden bileşenlere veriliyor:

- `AuthorizeView` (menüde): içindeki parça sadece giriş yapmışsa ya da belirtilen roldeyse çiziliyor.
- `[Authorize]` (sayfalarda): sayfa açılmadan önce kontrol ediliyor.
- `ICurrentUser` (servislerde): servisler kullanıcı kimliğini buradan okuyor.

Şablondaki `IdentityRevalidatingAuthenticationStateProvider` 30 dakikada bir kullanıcının hâlâ geçerli olup olmadığını (örneğin şifresi değişmiş mi) veritabanından kontrol ediyor; uzun açık kalan bağlantılarda eski oturum sonsuza kadar kalmıyor.

## Erişim tablosu

| Adres | Giriş yapmamış | Üye | Görevli |
|---|---|---|---|
| `/books`, `/books/{id}` | görür | görür | görür |
| `/my-loans` | giriş sayfasına yönlenir | görür | erişebilir ama menüde yok |
| `/staff/loans`, `/staff/books` | giriş sayfasına yönlenir | "Bu sayfaya erişim yetkiniz yok" | görür |
| `/Account/Login`, `/Account/Register` | görür | görür | görür |
| `/Account/Manage` | giriş sayfasına yönlenir | görür | görür |

Sayfalarda:

```razor
@page "/my-loans"
@attribute [Authorize]
```

```razor
@page "/staff/loans"
@attribute [Authorize(Roles = Roles.Staff)]
```

Rol adı metin olarak değil, #78'deki `Roles` sabitinden okunuyor.

Yetkisi olmayan biri sayfayı açtığında iki durum var:

- **Adres çubuğundan açtıysa** istek önce sunucuya gidiyor. ASP.NET Core sayfanın `[Authorize]` özniteliğini görüp giriş yapılmamışsa `/Account/Login`'e, rol yetmiyorsa `/Account/AccessDenied`'a yönlendiriyor.
- **Uygulama içindeki bir linkten geldiyse** sayfa değişimi sunucuya gitmeden Blazor'da oluyor. Bu durumda `Routes.razor`'daki `AuthorizeRouteView` devreye giriyor: giriş yapılmamışsa giriş sayfasına yönlendiriyor, yapılmışsa aynı "erişim yetkiniz yok" mesajını gösteriyor (`AccessDeniedMessage` bileşeni, iki yerde aynı).

Giriş sayfasına yönlendirmede gidilmek istenen adres `ReturnUrl` olarak ekleniyor; giriş yapınca kullanıcı o sayfaya dönüyor.

## `[Authorize]` yetmez mi? Neden serviste de kontrol var?

`[Authorize]` sadece **sayfanın** açılıp açılmayacağına karar veriyor. Sayfa açıldıktan sonra hangi kayıtların gösterileceğine, hangi kaydın iade edilebileceğine karışmıyor. Örnek:

- `/my-loans/{code}` sayfası `[Authorize]`; her üye açabilir. Ama `LIB-2026-102` başka bir üyenin kaydıysa bunu sayfa değil, servis kontrol etmeli. `LoanService.GetLoanAsync` kaydın `MemberId`'sini `ICurrentUser`'dan gelen kimlikle karşılaştırıyor; eşleşmezse (ve kullanıcı görevli değilse) kayıt dönmüyor.
- İade işlemi görevli sayfasında bir buton. Butonu sadece görevli görüyor ama `LoanService.ReturnAsync` rolü içeride yeniden kontrol ediyor. Sayfaya bir hata yüzünden yanlış bir kullanıcı girse bile işlem yapılamıyor.

Kural: **servisler kullanıcı kimliğini parametre olarak almıyor**, sadece `ICurrentUser`'dan okuyor. Böylece arayüzden başka birinin kimliği gönderilemiyor. Sayfa seviyesi (`[Authorize]`) ile kayıt seviyesi (servis) birlikte ödevdeki "sunucuda denetlenmeli" şartını karşılıyor.

## Kayıt

Kayıt formu (`RegisterInputModel`) ad soyad, e-posta ve şifre istiyor. Ad soyad ve e-posta mesajları vizedeki ödünç formuyla aynı:

| Alan | Kural | Mesaj |
|---|---|---|
| Ad soyad | zorunlu, 3-60 karakter | "Ad soyad zorunludur." / "Ad soyad 3 ile 60 karakter arasında olmalıdır." |
| E-posta | zorunlu, e-posta biçimi | "E-posta zorunludur." / "Geçerli bir e-posta adresi girin." |
| Şifre | en az 6 karakter, Identity kuralları (büyük harf, küçük harf, rakam, özel karakter) | Türkçe |
| Şifre (tekrar) | şifreyle aynı | "Şifreler aynı değil." |

Kendi kaydolan herkes **üye** rolünü alıyor ve hemen giriş yapmış oluyor. Görevli hesabı sadece örnek veride var; kayıt formundan görevli olunamıyor.

Identity'nin hata mesajları (ör. "bu e-postayla bir hesap var", "şifrede rakam olmalı") varsayılan olarak İngilizce. `TurkishIdentityErrorDescriber` bunların Türkçesini veriyor; `Program.cs`'te `.AddErrorDescriber<TurkishIdentityErrorDescriber>()`.

## Menü

| Kim | Menüde |
|---|---|
| Herkes | Kitaplar |
| Üye | Ödünç Kayıtlarım (rozetle) |
| Görevli | Ödünç Yönetimi, Katalog Yönetimi |
| Giriş yapmış | ad soyad, Hesabım, Çıkış Yap |
| Giriş yapmamış | Giriş Yap, Kayıt Ol |

**Çıkış** bir link değil, POST gönderen bir form ve içinde `<AntiforgeryToken />` var. Çıkış GET linki olsaydı başka bir site sayfasına `<img src=".../Account/Logout">` koyarak kullanıcıyı habersizce çıkarabilirdi. Antiforgery token sadece bizim sayfamızın ürettiği formda bulunuyor.

**Telefonda menü düğmesi:** #77'den kalan bir sorun vardı: giriş ve kayıt sayfaları statik render edildiği için C# ile çalışan aç/kapat düğmesi bu sayfalarda tepki vermiyordu. Düğmeyi bir onay kutusuna (`<input type="checkbox">`) çevirdik; menünün açık/kapalı olması CSS'teki `:checked` seçicisiyle uygulanıyor. C# koduna ihtiyaç olmadığı için her sayfada çalışıyor.

## Hesap sayfaları

Görünen sayfalar Türkçe: Giriş Yap, Kayıt Ol, Hesabım (ad soyad düzenleme), Şifre değiştir, Erişim yok. Şablondaki e-posta onayı, şifremi unuttum, iki adımlı doğrulama ve dış giriş (Google vb.) sayfaları duruyor ama menüde ve formlarda linkleri yok: e-posta gönderen bir servisimiz olmadığı için çalışmıyorlar ve ödevin kapsamında değiller.

## Testler

| Test | Ne deniyor |
|---|---|
| `MenuYetkiTests` (bUnit) | Giriş yapmamış, üye ve görevli için menü linkleri; ad soyad; çıkışın POST formu olması; menü düğmesinin onay kutusu olması |
| `RegisterInputModelTests` | Ad soyad boş, 2 ve 61 karakter, sınırdaki 3 ve 60; e-posta boş, "ali@", "ali"; kısa şifre; şifrelerin eşleşmemesi |
| `AnonimYetkiTestleri` (E2E) | `/my-loans` ve `/staff/*` giriş sayfasına yönleniyor; girişten sonra istenen sayfaya dönülüyor; yanlış şifre; kayıt olan kullanıcı üye olarak giriş yapmış ve adı menüde; kayıt formu doğrulaması |
| `UyeYetkiTestleri` (E2E) | Üye `/staff/*` açınca "erişim yetkiniz yok"; menü; çıkış |
| `GorevliYetkiTestleri` (E2E) | Görevli yönetim sayfalarını açabiliyor; menü |

E2E testleri artık giriş yapmış başlıyor (varsayılan `uye1`). Her testte formu doldurmak yerine her hesap için bir kez giriş yapılıyor ve oturum çerezi (`StorageStateAsync`) saklanıyor; sonraki testlerin tarayıcı bağlamına bu çerez veriliyor. Giriş yapmamış kullanıcıyı deneyen sınıflar `Hesap => null` diyor.
