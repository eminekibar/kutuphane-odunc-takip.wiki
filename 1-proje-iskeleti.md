# 1 - Proje İskeleti

İlgili issue: #1 · Branch: `feature/1-proje-iskeleti`

Bu sayfada geliştirme ortamının kurulmasını ve boş ama çalışan bir Blazor projesinin oluşturulmasını adım adım anlatıyoruz. Komutların hepsi **Windows PowerShell**'de çalıştırıldı.

## 1. Visual Studio 2026 Community kurulumu

Ders föyünde Visual Studio 2022 geçiyor. Biz güncel sürüm olan Visual Studio 2026 Community'yi kurduk, aynı işi görüyor. 

Kurulum sırasında **Visual Studio Installer** açılıyor. Burada "iş yükü" (workload) seçiliyor. İş yükü, belli bir tür uygulama geliştirmek için gereken araçların hazır paketi.

**İş yükleri** sekmesinde sadece **ASP.NET ve web geliştirme** seçildi. Blazor bir ASP.NET teknolojisi. Blazor proje şablonları ve web projesi araçları bu iş yükünün içinde geliyor.

Sağdaki **Yükleme ayrıntıları** panelinde, iş yükünün altında "İsteğe bağlı" bileşenler var. Bunların hiçbiri bu proje için gerekmediği için tikleri kaldırıldı:

| Bileşen | Ne işe yarıyor | Neden kaldırıldı |
|---|---|---|
| .NET Framework 4.8 geliştirme araçları | Eski .NET Framework projeleri | Biz .NET 8 kullanıyoruz |
| Web geliştirme için bulut araçları | Azure'a yayınlama | Azure kullanmıyoruz |
| .NET profil oluşturma araçları | Performans ölçümü | Gerek yok |
| Entity Framework 6 Tools | Veritabanı işlemleri | Veritabanı yok, veriler JSON dosyasında |
| WSL ile .NET Hata Ayıklaması | Linux ortamında hata ayıklama | Windows'ta çalışıyoruz |
| IntelliCode | Kod önerilerinin sırasını değiştiriyor | Normal kod tamamlama (IntelliSense) zaten var |
| GitHub Copilot, .NET Copilot Skills, GitHub Copilot modernizasyonu | Yapay zeka destekli kod yazma | Projede gerekmiyor |

"Eklendi" altındaki iki bileşen (".NET Framework 4.7.2 geliştirme araçları" ve "ASP.NET ve web geliştirme önkoşulları") iş yükünün zorunlu parçası, kaldırılamıyor.

**Bağımsız bileşenler** sekmesinde iki şeye dikkat ettik:

- **.NET Framework 4.8 SDK** işaretli bırakıldı. Kaldırmaya çalışınca Installer "Bileşenler kaldırılıyor" uyarısı veriyor ve ASP.NET ve web geliştirme iş yükünün de onunla birlikte kaldırılacağını söylüyor. Yani bu bileşen iş yükü için zorunlu. Böyle bir uyarı çıktığında listede ASP.NET ve web geliştirme varsa **İptal** denmeli.
- **.NET WebAssembly Build Tools** seçilmedi. Föyde geçiyor, ama sadece AOT derleme gibi ileri ayarlarda gerekiyor. Bizim projede kullanılmıyor.

Kurulum için gereken alan yaklaşık 7 GB oldu.

## 2. .NET 8 SDK kurulumu

**SDK (Software Development Kit)**, C# kodunu derleyen ve çalıştıran araçların bütünü. Komut satırında kullandığımız `dotnet` komutu da SDK'nın parçası.

Ders ve ödev .NET 8 üzerine kurulu. Visual Studio 2026 ise kendi içinde sadece .NET 10 SDK'yı getiriyor. Bu yüzden .NET 8 SDK'yı ayrıca kurduk:

```powershell
winget install Microsoft.DotNet.SDK.8
```

`winget`, Windows'un hazır paket yöneticisi. Programı internetten indirip kuruyor. Bu komut .NET SDK 8.0.427 sürümünü kurdu.

Kurulumdan sonra **PowerShell kapatılıp yeniden açıldı**. Bunun sebebi şu: PowerShell, programların nerede olduğunu (PATH bilgisini) pencere açılırken bir kez okuyor. Önceden açık olan pencere yeni kurulan `dotnet`'i bulamıyor, "dotnet is not recognized" hatası veriyor.

