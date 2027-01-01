Bu adımlar Softr Classic uygulamaları için geçerlidir.

1. Uygulamayı Softr Studio'da açın ve yorumların olması gereken sayfaya gidin.
2. Bir blok ekleyin ve `Static`, ardından `Custom code` seçeneğini seçin.
3. Blok ayarlarını açın ve aşağıdaki kodu yapıştırın:

[code-example-start config = {}; title = 'FastComments Softr Kodu'; code-example-end]

FastComments'a giriş yaptıysanız, yukarıdaki snippet sizin tenant ID'nizi içerir. Snippet içindeki tenant ID `demo` ise, giriş yapın ve bu sayfayı yeniden yükleyin veya `demo` yerine kendi tenant ID'nizi yazın.

Sayfayı kontrol etmek için `Preview` seçeneğine tıklayın, ardından uygulamayı yayınlayın.

Widget, yorum dizisini sayfa URL'sine göre tanımlar, bu nedenle aynı kod birden fazla statik sayfaya eklenebilir ve her sayfanın kendi yorum dizisi olur. Item Details bloğu içeren bir sayfa için bunun yerine [item details](#softr-item-details) kodunu kullanın.