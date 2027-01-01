Pelican, özel meta verileri şablonlara sunar. Bu kılavuzdaki şablon, `comments` adlı bir meta veri alanını okur ve değeri `false` olduğunda bileşeni çıkarır.

Bir Markdown makalesinde, alanı dosyanın en üstündeki meta verilere ekleyin:

[inline-code-attrs-start title = 'Markdown Makalesi'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

Bir reStructuredText makalesinde, alan listesi sözdizimini kullanın:

[inline-code-attrs-start title = 'reStructuredText Makalesi'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Yorumları kapatmak, bileşeni makaleden kaldırır. Mevcut yorumlar silinmez ve alan kaldırılırsa yeniden görünür.

Yorumları varsayılan olarak kapalı bırakmak için, `pelicanconf.py` içindeki `DEFAULT_METADATA` içinde alanı ayarlayın ve yorum alması gereken her makaleye `Comments: true` ekleyin:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]