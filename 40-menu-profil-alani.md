# 40 - Sol Menüde Profil Alanı

İlgili issue: #40 · PR: #59

Bu sayfada sol menünün en altına eklenen profil alanını, yani `ProfileBadge` bileşenini anlatıyoruz. Alan, #39'daki profili gösteriyor ve profil sayfasına gidiyor. Dosyalar `KutuphaneOdunc/Components/ProfileBadge.razor` ve `ProfileBadge.razor.css`. Menüde de `NavMenu.razor` ve `NavMenu.razor.css` değişti.

## Ne gösteriyor?

| Durum | Avatar | Yanındaki yazı |
|---|---|---|
| Profil var | Ana renkte dolu bir daire, içinde baş harfler ("AY") | Ad soyad ("Ayşe Yılmaz") |
| Profil yok | Kesik çizgili boş bir daire, içinde kişi ikonu | "Profil oluştur" |

Alanın tamamı bir link ve `/profile` sayfasına gidiyor. Profil yokken kullanıcıyı profil oluşturmaya, profil varken profilini düzenlemeye götürüyor.

## "Profilim" linki kaldırıldı

#39'da menüye "Ödünç Kayıtlarım"ın altına bir "Profilim" linki eklemiştik. O zaman profil sayfasına başka bir yoldan gidilemiyordu. Bu iş, menünün altına yine `/profile`'a giden bir alan ekliyordu. İkisi birlikte kalsaydı:

- Menüde aynı sayfaya giden iki link olurdu.
- `/profile` açıkken ikisi birden seçili görünürdü.
- Klavye ya da ekran okuyucu kullanan biri aynı yere iki kez gelirdi.

Bu yüzden "Profilim" linki kaldırıldı ve yerini profil alanı aldı. Menüde artık iki link (Kitaplar, Ödünç Kayıtlarım) ve en altta profil alanı var.

## ProfileBadge

```razor
@implements IDisposable
@inject ProfileService Profiles

<div class="profile-badge">
    <NavLink href="profile" aria-label="@Label">
        <span class="avatar @(Profile is null ? "no-profile" : null)" aria-hidden="true">
            @if (Profile is null)
            {
                <span class="person-icon"></span>
            }
            else
            {
                @Profile.Initials
            }
        </span>
        <span class="name">@(Profile?.FullName ?? "Profil oluştur")</span>
    </NavLink>
</div>
```

- **`NavLink`:** Blazor'un link bileşeni. Normal bir `<a>` çiziyor, tek farkı adres linkin adresiyle eşleşince linke `active` sınıfını eklemesi. `/profile` açıkken profil alanı, menüdeki diğer linkler gibi seçili görünüyor (#9).
- **`@Profile.Initials`:** Baş harfler #39'daki `UserProfile.Initials` özelliğinden geliyor. "ilker özgür" → "İÖ" gibi Türkçe "i" dönüşümü orada yapılıyor.
- **`Profile?.FullName ?? "Profil oluştur"`:** Profil varsa adı, yoksa "Profil oluştur" yazıyor. `?.` profil `null` ise `.FullName`'i okumadan `null` döndürüyor, `??` da o zaman sağdaki metni kullanıyor.
- **`@(Profile is null ? "no-profile" : null)`:** Profil yoksa avatara `no-profile` sınıfı ekleniyor ve daire boş görünüyor. Değer `null` olunca Blazor sınıf listesine bir şey eklemiyor.

### Erişilebilirlik

```csharp
private string Label => Profile is null ? "Profil oluştur" : $"Profilim: {Profile.FullName}";
```

- **`aria-label`:** Ekran okuyucunun link için okuyacağı ad. Profil varken "Profilim: Ayşe Yılmaz", yokken "Profil oluştur". Linkin içindeki yazı sadece "Ayşe Yılmaz" olduğu için, ekran okuyucu kullanan biri `aria-label` olmadan bunun bir profil linki olduğunu anlamayabilirdi.
- **Avatar `aria-hidden="true"`:** Ekran okuyucu baş harfleri ("A Y") okumuyor. Ad zaten okunuyor, harfleri ayrıca duymak gereksiz.

### Kendiliğinden güncellenmesi

```csharp
protected override async Task OnInitializedAsync()
{
    Profiles.OnChange += HandleProfileChanged;
    await Profiles.InitializeAsync();
}

// Profil sayfasında kaydedilince ya da silinince menüdeki alan da güncellensin.
private void HandleProfileChanged() => InvokeAsync(StateHasChanged);

public void Dispose()
{
    Profiles.OnChange -= HandleProfileChanged;
}
```

Menü sayfadan ayrı bir bileşen. Kullanıcı profil sayfasında profilini kaydettiğinde menü bunu kendiliğinden bilmiyor. #39'da `ProfileService`'e bir `OnChange` event'i koymuştuk, "ileride profili gösteren başka bir yer olursa" diye. Bu, o yer.

