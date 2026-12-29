Stil ve widget seçenekleri [Özelleştirme Dokümantasyonu](/guide-customizations-and-configuration.html) bölümünde açıklanmıştır.

Kod ile ayarlanan seçenekler, Smart Snippet içinde `tenantId` yanındaki `window.fcConfigs` nesnesine girilir. Kod gerektirmeyen seçenekler, snippet'i düzenlemeden [Widget Özelleştirme Arayüzü](https://fastcomments.com/auth/my-account/customize-widget) üzerinden ayarlanabilir.

## Koyu Arka Planlar

Widget, koyu sayfa arka planını algılar ve açık renkli metne geçer. Algılama, blogun tasarımıyla eşleşmiyorsa kodda `hasDarkBackground` değerini ayarlayın. Bkz. [Koyu Arka Planları Destekleme](/guide-customizations-and-configuration.html#has-dark-background).

## Özel CSS

Widget bir iframe içinde render edildiğinden, DropInBlog'daki blog tasarım ayarları ve web sitenizin CSS'i widget'a uygulanmaz. Widget için stilleri Widget Özelleştirme Arayüzü'ndeki `Custom CSS` altına ekleyin veya `customCSS` seçeneği ile iletin. Bkz. [Özel Stillendirme](/guide-customizations-and-configuration.html#custom-css).