Kontrol:

```powershell
dotnet --list-sdks
```

Çıktı:

```
8.0.427 [C:\Program Files\dotnet\sdk]
10.0.403 [C:\Program Files\dotnet\sdk]
```

İki SDK yan yana kurulu. 10.0.403'ü Visual Studio kurdu, 8.0.427'yi biz kurduk. İkisi birbirini bozmuyor. Hangi projede hangisinin kullanılacağını 4. adımda belirleyeceğiz.

## 3. Repoyu bilgisayara alma ve ilk commit

GitHub'da `kutuphane-odunc-takip` adında boş bir repo oluşturduk ve bilgisayara klonladık:

```powershell
cd C:\Users\eminekibar\Desktop\ileri-web
git clone https://github.com/eminekibar/kutuphane-odunc-takip.git
cd kutuphane-odunc-takip
```

Git "boş bir repo klonladınız" uyarısı veriyor. Repoda henüz hiçbir commit yok, dolayısıyla `main` branch'i de yok. Pull request açabilmek için önce `main`'in var olması gerekiyor. Bu yüzden ilk commit'i doğrudan `main`'e attık:

```powershell
git checkout -b main
Set-Content -Path README.md -Value "# Kütüphane Ödünç Takip" -Encoding utf8
git add README.md
git commit -m "docs: README sayfası eklendi"
git push -u origin main
```

Komutlar sırasıyla şunları yapıyor:

1. `git checkout -b main`: `main` adında bir branch oluşturup ona geçiyor.
2. `Set-Content ... -Encoding utf8`: Tek satırlık bir README dosyası yazıyor. `-Encoding utf8` olmadan Windows PowerShell dosyayı farklı bir kodlamayla yazıyor ve GitHub'da "ü", "ö" gibi Türkçe harfler bozuk görünüyor.
3. `git add`: Dosyayı bir sonraki commit'e dahil edilecekler listesine ekliyor.
4. `git commit`: Değişikliği yerel repoya kaydediyor.
5. `git push -u origin main`: Commit'i GitHub'a gönderiyor. `-u`, bu yerel branch'i GitHub'daki `main` ile eşliyor. Bundan sonra bu branch'te sadece `git push` ve `git pull` yazmak yetiyor.

Sonra bu issue için ayrı bir branch açtık:

```powershell
git checkout -b feature/1-proje-iskeleti
```

Branch, `main`'in bir kopyası gibi düşünülebilir. Bu issue'daki bütün değişiklikler burada yapılıyor ve `main`'e ancak pull request ile, diğer kişi kontrol ettikten sonra giriyor. Böylece `main` her zaman çalışan haliyle kalıyor.

## 4. SDK sürümünü sabitleme

```powershell
dotnet new globaljson --sdk-version 8.0.427 --roll-forward latestFeature
dotnet --version
```

`dotnet new`, hazır şablonlardan dosya ya da proje oluşturan komut. `globaljson` şablonu, bulunduğumuz klasöre bir `global.json` dosyası yazıyor:

```json
{
  "sdk": {
    "rollForward": "latestFeature",
    "version": "8.0.427"
  }
}
```

Bu dosya, bu klasörde ve alt klasörlerinde çalışan bütün `dotnet` komutlarına ".NET 8 SDK'yı kullan" diyor. Dosya olmasaydı bilgisayardaki en yeni SDK (.NET 10) kullanılırdı. O zaman ikimiz ve GitHub'daki CI farklı sürümlerle derlemiş olurduk.

`--roll-forward latestFeature` şu anlama geliyor: bilgisayarda 8.0.427 yoksa ama 8.0'ın daha yeni bir sürümü varsa onu kullan. Böylece ekip arkadaşının bilgisayarında tam olarak aynı yama sürümünün kurulu olması gerekmiyor.

Bu komut proje oluşturma komutlarından **önce** çalıştırılmalı. .NET 10 SDK, `dotnet new sln` ile solution dosyasını yeni `.slnx` formatında oluşturuyor. .NET 8 SDK klasik `.sln` formatını kullanıyor.

