Das Plugin kopiert neue Kommentare, Bearbeitungen und Löschungen von FastComments über ein WP-Cron-Ereignis, `fastcomments_cron_hook`, in die WordPress-Datenbank. Das Intervall wird mit `Sync Interval` unter `Advanced Settings` auf der FastComments-Plugin-Seite festgelegt: alle 24 Stunden (Standard), jede Stunde, alle 15 Minuten oder alle 5 Minuten. Ein großer initialer Kommentarimport läuft ebenfalls im Hintergrund über einmalige WP-Cron-Ereignisse weiter.

#### Standardverhalten von WP-Cron

Standardmäßig prüft WP-Cron beim Laden einer Seite auf fällige Ereignisse, sodass Ereignisse nur ausgeführt werden, wenn die Seite Traffic erhält. WP Engine dokumentiert geringen Traffic als häufigsten Grund dafür, dass ein Ereignis seinen geplanten Zeitpunkt verpasst ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Seitenaufrufe, die aus dem Seiten-Cache bereitgestellt werden, werden nicht von PHP verarbeitet und lösen WP-Cron nicht aus. Auf einer Website, auf der der größte Teil des anonymen Traffics gecacht wird, kann die FastComments-Synchronisierung daher später als das gewählte Intervall ausgeführt werden.

#### Aktivieren von Alternate Cron

WP Engines Alternate Cron ist ein Dienst auf dem Server, der jede Minute `wp-cron.php` anfordert und fällige Ereignisse ausführt. Aktivieren Sie ihn für jede Umgebung, in der das Plugin aktiv ist:

1. Gehen Sie im WP Engine User Portal zur Seite `Sites` und wählen Sie die Umgebung aus.
2. Klicken Sie im linken Menü auf `Utilities`. Möglicherweise müssen Sie das Dropdown-Menü `Advanced` aufklappen.
3. Schalten Sie den Schalter `Alternate cron` ein.

Alternate Cron setzt `define( 'DISABLE_WP_CRON', true );` in die `wp-config.php` der Umgebung. Das manuelle Hinzufügen dieser Zeile aktiviert Alternate Cron nicht.

Alternate Cron funktioniert mit WP Engines Passwortschutz. Es funktioniert nicht in Umgebungen, die mit anderen Methoden geschützt sind, wie z. B. Basic Authentication, da `wp-cron.php` öffentlich zugänglich bleiben muss. WP-Cron funktioniert auch nicht auf Websites hinter Basic Authentication.

#### Prüfen des Synchronisierungsereignisses

Listen Sie das Synchronisierungsereignis und seinen nächsten Ausführungszeitpunkt über SSH mit WP-CLI auf, oder führen Sie es sofort aus:

[inline-code-attrs-start title = 'FastComments-Synchronisierungsereignis prüfen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Eine Synchronisierung kann auch über die FastComments-Plugin-Seite mit `Manually Sync` gestartet werden.