- **`+=`:** Bileşen event'e abone oluyor. Profil kaydedilince ya da silinince `HandleProfileChanged` çalışıyor.
- **`InvokeAsync(StateHasChanged)`:** Bileşeni yeniden çiziyor. `StateHasChanged`, Blazor'a "görünüm değişti" diyor. Event başka bir bileşenin içinden (profil sayfasından) geldiği için çizim `InvokeAsync` ile Blazor'un kendi akışına alınıyor. #16'daki `/my-loans` sayfası da `LibraryState.OnChange` için aynısını yapıyor.
- **`IDisposable` ve `-=`:** Bileşen ekrandan kalkarken aboneliği bırakıyor. Menü uygulama boyunca ekranda kaldığı için bu normalde olmuyor. Ama abonelik bırakılmazsa kaldırılan bileşenin bellekte kalmasına (bellek sızıntısı) yol açar. #16'da bunu ayrıntılı anlattık.
- **`InitializeAsync`:** Profili localStorage'dan yüklüyor. Uygulama açılırken ilk çizilen şeylerden biri menü olduğu için yükleme büyük ihtimalle ilk burada yapılıyor. Profil sayfası sonra açılınca aynı yükleme tekrar yapılmıyor (#39).

Sonuç olarak kullanıcı profil sayfasında "Kaydet"e basınca menüdeki "Profil oluştur" yazısı, sayfa yenilenmeden "AY Ayşe Yılmaz" oluyor. Profil silinince de "Profil oluştur"a dönüyor.

## Menüde yerleşim

Issue, alanın masaüstünde menünün en altına sabitlenmesini, telefonda ise açılan menünün en sonunda görünmesini istiyordu.

`NavMenu.razor`'da alan, menü linklerinin hemen arkasına, `<nav>` elemanının içine kondu:

```razor
<nav class="flex-column" aria-label="Ana menü">
    <div class="nav-item px-3"> ... Kitaplar ... </div>
    <div class="nav-item px-3"> ... Ödünç Kayıtlarım ... </div>
    <ProfileBadge />
</nav>
```

`<nav>`'ın içinde olduğu için ekran okuyucu onu da "Ana menü"nün bir parçası olarak görüyor.

**Telefonda** başka bir şey yapmaya gerek kalmadı. Menü açılınca içindekiler sırayla alt alta diziliyor ve profil alanı en sonda geliyor.

**Masaüstünde** menü, ekranın tamamı yüksekliğinde. Linkler üstte, profil alanının ise en altta olması gerekiyor. Bunun için `NavMenu.razor.css`'te:

```css
@media (min-width: 641px) {
    .nav-scrollable {
        height: calc(100vh - 3.5rem);
        overflow-y: auto;
        display: flex;
        flex-direction: column;
    }

        .nav-scrollable nav {
            display: flex;
            flex: 1;
            flex-direction: column;
        }

            .nav-scrollable nav ::deep .profile-badge {
                margin-top: auto;
            }
}
```

