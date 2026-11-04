# 2 - CI: Build ve Test Workflow'u

İlgili issue: #2 · Branch: `feature/2-ci` · PR: #24

Bu sayfada GitHub Actions ile CI kurulumunu ve `main` branch'ini koruyan kuralı anlatıyoruz.

**CI (Continuous Integration, sürekli entegrasyon)**, koda yapılan her değişikliğin otomatik olarak derlenip test edilmesi demek. Bizde bu işi **GitHub Actions** yapıyor. Her pull request açıldığında ya da güncellendiğinde GitHub kendi sunucusunda temiz bir makine açıyor, repoyu oraya indiriyor, projeyi derliyor ve testleri çalıştırıyor. Bir şey bozuksa PR'da kırmızı çarpı, her şey yolundaysa yeşil tik görünüyor.

Bunun faydası şu: bir değişiklik geliştiricinin kendi bilgisayarında çalışıyor olabilir ama sadece orada kurulu bir şeye bağlı olabilir. Temiz bir makinede derlemek bu tür sorunları `main`'e girmeden yakalıyor.

## 1. main'i güncelleme ve branch açma

#1'in PR'ı (#23) merge edildikten sonra yerel `main` güncellendi:

```powershell
cd C:\Users\eminekibar\Desktop\ileri-web\kutuphane-odunc-takip
git checkout main
git pull
```

`git checkout main` yerel `main` branch'ine geçiyor. Bu noktada yerel `main` hâlâ eski haliyle duruyor, çünkü merge işlemi GitHub'da yapıldı ve bilgisayardaki kopya bundan habersiz.

`git pull` GitHub'daki `main`'in son halini indirip yerel `main`'e uyguluyor. Çıktıda #1'de eklenen 21 dosya listeleniyor. "Fast-forward" yazması, yerelde GitHub'da olmayan bir değişiklik bulunmadığını gösteriyor. Bu yüzden git sadece eksik commit'leri ekledi, birleştirme yapmasına gerek kalmadı.

Yeni branch'i her zaman güncel `main`'in üzerinden açıyoruz. Yoksa yeni iş eski kodun üzerine kurulur:

```powershell
git checkout -b feature/2-ci
```

## 2. Workflow dosyası

GitHub Actions, repodaki `.github/workflows/` klasöründeki `.yml` dosyalarını okuyup çalıştırıyor. Klasör oluşturuldu:

```powershell
mkdir .github\workflows
```

Klasörün adı nokta ile başlıyor ve tam olarak `.github` yazılmalı. GitHub başka bir adı tanımıyor.

İçine `ci.yml` dosyası yazıldı:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          global-json-file: global.json
      - run: dotnet restore
      - run: dotnet build --no-restore -c Release
      - run: dotnet test --no-build -c Release --logger "console;verbosity=normal"
```

**YAML**, girintiyle yapılandırılan bir ayar dosyası formatı. Satır başındaki boşluklar önemli: hangi satırın neyin altında olduğunu boşluk sayısı belirliyor. Tab karakteri kullanılmıyor, sadece boşluk kullanılıyor. Girinti kayarsa GitHub dosyayı okuyamıyor ve workflow hiç çalışmıyor.

Dosyanın satırları:

- `name: CI`: Workflow'un adı. GitHub'da Actions sekmesinde ve PR'daki kontrol satırında bu ad görünüyor.
- `on:`: Workflow'un ne zaman çalışacağı. İki durumda çalışıyor:
  - `push` → `main`'e yeni bir commit girdiğinde. Pratikte bu, bir PR merge edildiğinde oluyor.
  - `pull_request` → `main`'e açılmış bir PR oluşturulduğunda ya da o PR'ın branch'ine yeni commit push edildiğinde.
- `jobs:`: Yapılacak işler. Bizde tek bir iş var: `build-test`. Bu ad ileride ruleset'te zorunlu kontrol olarak seçilecek.
- `runs-on: ubuntu-latest`: İşin GitHub'ın sağladığı güncel bir Ubuntu Linux makinesinde çalışacağını söylüyor. Bu makine her çalışmada sıfırdan açılıyor ve iş bitince siliniyor. Biz Windows'ta geliştiriyoruz ama .NET iki sistemde de aynı çalıştığı için sorun değil.
- `steps:`: Makinede sırayla çalışacak adımlar. Bir adım hata verirse sonraki adımlar çalışmıyor ve iş kırmızıya düşüyor.
  - `uses: actions/checkout@v4`: Hazır bir GitHub adımı. Repoyu makineye indiriyor. `@v4` adımın sürümü.
  - `uses: actions/setup-dotnet@v4`: Makineye .NET SDK kuruyor. `global-json-file: global.json` ile hangi sürümün kurulacağını repodaki `global.json`'dan okuyor. Böylece bizim bilgisayarlarımızda ve CI'da aynı SDK (8.0.427) kullanılıyor. İleride sürüm değişirse sadece `global.json`'u güncellemek yetiyor.
  - `run: dotnet restore`: NuGet paketlerini indiriyor. Makine temiz olduğu için paketler her seferinde baştan iniyor.
  - `run: dotnet build --no-restore -c Release`: Solution'ı derliyor.
    - `--no-restore`: Paketleri bir önceki adımda indirdiğimiz için tekrar indirmesin diye.
    - `-c Release`: Yayına hazır ayarlarla derlesin diye. Bilgisayarımızda varsayılan olarak `Debug` kullanılıyor. `Debug` hata ayıklama bilgisi ekliyor, `Release` kodu optimize ediyor. Bazı hatalar sadece bir modda çıkabildiği için CI'da `Release` kullanıyoruz.
  - `run: dotnet test --no-build -c Release --logger "console;verbosity=normal"`: Testleri çalıştırıyor.
    - `--no-build`: Bir önceki adımda derlenmiş dosyaları kullansın diye.
    - `--logger "console;verbosity=normal"`: Hangi testin geçip hangisinin kaldığını log'a ayrıntılı yazsın diye.

## 3. Commit, push ve PR

```powershell
git add .
git commit -m "ci: build ve test workflow'u eklendi"
git push -u origin feature/2-ci
gh pr create --base main --title "CI: build ve test workflow'u" --body "Closes #2"
```

Commit mesajındaki `ci:` öneki değişikliğin CI ile ilgili olduğunu gösteriyor.

PR **#24** numarasıyla açıldı. GitHub'da issue'lar ve PR'lar aynı numara sırasını paylaşıyor. #1–#22 issue'lar, #23 birinci PR, bu da ikinci PR.

## 4. CI'ın çalışması

PR açılır açılmaz workflow kendiliğinden başladı. Sonuç PR sayfasında **CI / build-test** satırında görünüyor. Repo'nun Actions sekmesinde çalışmanın her adımı ve süresi ayrı ayrı listeleniyor:

![Workflow adımları](images/2-ci-workflow-adimlari.png)

Her adımın solundaki ok açılınca o adımın tam log'u görünüyor. CI kırmızıya düşerse sebebi bu log'larda yazıyor. Toplam süre 35 saniye. En uzun süren adımlar paketleri indirmek (restore) ve derlemek (build).

Testler adımı 4 saniyede bitti. Henüz test yazmadığımız için sadece test altyapısının çalıştığını gösteriyor.

## 5. Merge

CI yeşil olduktan sonra PR merge edildi. PR **squash merge** ile birleştirildi: branch'teki bütün commit'ler `main`'e tek bir commit olarak giriyor. Commit mesajının sonuna PR numarası ekleniyor: `ci: build ve test workflow'u eklendi (#24)`. Böylece `main`'in geçmişinde her issue tek bir satır oluyor ve o satırdan ilgili PR'a ulaşılabiliyor.

