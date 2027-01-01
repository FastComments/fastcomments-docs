Bir sayfanın yorum dizisi, [urlId](/guide-customizations-and-configuration.html#url-id) ile tanımlanır; bu kılavuzdaki şablonlar bunu sayfanın yolundan üretir. Bir sayfanın başlığını veya sitenin alan adını değiştirmek, yorum dizisini etkilemez.

Markdown dosyasını yeniden adlandırdığınızda veya taşıdığınızda ya da `use_directory_urls` ayarını değiştirdiğinizde yol değişir. Sayfa daha sonra yeni ve boş bir yorum dizisi yükler. Mevcut yorumlar önceki yol altında saklanır.

Bir sayfayı taşırken yorum dizisini korumak için, taşınan sayfanın front matter bölümündeki `comments_id` değerini önceki yoluna ayarlayın:

[inline-code-attrs-start title = 'Taşınan Bir Sayfanın Front Matter Bölümü'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

Değer, baştaki ve sondaki eğik çizgiler dahil olmak üzere önceki `urlId` ile tam olarak eşleşmelidir. `docs/guide/install.md` dosyasından oluşturulan bir sayfa için değer `/guide/install/` olur. `use_directory_urls` değeri `false` ise, değer `/guide/install.html` olur.

`comments_id`, bu kılavuzdaki şablonlar tarafından tanımlanan bir özelliktir ve bir MkDocs ayarı değildir. Aynı `comments_id` değerine sahip iki sayfa aynı yorum dizisini gösterir.