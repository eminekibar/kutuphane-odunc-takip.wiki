# 22 - GitHub Pages'e Yayınlama

İlgili issue: #22 · PR: #66

Bu sayfada uygulamanın her `main` merge'inden sonra kendiliğinden internette yayınlanmasını anlatıyoruz. Uygulama şu adreste açılıyor:

https://eminekibar.github.io/kutuphane-odunc-takip/

Yeni dosya:
- `.github/workflows/pages.yml`

Ödev uygulamanın yayınlanmasını istemiyor; teslim ZIP ve video ile. Bu iş planda opsiyoneldi. Faydası şu: uygulamayı denemek isteyen biri .NET kurup projeyi derlemeden, tarayıcıda bir link açarak deneyebiliyor.

## Neden GitHub Pages?

Blazor WebAssembly uygulaması tarayıcıda çalışıyor. `dotnet publish` çıktısı, tarayıcının indireceği sabit dosyalardan oluşuyor: HTML, CSS, görseller, `books.json` ve `_framework` klasöründeki `.wasm` ve `.dll` dosyaları. Sunucuda çalışan bir C# kodu yok. Bu yüzden uygulamayı yayınlamak için sabit dosya sunan herhangi bir yer yetiyor.

**GitHub Pages**, GitHub'ın bir repodaki sabit dosyaları bir web adresinden sunan hizmeti. Kod zaten GitHub'da olduğu için ayrı bir hesaba ya da sunucuya gerek kalmıyor.

Repo private. Pages private repolarda ücretli GitHub planlarında çalışıyor. Yayınlanan site ise herkese açık; kod gizli kalıyor ama uygulamanın kendisi link bilen herkes tarafından açılabiliyor. Uygulamada kişisel bir veri yok: kayıtlar ve profil kullanıcının kendi tarayıcısının localStorage'ında duruyor, sunucuya hiçbir şey gitmiyor.

## Ayar

Repoda **Settings → Pages → Build and deployment → Source** alanı **"GitHub Actions"** yapıldı. Bu ayar GitHub'a sitenin dosyalarını bir branch'ten değil, bir workflow'un yüklediği paketten almasını söylüyor.

Bu ayar workflow `main`'e girmeden önce yapıldı. Ayar yapılmasaydı workflow'un son adımı yükleyecek yer bulamaz ve hata verirdi.

## Workflow

```yaml
name: GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false
```

- **`on: push: branches: [main]`**: Workflow `main`'e her yeni commit geldiğinde, yani her PR merge'inde çalışıyor. PR'ların içinde çalışmıyor; açık bir PR'daki yarım iş yayınlanmıyor.
- **`workflow_dispatch`**: Actions sekmesinde workflow'un yanına "Run workflow" butonu ekliyor. Yeni bir merge beklemeden elle yeniden yayınlamak mümkün.
- **`permissions`**: Workflow'un GitHub'da neler yapabileceği.
  - `pages: write`: Pages'e yükleme izni veriyor.
  - `id-token: write`: Yüklemenin gerçekten bu repodaki bu workflow'dan geldiğini GitHub'a kanıtlamak için gerekiyor.
  - `contents: read`: Kodu sadece okuyabildiğini söylüyor. Workflow repoya hiçbir şey yazamıyor.
- **`concurrency`**: Arka arkaya iki merge olursa iki yayın aynı anda çalışmıyor, sırayla yapılıyor. `cancel-in-progress: false` başlamış bir yayının yarıda kesilmemesini sağlıyor.

İş iki job'dan oluşuyor:

| Job | Ne yapıyor |
|---|---|
| `build` | Kodu indiriyor, .NET'i kuruyor, uygulamayı publish ediyor, yayın için gereken üç ayarı yapıyor ve sonucu bir paket olarak yüklüyor |
| `deploy` | `build` bitince paketi GitHub Pages'e yayınlıyor |

```yaml
      - name: Uygulamayı yayına hazırla
        run: dotnet publish KutuphaneOdunc/KutuphaneOdunc.csproj -c Release -o publish
```

`-c Release` uygulamayı yayın ayarlarıyla derliyor: hata ayıklama bilgisi yok, kod küçültülmüş. `-o publish` çıktıyı `publish` klasörüne koyuyor. Tarayıcıya gidecek dosyalar `publish/wwwroot` içinde.

## Yayın için üç ayar

```yaml
      - name: Alt klasör adresi, sayfa yenileme ve Jekyll ayarı
        working-directory: publish/wwwroot
        run: |
          sed -i 's|<base href="/" />|<base href="/${{ github.event.repository.name }}/" />|' index.html
          grep -q '<base href="/${{ github.event.repository.name }}/" />' index.html
          cp index.html 404.html
          touch .nojekyll
```