`dotnet --version` çıktısı `8.0.427` oldu. Klasörde artık .NET 8 kullanılıyor.

`dotnet` komutu ilk kez çalıştırıldığında ekrana uzun bir karşılama metni geliyor. İçinde iki bilgi var:

- **Telemetri:** Microsoft'a anonim kullanım verisi gönderildiğini söylüyor. Proje için önemi yok.
- **HTTPS geliştirme sertifikası:** Uygulamayı kendi bilgisayarımızda `https://` ile çalıştırabilmek için bir sertifika oluşturulduğunu söylüyor. Visual Studio ile ilk çalıştırmada bu sertifikaya güvenip güvenmediğimizi soruyor, **Evet** deniyor.

## 5. .gitignore dosyası

```powershell
dotnet new gitignore
```

`.gitignore`, git'in takip etmeyeceği dosya ve klasörlerin listesi. .NET projesi derlenince her projenin içinde `bin/` ve `obj/` klasörleri oluşuyor. Bunlar derleme çıktısı ve her derlemede baştan üretiliyor, repoya girmemeleri gerekiyor. Visual Studio'nun kendi ayarlarını tuttuğu `.vs/` klasörü ve kişiye özel `.csproj.user` dosyaları da bu listede.

Bu komutun oluşturduğu şablon .NET projeleri için hazırlanmış ve bunların hepsini zaten içeriyor.

## 6. Solution oluşturma

```powershell
dotnet new sln -n KutuphaneOdunc
```

Bir uygulama birden fazla **proje**den oluşabiliyor. Her projenin bir `.csproj` dosyası var. Bu dosya projenin hangi .NET sürümünü kullandığını, hangi paketlere ve hangi diğer projelere bağlı olduğunu yazıyor. Her proje ayrı derleniyor ve ayrı bir `.dll` dosyası üretiyor.

**Solution (`.sln`)**, bu projeleri bir arada tutan dosya. Visual Studio'da `KutuphaneOdunc.sln` açıldığında üç proje birlikte geliyor. `dotnet build` de solution'daki bütün projeleri birlikte derliyor. `-n KutuphaneOdunc` dosyanın adını veriyor.

Bu komut şimdilik içi boş bir solution oluşturuyor. Projeler 10. adımda eklenecek.

## 7. Blazor uygulama projesi

```powershell
dotnet new blazorwasm -n KutuphaneOdunc -f net8.0
```

`blazorwasm` şablonu bir **Blazor WebAssembly Standalone** uygulaması oluşturuyor. `-f net8.0`, projenin .NET 8 kullanacağını belirtiyor.

Bu modda C# kodu derleniyor ve tarayıcıya gönderiliyor. Kod tamamen tarayıcının içinde, WebAssembly üzerinde çalışıyor. Sunucu sadece dosyaları veriyor. Ödevde kitap verisi `books.json` dosyasından HttpClient ile okunuyor ve ödünç kayıtları tarayıcının localStorage'ında tutuluyor. İkisi de tarayıcıda çalışan bu modda en sorunsuz şekilde yapılıyor. Bu yüzden Server ya da Auto modu yerine bu modu seçtik.

Komut çıktısında "Geri yükleme başarılı oldu" yazıyor. **Geri yükleme (restore)**, projenin ihtiyaç duyduğu paketlerin **NuGet**'ten indirilmesi demek. NuGet, .NET'in paket deposu. Hazır kütüphaneler buradan indiriliyor. İlk seferde paketler internetten indirildiği için yaklaşık 30 saniye sürdü.

Oluşan `KutuphaneOdunc` klasöründe şunlar var:

