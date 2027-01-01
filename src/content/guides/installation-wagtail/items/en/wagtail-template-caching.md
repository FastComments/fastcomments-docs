The comments template outputs a different `urlId` for each page. If it is included inside a cached template fragment, the cache key must identify the page. Otherwise, the fragment cached for one page is also output on other pages, and those pages show the first page's comments.

Wagtail's `{% wagtailpagecache %}` tag includes the page and site in the cache key:

[inline-code-attrs-start title = 'Cached Fragment With Comments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

With `{% wagtailcache %}`, pass the page ID as an additional argument, for example `{% wagtailcache 500 comments page.pk %}`.

Both Wagtail tags skip the cache in previews. Django's own `{% cache %}` tag does not, so a preview can store a fragment without the widget, which is then output on the published page. Use one of the Wagtail tags for fragments that contain the comments template, or place the `{% include %}` line outside of the cached fragment.

The comments are loaded by the browser from FastComments, so cached pages and fragments show new comments without being cleared.
