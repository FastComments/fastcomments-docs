Das Plugin kopiert neue Kommentare, Bearbeitungen und Löschungen von FastComments über ein WP-Cron-Ereignis, `fastcomments_cron_hook`, in die WordPress-Datenbank. Das Intervall wird mit `Sync Interval` unter `Advanced Settings` auf der FastComments-Plugin-Seite festgelegt: alle 24 Stunden (Standard), jede Stunde, alle 15 Minuten oder alle 5 Minuten. Ein großer anfänglicher Kommentarimport läuft ebenfalls im Hintergrund über einmalige WP-Cron-Ereignisse weiter.

#### Wie Pagely WP-Cron ausführt

Auf Pagely wird WP-Cron nicht bei Seitenaufrufen ausgeführt. Ein Cron auf Serverebene führt geplante WordPress-Aufgaben auf VPS-Tarifen standardmäßig alle drei Minuten aus, und das Intervall kann angepasst werden ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). Die FastComments-Synchronisierung läuft planmäßig, unabhängig davon, ob Seiten aus dem Cache ausgeliefert werden, bis zu etwa drei Minuten nach dem fälligen Zeitpunkt. Es ist keine Konfigurationsänderung erforderlich.

Das WordPress-Dashboard zeigt möglicherweise einen Hinweis an, dass `DISABLE_WP_CRON` auf true gesetzt ist und dass geplante Aufgaben nicht ausgeführt werden. Pagely dokumentiert diesen Hinweis als erwartetes Verhalten: geplante Aufgaben werden stattdessen vom Server-Cron ausgeführt ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Überprüfen des Synchronisierungsereignisses

Über SSH können Sie das Synchronisierungsereignis und seinen nächsten Ausführungszeitpunkt mit WP-CLI auflisten oder es sofort ausführen:

[inline-code-attrs-start title = 'FastComments-Synchronisierungsereignis prüfen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Eine Synchronisierung kann auch über die FastComments-Plugin-Seite mit `Manually Sync` gestartet werden.