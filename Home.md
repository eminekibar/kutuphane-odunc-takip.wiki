# Kütüphane Ödünç Takip

İleri Web Programlama dersi vize ödevi: Blazor WebAssembly (.NET 8) ile kütüphane kitap ödünç alma ve takip uygulaması.

Her issue için bir sayfa var. Sayfalar issue numarası sırasıyla dizildi. Her sayfada o işte ne yapıldığı, neden öyle yapıldığı, kodun ne yaptığı ve nasıl test edildiği anlatılıyor.

- [[1 - Proje İskeleti|1-proje-iskeleti]]: Geliştirme ortamının kurulması ve boş Blazor projesinin oluşturulması
- [[2 - CI|2-ci]]: GitHub Actions ile otomatik derleme ve test, `main` branch'ini koruyan kural
- [[3 - books.json|3-books-json]]: Kitap verisi ve veriyi doğrulayan testler
- [[4 - Kapak Görselleri|4-kapaklar]]: Kitap kapaklarının scriptle üretilmesi
- [[5 - Modeller ve Doğrulama|5-model-ve-dogrulama]]: Veri sınıfları, form doğrulama kuralları ve `LoanRules`
- [[6 - Servisler|6-servisler]]: `BookService`, `LocalStorageService` ve servis kayıtları
- [[7 - LibraryState API ve Kural Testleri|7-librarystate-api]]: `LibraryState`'in metot imzaları ve ödünç kurallarının önceden yazılan testleri
- [[8 - LibraryState İmplementasyonu|8-librarystate]]: Ödünç alma, uzatma ve iade kurallarının yazılması ve kural testlerinin açılması
- [[9 - Layout ve Menü|9-layout-menu]]: Sayfa iskeleti, menü, renk ve yazı tipi temeli
- [[10 - BookCard ve BookList|10-kitap-listesi]]: Kitap kartı ve arama/filtreli kitap listesi bileşenleri
- [[11 - BookDetails|11-kitap-detay]]: Kitap ayrıntıları ve kurala göre pasifleşen Ödünç Al butonu
- [[12 - BorrowForm|12-odunc-formu]]: Ödünç alma formu ve form doğrulama
- [[13 - LoanStatus|13-loan-status]]: Ödünç kaydı kartı, durum etiketleri ve kurala göre pasifleşen Uzat / İade Et butonları
- [[14 - /books Sayfası|14-kitaplar-sayfasi]]: Kitap listesi sayfası, verinin yüklenmesi ve hata durumu
- [[15 - /books/{id} Sayfası|15-book-detail-page]]: Kitap detay sayfası, ödünç alma formu ve sonucu, bulunamayan kitap
- [[16 - /my-loans Sayfası|16-my-loans]]: Ödünç kayıtları sayfası, uzatma ve iade işlemleri, Güncel / Geçmiş bölümleri
- [[17 - Responsive ve Erişilebilirlik|17-responsive-erisilebilirlik]]: Üç ekran genişliğinde ve klavyeyle kontrol, Lighthouse ölçümü, taşma ve odak düzeltmeleri
- [[18 - Uçtan Uca Testler|18-e2e-testler]]: Ödevdeki kuralların Playwright ile gerçek tarayıcıda otomatik test edilmesi ve CI'daki e2e job'ı
- [[22 - GitHub Pages Yayını|22-github-pages]]: main'e her merge'de uygulamanın GitHub Pages'e otomatik yayınlanması, alt klasör adresi ve sayfa yenileme ayarları
- [[39 - Profil Sayfası|39-profil]]: Bu tarayıcıya ait profil, baş harfli avatar, sayfa içi silme onayı ve menü linki
- [[40 - Sol Menüde Profil Alanı|40-menu-profil-alani]]: Menünün altında baş harfli avatar ve ad, profil kaydedilince kendiliğinden güncellenmesi
- [[41 - Ödünç Formunun Profilden Dolması|41-profilden-doldurma]]: Profil varsa ödünç formunun dolu açılması, yoksa profil oluşturma notu
- [[42 - Kayıtlarda Kişi Bilgisi ve Filtre|42-kayit-kisi-filtresi]]: Kayıt kartında ödünç alan kişi ve profil e-postasına göre "Sadece benim kayıtlarım" filtresi
- [[43 - Bildirim Sistemi|43-toast-bildirim]]: İşlem sonuçlarını köşede kısa süre gösteren bildirimler, kendiliğinden kapanma ve erişilebilirlik
- [[44 - Teslimi Yaklaşıyor Etiketi|44-teslimi-yaklasiyor]]: Teslimine 3 gün ya da daha az kalan aktif kayıtlarda turuncu etiket ve "X gün kaldı" yazısı
- [[45 - Menüde Ödünç Rozeti|45-menu-rozeti]]: Menüde iade edilmemiş kayıt sayısı, gecikmede kırmızı; aynı servisin menüyü ve sayfayı birlikte güncellemesi
- [[46 - Ödünç Kayıtları Özeti|46-odunc-ozeti]]: Ödünç kayıtları sayfasının üstünde Aktif / Gecikmiş / İade edilen sayıları
- [[47 - Takvime Ekle (.ics)|47-takvime-ekle]]: Teslim günü için takvim dosyası, iCalendar biçimi, UTF-8 ve 75 baytlık satır sınırı, tarayıcıda dosya indirme
- [[48 - Benzer Kitaplar|48-benzer-kitaplar]]: Kitap detayında aynı kategoriden en fazla 4 kitap, BookCard'ın tekrar kullanılması, sayfa değişmeden kitap değişince kaydırma ve odak
- [[49 - Sıralama ve Stok Filtresi|49-siralama]]: Kitap listesinde ada, yazara, yıla ve kopyaya göre iki yönlü sıralama, Türk alfabesi sırası, "Sadece ödünç alınabilir olanlar"
- [[50 - Bonus Özellikler İçin Kontrol|50-bonus-kontrol]]: Bonus özellikler için uçtan uca senaryo, responsive, klavye ve axe-core testleri, Lighthouse, bulunan hatalar
- [[52 - Ödünç Formu Kart Görünümü|52-odunc-formu-kart]]: Formun beyaz kart içinde görünmemesi hatası, scoped CSS'in sebebi ve düzeltme
- [[67 - Profil Linkinin Erişilebilir Adı|67-profil-link-adi]]: axe'nin bulduğu WCAG 2.5.3 (Label in Name) hatası, aria-label yerine görünmeyen önek
- [[69 - Menüdeki Rozet ve Özet Kutuları|69-menu-ozet-gorunum]]: Linux yazı tipinde menüye sığmayan rozet ve telefonda 2+1 dizilen özet kutuları; CI'ın yakaladığı hata
- [[71 - Vazgeç Butonunun Kontrastı|71-vazgec-kontrast]]: axe'nin bulduğu kontrast hatası (WCAG 1.4.3), Bootstrap 5.1'de buton zemini ve :not(:hover)

