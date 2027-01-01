Die Themes `mkdocs` und `readthedocs` verfügen über keine Vorlage für Kommentare. Das Widget wird hinzugefügt, indem der `content`-Block in `main.html` erweitert wird.

Erstellen Sie im Stammordner Ihres Projekts (der Ordner, der `mkdocs.yml` enthält) einen Ordner namens `overrides`. Legen Sie diesen als `custom_dir` des Themes in `mkdocs.yml` fest:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Verwenden Sie für das Read-the-Docs-Theme `name: readthedocs`. Setzen Sie `site_url` auf die Adresse, unter der die Seite veröffentlicht wird, damit FastComments die vollständige URL jeder Seite erhält.

Erstellen Sie `overrides/main.html` mit dem folgenden Inhalt:

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

Ersetzen Sie `demo` durch Ihre Tenant-ID, die im [Code-Snippet in Ihrem FastComments-Konto](https://fastcomments.com/auth/my-account/get-acct-code) angezeigt wird.

`{{ super() }}` gibt den ursprünglichen Seiteninhalt des Themes aus, und das Widget wird danach platziert. Die Klassen `col-md-9 offset-md-3` richten das Widget an der Inhaltsspalte des `mkdocs`-Themes aus. Im `readthedocs`-Theme haben sie keine Wirkung.

Wenn `overrides/main.html` bereits existiert, fügen Sie den `content`-Block zur bestehenden Datei hinzu.

#### Auswahl der Seiten

Das Widget erscheint auf Seiten, die `comments: true` in ihrem Front Matter setzen:

[inline-code-attrs-start title = 'Page Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Um Kommentare auf jeder Seite anzuzeigen außer auf denen, die `comments: false` setzen, ändern Sie die Bedingung in `main.html`:

[inline-code-attrs-start title = 'Bedingung für alle Seiten'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Dunkelmodus

Das Widget erkennt einen dunklen Seitenhintergrund beim Laden der Seite. Wenn `user_color_mode_toggle` im `mkdocs`-Theme aktiviert ist und ein Besucher den Farbmodus ändert, ändert sich das Widget beim nächsten Laden der Seite. Um es sofort zu ändern, rufen Sie die `update`-Funktion des Widgets auf, wie in [Umschalten des Dunkelmodus](/guide-customizations-and-configuration.html#has-dark-background-toggle) beschrieben.