- `KutuphaneOdunc.csproj`: Proje dosyası.
- `Program.cs`: Uygulama buradan başlıyor. Uygulamanın kullanacağı servisler burada kaydediliyor (dependency injection). Şablon şimdiden bir `HttpClient` kaydetmiş durumda. books.json'u okumak için ileride bunu kullanacağız.
- `App.razor`: Router. Adres çubuğundaki URL'e bakıp hangi sayfanın açılacağına karar veriyor.
- `_Imports.razor`: Bütün `.razor` dosyalarında geçerli olan ortak `using` satırları. Her dosyaya tek tek yazmamak için var.
- `Layout/MainLayout.razor`: Her sayfada ortak olan iskelet: soldaki menü ve sağdaki içerik alanı. Açılan sayfanın içeriği `@Body` yazan yere yerleşiyor.
- `Layout/NavMenu.razor`: Sol menü.
- `Layout/*.razor.css`: Bu bileşenlerin **scoped CSS** dosyaları. Bir `.razor.css` dosyasındaki stiller sadece aynı adlı bileşene uygulanıyor, başka bileşenleri etkilemiyor. Ödevde her bileşenin kendi scoped CSS'i olması isteniyor.
- `Pages/`: Sayfalar. Başında `@page "/adres"` satırı olan her bileşen o adresle açılabiliyor. Şablon üç sayfayla geliyor:
  - `Home.razor`: Ana sayfa.
  - `Counter.razor`: Butona basınca sayı artan örnek sayfa.
  - `Weather.razor`: `sample-data/weather.json` dosyasını okuyup tablo gösteren örnek sayfa.
- `wwwroot/`: Tarayıcıya olduğu gibi gönderilen dosyalar: `index.html`, CSS dosyaları, Bootstrap, ikonlar ve `sample-data/weather.json`. `books.json` ve kapak görselleri de buraya gelecek.
- `Properties/launchSettings.json`: Uygulamanın kendi bilgisayarımızda hangi adreste ve portta çalışacağı. Örneğin `http://localhost:5161`.

## 8. Models projesi

```powershell
dotnet new classlib -n KutuphaneOdunc.Models -f net8.0
```

`classlib` şablonu bir **class library** (sınıf kitaplığı) oluşturuyor. Class library tek başına çalışan bir uygulama değil. İçindeki sınıfları başka projeler kullanıyor.

Bu projeye sadece veri sınıflarını koyacağız: `Book`, `Loan`, form modeli ve kurallarla ilgili yardımcılar. Ders 3'te de modeller `Data.Models` adında ayrı bir projede tutuluyor. Sebebi şu: modeller arayüzden bağımsız olur ve test projesi de onları kolayca kullanabilir.

Şablon içinde boş bir `Class1.cs` dosyası geliyor. Onu 11. adımda sileceğiz.

## 9. Test projesi

```powershell
dotnet new xunit -n KutuphaneOdunc.Tests -f net8.0
```

**Birim testi (unit test)**, kodun küçük bir parçasının doğru çalıştığını otomatik kontrol eden kod. Örneğin "iade edilmiş bir kayıt tekrar iade edilemez" kuralı için bir test yazıyoruz. Test, bu durumu kendisi oluşturup sonucun beklenen gibi olup olmadığına bakıyor. Testler sonradan yapılan bir değişikliğin eski bir özelliği bozup bozmadığını da yakalıyor.

**xUnit**, .NET'te test yazmak ve çalıştırmak için kullanılan bir kütüphane. Bir metodun üstüne `[Fact]` yazılınca o metot bir test oluyor ve `dotnet test` komutu onu buluyor.

Şablon `.csproj` dosyasına şu paketleri ekliyor:

- `xunit`: Test yazmak için kütüphanenin kendisi.
- `xunit.runner.visualstudio` ve `Microsoft.NET.Test.Sdk`: Testlerin `dotnet test` ile ve Visual Studio'nun Test Gezgini'nde çalışabilmesi için.
- `coverlet.collector`: Testlerin kodun ne kadarını çalıştırdığını (coverage) ölçmek için. Şimdilik kullanmıyoruz.

Şablon içinde boş bir test dosyası (`UnitTest1.cs`) geliyor. Onu da 11. adımda sileceğiz.

## 10. Projeleri solution'a ekleme ve birbirine bağlama

```powershell
dotnet sln add KutuphaneOdunc KutuphaneOdunc.Models KutuphaneOdunc.Tests
```

Üç projeyi 6. adımda oluşturduğumuz solution'a ekliyor. Bu komuttan sonra Visual Studio'da `.sln` açıldığında üç proje birlikte görünüyor.

```powershell
dotnet add KutuphaneOdunc reference KutuphaneOdunc.Models
dotnet add KutuphaneOdunc.Tests reference KutuphaneOdunc KutuphaneOdunc.Models
```

