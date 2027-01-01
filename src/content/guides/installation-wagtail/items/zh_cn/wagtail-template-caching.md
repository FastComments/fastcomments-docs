评论模板会为每个页面输出不同的 `urlId`。如果它被包含在缓存的模板片段中，缓存键必须能够标识页面。否则，为一个页面缓存的片段也会输出到其他页面上，导致这些页面显示第一个页面的评论。

Wagtail 的 `{% wagtailpagecache %}` 标签会将页面和站点包含在缓存键中：

[inline-code-attrs-start title = '包含评论的缓存片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

使用 `{% wagtailcache %}` 时，请将页面 ID 作为附加参数传入，例如 `{% wagtailcache 500 comments page.pk %}`。

这两个 Wagtail 标签在预览时都会跳过缓存。Django 自带的 `{% cache %}` 标签则不会，因此预览可能会存储一个不包含该组件的片段，随后该片段会被输出到已发布的页面上。对于包含评论模板的片段，请使用其中一个 Wagtail 标签，或者将 `{% include %}` 行放在缓存片段之外。

评论由浏览器从 FastComments 加载，因此缓存的页面和片段无需清除即可显示新评论。