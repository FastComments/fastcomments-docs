Ein boolesches Feld am Inhaltstyp ermöglicht es Redakteuren, Kommentare für einzelne Einträge zu deaktivieren. Das Frontend liest das Feld und rendert das Widget nur, wenn Kommentare aktiviert sind.

#### Feld im Content-Type Builder hinzufügen

Der Content-Type Builder ist nur verfügbar, wenn Strapi im Entwicklungsmodus läuft.

1. Öffnen Sie den Content-Type Builder und wählen Sie den Collection-Typ aus, z. B. Article.
2. Klicken Sie auf Add another field und wählen Sie Boolean.
3. Geben Sie `commentsEnabled` als Namen ein. Setzen Sie in den erweiterten Einstellungen den Standardwert auf `true`.
4. Klicken Sie auf Finish und dann auf Save.

Der Content-Type Builder schreibt das Feld in die `schema.json`-Datei des Inhaltstyps, z. B. `src/api/article/content-types/article/schema.json`. Das Attribut kann auch direkt zu dieser Datei hinzugefügt werden:

[inline-code-attrs-start title = 'schema.json Attribut'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Feld im Frontend prüfen

Die REST-API gibt das Feld zusammen mit den anderen Feldern des Eintrags zurück. Rendern Sie in der Next.js-Seite aus Schritt 2 die `FastComments`-Komponente nur, wenn das Feld nicht `false` ist:

[inline-code-attrs-start title = 'Bedingtes Rendering'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

Wenn Sie bei FastComments angemeldet sind, enthält der obige Ausschnitt Ihre Tenant-ID. Ersetzen Sie andernfalls `demo` durch Ihre Tenant-ID.

Die Prüfung verwendet `!== false`, damit Einträge ohne Wert für das Feld, z. B. Einträge, die vor dem Hinzufügen des Felds erstellt wurden, weiterhin Kommentare anzeigen.

Das Ausblenden des Widgets löscht nicht die vorhandenen Kommentare des Eintrags. Sie werden wieder angezeigt, wenn das Feld zurück auf `true` gesetzt wird.