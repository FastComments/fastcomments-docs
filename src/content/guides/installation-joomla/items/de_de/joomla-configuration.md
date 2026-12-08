Die Plugin-Einstellungen befinden sich unter `System > Manage > Plugins > Content - FastComments`. Die Module verwenden die Tenant-ID, Region und SSO-Einstellungen des Plugins, daher müssen diese nur an dieser Stelle eingegeben werden.

<div class="screenshot white-bg">
    <div class="title">Plugin-Einstellungen</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Plugin-Einstellungen" />
</div>

## Plugin-Tab

| Einstellung | Beschreibung |
|---|---|
| **Tenant ID** | Ihre FastComments Tenant-ID, von [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Erforderlich. |
| **API Secret** | Von derselben Seite. Wird für Secure SSO, Seitensynchronisierung und Autoren-E-Mails benötigt. |
| **Data Region** | **United States** für Konten auf fastcomments.com, **European Union** für Konten auf eu.fastcomments.com. **Custom** zeigt die Felder CDN URL und Site URL für eine dedizierte Bereitstellung. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments oder Image Chat. Siehe Commenting Styles. |
| **Comment Counts in Listings** | Zeigt die Kommentaranzahl jedes Artikels in Kategorie-, Blog-, Featured- und Archivansichten. |

## Where to Show-Tab

| Einstellung | Beschreibung |
|---|---|
| **Who Sees Comments** | Die Zugriffsstufe, die ein Besucher benötigt, um Kommentare und Zählungen zu sehen. Standardmäßig Public. |
| **Categories** | Alle Kategorien, nur die ausgewählten Kategorien oder alle außer den ausgewählten Kategorien. Unterkategorien werden nicht automatisch einbezogen. |

Verwenden Sie **Who Sees Comments**, um Kommentare auf eine Benutzergruppe zu beschränken. Die eigene **Access**-Einstellung des Plugins in der rechten Spalte muss auf Public bleiben, da FastComments-Webhooks die Seite als Gast erreichen.

Jeder Artikel kann diese Regeln über seinen FastComments-Tab im Artikel-Editor überschreiben. Siehe Per-Article Settings.

## Thread-Bezeichner

Der Kommentar-Thread jedes Artikels wird durch `joomla-article-<id>` identifiziert und verwendet die numerische ID des Artikels, sodass der Thread gleich bleibt, wenn sich Titel, Alias oder Kategorie des Artikels ändern. Die mit dem Thread gesendete Seiten-URL ist die kanonische URL des Artikels, ohne Tracking-Parameter wie `utm_source`.

<sup>Hinweis!</sup> Das Kommentar-Widget wird nur in der Einzelartikel-Ansicht gerendert. Kategorie-, Blog-, Featured- und Archivansichten zeigen eine Kommentaranzahl, wenn **Comment Counts in Listings** aktiviert ist.