# 79 - Örnek Veri (Seed) ve Deneme Hesapları

İlgili issue: #79 · PR: #94

#78'den sonra tablolar hazırdı ama içleri boştu. Bu işte uygulama ilk açıldığında rolleri, deneme hesaplarını, kitapları ve örnek ödünç kayıtlarını ekleyen `SeedData` sınıfını yazdık. **Seed**, boş bir veritabanına konan başlangıç verisi demek. Projeyi yeni indiren biri `dotnet run` dediğinde ayrıca bir şey yapmadan denenebilir bir uygulama buluyor.

## Hesaplar

| Rol | Ad soyad | E-posta |
|---|---|---|
| Üye | Deniz Yılmaz | `uye1@kutuphane.test` |
| Üye | Can Aydın | `uye2@kutuphane.test` |
| Görevli | Selin Kaya | `gorevli@kutuphane.test` |

Kişiler kurgusal. Üç hesabın şifresi aynı; README'deki deneme hesapları tablosunda yazılacak (#90). `.test` alan adı test için ayrılmış; gerçek bir adrese e-posta gitmesi mümkün değil.

Hesapları tabloya doğrudan satır olarak yazmıyoruz, Identity'nin `UserManager` sınıfıyla oluşturuyoruz. Şifre böylece düz metin olarak değil, hash'lenerek kaydediliyor. Roller için de `RoleManager` kullanıyoruz; bunun için `Program.cs`'te Identity kaydına `.AddRoles<IdentityRole>()` eklendi.

## Kitaplar

Vizedeki 18 kitap ve 5 kategori aynen kullanılıyor. `books.json` `wwwroot/data` klasöründen `Data/Seed` klasörüne taşındı. `wwwroot` içindeki dosyalar tarayıcıdan açılabiliyor; başlangıç verisinin orada durmasına gerek yok. Vize ekranlarının kullandığı `BookService` de dosyayı yeni yerinden okuyor.

Dosyadaki `availableCopies` alanı seed'de okunmuyor. Kullanılabilir kopya, #78'deki kuralla hesaplanıyor:

```
AvailableCopies = TotalCopies - (iade edilmemiş kayıt sayısı)
```

## Ödünç kayıtları

| Kod | Üye | Kitap | Ödünç | Son teslim | Hangi senaryo için |
|---|---|---|---|---|---|
| `LIB-<yıl>-101` | uye1 | B003 | 20 gün önce | 6 gün önce | Gecikmiş kayıt; görevlinin iade alması |
| `LIB-<yıl>-102` | uye1 | B009 | 5 gün önce | 9 gün sonra | Aktif kayıt; süre uzatma |
| `LIB-<yıl>-103` | uye2 | B014 | 30 gün önce | 9 gün önce | Uzatılmış ve 10 gün önce iade edilmiş kayıt |
| `LIB-<yıl>-104` | uye2 | B016 | 12 gün önce | 2 gün sonra | "Teslimi yaklaşıyor" etiketi |

B005 "Ağ Güvenliğinin Temelleri" tek kopyalı ve bilerek boşta bırakıldı. İki üyenin son kopyayı aynı anda istemesi bu kitapla denenecek (#82).

### Tarihler neden bugüne göre?

Sabit tarih yazsaydık "teslimi yaklaşıyor" kaydı birkaç gün sonra gecikmiş olurdu. Tarihler veritabanının oluşturulduğu güne göre hesaplandığı için kurulum hangi gün yapılırsa yapılsın aynı dört durum görünüyor. Bugünün tarihi `TimeProvider`'dan geliyor; testlerde sabit bir gün veriliyor.

Hesap bir kez, kayıtlar eklenirken yapılıyor. Aynı veritabanı günlerce kullanılırsa kayıtlar normal şekilde eskir; demodan önce veritabanını sıfırlamak gerekiyor.

## Tekrar çalışınca neden çoğalmıyor?

`SeedData.InitializeAsync` uygulamanın her açılışında çalışıyor ama her adım önce bakıyor:

- Rol yoksa eklenir.
- Bu e-postayla hesap yoksa eklenir.
- Hiç kategori yoksa kategoriler ve kitaplar eklenir.
- Hiç ödünç kaydı yoksa dört kayıt eklenir ve kopya sayıları ayarlanır.

Kullanıcının sonradan yaptığı değişikliklere dokunulmuyor.

## Veritabanını sıfırlama

Uygulama kapalıyken `KutuphaneOdunc/kutuphane.db` dosyası silinip uygulama yeniden başlatılıyor. Dosya ve örnek veri baştan oluşuyor.

## Testler

`SeedDataTests` örnek veriyi bellekteki SQLite'a, gerçek `UserManager` ve `RoleManager` ile yüklüyor.

| Test | Beklenen |
|---|---|
| Sayılar | 18 kitap, 5 kategori, 3 hesap, 2 rol, 4 kayıt |
| Hesaplar | Ad, rol ve şifre doğru |
| Her kitabın kullanılabilir kopyası | Toplam − açık kayıt |
| B005 ve B012 | 1 kopya, boşta, kaydı yok |
| 101, 102, 103, 104 | Gecikmiş, aktif, iade edilmiş, teslimi yaklaşan |
| 103'ü onaylayan | Görevli hesabı |
| `InitializeAsync` ikinci kez | Hiçbir sayı değişmiyor |

| Ne | Sonuç |
|---|---|
| `dotnet test KutuphaneOdunc.Tests` | 305 test geçti (292 eski + 13 yeni) |
| CI `build-test` ve `e2e` | Geçti |