**Referans (project reference)**, bir projenin başka bir projedeki sınıfları kullanabilmesi için verilen izin. Referans olmadan uygulama projesi `Book` sınıfını tanımıyor.

- Uygulama, Models projesindeki sınıfları kullanacak.
- Test projesi hem uygulamadaki servisleri ve bileşenleri hem de modelleri test edeceği için ikisini de referans alıyor.

Komut, ilgili `.csproj` dosyasına bir `<ProjectReference>` satırı ekliyor.

```powershell
dotnet add KutuphaneOdunc.Tests package bunit
```

Test projesine **bUnit** paketini NuGet'ten ekliyor. xUnit sıradan C# sınıflarını test edebiliyor ama bir Blazor bileşenini ekrana çizdiremiyor. bUnit bunu yapıyor: bileşeni tarayıcı açmadan bellekte çalıştırıyor, oluşan HTML'i kontrol etmemize ve butona tıklamak gibi kullanıcı hareketlerini taklit etmemize izin veriyor. Örneğin "stok 0 iken Ödünç Al butonu pasif mi?" sorusunu bUnit ile test edeceğiz.

Komut uygun en yeni sürümü (2.13.3) buldu ve .NET 8 ile uyumlu olduğunu doğruladı. bUnit'in ihtiyaç duyduğu başka paketler (AngleSharp vb.) de onunla birlikte otomatik indirildi. Çıktıdaki uzun `GET ... OK ...` satırları bu indirmeler.

## 11. Şablondan gelen gereksiz dosyaları silme

```powershell
Remove-Item KutuphaneOdunc\Pages\Counter.razor, KutuphaneOdunc\Pages\Weather.razor
Remove-Item -Recurse KutuphaneOdunc\wwwroot\sample-data
Remove-Item KutuphaneOdunc.Models\Class1.cs, KutuphaneOdunc.Tests\UnitTest1.cs
```

Bunlar şablonun Blazor'u tanıtmak için koyduğu örnekler:

- **Counter.razor:** Bir sayaç örneği. Projemizde böyle bir sayfa yok.
- **Weather.razor ve `sample-data/weather.json`:** Uydurma hava durumu verisini okuyan örnek. Bizim books.json'u okuma yöntemimiz buna benziyor, ama bu dosyaların kendisi projemize ait değil.
- **Class1.cs ve UnitTest1.cs:** İçi boş başlangıç dosyaları.

Projede kalırlarsa kodu inceleyen biri hangi dosyanın gerçekten bize ait olduğunu ayırt edemez. Videoda proje yapısını gösterirken de karışıklık yaratırlar.

`-Recurse`, klasörü içindeki dosyalarla birlikte siliyor. Bu parametre olmadan PowerShell dolu bir klasörü silmeden önce onay istiyor.

Sayfalar silindi ama sol menüde (`KutuphaneOdunc\Layout\NavMenu.razor`) hâlâ onlara giden linkler vardı. Bu linklere tıklanınca "sayfa bulunamadı" hatası çıkardı. Bu yüzden dosyada Counter ve Weather'a ait iki `<div class="nav-item px-3">` bloğu elle silindi, sadece Home bırakıldı. Menü maddelerini Türkçe yapmak ve yeni sayfaların linklerini eklemek #9'un işi.

## 12. Test projesinin SDK'sını değiştirme

`KutuphaneOdunc.Tests\KutuphaneOdunc.Tests.csproj` dosyasının ilk satırı:

```xml
<Project Sdk="Microsoft.NET.Sdk">
```

olarak değiştirildi:

```xml
<Project Sdk="Microsoft.NET.Sdk.Razor">
```

`Sdk` değeri, projenin hangi tür dosyaları derleyebileceğini belirliyor. `Microsoft.NET.Sdk` sadece `.cs` dosyalarını derliyor. `Microsoft.NET.Sdk.Razor` ise `.razor` dosyalarını da derliyor. bUnit testleri istenirse `.razor` dosyası olarak da yazılabiliyor, bu yüzden bu değişikliği şimdiden yaptık.

Bu adımdan sonra test projesinin `.csproj` dosyası şöyle:

