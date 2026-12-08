Das Plugin fügt einen **FastComments**-Tab zum Artikel-Editor im Administrator und im Frontend hinzu.

<div class="screenshot white-bg">
    <div class="title">FastComments-Tab im Artikel-Editor</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="FastComments-Tab im Artikel-Editor" />
</div>

| Einstellung | Beschreibung |
|---|---|
| **Kommentare** | **Plugin-Einstellungen verwenden** wendet die Kategorieregeln des Plugins an. **Anzeigen** und **Ausblenden** überschreiben diese für diesen Artikel. |
| **Thread-Identifier** | Leer verwendet `joomla-article-<id>`. Setzen Sie einen Wert, um einen anderen Thread zu verwenden. |

Ein benutzerdefinierter Thread-Identifier hat zwei Verwendungszwecke:

- **Beibehaltung eines importierten Threads.** Wenn Kommentare aus einem anderen System unter einem anderen Identifier importiert wurden, z. B. der alten URL des Artikels, geben Sie diesen Identifier ein, um die importierten Kommentare im Artikel anzuzeigen.
- **Teilen eines Threads zwischen Artikeln.** Artikel mit demselben Identifier zeigen dieselben Kommentare. Wenn einer davon gelöscht wird, lässt die Seiten-Synchronisierung den gemeinsamen Thread bestehen.