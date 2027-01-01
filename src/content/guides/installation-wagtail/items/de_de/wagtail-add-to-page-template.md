Wagtail rendert jeden Seitentyp mit einem Template, das nach dem Seitenmodell benannt ist. Ein `BlogPage`-Modell in einer App namens `blog` verwendet `blog/templates/blog/blog_page.html`, es sei denn, das Modell legt ein anderes `template` fest.

Öffnen Sie das Template des Seitentyps, der Kommentare haben soll, und binden Sie das Kommentare-Template an der Stelle ein, an der die Kommentare erscheinen sollen:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}
{% load wagtailcore_tags %}

{% block content %}
    <h1>{{ page.title }}</h1>

    {{ page.body|richtext }}

    {% include "includes/fastcomments.html" %}
{% endblock %}
[inline-code-end]

Der Rest dieses Templates ist ein Beispiel. Behalten Sie Ihr eigenes Markup bei und fügen Sie nur die `{% include %}`-Zeile hinzu. Die Zeile muss sich innerhalb eines `{% block %}` befinden, da Django Inhalte, die sich außerhalb eines Blocks befinden, in einem Template, das ein anderes Template erweitert, nicht ausgibt.

Wiederholen Sie diesen Schritt für jeden Seitentyp, der Kommentare haben soll. Binden Sie das Template einmal pro Seite ein.

Das eingebundene Template liest die Variablen `page` und `request` aus dem Seiten-Template. Wagtail stellt `page` in jedem Seiten-Template bereit. Die Variable `request` erfordert den Context Processor `django.template.context_processors.request`, der in Projekten, die mit `wagtail start` erstellt wurden, aktiviert ist.

Deployen Sie die Template-Änderungen und öffnen Sie eine veröffentlichte Seite. Das Kommentar-Widget erscheint an der Stelle, an der das Template eingebunden wurde.