- **`.nav-scrollable`:** Menünün üst başlık dışındaki kısmı. `height: calc(100vh - 3.5rem)` ekranın yüksekliğinden başlığın yüksekliğini çıkarıyor (#9). Sütun düzenine (`flex-direction: column`) alındı.
- **`nav { flex: 1 }`:** `<nav>` bu alanın kalan yüksekliğinin tamamını kaplıyor. O da sütun düzeninde.
- **`margin-top: auto`:** Flex düzeninde bir öğenin üst boşluğu `auto` olunca, boştaki bütün alan o boşluğa veriliyor. Profil alanı, linklerle arasındaki boşluğun tamamını alıp en alta itiliyor.
- **`::deep`:** `.profile-badge` elemanı `NavMenu`'nün değil, `ProfileBadge`'in içinde. Scoped CSS normalde sadece kendi bileşeninin elemanlarına ulaşıyor. `::deep` alt bileşenin elemanlarına da ulaşmasını sağlıyor (#9).

Bu kurallar `@media (min-width: 641px)` içinde. Menünün yandan açılan haline geçtiği genişlikle aynı (#9). Telefonda uygulanmıyorlar.

## Tasarım (scoped CSS)

Stil dosyası `ProfileBadge.razor.css`.

```css
.profile-badge {
    padding: 0.75rem 1rem 1rem;
    border-top: 1px solid rgba(255, 255, 255, 0.12);
}

    /* Menüdeki diğer linklerle aynı görünüm (NavMenu.razor.css). */
    .profile-badge ::deep a {
        display: flex;
        align-items: center;
        gap: 0.75rem;
        /* ... */
    }
```

- **Üstteki ince çizgi:** Profil alanını menü linklerinden ayırıyor. Yarı saydam beyaz olduğu için koyu menü zemininde hafif görünüyor.
- **`::deep a`:** Linkin `<a>` elemanını `NavLink` bileşeni çiziyor. #39'daki `<form>` sorunu burada da var: Scoped CSS, `ProfileBadge`'in kendi çizmediği `<a>` elemanına ulaşmıyor. Bu yüzden stil, bileşenin kendi çizdiği `.profile-badge` kutusunun içinden `::deep` ile veriliyor. Linkin üstüne gelme, seçili ve klavye odağı görünümleri de menüdeki diğer linklerle aynı.

```css
.avatar {
    /* ... */
    width: 2.25rem;
    height: 2.25rem;
    color: #FFFFFF;
    background-color: var(--renk-ana);
    border: 2px solid rgba(255, 255, 255, 0.6);
    border-radius: 50%;
}

    /* "empty" değil: /my-loans'taki boş liste kutusu .empty sınıfını kullanıyor. */
    .avatar.no-profile {
        background-color: transparent;
        border-style: dashed;
    }
```

- **`border-radius: 50%`:** Kare bir kutuyu daireye çeviriyor.
- **Beyaz kenarlık:** Avatarın zemini (ana mavi) menünün koyu lacivert zeminine yakın. Yarı saydam beyaz kenarlık daireyi zeminden ayırıyor.
- **Profil yokken:** Zemin saydam, kenarlık kesik çizgili. "Burada henüz bir şey yok" hissini veriyor. İçindeki kişi ikonu, #39'da menü linki için yazdığımız SVG ikonun aynısı. "Profilim" linki kaldırılınca ikon `NavMenu.razor.css`'ten buraya taşındı.

```css
/* Uzun adlar menüyü genişletmesin; tam ad aria-label'da ve profil sayfasında. */
.name {
    min-width: 0;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}
```

Menünün genişliği 240 piksel. Ad soyad 60 karaktere kadar olabiliyor (#39) ve o kadar uzun bir ad menüye sığmaz.

- **`white-space: nowrap`:** Ad alt satıra geçmiyor, tek satırda kalıyor.
- **`overflow: hidden` ve `text-overflow: ellipsis`:** Sığmayan kısım gizleniyor ve sonuna "…" konuyor.
- **`min-width: 0`:** Flex öğesi varsayılan olarak içeriğinden dar olamıyor (#17'de anlatıldı). Bu olmadan uzun ad kısalmaz, menüyü taşırırdı.

Tam ad `aria-label`'da ("Profilim: ...") ve profil sayfasında görünüyor.

### Sınıf adı: neden "no-profile"?

İlk yazımda profil yokken avatara `empty` sınıfı verilmişti. Birim ve bileşen testleri geçti ama #55'teki Playwright testlerinden 4'ü başarısız oldu:

```
Error: strict mode violation: Locator(".empty") resolved to 2 elements:
    1) <span aria-hidden="true" class="avatar empty">…</span>
    2) <div class="empty">…</div>
```

`/my-loans`'taki "Henüz ödünç kaydınız yok" kutusu (#16) da `empty` sınıfını kullanıyor. Playwright testleri bu kutuyu `.empty` diye arıyor. Menü her sayfada olduğu için `.empty` artık iki eleman buluyordu. Playwright bir seçici birden fazla elemana uyunca hangisini kastettiğini bilemediği için hata veriyor (**strict mode**).

Scoped CSS sayesinde iki `empty` sınıfı birbirinin stilini etkilemiyordu. Yani uygulamada görünür bir sorun yoktu. Ama sınıf adları sadece CSS için değil, testler ve sayfayı inceleyen herkes için de bir ad. Avatarınki `no-profile` yapıldı, 39 testin hepsi geçti.

## Tarayıcıda deneme

1. localStorage temizlenip `/books` 1280px genişlikte açıldı. Menünün en altında kesik çizgili daire, kişi ikonu ve "Profil oluştur" göründü. Alanın alt kenarı ekranın alt kenarıyla aynı yerdeydi (720. piksel). Linkin `aria-label`'ı "Profil oluştur".
2. "Profil oluştur"a tıklandı, `/profile` açıldı. Ad soyad "Ayşe Yılmaz", e-posta "ayse@ornek.com" yazılıp Enter'a basıldı.
3. Menüdeki alan sayfa yenilenmeden "AY Ayşe Yılmaz" oldu. Linkin `aria-label`'ı "Profilim: Ayşe Yılmaz" oldu. `/profile`'dayken alan seçili göründü. Menüde `/profile`'a giden başka bir link yoktu.
4. Genişlik 375px yapılıp `/books` açıldı. Menü kapalıyken profil alanı görünmüyordu. Menü butonuna basılınca liste "Kitaplar", "Ödünç Kayıtlarım" ve en sonda "AY Ayşe Yılmaz" olarak açıldı. Sayfa yana taşmıyordu.

## Testler

### ProfileBadgeTests

Testler bUnit ile yazıldı. `ProfileService` gerçek, kullandığı localStorage sahte (#39'daki gibi).

```csharp
[Fact]
public void Profil_kaydedilince_bilesen_yeniden_cizilmeli()
{
    var cut = Render<ProfileBadge>();
    Assert.Equal("Profil oluştur", cut.Find(".name").TextContent);

    // Profil sayfasında kaydedilmiş gibi: bileşenin dışından servis üzerinden.
    cut.InvokeAsync(() => Profiles.SaveAsync(new UserProfile { FullName = "ilker özgür", Email = "ilker@ornek.com" }));

    cut.WaitForAssertion(() => Assert.Equal("İÖ", cut.Find(".avatar").TextContent.Trim()));
    Assert.Equal("ilker özgür", cut.Find(".name").TextContent);
    Assert.Equal("Profilim: ilker özgür", cut.Find("a").GetAttribute("aria-label"));
}
```

Bileşen çiziliyor, sonra profil bileşenin dışından, doğrudan servis üzerinden kaydediliyor. Profil sayfasında "Kaydet"e basılmasının karşılığı bu. Bileşenin kendiliğinden yeniden çizilip yeni profili göstermesi bekleniyor. `OnChange` aboneliği çalışmasaydı bileşen "Profil oluştur" yazmaya devam ederdi.

| Test | Kontrol ettiği |
|---|---|
| `Profil_yokken_Profil_olustur_ve_kisi_ikonu_gorunmeli` | **Issue'daki test.** Yazı "Profil oluştur", boş avatarın içinde kişi ikonu var, `aria-label` "Profil oluştur". |
| `Profil_varken_bas_harfler_ve_ad_gorunmeli` | **Issue'daki test.** Avatarda "AY", ikon yok, yazı "Ayşe Yılmaz", `aria-label` "Profilim: Ayşe Yılmaz". |
| `Profil_kaydedilince_bilesen_yeniden_cizilmeli` | **Issue'daki test.** Yukarıdaki örnek. |
| `Link_profile_adresine_gitmeli` | **Issue'daki test.** Link `profile` adresine gidiyor. |
| `Avatar_ekran_okuyucudan_gizlenmeli` | Avatar `aria-hidden="true"` taşıyor. |
| `Profil_silinince_Profil_olustur_a_donmeli` | Profil silinince yazı "Profil oluştur"a, avatar boş daireye dönüyor. |
| `Bilesen_kaldirilinca_OnChange_aboneligi_birakilmali` | Bileşen kaldırılınca `ProfileService.OnChange`'e abone kalmıyor. Event'in arkasındaki alana reflection ile bakılıyor (#16'daki yöntem). |

### LayoutTests

Menü artık `ProfileBadge` içerdiği, o da `ProfileService` istediği için #9'daki menü testlerine servis kaydı eklendi:

```csharp
// Menüdeki profil alanı (ProfileBadge, #40) ProfileService kullanıyor.
public LayoutTests()
{
    Services.AddSingleton<ILocalStorageService>(new FakeLocalStorage());
    Services.AddScoped<ProfileService>();
}
```

Bu olmadan bUnit menüyü çizerken `ProfileService`'i bulamaz ve testler hata verirdi. Testlerin kendisi değişmedi.

#39'da eklenen `Menude_profilim_linki_olmali` testi, linkin kaldırılmasına göre değişti:

```csharp
[Fact]
public void Menude_profil_alani_olmali_ve_ayri_Profilim_linki_olmamali()
{
    var cut = Render<NavMenu>();

    // #39'daki "Profilim" linkinin yerini menünün altındaki profil alanı aldı; aynı sayfaya iki link olmasın.
    Assert.DoesNotContain(cut.FindAll("a.nav-link"), a => a.GetAttribute("href") == "profile");
    Assert.Equal("profile", cut.Find(".profile-badge a").GetAttribute("href"));
}
```

Test hem profil alanının menüde olduğunu hem de `/profile`'a giden ayrı bir menü linki kalmadığını kontrol ediyor. Biri ileride "Profilim" linkini yanlışlıkla geri eklerse bu test başarısız olur.

Testler çalıştırıldı:

```powershell
dotnet test KutuphaneOdunc.Tests
```

```
Başarılı!  - Başarısız:     0, Başarılı:   193, Atlanan:     0, Toplam:   193
```

```powershell
dotnet test KutuphaneOdunc.E2ETests
```

```
Başarılı!  - Başarısız:     0, Başarılı:    39, Atlanan:     0, Toplam:    39
```

7 yeni bileşen testi eklendi ve bir menü testi değişti, toplam 193 testin hepsi geçti. Playwright testlerinin 39'u da geçti. PR'da CI'daki iki iş de (`build-test` ve `e2e`) yeşil geçti.
