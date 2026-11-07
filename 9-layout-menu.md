# 9 - Layout ve Menü

İlgili issue: #9 · PR: #29

Bu sayfada uygulamanın ortak iskeletini (layout), sol menüyü, renk ve yazı tipi temelini, `/` adresinin yönlendirmesini ve "Sayfa bulunamadı" ekranını anlatıyoruz. Şablondan gelen İngilizce metinlerin hepsi Türkçe yapıldı.

![Masaüstü görünümü](images/9-layout-menu-masaustu.png)

![Telefon görünümü](images/9-layout-menu-telefon.png)

Görüntülerde "Sayfa bulunamadı" yazmasının sebebi şu: `/books` ve `/my-loans` sayfaları henüz yok (#14 ve #16'da yapılacak). Şu an doğru davranış bu. Hem yönlendirmenin hem de bulunamadı ekranının çalıştığını gösteriyor.

## index.html

`wwwroot/index.html`, tarayıcının ilk yüklediği dosya. Blazor uygulaması bunun içindeki `<div id="app">` elemanına yerleşiyor. Üç yerde değişiklik yapıldı:

- `<html lang="en">` → `<html lang="tr">`. `lang` sayfanın dilini belirtiyor. Ekran okuyucular metni Türkçe telaffuzla okuyor ve tarayıcı sayfayı çevirmeyi önermiyor.
- `<title>` → `Kütüphane Ödünç Takip`. Bu, tarayıcı sekmesinde görünen başlık. Sayfalar `<PageTitle>` bileşeniyle kendi başlıklarını koyuyor. Bu değer sadece yedek olarak duruyor.
- Uygulama çökünce altta çıkan hata kutusunun metni Türkçe yapıldı: "Beklenmeyen bir hata oluştu. Sayfayı yenile". Kapatma butonuna `aria-label="Kapat"` eklendi. Butonda sadece "🗙" işareti var, ekran okuyucu bu etiketi okuyor.

## Renk ve yazı tipi: app.css

`wwwroot/css/app.css`, bütün uygulamaya uygulanan **global** stil dosyası. Bileşenlerin kendi stilleri ayrı `.razor.css` dosyalarında (scoped CSS) duruyor. Ama renkler ve yazı tipi her bileşende aynı olmalı. Bu yüzden onları burada **CSS değişkenleri** olarak tanımladık:

```css
:root {
    --renk-ana: #1E4D8C;
    --renk-ana-koyu: #163A69;
    --renk-yan-menu: #1F2A44;
    --renk-zemin: #F5F6F8;
    --renk-yazi: #1F2933;
    --renk-yazi-soluk: #5F6B7A;
    --renk-kenar: #DDE1E6;
    --renk-basari: #1F7A3A;
    --renk-uyari: #9A5B00;
    --renk-tehlike: #B42318;
    --yazi-tipi: "Segoe UI", system-ui, -apple-system, Roboto, "Helvetica Neue", Arial, sans-serif;
}
```

- **`:root`**, sayfanın en üst elemanı. Burada tanımlanan değişkenler her yerde, scoped CSS dosyalarında da kullanılabiliyor.
- Değişken `--` ile tanımlanıyor ve `var(--renk-ana)` diye kullanılıyor. Bir rengi değiştirmek istediğimizde sadece buradaki tek satırı değiştirmek yetiyor, bütün bileşenler güncelleniyor.
- **`--renk-ana`**, kapaklardaki Bilgisayar Bilimleri lacivertiyle aynı. Butonlar ve linkler bu renkte.
- **`--renk-basari`, `--renk-uyari` ve `--renk-tehlike`** ödünç kayıtlarının durum etiketleri (Aktif / Gecikmiş) ve form hataları için şimdiden tanımlandı.
- **Yazı tipi:** Önce Windows'un Segoe UI'ı deneniyor. O yoksa işletim sisteminin kendi yazı tipi kullanılıyor (`system-ui`, `-apple-system`, `Roboto`). Dışarıdan font indirilmiyor, sayfa daha hızlı açılıyor.

Şablondaki şu kurallar da bu değişkenleri kullanacak şekilde değiştirildi:
- Sayfanın yazı ve zemin rengi
- Link rengi
- `.btn-primary` buton rengi ve üzerine gelinince koyulaşması
- Form hatalarının (`.invalid`, `.validation-message`) kırmızısı

Uygulama açılırken görünen yükleme dairesi de ana renkte. Altındaki "Loading" yazısı "Yükleniyor", hata kutusundaki "An error has occurred." yazısı "Bir hata oluştu." oldu.

## Sayfa iskeleti: MainLayout

`Layout/MainLayout.razor`, her sayfanın içine yerleştiği ortak iskelet:

```razor
@inherits LayoutComponentBase
<div class="page">
    <div class="sidebar">
        <NavMenu />
    </div>

    <main>
        <article class="content px-4">
            @Body
        </article>
    </main>
</div>
```

- `@inherits LayoutComponentBase` bu bileşenin bir layout olduğunu söylüyor.
- **`@Body`**, açılan sayfanın içeriğinin yerleştiği yer. Her sayfa solda menü, sağda içerik olacak şekilde bu iskeletin içinde görünüyor.

Şablonda içerik alanının üstünde Microsoft'un sitesine giden bir "About" linkinin bulunduğu bir bant vardı. Projemizle ilgisi olmadığı için kaldırıldı.

`MainLayout.razor.css` ekran genişliğine göre iki farklı düzen kuruyor (**responsive** tasarım):

```css
.page {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

@media (min-width: 641px) {
    .page {
        flex-direction: row;
    }

    .sidebar {
        width: 240px;
        height: 100vh;
        position: sticky;
        top: 0;
    }
}
```

- **Varsayılan (telefon):** `flex-direction: column` ile menü üstte, içerik altta, alt alta duruyor.
- **`@media (min-width: 641px)`:** Bu bloktaki kurallar sadece ekran 641 pikselden genişse uygulanıyor. Menü solda 240 piksel genişliğinde, içerik sağda.
- **`position: sticky; top: 0`:** Sayfa aşağı kaydırılınca menü yerinde kalıyor.
- **`max-width: 1200px`:** İçerik alanına verildi. Çok geniş ekranlarda satırlar okunamayacak kadar uzamıyor.
- **Menü zemini:** Şablondaki mavi-mor geçişli zemin yerine düz koyu lacivert (`--renk-yan-menu`) kullanıldı.

## Menü: NavMenu

`Layout/NavMenu.razor` iki bölümden oluşuyor: üstte uygulama adı ve hamburger butonu, altta linkler.

```razor
<div class="top-row ps-3 navbar navbar-dark">
    <div class="container-fluid">
        <a class="navbar-brand" href="books">Kütüphane Ödünç Takip</a>
        <button class="navbar-toggler" title="Menüyü aç/kapat" aria-label="Menüyü aç/kapat"
                aria-expanded="@(collapseNavMenu ? "false" : "true")" @onclick="ToggleNavMenu">
            <span class="navbar-toggler-icon"></span>
        </button>
    </div>
</div>

<div class="@NavMenuCssClass nav-scrollable" @onclick="ToggleNavMenu">
    <nav class="flex-column" aria-label="Ana menü">
        <div class="nav-item px-3">
            <NavLink class="nav-link" href="books">
                <span class="bi bi-book-nav-menu" aria-hidden="true"></span> Kitaplar
            </NavLink>
        </div>
        <div class="nav-item px-3">
            <NavLink class="nav-link" href="my-loans">
                <span class="bi bi-list-nested-nav-menu" aria-hidden="true"></span> Ödünç Kayıtlarım
            </NavLink>
        </div>
    </nav>
</div>
```

**`NavLink`**, Blazor'un link bileşeni. HTML'de normal bir `<a>` etiketi üretiyor. Tek farkı şu: tarayıcının adresi `href` ile başlıyorsa kendine `active` sınıfını ekliyor. Menüde bulunulan sayfanın vurgulanması böyle oluyor. Örneğin "Kitaplar" linki hem `/books` hem `/books/B001` adresinde aktif görünüyor.

**`href="books"`** başında `/` olmadan yazıldı. Blazor adresi `index.html`'deki `<base href="/" />`'a göre çözüyor. Uygulama ileride bir alt klasörde yayınlansa bile (örneğin GitHub Pages'te `/kutuphane-odunc-takip/`) linkler bozulmuyor.

**Hamburger butonu** sadece dar ekranlarda görünüyor. Tıklanınca `ToggleNavMenu` metodu çalışıyor:

```csharp
private bool collapseNavMenu = true;

private string? NavMenuCssClass => collapseNavMenu ? "collapse" : null;

private void ToggleNavMenu()
{
    collapseNavMenu = !collapseNavMenu;
}
```

- `@onclick="ToggleNavMenu"`, tıklama olayını C# metoduna bağlıyor. Blazor'da olay yönetimi (event handling) bu şekilde yapılıyor.
- Metot `collapseNavMenu` değerini tersine çeviriyor. Değer `true` iken link alanına `collapse` sınıfı ekleniyor ve alan gizleniyor. Blazor değer değişince bileşeni kendiliğinden yeniden çiziyor.
- Linklerin bulunduğu alana da aynı `@onclick` verildi. Telefonda bir linke tıklanınca menü kendiliğinden kapanıyor.

**Erişilebilirlik için eklenenler:**

- `aria-label="Menüyü aç/kapat"`: Butonun üzerinde yazı yok, sadece üç çizgi var. Ekran okuyucu butonun ne işe yaradığını bu etiketten okuyor.
- `aria-expanded`: Menünün açık mı kapalı mı olduğunu ekran okuyucuya bildiriyor. Değer `"true"` veya `"false"` metni olarak yazıldı. Blazor'a `bool` bir değer verilirse bu nitelik doğru yazılmıyor.
- `aria-label="Ana menü"`: `<nav>` alanını ekran okuyucuya ana menü olarak tanıtıyor.
- `aria-hidden="true"`: İkonların ekran okuyucu tarafından okunmasını engelliyor. Yanlarındaki yazı zaten yeterli.

### Menü stili: NavMenu.razor.css

**İkonlar** ayrı dosya olarak değil, CSS'in içine gömülü küçük SVG'ler olarak duruyor (`data:image/svg+xml,...`). Liste ikonu şablonda vardı. Açık kitap ikonu yeni çizildi. Şablondaki kullanılmayan ev ve artı ikonları silindi.

```css
.nav-item ::deep a.active {
    background-color: rgba(255, 255, 255, 0.15);
    border-left-color: #FFFFFF;
    color: #FFFFFF;
}

.nav-item ::deep a:focus-visible {
    outline: 2px solid #FFFFFF;
    outline-offset: 2px;
}
```

- **`::deep`:** Scoped CSS normalde sadece kendi bileşenindeki HTML elemanlarına uygulanıyor. Linklerin `<a>` etiketini ise `NavLink` bileşeni üretiyor, yani başka bir bileşenin elemanı. `::deep`, stilin bu alt bileşenin elemanlarına da ulaşmasını sağlıyor.
- **Aktif link:** Arka planı biraz açılıyor ve solunda beyaz bir çizgi çıkıyor. Seçili sayfa sadece renk farkıyla değil şekille de belli oluyor. Renk ayırt etmekte zorlanan kullanıcılar için bu önemli.
- **`:focus-visible`:** Sadece klavyeyle (Tab tuşu) gezilirken odaktaki linkin etrafına beyaz bir çerçeve çiziyor. Fareyle tıklayınca çıkmıyor. Telefon görüntüsünde "Ödünç Kayıtlarım"ın etrafındaki çerçeve bu.

## Ana sayfa yönlendirmesi

Ödevde istenen sayfalar `/books`, `/books/{id}` ve `/my-loans`. Ayrı bir ana sayfaya gerek yok. `/` adresine gelen kullanıcı kitap listesine gönderiliyor. `Pages/Home.razor`:

```razor
@page "/"
@inject NavigationManager Navigation

@code {
    protected override void OnInitialized()
    {
        Navigation.NavigateTo("books", replace: true);
    }
}
```

- **`@page "/"`:** Bu bileşen `/` adresinde açılıyor.
- **`@inject NavigationManager Navigation`:** Blazor'un yönlendirme servisini bileşene alıyor. Bir servisin bileşene bu şekilde verilmesine **dependency injection** deniyor. Servisi bileşenin kendisi oluşturmuyor, Blazor hazır bir tane veriyor.
- **`OnInitialized()`:** Bileşenin yaşam döngüsü metotlarından biri. Bileşen ilk oluşturulduğunda bir kez çalışıyor.
- **`replace: true`:** Tarayıcı geçmişine `/` yerine doğrudan `/books` yazılıyor. Böylece kullanıcı geri tuşuna basınca tekrar `/` adresine dönüp yeniden yönlendirilmiyor, yani döngüye girmiyor.

## Sayfa bulunamadı

`App.razor` içindeki **Router**, adres çubuğundaki adrese uyan bir `@page` arıyor. Bulamazsa `<NotFound>` bölümünü gösteriyor:

```razor
<NotFound>
    <PageTitle>Sayfa bulunamadı - Kütüphane Ödünç Takip</PageTitle>
    <LayoutView Layout="@typeof(MainLayout)">
        <h1>Sayfa bulunamadı</h1>
        <p role="alert">Aradığınız adreste bir sayfa yok.</p>
        <a href="books">Kitaplara dön</a>
    </LayoutView>
</NotFound>
```

- **`LayoutView`:** Mesajın da menülü iskeletin içinde görünmesini sağlıyor. Kullanıcı yanlış bir adrese gelse bile menüden istediği sayfaya gidebiliyor.
- **`role="alert"`:** Ekran okuyucuya bu mesajın önemli olduğunu ve hemen okunması gerektiğini söylüyor.
- **`<PageTitle>`:** Tarayıcı sekmesindeki başlığı değiştiriyor. Bütün sayfa başlıkları `<Sayfa adı> - Kütüphane Ödünç Takip` formatında yazılacak. Kullanıcı birden fazla sekme açtığında hangisinin hangi sayfa olduğunu buradan anlıyor.

## Testler

`KutuphaneOdunc.Tests/Layout/LayoutTests.cs` dosyasında iki bUnit testi var:

```csharp
public class LayoutTests : BunitContext
{
    [Fact]
    public void Menude_kitaplar_ve_odunc_kayitlarim_linkleri_olmali()
    {
        var cut = Render<NavMenu>();

        var linkler = cut.FindAll("a.nav-link").Select(a => a.GetAttribute("href")).ToList();

        Assert.Contains("books", linkler);
        Assert.Contains("my-loans", linkler);
    }

    [Fact]
    public void Ana_sayfa_kitaplar_sayfasina_yonlendirmeli()
    {
        var navigation = Services.GetRequiredService<NavigationManager>();

        Render<Home>();

        Assert.EndsWith("/books", navigation.Uri);
    }
}
```

**bUnit**, Blazor bileşenlerini tarayıcı açmadan bellekte çalıştırıp test etmeye yarayan bir kütüphane.

- **`BunitContext`:** bUnit'in test ortamı. Test sınıfı bundan türetilince `Render<T>()` ve `Services` doğrudan kullanılabiliyor.
- **`Render<NavMenu>()`:** Bileşeni çiziyor ve sonucu döndürüyor. `cut` (component under test, "test edilen bileşen") bUnit'te bu değişken için yaygın kullanılan ad.
- **`FindAll("a.nav-link")`:** Oluşan HTML'de CSS seçicisine uyan elemanları buluyor. İlk testte menüdeki linklerin adresleri toplanıyor ve `books` ile `my-loans`'un aralarında olduğu kontrol ediliyor.
- **İkinci test:** bUnit gerçek tarayıcı adresi yerine kendi sahte `NavigationManager`'ını kullanıyor ve onu `Services` içinden veriyor. `Home` çizilince `OnInitialized` çalışıyor, yönlendirme yapılıyor ve adresin `/books` ile bittiği kontrol ediliyor.

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:    42, Atlanan:     0, Toplam:    42
```

## Kontrol

Uygulama çalıştırılıp şunlar kontrol edildi:

- Sekme başlığı "Sayfa bulunamadı - Kütüphane Ödünç Takip".
- Masaüstünde menü solda sabit duruyor ve bulunulan sayfanın linki vurgulu.
- Tarayıcının geliştirici araçlarında (F12 → Ctrl+Shift+M) telefon görünümünde menü üstte. Hamburger butonu menüyü açıp kapatıyor.
- Tab tuşuyla linkler arasında gezilebiliyor ve odaktaki linkin etrafında çerçeve görünüyor.
