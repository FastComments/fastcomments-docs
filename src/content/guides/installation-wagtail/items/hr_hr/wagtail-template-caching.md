Predložak za komentare ispisuje različit `urlId` za svaku stranicu. Ako je uključen unutar predmemoriranog dijela predloška, ključ predmemorije mora identificirati stranicu. Inače se dio predmemoriran za jednu stranicu ispisuje i na drugim stranicama, a te stranice prikazuju komentare prve stranice.

Wagtailova oznaka `{% wagtailpagecache %}` uključuje stranicu i lokaciju u ključ predmemorije:

[inline-code-attrs-start title = 'Predmemorirani dio s komentarima'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

S `{% wagtailcache %}`, proslijedite ID stranice kao dodatni argument, na primjer `{% wagtailcache 500 comments page.pk %}`.

Obje Wagtail oznake preskaču predmemoriju u pretpregledima. Djangoova vlastita oznaka `{% cache %}` to ne čini, pa pretpregled može pohraniti dio bez widgeta, koji se zatim ispisuje na objavljenoj stranici. Koristite jednu od Wagtail oznaka za dijelove koji sadrže predložak za komentare, ili postavite redak `{% include %}` izvan predmemoriranog dijela.

Komentari se učitavaju u pregledniku s FastCommentsa, pa predmemorirane stranice i dijelovi prikazuju nove komentare bez čišćenja predmemorije.