## Final

Final ödevinde uygulama Blazor Web App, EF Core (SQLite) ve ASP.NET Core Identity ile sunucu tarafına taşınıyor.

- [[77 - Blazor Web App'e Geçiş|77-blazor-web-app]]: WebAssembly'den Blazor Web App'e geçiş, yeni klasör yapısı, ön render'ın neden kapalı olduğu, hesap sayfalarının statik render'ı, uçtan uca testlerin sunucuyu başlatması
- [[78 - Veri Modeli ve EF Core|78-veri-modeli]]: tablolar ve ilişkiler, kaydın kullanıcıya bağlanması, filtreli tekil indeks, saklanan `AvailableCopies`, `LoanDates`, `IDbContextFactory`
- [[79 - Örnek Veri ve Deneme Hesapları|79-seed]]: Uygulama açılırken eklenen roller, hesaplar, kitaplar ve ödünç kayıtları; tarihlerin neden bugüne göre hesaplandığı, veritabanını sıfırlama
- [[80 - Oturum Açma ve Rol Bazlı Erişim|80-oturum-roller]]: Identity'nin ne yaptığı, ad soyad claim'i, erişim tablosu, `[Authorize]` ile servis içindeki kontrolün farkı, çıkışın neden POST olduğu
- [[81 - LoanService ve İş Kuralı Testleri|81-loan-service]]: Ödünç kurallarının sunucuya taşınması, kullanıcı kimliğinin neden parametre olmadığı, `OperationResult`, `CatalogService`
- [[82 - Son Kopya İçin Eşzamanlılık Kontrolü|82-eszamanlilik]]: Yarış durumu, koşullu `UPDATE`, transaction, tekil indeks, neden `lock` kullanılmadığı, yarışı oluşturan testler
- [[83 - Kitap Sayfalarının Veritabanına Bağlanması|83-katalog-sayfalari]]: Buton durumunun sayfada hesaplanması, profilden gelen salt okunur form, onay kutusu, E2E'de sınıf başına temiz veritabanı
- [[84 - /my-loans ve Kayıt Detay Sayfası|84-my-loans]]: Kayıtların veritabanından gelmesi, üyenin iade butonunun neden kalktığı, `/my-loans/{kod}` adresi ve erişim reddi
- [[85 - Ödünç Yönetimi (/staff/loans)|85-staff-loans]]: Görevlinin iade onayı, gecikenler ve bütün kayıtlar, satır içi onay, iki görevli aynı kaydı iade ederse ne olduğu
- [[86 - Katalog Yönetimi (/staff/books)|86-staff-books]]: Görevlinin kitap eklemesi ve düzenlemesi, kopya kuralı, sayma ve güncellemenin neden aynı transaction'da olduğu, form bileşeninin parametreleri
- [[88 - Kabul Senaryolarının Uçtan Uca Testleri|88-kabul-testleri]]: Dört senaryo, iki ayrı oturumun Playwright'ta kurulması, yarışın oluşturulması, uygulamanın testte yeniden başlatılması, trace
