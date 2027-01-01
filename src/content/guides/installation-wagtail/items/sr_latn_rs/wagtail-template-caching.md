Comments template ispisuje različit `urlId` za svaku stranicu. Ako je uključen unutar keširanog delka šablona, ključ keša mora da identifikuje stranicu. U suprotnom, fragment keširan za jednu stranicu ispisuje se i na drugim stranicama, i te stranice prikazuju komentare prve stranice.

Wagtail-ov `{% wagtailpagecache %}` tag uključuje stranicu i sajt u ključ keša:

[inline-code-attrs-start title = 'Keširan fragment sa komentarima'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

Sa `{% wagtailcache %}`, prosledite ID stranice kao dodatni argument, na primer `{% wagtailcache 500 comments page.pk %}`.

Oba Wagtail taga preskaču keš u pregledima. Django-ov sopstveni `{% cache %}` tag to ne čini, tako da pregled može da sačuva fragment bez vidžeta, koji se zatim ispisuje na objavljenoj stranici. Koristite jedan od Wagtail tagova za fragmente koji sadrže comments template, ili postavite `{% include %}` liniju van keširanog fragmenta.

Komentari se učitavaju u pregledaču sa FastComments, tako da keširane stranice i fragmenti prikazuju nove komentare bez čišćenja keša.