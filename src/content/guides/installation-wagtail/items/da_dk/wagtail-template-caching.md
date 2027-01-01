Kommentar-skabelonen udsender en anden `urlId` for hver side. Hvis den inkluderes i et cachet skabelonfragment, skal cache-nøglen identificere siden. Ellers vises det fragment, der er cachet for én side, også på andre sider, og disse sider viser den første sides kommentarer.

Wagtails `{% wagtailpagecache %}`-tag inkluderer siden og sitet i cache-nøglen:

[inline-code-attrs-start title = 'Cachet fragment med kommentarer'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

Med `{% wagtailcache %}` skal du sende side-ID'et som et ekstra argument, for eksempel `{% wagtailcache 500 comments page.pk %}`.

Begge Wagtail-tags springer cachen over i forhåndsvisninger. Djangos eget `{% cache %}`-tag gør ikke, så en forhåndsvisning kan gemme et fragment uden widgetten, som derefter vises på den publicerede side. Brug et af Wagtail-tags til fragmenter, der indeholder kommentar-skabelonen, eller placér `{% include %}`-linjen uden for det cachede fragment.

Kommentarerne indlæses af browseren fra FastComments, så cachede sider og fragmenter viser nye kommentarer uden at blive ryddet.