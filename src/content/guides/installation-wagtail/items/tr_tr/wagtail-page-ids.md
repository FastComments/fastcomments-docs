Yorum dizisi, Wagtail sayfa kimliği ile tanımlanır, bu nedenle dizi sayfa kaydını takip eder.

- Bir sayfayı taşımak veya slug'ını değiştirmek, kimliğini korur. Sayfa yorumlarını korur.
- Bir sayfayı kopyalamak, yeni bir kimliğe sahip yeni bir sayfa oluşturur. Kopya boş bir diziyle başlar ve orijinal sayfa yorumlarını korur.
- Bir sayfanın takma adı (alias), kendi kimliğine sahip ayrı bir sayfadır. Kendi dizisine sahiptir.

#### Çevrilmiş Sayfalar

Wagtail'de bir sayfanın her çevirisi, kendi kimliğine sahip ayrı bir sayfadır. Bu nedenle varsayılan olarak her çevirinin kendi yorum dizisi vardır.

Aynı sayfanın çevirileri aynı `translation_key` değerini, yani bir UUID'yi paylaşır. Wagtail'in `simple_translation` modülü, bir sayfayı başka bir dile kopyalarken bu değeri korur. Bir sayfanın tüm çevirilerinde tek bir yorum dizisi göstermek için, `includes/fastcomments.html` içinde `urlId` olarak çeviri anahtarını kullanın:

[inline-code-attrs-start title = 'Tüm Çeviriler İçin Tek Dizi'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

Wagtail, sayfa gezgininde bir sayfa kopyalandığında sayfaya yeni bir `translation_key` verir, böylece kopya yine kendi dizisine sahip olur.

Bu değeri, sitede yorumlar oluşmadan önce seçin. Canlı bir sitede `urlId` değerini değiştirmek, her sayfanın farklı bir dizi yüklemesine neden olur ve mevcut dizilerdeki yorumlar artık gösterilmez.