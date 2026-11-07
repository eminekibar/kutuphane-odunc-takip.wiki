# 12 - BorrowForm Bileşeni

İlgili issue: #12 · PR: #35

Bu sayfada kullanıcının ödünç almak için ad soyad ve e-posta girdiği `BorrowForm` bileşenini anlatıyoruz. Dosyalar `KutuphaneOdunc/Components/BorrowForm.razor` ve `BorrowForm.razor.css`. Formu kitap ayrıntı sayfası (#15) kullanacak. Kullanıcı "Ödünç Al" butonuna basınca form açılacak.

Ödevin form için istedikleri:
- `EditForm`, `DataAnnotationsValidator` ve `ValidationMessage` kullanılması
- Ad soyad ve e-postanın zorunlu olması
- `[Required]`, `[EmailAddress]` ve `[StringLength]` doğrulamaları

Değerlendirmede bu bölüm 15 puan.

## Doğrulama kuralları nerede?

Kurallar formun içinde değil, #5'te yazılan `BorrowFormModel` sınıfında duruyor:

```csharp
public class BorrowFormModel
{
    [Required(ErrorMessage = "Ad soyad zorunludur.")]
    [StringLength(60, MinimumLength = 3, ErrorMessage = "Ad soyad 3 ile 60 karakter arasında olmalıdır.")]
    public string FullName { get; set; } = "";

    [Required(ErrorMessage = "E-posta zorunludur.")]
    [EmailAddress(ErrorMessage = "Geçerli bir e-posta adresi girin.")]
    public string Email { get; set; } = "";
}
```

`[Required]`, `[StringLength]` ve `[EmailAddress]` **DataAnnotations** öznitelikleri. Bir özelliğin hangi kurallara uyması gerektiğini, özelliğin hemen üstünde tarif ediyorlar. Form bu kuralları kendisi yazmıyor, modelden okuyor. Böylece kurallar tek yerde duruyor ve formdan bağımsız olarak #5'teki testlerle de kontrol ediliyor.

## Form

```razor
<EditForm Model="model" OnValidSubmit="SubmitAsync" class="borrow-form" novalidate>
    <DataAnnotationsValidator />

    <h2 class="form-title">Ödünç alma bilgileri</h2>

    <div class="field">
        <label for="borrow-fullname">Ad soyad</label>
        <InputText id="borrow-fullname" class="form-control" autocomplete="name" @bind-Value="model.FullName" />
        <ValidationMessage For="() => model.FullName" />
    </div>

    <div class="field">
        <label for="borrow-email">E-posta</label>
        <InputText id="borrow-email" type="email" class="form-control" autocomplete="email" @bind-Value="model.Email" />
        <ValidationMessage For="() => model.Email" />
    </div>

    <p class="note">Teslim süresi ödünç alma tarihinden itibaren 14 gündür.</p>

    <div class="buttons">
        <button type="submit" class="btn btn-primary">Ödünç Al</button>
        <button type="button" class="btn btn-outline-secondary" @onclick="OnCancel">Vazgeç</button>
    </div>
</EditForm>
```

Formdaki parçalar:

- **`EditForm`**: Blazor'un form bileşeni. HTML'de bir `<form>` üretiyor ve formun durumunu (hangi alan değişti, hangisinde hata var) bir `EditContext` nesnesinde tutuyor.
  - `Model="model"`: Formun hangi nesneyle çalıştığını söylüyor.
- **`DataAnnotationsValidator`**: Ekranda görünmeyen bir bileşen. `EditForm`'a "modeldeki DataAnnotations özniteliklerine göre doğrula" diyor. Bu satır olmasa `[Required]` gibi kurallar hiç kontrol edilmez.
- **`InputText`**: Blazor'un metin kutusu bileşeni. HTML'de bir `<input>` üretiyor.
  - `@bind-Value="model.FullName"`: Kutuyu modelin özelliğine iki yönlü bağlıyor. Kullanıcı yazınca `model.FullName` güncelleniyor.
  - Normal `<input>` yerine `InputText` kullanılmasının sebebi şu: `EditForm`'un doğrulama sistemiyle konuşuyor. Alan değişince doğrulama çalışıyor ve hatalı alana kendiliğinden `invalid` sınıfıyla `aria-invalid="true"` niteliğini ekliyor.
- **`ValidationMessage`**: `For` ile verilen alanın hata mesajını gösteriyor. `For="() => model.FullName"` bir **lambda ifadesi**. Blazor buradan hangi özelliğin kastedildiğini anlıyor. Hata yoksa hiçbir şey göstermiyor.
- **`OnValidSubmit="SubmitAsync"`**: Form gönderildiğinde önce bütün kurallar kontrol ediliyor. `SubmitAsync` **sadece hepsi geçerse** çağrılıyor. Bir alan hatalıysa form gönderilmiyor, hatalar alanların altında görünüyor.
- **`autocomplete="name"` / `"email"`**: Tarayıcıya bu alanların ne olduğunu söylüyor. Kullanıcının kayıtlı adı ve e-postası tek tıkla doldurulabiliyor.
- **`type="email"`**: Telefonlarda `@` işaretli klavye açılıyor.
- **`novalidate`**: Tarayıcının kendi form doğrulamasını kapatıyor. `type="email"` yüzünden tarayıcı, hatalı e-postada kendi dilinde (çoğu zaman İngilizce) bir baloncuk gösterirdi ve bizim Türkçe mesajımız hiç görünmezdi. Doğrulamayı sadece Blazor yapıyor. `EditForm`'a yazılan ve kendisinin tanımadığı nitelikler, ürettiği `<form>` etiketine aynen aktarılıyor.
- **Teslim süresi notu**: Kullanıcı formu göndermeden önce kitabı ne kadar süreyle alacağını görüyor.

## Parametreler

```csharp
[Parameter]
public EventCallback<BorrowFormModel> OnSubmit { get; set; }

[Parameter]
public EventCallback OnCancel { get; set; }

private readonly BorrowFormModel model = new();

private Task SubmitAsync() => OnSubmit.InvokeAsync(model);
```

- **`OnSubmit`**: Form geçerli şekilde gönderilince, girilen bilgileri taşıyan `BorrowFormModel` nesnesiyle çağrılıyor. Formun kendisi ödünç kaydı oluşturmuyor. Bu işi onu kullanan sayfa `LibraryState.BorrowAsync` ile yapacak (#15). Form sadece bilgiyi toplayıp doğruluyor. Bu sayede `LibraryState`'ten bağımsız olarak test edilebiliyor.
- **`OnCancel`**: "Vazgeç" butonuna basılınca çağrılıyor. Sayfa formu kapatacak.
- **`model`**: Formun kendi içinde tuttuğu, başlangıçta boş bir `BorrowFormModel`. `readonly` olması bu değişkene başka bir nesne atanamayacağı anlamına geliyor. Nesnenin içindeki alanlar yine değişebiliyor, kullanıcı yazdıkça doluyor.

"Vazgeç" butonu `type="button"`. Bir formun içindeki butonun varsayılan tipi `submit`. Tip yazılmasaydı "Vazgeç" de formu göndermeye çalışırdı.

## Tasarım (scoped CSS)

`BorrowForm.razor.css`:

```css
.field ::deep .form-control:focus {
    border-color: var(--renk-ana);
    box-shadow: 0 0 0 0.2rem rgba(30, 77, 140, 0.25);
}

.field ::deep .form-control.invalid {
    border-color: var(--renk-tehlike);
    outline: none;
}

.field ::deep .validation-message {
    margin-top: 0.25rem;
    font-size: 0.85rem;
    color: var(--renk-tehlike);
}
```

- **`::deep` kullanımı**: `<input>` ve hata mesajı bizim bileşenimizin değil, `InputText` ve `ValidationMessage` bileşenlerinin ürettiği elemanlar. Scoped CSS normalde onlara ulaşamıyor. `::deep`, kuralın `.field` içindeki bu alt bileşen elemanlarına da uygulanmasını sağlıyor.
- **Odaklanılan alan**: Etrafında lacivert bir halka çıkıyor. Klavyeyle gezen kullanıcı hangi alanda olduğunu görüyor.
- **Hatalı alan**: Kenarlığı kırmızı oluyor ve altındaki mesaj kırmızı yazılıyor. #9'da `app.css`'te `.invalid` için genel bir dış çizgi (outline) tanımlanmıştı. Burada onun yerine kenarlığın rengi değiştirildi, çift çizgi görünmesin diye `outline: none` verildi.
- **Telefon**: Ekran 576 pikselden darsa iki buton tam genişlikte, alt alta duruyor. Parmakla basmak kolaylaşıyor.
- **Etiketler**: Her alanın bir `<label for="...">`'ı var ve `for` değeri alanın `id`'siyle aynı. Ekran okuyucu alana gelince etiketi okuyor, etikete tıklanınca da imleç alana geçiyor.

## Testler

`KutuphaneOdunc.Tests/Components/BorrowFormTests.cs` dosyasında 8 bUnit testi var. Issue'daki dört testin yanına dört test daha eklendi.

Formu doldurup göndermek bUnit'te şöyle yapılıyor:

```csharp
BorrowFormModel? gelen = null;
var cut = Render<BorrowForm>(p => p.Add(x => x.OnSubmit, (BorrowFormModel m) => gelen = m));

cut.Find("#borrow-fullname").Change("Ayşe Yılmaz");
cut.Find("#borrow-email").Change("ayse@ornek.com");
cut.Find("form").Submit();

Assert.Equal("Ayşe Yılmaz", gelen!.FullName);
Assert.Equal("ayse@ornek.com", gelen.Email);
```

- **`.Change("...")`**: Kutuya yazıp çıkmayı taklit ediyor. `InputText` değeri `onchange` olayında modele aktarıyor.
- **`.Submit()`**: Formu göndermeyi taklit ediyor. Doğrulama gerçek uygulamadaki gibi çalışıyor.

| Test | Ne kontrol ediyor |
|---|---|
| `Bos_form_gonderilince_hata_mesajlari_gorunmeli_ve_OnSubmit_cagrilmamali` | Boş formda iki "zorunludur" mesajı çıkıyor ve olay çağrılmıyor |
| `Hatali_e_posta_icin_mesaj_gorunmeli` | "ayse" gibi bir e-postada sadece "Geçerli bir e-posta adresi girin." çıkıyor, olay çağrılmıyor |
| `Kisa_ad_icin_mesaj_gorunmeli` | 2 harflik adda uzunluk mesajı (`[StringLength]`) |
| `Hatali_alan_invalid_olarak_isaretlenmeli` | Hatalı alanda `invalid` sınıfı ve `aria-invalid="true"` var |
| `Gecerli_form_OnSubmit_i_girilen_bilgilerle_cagirmali` | Geçerli formda olay girilen ad ve e-postayla çağrılıyor, hata mesajı yok |
| `Vazgec_butonu_OnCancel_i_cagirmali` | "Vazgeç" butonu iptal olayını çağırıyor |
| `Her_alanin_etiketi_olmali` (2 kez) | İki alanın da doğru `label`'ı var. `[Theory]` ile her alan için ayrı çalışıyor |

```powershell
dotnet test
```

```
Başarılı!  - Başarısız:     0, Başarılı:   119, Atlanan:     0, Toplam:   119
```
