# 84 - /my-loans ve Kayıt Detay Sayfası

İlgili issue: #84 · PR: #98

"Ödünç Kayıtlarım" sayfası vizede kayıtları tarayıcının localStorage'ından okuyordu. Artık `LoanService` (#81) üzerinden veritabanından okuyor ve her kaydın kendi sayfası var: `/my-loans/LIB-2026-102`.

## Sayfanın yeni hali

```csharp
loans = await LoanService.GetMyLoansAsync();
```

Sayfa hangi kullanıcının kayıtlarını istediğini söylemiyor. Servis kimliği oturumdan okuyor ve sadece o üyenin kayıtlarını veritabanından çekiyor. "Güncel kayıtlar" ve "Geçmiş" bölümleri, özet kutuları ve durum etiketleri vizedeki gibi.

| Değişen | Neden |
|---|---|
| "İade Et" butonu kalktı | Finalde kitabı teslim alan görevli iadeyi onaylıyor (#85). Üye kendi kitabını "iade edildi" yapabilseydi, kitap geri gelmeden stokta görünürdü. |
| "Sadece benim kayıtlarım" filtresi kalktı | Aynı tarayıcıyı birden fazla kişinin kullandığı vize yapısı içindi. Sayfada artık başkasının kaydı yok. |
| "Ödünç alan" satırı üyenin kartında yok | Hepsi zaten kendisi. Görevlinin görünümünde duruyor. |
| Uzatma butonu pasifse sebebi yazıyor | "Süre bir kez uzatılabilir.", "Gecikmiş kayıt uzatılamaz." |

## Kayıt detay sayfası

Kabul senaryosu "Kayıt erişimi" ikinci bir kullanıcının birinci kullanıcının kaydını açmayı denemesini istiyor. Bunun denenebilmesi için her kaydın bir adresi olmalı. Karttaki kitap adı bu adrese gidiyor.

`GetLoanAsync(kod)` üç sonuçtan birini döndürüyor:

| Sonuç | Ne zaman | Sayfada |
|---|---|---|
| `Found` | Kayıt bu üyenin ya da kullanıcı görevli | Kapak, tarihler, durum; üyeye uzatma butonu |
| `Forbidden` | Kayıt başka bir üyenin | "Bu kayda erişim yetkiniz yok." |
| `NotFound` | Böyle bir kod yok | "Kayıt bulunamadı." |

![uye2, uye1'in kaydını açmayı deniyor](https://github.com/user-attachments/assets/c46da496-85b4-4c8c-951a-d9c880a89069)

Ekranda Can Aydın giriş yapmış ve Deniz Yılmaz'ın kaydını açmaya çalışıyor.

### Neden hiçbir bilgi göstermiyoruz?

Kimin hangi kitabı aldığı kişisel bir bilgi. "Rüzgârın Getirdiği Mektuplar kaydına erişemezsiniz" yazsaydık, erişimi reddederken bilgiyi vermiş olurduk.

### Kontrol neden sayfada değil?

Sayfa kaydı alıp "sahibi bu kişi mi?" diye baksaydı, başka bir sayfada bu kontrolü unutmak kolay olurdu. Kontrol serviste olduğu için `Forbidden` durumunda kayıt sayfaya hiç gelmiyor. Sayfa istese de gösteremez.

## Bileşenler

`LoanStatus`, `LoanSummary` ve takvim dosyası artık veritabanı nesnesi `Loan` yerine `LoanView` alıyor. `LoanStatus`'e iki parametre eklendi:

- `DetailHref`: verilirse kitap adı link oluyor. Kaydın kendi sayfasında verilmiyor.
- `StaffView`: görevlinin salt okunur görünümü.

## Testler

| Ne | Sonuç |
|---|---|
| CI `build-test` ve `e2e` | Geçti |
| Elle, iki tarayıcı oturumu | uye2 kaydı açamadı, kaydın teslim tarihi değişmedi |

E2E testleri örnek verideki (#79) kayıtları kullanıyor. Veritabanı bütün testlerde ortak olduğu için bir kaydı sadece bir test değiştiriyor; yoksa testler çalışma sırasına göre bozulurdu.

## Bilinen eksik

Kitap detay sayfası ödünç kaydını hâlâ localStorage'a yazıyor. #83'e kadar oradan alınan kitap bu sayfada görünmüyor. Menüdeki rozet #87'de veritabanına bağlanacak.
