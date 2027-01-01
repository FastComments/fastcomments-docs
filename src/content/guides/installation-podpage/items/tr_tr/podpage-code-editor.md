Podpage'nin görsel editörü, sayfa kaydedildiğinde elle yazılmış HTML'i yeniden yazabilir. Podpage, `<>` kaynak görünümünü gömülmeler ve küçük kod parçacıkları için uygun olarak tanımlar ve HTML'in tam olarak yazıldığı gibi kalması gereken sayfalar için bir kod editörü sağlar.

Widget, sayfa düzenlendikten sonra görünmeyi bıraktıysa, görsel editör FastComments kodunu değiştirmiş olabilir. Bunu önlemek için sayfayı kod editörüne geçirin:

1. Podpage panelinde `Pages` bölümüne gidin, özel sayfayı açın ve `Edit Page` düğmesine tıklayın.
2. Editörün üst kısmındaki `Switch to the code editor` düğmesine tıklayın. Podpage sayfayı kaydeder ve kod editöründe yeniden açar.
3. FastComments kodunun eksiksiz olduğunu kontrol edin ve eksikse tekrar yapıştırın.
4. `Save` düğmesine tıklayın.

Görsel editöre geri dönmek, sayfa ilk kez kaydedildiğinde sayfanın HTML'inin bazı bölümlerini yeniden yazmasına veya kaldırmasına neden olabilir.

#### Canvas Sayfaları

`Page Style` özelliği `Canvas` olarak ayarlanmış özel bir sayfada içerik sütunu bulunmaz, bu nedenle widget sayfanın tüm genişliğini kaplar. Podpage sayfaları Bootstrap 4 yükler, böylece FastComments kodu `container` sınıfına sahip bir öğenin içine yerleştirilerek widget'a standart içerik genişliği verilebilir:

[inline-code-attrs-start title = 'Canvas Sayfası için Container'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- FastComments kodunu buraya yapıştırın -->
</div>
[inline-code-end]