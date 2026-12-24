# 86 - Katalog Yönetimi (/staff/books)

İlgili issue: #86 · PR: #99

Vizede kitaplar `books.json` dosyasında sabitti; değiştirmek için dosyayı elle düzenlemek gerekiyordu. Finalde görevli kitap ekleyebiliyor, kitap bilgilerini ve toplam kopya sayısını değiştirebiliyor.

## Görevli ne yapıyor?

1. Menüden **Katalog Yönetimi**'ni açıyor. Tabloda her kitabın toplam, kullanılabilir ve ödünçteki kopya sayısı var.
2. Kitabı ada ya da yazara göre arıyor.
3. **Düzenle** ya da **Yeni kitap** ile formu açıyor.
4. Kaydedince tablo yenileniyor ve bildirim çıkıyor. Sunucu isteği reddederse mesaj formun üstünde görünüyor, form yazılanlarla birlikte açık kalıyor.

Sayfayı sadece görevli açabiliyor (`[Authorize(Roles = Roles.Staff)]`). `CatalogAdminService` rolü ayrıca kendi içinde de kontrol ediyor; nedeni [[80 numaralı sayfada|80-oturum-roller]] anlatılıyor.

## Kopya kuralı

```
kullanılabilir = toplam − iade edilmemiş kayıt sayısı
```

4 kopyalı bir kitabın 1 kopyası ödünçteyse 3 kopya kullanılabilir. Görevli toplamı değiştirdiğinde:

| Yeni toplam | Hesap | Sonuç |
|---|---|---|
| 6 | 6 − 1 | 5 kullanılabilir |
| 1 | 1 − 1 | 0 kullanılabilir |
| 0 | 0 − 1 | Reddedilir |

Son satırda kütüphanede hiç kopya olmadığını söylerken bir kopya hâlâ üyede olurdu. Görevli şu mesajı görüyor: "Toplam kopya, iade edilmemiş ödünç sayısının (1) altına düşürülemez."

## Neden aynı transaction?

Güncelleme iki adım: önce açık kayıtlar sayılıyor, sonra kitap kaydediliyor. Bu iki adımın arasında bir üye kitabı ödünç alırsa sayı eskir ve kural bozulur.

İki adım tek transaction içinde. SQLite'ta transaction başlarken yazma kilidi alınıyor; üyenin isteği görevlinin işlemi bitene kadar bekliyor. Bir test bunu deniyor: tek kopyalı B005'in toplamı 0'a düşürülürken bir üye aynı anda kitabı istiyor. İkisinden sadece biri başarılı oluyor.

Issue'da tek bir koşullu `UPDATE` de önerilmişti. Say ve güncelle yolunu seçtik, çünkü açık kayıt sayısı hata mesajında da lazım.

Yeni kitabın kimliği de aynı şekilde korunuyor. Sıra en büyük kimliğin bir fazlası: B018'den sonra B019.

## Form bileşeni

`BookEditForm` veritabanını ya da servisi bilmiyor. Bilgileri parametreyle alıyor, sonucu olayla (`EventCallback`) sayfaya bildiriyor:

| Parametre | Ne işe yarıyor |
|---|---|
| `Model` | Formdaki değerler. Düzenlemede kitabın bilgileriyle dolu, yeni kitapta boş |
| `Categories` | Kategori listesi |
| `OpenLoanCount` | "Şu an ödünçte: 1. Toplam kopya bunun altına inemez." notu |
| `OnSave` | Form geçerliyse çağrılıyor; kaydetmeyi sayfa yapıyor |
| `OnCancel` | Vazgeç |

Böylece aynı form hem ekleme hem düzenleme için kullanılıyor ve servis olmadan test edilebiliyor. Kayıt sürerken Kaydet butonu pasif; çift tıklama iki kitap eklemiyor.

### Doğrulama

Kurallar `BookEditModel` sınıfında. Aynı kurallar formda ve kaydederken sunucuda çalışıyor. Basım yılının üst sınırı içinde bulunulan yıl; hazır `[Range]` sadece sabit sayı kabul ettiği için `PublicationYearAttribute` adında küçük bir kural yazdık.

## Telefonda tablo

Altı sütun telefona sığmıyor. 992 pikselden dar ekranda her satır bir karta dönüşüyor. Sütun adları hücrelerdeki `data-label` değerinden CSS ile yazılıyor; HTML iki kez yazılmıyor.

## Testler

| Ne | Ne deniyor |
|---|---|
| `BookEditModelTests` | Her alan için geçersiz değerler ve sınırlar |
| `CatalogAdminServiceTests` | Kopya kuralı, yeni kitap, yetki, aynı anda gelen istekler |
| `BookEditFormTests` | Boş başlıkla kaydedilmemesi, pasif buton |
| `StaffBooksPageTests` | Tablo, Türkçe arama, ret mesajı |
| E2E | Gerçek tarayıcıda kopya düşürme reddi, boş form, taşma, erişilebilirlik |

| Ne | Sonuç |
|---|---|
| `dotnet test KutuphaneOdunc.Tests` | 381 test geçti |
| CI `build-test` ve `e2e` | Geçti |

## Bilinen eksik

- `/books` sayfaları hâlâ `books.json`'dan okuyor. Buradaki değişiklikler #83'e kadar orada görünmüyor.
- Kitap silme yok. Kaydı olan bir kitap silinirse geçmiş ödünç kayıtları da kaybolurdu; ödev de istemiyor.
