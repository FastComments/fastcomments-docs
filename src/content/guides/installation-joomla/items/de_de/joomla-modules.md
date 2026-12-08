Das Paket installiert vier Modultypen. Joomla platziert sie auf keiner Seite, bis Sie dies tun.

| Modul | Beschreibung |
|---|---|
| **FastComments - Widget** | Kommentare, Live-Chat, Collab-Chat oder Bild-Chat auf jeder Seite. |
| **FastComments - Recent Comments** | Die neuesten Kommentare auf Ihrer gesamten Website. |
| **FastComments - Recent Discussions** | Die Seiten mit der neuesten Diskussionsaktivität. |
| **FastComments - Top Pages** | Ihre Seiten mit den meisten Kommentaren. |

## Modul hinzufügen

1. Gehen Sie zu `Content > Site Modules` und klicken Sie auf `New`.
2. Wählen Sie eines der `FastComments - ...`-Module.
3. Wählen Sie eine Template-Position, z. B. eine Seitenleiste.
4. Verwenden Sie **Menu Assignment** und **Access**, um festzulegen, auf welchen Seiten es angezeigt wird und wer es sieht.
5. Speichern.

Die Module verwenden die Tenant-ID, Region und SSO-Einstellungen des Plugins. Recent Comments, Recent Discussions und Top Pages können ihre eigene Tenant-ID festlegen, und Recent Comments und Recent Discussions legen die Anzahl der anzuzeigenden Elemente fest (1 bis 50). Der Tab „Advanced" enthält die Optionen Layout, Module Class und Caching der Kernmodule.

<div class="screenshot white-bg">
    <div class="title">Recent Comments in einer Seitenleiste</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments in einer Seitenleiste" />
</div>

## Widget-Modul

<div class="screenshot white-bg">
    <div class="title">Widget-Modul als siteweiter Live-Chat eingerichtet</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Widget-Modul als siteweiter Live-Chat eingerichtet" />
</div>

| Einstellung | Beschreibung |
|---|---|
| **Widget** | Kommentare, Live-Chat, Collab-Chat, Collab-Chat + Kommentare oder Bild-Chat. |
| **Thread Identifier** | Leer bedeutet, dass jede Seite ihren eigenen Thread erhält: Eine Artikelseite verwendet den Thread des Artikels, andere Seiten ihre URL. Ein Wert sorgt dafür, dass alle Seiten, auf denen das Modul angezeigt wird, diesen Thread teilen, z. B. `site-chat` für einen siteweiten Live-Chat. |
| **Content Selector** | Für Collab-Chat und Bild-Chat ein CSS-Selektor für das Element, an das angehängt werden soll. |

Das Widget-Modul platziert FastComments auf Seiten, die das Plugin nicht abdeckt, z. B. Kontaktseiten, Kategorieseiten und Komponenten von Drittanbietern. Auf einer Artikelseite kann es ein anderes Widget zum Thread des Artikels hinzufügen, z. B. einen Live-Chat neben den Kommentaren des Plugins. Es wiederholt kein Widget, das die Seite bereits für denselben Thread anzeigt, daher rendert ein Kommentare-Modul auf einem Artikel, auf dem das Plugin Kommentare anzeigt, nichts.