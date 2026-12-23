# 82 - Son Kopya İçin Eşzamanlılık Kontrolü

İlgili issue: #82 · PR: #96

Ödevin "Son kopya" senaryosu: iki üye aynı kitabın son kopyasını ister, yalnızca bir ödünç kaydı oluşur ve kopya sayısı sıfırın altına inmez. #81'deki kod bunu tek tek gelen isteklerde sağlıyordu, tam aynı anda gelenlerde sağlamıyordu.

## Sorun

#81'de önce kopya sayısı okunuyor, sonra bir eksiği yazılıyordu. İki istek üst üste gelirse:

| Zaman | Deniz | Can | Veritabanındaki kopya |
|---|---|---|---|
| 1 | Kopyayı okur: 1 | | 1 |
| 2 | | Kopyayı okur: 1 | 1 |
| 3 | 0 yazar, kaydı ekler | | 0 |
| 4 | | 0 yazar, kaydı ekler | 0 |

Tek kopya için iki ödünç kaydı oluşur. İkisi de 0 yazdığı için kopya sayısına bakan biri hatayı fark etmez. Bu tür hatalara **yarış durumu** (race condition) deniyor: sonuç, hangi adımın önce çalıştığına bağlı.

## Çözüm: koşullu UPDATE

Okuma ve yazma tek komutta birleşti:

```csharp
var taken = await db.Books
    .Where(b => b.Id == bookId && b.AvailableCopies > 0)
    .ExecuteUpdateAsync(s => s.SetProperty(b => b.AvailableCopies, b => b.AvailableCopies - 1));

return taken == 1;
```

`ExecuteUpdateAsync` nesneyi belleğe almadan doğrudan bir SQL `UPDATE` çalıştırıyor ve kaç satırın değiştiğini döndürüyor. Veritabanı aynı anda iki yazma yapmadığı için ikinci istek birincinin bitmesini bekliyor. Sıra ona geldiğinde kopya 0, `AvailableCopies > 0` koşulu tutmuyor ve 0 satır değişiyor. Kullanıcı "Bu kitabın son kopyası az önce başka bir üye tarafından ödünç alındı." mesajını görüyor.

## Transaction

Kopyayı düşürmek ve ödünç kaydını eklemek iki ayrı komut. Kopya düşüp kayıt eklenemezse kitap boşa eksilir. İkisi aynı **transaction** içinde: ya ikisi de kaydediliyor ya hiçbiri.

## İkinci savunma: tekil indeks

Aynı üye aynı kitabı iki sekmeden aynı anda isteyebilir. Kitabın birden fazla kopyası varsa koşullu `UPDATE` ikisine de izin verir. Burada #78'de eklenen indeks devreye giriyor: bir üyenin aynı kitap için iki açık kaydı olamaz. İkinci kayıt hata veriyor, transaction geri alınıyor, kopya yerine dönüyor ve üye "Bu kitap için iade edilmemiş bir ödünç kaydınız var." mesajını görüyor.

Ödünç kodu da tekil. İki istek aynı kodu üretirse kaydedilemeyen istek yeni bir kodla, toplam en fazla 3 kez deniyor.

## İade

Görevli butona iki kez hızlı basarsa ya da iki görevli aynı kaydı onaylarsa kopya bir kez artmalı. Aynı yöntem: sadece `ReturnedAt` alanı hâlâ boş olan kayıt güncelleniyor. İkinci istek 0 satır değiştiriyor, kopyaya dokunmuyor ve "Bu kayıt zaten iade edilmiş; kopya sayısı değişmedi." mesajı dönüyor.

## Neden C# `lock` kullanmadık?

`lock` aynı anda tek bir iş parçacığının çalışmasını sağlar ama sadece tek bir uygulama içinde. Uygulama iki sunucuda çalışırsa ya da veritabanına başka bir program yazarsa birbirlerinin kilidini görmezler. Veritabanı ise hepsinin ortak noktası; koruma orada olunca kaç uygulama olduğu fark etmiyor.

## SQLite notu

SQLite aynı anda tek yazıcıya izin veriyor. İkinci yazıcı hemen hata almıyor; `Microsoft.Data.Sqlite` varsayılan olarak 30 saniyeye kadar bekleyip yeniden deniyor. Bizim işlemlerimiz çok kısa sürdüğü için bu süreye yaklaşılmıyor.

## Testler

`ConcurrencyTests` yarışı bilerek oluşturuyor. Bütün istekler hazırlanıp bir kapıda bekletiliyor, kapı açılınca birlikte başlıyor. Bellekteki SQLite tek bağlantı kullandığı için bu testler geçici bir dosya veritabanıyla çalışıyor; her istek kendi bağlantısını açıyor.

| Test | Beklenen |
|---|---|
| İki üye, son kopya (20 tur) | Her turda bir başarı, bir ret; bir açık kayıt, 0 kopya |
| Aynı üye, iki sekme | Bir kayıt, kopya 1 azalıyor |
| Aynı kayda iki iade | Bir başarı, kopya 1 artıyor |
| Aynı anda on kitap | On farklı kod |

| Ne | Sonuç |
|---|---|
| `dotnet test KutuphaneOdunc.Tests` | 341 test geçti (337 eski + 4 yeni), üst üste 3 kez |
| CI `build-test` ve `e2e` | Geçti |

## Bilinen eksik

İki farklı tarayıcıyla elle deneme henüz yapılmadı. Kitap sayfaları `LoanService`'i #83'te kullanmaya başlayacak; deneme ondan sonra yapılabilir.
