# 52 - Ödünç Formu Kart Görünümü (Hata)

İlgili issue: #52 · PR: #53

#18'deki uçtan uca test sırasında bulunan bir tasarım hatasını ve düzeltmesini anlatıyoruz.

## Hata

Kitap detay sayfasında "Ödünç Al"a basınca açılan form, #12'de tasarlandığı gibi beyaz bir kartın içinde ve en fazla 520 piksel genişlikte görünmeliydi. Bunun yerine gri zeminin üzerinde, kenarlıksız ve sayfa genişliğinde görünüyordu. Formun içindeki alanlar, kırmızı hata kenarlıkları ve mesajlar ise doğru görünüyordu.

## Sebep

`BorrowForm.razor`'da kartın sınıfı doğrudan `EditForm` bileşenine verilmişti:

```razor
<EditForm Model="model" OnValidSubmit="SubmitAsync" class="borrow-form" novalidate>
```

Sorunun kaynağı scoped CSS'in çalışma şekli. Blazor derleme sırasında bir bileşenin **kendi yazdığı** HTML elemanlarına o bileşene özel bir nitelik ekliyor, örneğin `b-x7k2m`. `BorrowForm.razor.css`'teki kurallar da buna göre yeniden yazılıyor:

```css
/* yazdığımız */
.borrow-form { background-color: #FFFFFF; ... }

/* derlemeden sonra */
.borrow-form[b-x7k2m] { background-color: #FFFFFF; ... }
```

Ama `<form>` etiketini `BorrowForm` yazmıyor, `EditForm` bileşeni üretiyor. `class="borrow-form"` niteliği `EditForm` tarafından `<form>`'a aktarılıyor, fakat `BorrowForm`'un `b-x7k2m` niteliği aktarılmıyor. Sonuç olarak sayfada `<form class="borrow-form">` vardı ama `.borrow-form[b-x7k2m]` kuralına uymuyordu ve kart stilleri hiç uygulanmıyordu.

Formun içindeki `.field`, `.note` ve `.buttons` elemanlarını ise `BorrowForm`'un kendisi yazıyor. Bu yüzden onlar niteliği alıyor ve stilleri çalışıyordu. Alt bileşenlerin ürettiği `<input>` ve hata mesajları da zaten `::deep` ile stilleniyordu.

Projenin geri kalanında aynı durumu aradık. Başka bir bileşene `class` verilen tek yer menüdeki `NavLink`'ler. Onlar da `::deep` ile stilleniyor ve doğru çalışıyor.

## Düzeltme

`EditForm`, `BorrowForm`'un kendi yazdığı bir `<div>`'in içine alındı ve sınıf bu `<div>`'e verildi:

```razor
@* class EditForm'a değil kapsayıcı div'e veriliyor: <form> etiketini EditForm ürettiği için
   BorrowForm'un scoped CSS niteliğini almıyor, .borrow-form kuralı ona uygulanmıyordu. *@
<div class="borrow-form">
    <EditForm Model="model" OnValidSubmit="SubmitAsync" novalidate>
        ...
    </EditForm>
</div>
```

CSS dosyasında hiçbir değişiklik gerekmedi. `<div>`, `BorrowForm`'un kendi elemanı olduğu için `b-x7k2m` niteliğini alıyor ve `.borrow-form` kuralı ona uygulanıyor. Dosyanın başına sebebini açıklayan bir yorum eklendi. Böylece ileride biri "bu `div` gereksiz" deyip silmiyor.

## Etkilenen test

Düzeltmeden sonra `dotnet test` bir testi başarısız gösterdi:

```
KutuphaneOdunc.Tests.Pages.BookDetailPageTests.Odunc_Al_a_tiklaninca_form_acilmali [FAIL]
Bunit.ElementNotFoundException : No elements were found that matches the selector 'form.borrow-form'
```

Test, formu `form.borrow-form` seçicisiyle arıyordu: "`borrow-form` sınıfı olan bir `<form>`". Sınıf artık `<div>`'de olduğu için böyle bir eleman yoktu. Seçici yeni yapıya göre güncellendi:

```diff
-        Assert.NotNull(cut.Find("form.borrow-form"));
+        Assert.NotNull(cut.Find(".borrow-form form"));
```

`.borrow-form form`: "`borrow-form` sınıflı elemanın içindeki form". Testin kontrol ettiği şey aynı kaldı: "Ödünç Al'a tıklanınca form açılıyor mu?". Sadece formu bulma yolu değişti.

Bir bileşenin HTML yapısı değişince ona bakan testlerin de güncellenmesi gerekebiliyor. Böyle durumlarda test, kontrol ettiği davranış değişmeden, yeni yapıya uyarlanıyor.

## Tekrar etmemesi için

bUnit testleri CSS uygulamadığı için bu hatayı yakalayamazdı. #18'deki uçtan uca testlere formun görünümünü gerçek tarayıcıda kontrol eden bir test eklendi:

```csharp
[Fact]
public async Task Form_beyaz_kart_icinde_ve_dar_gorunmeli()
{
    await FormuAcAsync("B001");

    var kart = Page.Locator(".borrow-form");
    var kutu = await kart.BoundingBoxAsync();
    var zemin = await kart.EvaluateAsync<string>("e => getComputedStyle(e).backgroundColor");

    Assert.NotNull(kutu);
    Assert.True(kutu!.Width <= 560, $"Form genişliği {kutu.Width}px, en fazla 520px olmalı.");
    Assert.Equal("rgb(255, 255, 255)", zemin);
}
```

- **`BoundingBoxAsync`**: Elemanın ekrandaki konumunu ve boyutunu veriyor.
- **`getComputedStyle`**: Tarayıcının elemana gerçekten uyguladığı stili veriyor.

Bu test, eski kodla formun genişliği sayfa genişliğine yakın ve zemini saydam olduğu için başarısız olurdu. Düzeltmeden sonra geçiyor.
