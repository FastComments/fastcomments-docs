2. Adımdaki şablon, `comments` özelliğinin `true` olduğu sayfalarda widget'ı gösterir.

#### Tek Sayfa

Sayfanın Markdown dosyasının en üstündeki front matter'a `comments: true` ekleyin:

[inline-code-attrs-start title = 'Sayfa Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Bir Klasördeki Tüm Sayfalar

meta eklentisi, bir klasördeki ve alt klasörlerindeki her sayfaya front matter uygular. Material for MkDocs 9.6.0 ve sonraki sürümlerle birlikte gelir. `mkdocs.yml` dosyasında etkinleştirin:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs, `plugins` ayarı yokluğunda `search` eklentisini varsayılan olarak etkinleştirir, bu nedenle arama çubuğunu korumak için `search`'ü açıkça listeleyin.

Klasörde `.meta.yml` adında bir dosya oluşturun, örneğin `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Klasördeki tek bir sayfa için yorumları kapatmak için, o sayfanın front matter'ında `comments: false` ayarlayın.

#### Tüm Sayfalar

Meta eklentisi olmadan her sayfada yorumları göstermek için, `overrides/partials/comments.html` dosyasının ilk satırını aşağıdakiyle değiştirin:

[inline-code-attrs-start title = 'Tüm Sayfalar için Koşul'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Front matter'larında `comments: false` ayarlayan sayfalar widget'ı göstermez. Blog eklentisi tarafından oluşturulan yazı listeleme sayfaları, comments partial'ını içermeyen bir şablon kullanır, bu nedenle widget blog yazılarında görünür, listelerde görünmez.

#### Siteyi Önizleyin

Yerel sunucuyu `mkdocs serve` ile başlatın ve yorumların etkinleştirildiği bir sayfayı açın. Widget, sayfa içeriğinin altında görünür.

Yerel önizleme ve yayınlanmış site, bir sayfa için aynı `urlId` değerini kullanır, böylece önizlemede gönderilen yorumlar yayınlanmış sayfanın thread'ine eklenir.