Yorumlar şablonu her sayfa için farklı bir `urlId` üretir. Bu şablon önbelleğe alınmış bir şablon parçasının içinde yer alıyorsa, önbellek anahtarı sayfayı tanımlamalıdır. Aksi halde, bir sayfa için önbelleğe alınan parça diğer sayfalarda da çıktı olarak verilir ve bu sayfalar ilk sayfanın yorumlarını gösterir.

Wagtail'in `{% wagtailpagecache %}` etiketi önbellek anahtarına sayfayı ve siteyi dahil eder:

[inline-code-attrs-start title = 'Yorumlarla Önbelleğe Alınmış Parça'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

`{% wagtailcache %}` ile, sayfa kimliğini ek bir argüman olarak iletin, örneğin `{% wagtailcache 500 comments page.pk %}`.

Her iki Wagtail etiketi de önizlemelerde önbelleği atlar. Django'nun kendi `{% cache %}` etiketi atlamaz, bu nedenle bir önizleme, widget olmadan bir parça depolayabilir ve bu parça daha sonra yayınlanmış sayfada çıktı olarak verilir. Yorumlar şablonunu içeren parçalar için Wagtail etiketlerinden birini kullanın veya `{% include %}` satırını önbelleğe alınmış parçanın dışına yerleştirin.

Yorumlar tarayıcı tarafından FastComments'ten yüklendiği için, önbelleğe alınmış sayfalar ve parçalar temizlenmeden yeni yorumları gösterir.