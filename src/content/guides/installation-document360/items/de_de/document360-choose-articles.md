Benutzerdefiniertes JavaScript gilt für das gesamte Projekt, einschließlich aller Workspaces und Sprachen. Um Kommentare nur auf einigen Artikeln anzuzeigen, ersetzen Sie die Funktion `shouldShowComments` im Code aus [Schritt 2](#document360-add-javascript). Die Funktion erhält den Pfad des Artikels und gibt `true` zurück, um Kommentare anzuzeigen, oder `false`, um sie auszublenden.

Der Slug eines Artikels ist das letzte Segment seiner URL. Zum Beispiel ist der Slug von `docs.example.com/docs/set-up-billing` gleich `set-up-billing`.

#### Artikel ausschließen

[inline-code-attrs-start title = 'Kommentare auf ausgewählten Artikeln ausblenden'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Nur ausgewählte Artikel einschließen

[inline-code-attrs-start title = 'Kommentare nur auf ausgewählten Artikeln anzeigen'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Kommentare auf einen Workspace beschränken

In einem Projekt mit mehr als einem Workspace kann die Artikel-URL den Slug des Workspaces enthalten, wie in `docs.example.com/v1/docs/set-up-billing`. Ersetzen Sie `/v1/` durch das Pfadsegment Ihres Workspaces:

[inline-code-attrs-start title = 'Kommentare in einem Workspace anzeigen'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

Die `Code inclusion/exclusion conditions` unter `Connections` > `Integrations` gelten für Integrationen. Sie gelten nicht für Code im Tab `JavaScript`.