Merge `main`'e bir push sayıldığı için workflow bir kez daha çalıştı. Bu sefer `main`'in kendisini derleyip test etti:

![main üzerindeki kontrol](images/2-ci-main-checks.png)

Repo ana sayfasındaki son commit'in yanında yeşil tik görünüyor. Üzerine tıklanınca `CI / build-test (push)` kontrolünün başarılı olduğu yazıyor.

Merge'den sonra yerel `main` güncelleniyor:

```powershell
git checkout main
git pull
```

## 6. main için kural (ruleset)

Şu ana kadar herkes `main`'e doğrudan push edebiliyordu ve CI kırmızı olsa bile PR merge edilebiliyordu. **Ruleset**, bir branch'e kimin ne şekilde değişiklik sokabileceğini belirleyen kurallar. Kuralı repoda **Settings → Rules → Rulesets → New ruleset → New branch ruleset** yolundan ekledik.

![Ruleset genel ayarları](images/2-ci-ruleset-genel.png)

- **Ruleset Name:** `main-koruma`
- **Enforcement status:** `Active`. Kural hemen uygulanıyor.
- **Bypass list:** Boş. Bu listeye eklenen kişi ya da rol kuralları atlayabiliyor. Boş bıraktığımız için kural repo sahibi de dahil herkese uygulanıyor.

![Hedef branch ve kurallar](images/2-ci-ruleset-hedef.png)

- **Target branches:** **Add target → Include default branch**. Kural repo'nun varsayılan branch'ine, yani `main`'e uygulanıyor. Ekranda "Applies to 1 target: main" yazıyor.
- Üstteki "Restrict ..." ve "Require ..." seçeneklerinin hiçbirini açmadık. Biz sadece iki kural kullanıyoruz, onlar aşağıda.

![Pull request kuralı](images/2-ci-ruleset-pr.png)

**Require a pull request before merging** açıldı. Artık `main`'e doğrudan push edilemiyor, her değişiklik bir PR üzerinden girmek zorunda. Altındaki ayarlar:

- **Required approvals: 1.** PR'ın merge edilebilmesi için bir kişinin onaylaması gerekiyor. GitHub'da kimse kendi açtığı PR'ı onaylayamıyor. Bu yüzden her PR'ı diğer ekip üyesi incelemek zorunda kalıyor.
- Diğer seçenekler kapalı. "Dismiss stale approvals" açık olsaydı, onaydan sonra eklenen her küçük düzeltme onayı sıfırlardı. "Code Owners" ve "specific teams" ise organizasyon ve takım yapısı için, bizde yok.
- **Allowed merge methods:** Varsayılan haliyle Merge, Squash ve Rebase açık.

![Status check kuralı](images/2-ci-ruleset-status-check.png)

**Require status checks to pass** açıldı ve **Add checks** ile `build-test` eklendi. Artık CI yeşil olmadan PR merge edilemiyor.

Bu kuralı CI'dan sonra eklememizin sebebi şu: GitHub bir kontrolü ancak en az bir kez çalıştıktan sonra tanıyor. `build-test` daha önce hiç çalışmamış olsaydı "Add checks" listesinde görünmezdi.

En altta **Save changes** ile kural kaydedildi. Sayfanın üstünde "Ruleset created" yazısı ve kuralın yanında "Active" etiketi çıktı.
