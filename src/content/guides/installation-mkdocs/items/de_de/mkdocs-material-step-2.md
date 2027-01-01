Material for MkDocs enthält die Vorlage `partials/comments.html` am Ende des Seiteninhalts. Die eigene Version dieser Datei im Theme ist leer.

Kopiere den folgenden Code in `overrides/partials/comments.html`:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

Die Vorlage gibt eine Überschrift aus, die vom Theme in die Sprache der Website übersetzt wird, sowie einen leeren Container. Das `data-page`-Attribut des Containers enthält die Werte für die aktuelle Seite:

- `urlId` identifiziert den Kommentar-Thread der Seite. Es ist der Pfad der Seite innerhalb der Website, z. B. `/guide/install/` oder `/` für die Startseite. Eine Seite kann über `comments_id` einen anderen Wert festlegen, wie in [Verschieben oder Umbenennen von Seiten](#mkdocs-moving-pages) beschrieben.
- `url` ist die vollständige URL der Seite, generiert aus `site_url`.
- `pageTitle` ist der Titel, der für die Seite in den Moderationswerkzeugen angezeigt wird.

Der `tojson`-Filter maskiert die Werte, sodass Anführungszeichen in einem Titel das Markup nicht zerstören. Behalte die einfachen Anführungszeichen um den `data-page`-Wert bei, da das JSON doppelte Anführungszeichen enthält.

`page.url` enthält nicht den in `site_url` festgelegten Pfad. Wenn du mehrere Kopien der Dokumentation mit demselben FastComments-Konto veröffentlichst, z. B. einen Ordner pro Version, teilen sich Seiten mit demselben Pfad einen Thread. Um sie zu trennen, füge dem Wert ein Präfix hinzu, z. B. `"/v2/" ~ page.url`.