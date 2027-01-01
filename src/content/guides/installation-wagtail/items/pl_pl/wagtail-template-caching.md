Szablon komentarzy generuje inny `urlId` dla każdej strony. Jeśli jest on dołączony wewnątrz fragmentu szablonu przechowywanego w cache, klucz cache musi identyfikować stronę. W przeciwnym razie fragment zapisany w cache dla jednej strony jest również wyświetlany na innych stronach, a te strony pokazują komentarze z pierwszej strony.

Tag Wagtail `{% wagtailpagecache %}` uwzględnia stronę i witrynę w kluczu cache:

[inline-code-attrs-start title = 'Fragment w cache z komentarzami'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

W przypadku `{% wagtailcache %}`, przekaż identyfikator strony jako dodatkowy argument, na przykład `{% wagtailcache 500 comments page.pk %}`.

Oba tagi Wagtail pomijają cache w podglądach. Wbudowany tag Django `{% cache %}` tego nie robi, więc podgląd może zapisać w cache fragment bez widżetu, który zostanie następnie wyświetlony na opublikowanej stronie. Użyj jednego z tagów Wagtail dla fragmentów zawierających szablon komentarzy albo umieść linię `{% include %}` poza fragmentem przechowywanym w cache.

Komentarze są ładowane przez przeglądarkę z FastComments, więc strony i fragmenty w cache pokazują nowe komentarze bez konieczności ich czyszczenia.