**1. `<base href>`.** #9'da anlatıldığı gibi uygulamadaki bütün linkler ve dosya adresleri `index.html`'deki `<base href>`'e göre çözülüyor. Bilgisayarda uygulama adresin kökünde (`localhost`) çalıştığı için değer `/`.
- GitHub Pages'te ise site bir alt klasörde: `eminekibar.github.io/kutuphane-odunc-takip/`. Değer `/` kalsaydı tarayıcı `css/app.css`'i `eminekibar.github.io/css/app.css`'te arardı ve hiçbir dosya bulunamazdı.
- **`sed`**: Linux'un metin değiştirme komutu. Yayınlanacak `index.html`'de `/` değerini `/kutuphane-odunc-takip/` yapıyor. `${{ github.event.repository.name }}` GitHub'ın repo adını yerleştirdiği bir değişken; repo adı değişirse workflow kendiliğinden uyuyor.
- Repodaki `index.html`'e dokunulmuyor, değişiklik sadece yayınlanacak kopyada. Visual Studio'da, testlerde ve CI'da her şey eskisi gibi `/` ile çalışıyor.
- **`grep -q`**: Değiştirmenin gerçekten yapıldığını kontrol ediyor. `index.html`'deki satır bir gün değişir ve `sed` eşleşme bulamazsa `grep` hata veriyor. Workflow duruyor, bozuk bir site yayınlanmıyor.

**2. `404.html`.** Uygulama içinde `/books/B001` gibi adresleri sunucu değil, tarayıcıdaki Blazor router'ı çözüyor. Ama kullanıcı bu adreste F5'e basınca ya da adresi doğrudan açınca tarayıcı sunucudan `books/B001` adında bir dosya istiyor. GitHub Pages böyle bir dosya bulamıyor ve sitenin `404.html` sayfasını döndürüyor.
- `index.html`'in bir kopyası `404.html` olarak konunca bu "bulunamadı" sayfası aslında uygulamanın kendisi oluyor.
- Blazor açılıyor, adres çubuğundaki adrese bakıyor ve doğru sayfayı gösteriyor.
- #18'deki test sunucusunda `MapFallbackToFile("index.html")` aynı işi yapıyordu; GitHub Pages'te böyle bir ayar olmadığı için bu yol kullanıldı.

**3. `.nojekyll`.** GitHub Pages dosyaları yayınlamadan önce varsayılan olarak **Jekyll** adlı bir site üreticisinden geçiriyor. Jekyll, adı alt çizgiyle başlayan klasörleri "iç dosya" sayıp yayınlamıyor. Blazor'un bütün çalışma dosyaları `_framework` klasöründe. Jekyll çalışsaydı uygulama hiç açılmazdı. Klasöre konan boş `.nojekyll` dosyası GitHub'a Jekyll'ı çalıştırmamasını söylüyor.

## Yayın

```yaml
      - uses: actions/configure-pages@v5

      - uses: actions/upload-pages-artifact@v3
        with:
          path: publish/wwwroot

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

GitHub'ın hazır action'ları kullanılıyor:
- **`configure-pages`**: Pages ayarlarını okuyor.
- **`upload-pages-artifact`**: `publish/wwwroot` klasörünü paketleyip yüklüyor.
- **`deploy-pages`**: Paketi yayınlıyor.
- **`needs: build`**: `deploy` ancak `build` başarılıysa başlıyor.
- **`environment: github-pages`**: Yayını GitHub'daki "github-pages" ortamına bağlıyor. Repo sayfasının sağında "Deployments" altında her yayın, tarihi ve linkiyle görünüyor.

Yayınlanan sitenin kendisi CI'daki `build-test` ve `e2e` kontrollerinden ayrıca geçmiyor. Ama `main`'e sadece bu kontrollerden geçmiş PR'lar girebildiği için (#2'deki kural), yayınlanan kod her zaman testleri geçmiş kod oluyor.

## Kontrol

Yayından sonra canlı site Playwright ile gerçek bir tarayıcıda denendi:

| Kontrol | Sonuç |
|---|---|
| `/books/B001` adresi doğrudan açıldı (sayfa yenilemeyle aynı durum) | Kitabın sayfası geldi, başlık "Yazılım Tasarımına Giriş" |
| Formla ödünç alındı | Kod `LIB-2026-101` oluştu, bildirim çıktı, menüdeki rozet 1 oldu |
| `/my-loans` açılıp F5'e basıldı | Kayıt duruyor, özetteki "Aktif" sayısı 1 |
| Yatay taşma (1280 piksel) | Yok |

Tarayıcı konsolunda adres başına bir tane "404 (Not Found)" satırı görünüyor. Bu bir hata değil: `/books/B001` gibi bir adres doğrudan açılınca GitHub Pages sayfayı `404.html`'den, yani 404 durum koduyla gönderiyor ve tarayıcı bunu konsola yazıyor. İçerik `index.html`'in kopyası olduğu için Blazor normal şekilde açılıyor. Uygulamanın kendi dosyalarının (`_framework`, `books.json`, kapaklar) hepsi 200 ile geliyor.
