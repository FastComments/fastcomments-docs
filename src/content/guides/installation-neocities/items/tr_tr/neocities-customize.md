Stil ve widget seçenekleri [Özelleştirme Dokümantasyonu](/guide-customizations-and-configuration.html) bölümünde açıklanmıştır.

Kodda ayarlanan seçenekler `window.FastCommentsUI` öğesine geçirilen nesneye girer. Kod gerektirmeyen seçenekler [Widget Özelleştirme Arayüzü](https://fastcomments.com/auth/my-account/customize-widget) üzerinden ayarlanabilir.

## Koyu Arka Planlar

Widget, koyu sayfa arka planını algılar ve açık renkli metne geçer. Algılama sitenin tasarımıyla eşleşmezse, kodda `hasDarkBackground` değerini ayarlayın. Bkz. [Koyu Arka Planları Destekleme](/guide-customizations-and-configuration.html#has-dark-background).

## Özel CSS

Widget bir iframe içinde render edildiğinden, Neocities sitesinin CSS dosyaları ona uygulanmaz. Widget için stilleri Widget Özelleştirme Arayüzü'ndeki `Custom CSS` bölümüne ekleyin veya `customCSS` seçeneğiyle geçirin. Bkz. [Özel Stillandırma](/guide-customizations-and-configuration.html#custom-css).

Widget'ın varsayılan stillerini kaldırmak ve onu boş bir temelden stillandırmak için bkz. [Tüm Varsayılan Stilleri Devre Dışı Bırakma](/guide-customizations-and-configuration.html#no-styles).