```xml
<Project Sdk="Microsoft.NET.Sdk.Razor">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <IsPackable>false</IsPackable>
    <IsTestProject>true</IsTestProject>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="bunit" Version="2.13.3" />
    <PackageReference Include="coverlet.collector" Version="6.0.0" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.8.0" />
    <PackageReference Include="xunit" Version="2.5.3" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.5.3" />
  </ItemGroup>

  <ItemGroup>
    <Using Include="Xunit" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\KutuphaneOdunc\KutuphaneOdunc.csproj" />
    <ProjectReference Include="..\KutuphaneOdunc.Models\KutuphaneOdunc.Models.csproj" />
  </ItemGroup>

</Project>
```

- `TargetFramework`: projenin .NET sürümü.
- `PackageReference`: NuGet paketleri.
- `ProjectReference`: 10. adımda verdiğimiz referanslar.
- `<Using Include="Xunit" />`: Her test dosyasına `using Xunit;` yazmamak için.

## 13. Derleme, test ve çalıştırma

```powershell
dotnet build
```

Solution'daki üç projeyi derliyor. Her proje için `bin\Debug\net8.0\` altında bir `.dll` oluşuyor. Sonuç: `Oluşturma başarılı oldu. 0 Uyarı, 0 Hata`.

```powershell
dotnet test
```

Test projesini derleyip içindeki testleri çalıştırıyor. Henüz test yazmadığımız için "içinde hiç test yok" mesajı çıkıyor. Bu bir hata değil, test altyapısının çalıştığını gösteriyor. Testler sonraki issue'larda eklenecek.

```powershell
dotnet run --project KutuphaneOdunc
```

Uygulama projesini derleyip çalıştırıyor. `--project` hangi projenin çalışacağını söylüyor. Solution'da üç proje var ama sadece uygulama çalıştırılabilir bir proje. Çıktıda şu satır görünüyor:

```
Now listening on: http://localhost:5161
```

`localhost`, kendi bilgisayarımız demek. Bu adres tarayıcıda açıldığında uygulamanın ana sayfası geliyor. Uygulama **Ctrl+C** ile durduruluyor.

Aynı uygulama Visual Studio'da `KutuphaneOdunc.sln` açılıp **F5** (hata ayıklayarak) ya da **Ctrl+F5** (hata ayıklamadan) ile de çalıştırılabiliyor. Visual Studio, `launchSettings.json`'daki https profilini kullandığı için uygulama `https://localhost:7297` adresinde açılıyor.

![Çalışan uygulama](images/1-proje-iskeleti-calisan-uygulama.png)

Sağ üstteki "About" linki ve "Hello, world!" yazısı şablondan geliyor. Bunlar #9 (layout ve menü) ve #14'te (/books sayfası) değişecek.

## 14. Repoya gönderme ve pull request

Önce repoya nelerin gideceğini kontrol ettik:

```powershell
git status
```

Listede 21 yeni dosya var:

- `global.json`, `.gitignore`, `KutuphaneOdunc.sln`
- Üç projenin `.csproj` dosyaları
- Uygulamanın kaynak dosyaları (`.razor`, `.cs`, `.css`, `wwwroot` içeriği)

`bin/`, `obj/`, `.vs/` ve `.csproj.user` listede yok, `.gitignore` doğru çalışıyor.

```powershell
git add .
git commit -m "feat: proje iskeleti oluşturuldu"
git push -u origin feature/1-proje-iskeleti
gh pr create --base main --title "Proje iskeleti" --body "Closes #1"
```

- `git add .`: Bulunulan klasördeki bütün değişiklikleri commit'e ekliyor.
- `git push -u origin feature/1-proje-iskeleti`: Branch'i GitHub'a gönderiyor.
- `gh pr create`: GitHub CLI ile pull request açıyor. `--base main`, değişikliklerin `main`'e alınmak istendiğini söylüyor. Açıklamadaki `Closes #1` sayesinde PR merge edilince #1 otomatik kapanıyor.

Pull request, "bu branch'teki değişiklikleri `main`'e almak istiyorum" isteği. Diğer ekip üyesi değişiklikleri GitHub'da inceliyor ve onaylarsa **Merge** ediyor. Merge'den sonra yerelde `main` güncelleniyor:

```powershell
git checkout main
git pull
```
