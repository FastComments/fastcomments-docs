Kopiere den folgenden Code in `theme_overrides/article.html`:

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

Ersetze `demo` durch deine Tenant-ID, die im [Code-Snippet in deinem FastComments-Konto](https://fastcomments.com/auth/my-account/get-acct-code) angezeigt wird.

Wenn sich dein Konto in der EU-Region befindet, ändere die Skript-Adresse zu `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` und füge `region: 'eu'` zum Konfigurationsobjekt hinzu.

Das Template funktioniert wie folgt:

- `{% extends "!theme/article.html" %}` erweitert das Artikel-Template des aktiven Themes. `{{ super() }}` gibt den ursprünglichen Artikel des Themes aus, und das Widget wird danach platziert.
- Die `{% if %}`-Bedingung lässt Entwürfe und Artikel aus, die [Kommentare deaktiviert](#pelican-disable-per-article) haben.
- `urlId` identifiziert den Kommentar-Thread des Artikels. Er ist auf den Slug des Artikels gesetzt. Siehe [Slugs und Übersetzungen](#pelican-slugs-and-translations).
- `url` ist die vollständige URL des Artikels, die FastComments für Links in Benachrichtigungs-E-Mails und auf der Moderationsseite verwendet. Sie ist nur enthalten, wenn `SITEURL` eine vollständige Adresse ist.
- Der `tojson`-Filter gibt jeden Wert als in Anführungszeichen gesetzten und escapten JavaScript-String aus, füge also keine Anführungszeichen darum hinzu.
- Die `body`-Klasse gibt dem Widget die Breite der Inhalts-Spalte im `notmyidea`-Theme.

#### Themes mit einer anderen Struktur

Der Code erfordert, dass das `article.html` des Themes einen Block namens `content` definiert, wie es bei den enthaltenen Themes `notmyidea` und `simple` der Fall ist. Wenn das Widget nicht erscheint, öffne das `article.html` des Themes und verwende den Namen des Blocks, der den Artikel enthält.

Wenn das Theme kein eigenes `article.html` hat, verwendet Pelican das aus dem `simple`-Theme. Ändere in diesem Fall die erste Zeile zu `{% extends "!simple/article.html" %}`.