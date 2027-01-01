Das Kommentare-Template gibt für jede Seite eine andere `urlId` aus. Wenn es in einem gecachten Template-Fragment enthalten ist, muss der Cache-Schlüssel die Seite identifizieren. Andernfalls wird das für eine Seite gecachte Fragment auch auf anderen Seiten ausgegeben, und diese Seiten zeigen die Kommentare der ersten Seite.

Wagtails `{% wagtailpagecache %}`-Tag bezieht die Seite und die Site in den Cache-Schlüssel ein:

[inline-code-attrs-start title = 'Gecachtes Fragment mit Kommentaren'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

Bei `{% wagtailcache %}` übergibt man die Seiten-ID als zusätzliches Argument, zum Beispiel `{% wagtailcache 500 comments page.pk %}`.

Beide Wagtail-Tags überspringen den Cache in der Vorschau. Djangos eigenes `{% cache %}`-Tag tut dies nicht, sodass eine Vorschau ein Fragment ohne das Widget speichern kann, das dann auf der veröffentlichten Seite ausgegeben wird. Verwenden Sie eines der Wagtail-Tags für Fragmente, die das Kommentare-Template enthalten, oder platzieren Sie die `{% include %}`-Zeile außerhalb des gecachten Fragments.

Die Kommentare werden vom Browser von FastComments geladen, sodass gecachte Seiten und Fragmente neue Kommentare anzeigen, ohne geleert werden zu müssen.