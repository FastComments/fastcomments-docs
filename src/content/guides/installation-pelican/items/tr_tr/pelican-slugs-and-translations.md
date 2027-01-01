Şablon, makalenin slug değerini yorum dizisinin [urlId](/guide-customizations-and-configuration.html#url-id) değeri olarak kullanır. Makalenin tarihi veya kategorisi değiştiğinde ya da `ARTICLE_URL` ayarını değiştirdiğinizde dizi makaleye bağlı kalır.

#### Slug Değiştirme

Varsayılan olarak, Pelican bir makale slug belirlemediğinde slug'ı başlıktan üretir. Başlığı değiştirmek slug'ı da değiştirir ve makale yeni, boş bir yorum dizisi yükler. Slug'ı sabit tutmak için makalenin meta verilerinde `Slug` alanını ayarlayın:

[inline-code-attrs-start title = 'Sabit Slug\'lı Makale'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Önceki bir slug altında gönderilen yorumlar o slug altında saklanır.

#### Çevrilmiş Makaleler

Pelican, aynı slug'a ve farklı `lang` değerlerine sahip makaleleri birbirinin çevirisi olarak değerlendirir. Çeviriler aynı slug'ı paylaştığı için, bir makalenin tüm dil sürümleri aynı yorum dizisini gösterir.

Her dile kendi yorum dizisini vermek için `theme_overrides/article.html` içindeki `urlId` satırını aşağıdakiyle değiştirin:

[inline-code-attrs-start title = 'Dil Başına Bir Yorum Dizisi'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Bu kararı site yorumları almaya başlamadan önce verin. `urlId` biçimini daha sonra değiştirmek, makaleleri mevcut yorum dizilerinden koparır.

`ARTICLE_TRANSLATION_ID` değerini `slug` dışında bir alana ayarlarsanız, çeviriler farklı slug'lara sahip olabilir ve her slug kendi yorum dizisine sahip olur.