Die FastComments Joomla-Erweiterung fügt Joomla-Artikeln Echtzeit-Kommentare, Live-Chat, Collab-Chat und Image-Chat hinzu. Sie funktioniert mit Joomla 4.4, 5 und 6. Für Joomla-3-Seiten, einschließlich Kommentaren bei K2-Elementen, siehe [Joomla 3 und K2](#joomla-3-and-k2).

Die Erweiterung ist ein einzelnes Paket, das Folgendes installiert:

- **Content - FastComments**, ein Plugin, das das Kommentar-Widget zu Artikeln hinzufügt und Kommentarzahlen zu Artikellisten
- **FastComments - Widget**, ein Modul, das Kommentare, Live-Chat, Collab-Chat oder Image-Chat auf jeder Seite platziert
- Die Module **FastComments - Recent Comments**, **Recent Discussions** und **Top Pages**
- eine gemeinsame Bibliothek, die das Plugin und die Module verwenden

<div class="screenshot white-bg">
    <div class="title">Kommentare unter einem Joomla-Artikel</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Kommentare unter einem Joomla-Artikel" />
</div>

## Paket installieren

1. Laden Sie `pkg_fastcomments-<version>.zip` von der [neuesten Version](https://github.com/FastComments/fastcomments-joomla/releases/latest) herunter. Verwenden Sie die Paket-ZIP, nicht die „Source code“-Archive, die nicht installierbar sind.
2. Gehen Sie in der Joomla-Verwaltung zu `System > Install > Extensions`.
3. Ziehen Sie die ZIP-Datei auf den Tab `Upload Package File`.

Das Installationsprogramm prüft die Joomla- und PHP-Versionen, installiert alle Teile des Pakets und aktiviert das Plugin. Die Bestätigungsmeldung verlinkt zu den Plugin-Einstellungen.

## Updates

Das Paket registriert den FastComments-Update-Server. Neue Versionen erscheinen unter `System > Update > Extensions` und werden wie jedes andere Joomla-Update installiert. Einstellungen bleiben über Updates hinweg erhalten.

<sup>Hinweis!</sup> Die Erweiterung hängt nur vom Joomla-Kern ab. Es gibt keine anderen Erweiterungen oder Bibliotheken zu installieren.