Das Plugin kopiert neue Kommentare, Bearbeitungen und Löschungen von FastComments über ein WP-Cron-Ereignis, `fastcomments_cron_hook`, in die WordPress-Datenbank. Die Kopie dient als Backup und für Plugins, die WordPress-Kommentare lesen. Besuchern werden die Kommentare von FastComments angezeigt, daher hat der Sync-Zeitplan keinen Einfluss darauf, was Besucher sehen.

#### Wie WordPress VIP Cron ausführt

WordPress VIP führt WP-Cron-Ereignisse mit dem Cron-Control-Plugin aus. Ein Runner prüft alle 30 Sekunden auf fällige Ereignisse und führt sie in Containern aus, die von denen, die Webanfragen bedienen, getrennt sind. Seitenaufrufe lösen kein Cron aus, und `wp-cron.php` ist deaktiviert ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

Der FastComments-Sync verwendet die Standard-WP-Cron-Funktionen und erfordert keine Cron-Control-Konfiguration. Er läuft nach Zeitplan, unabhängig vom Website-Traffic oder Page-Caching.

#### Sync-Intervall

Das Intervall wird über `Sync Interval` unter `Advanced Settings` auf der FastComments-Plugin-Seite festgelegt:

- Alle 24 Stunden (Standard)
- Jede Stunde
- Alle 15 Minuten
- Alle 5 Minuten

Die Dokumentation von WordPress VIP gibt an, dass Cron-Ereignisse, die häufiger als alle 15 Minuten laufen, [die Leistung der Website erheblich beeinträchtigen können](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). Verwenden Sie ein Intervall von 15 Minuten oder länger.

#### Erster Kommentar-Upload

Wenn die Einrichtungsseite geschlossen wird, während bestehende Kommentare hochgeladen werden, wird der Upload über Einmalereignisse am Hook `fastcomments_send_comments_continue_hook` fortgesetzt. Jedes Ereignis sendet Kommentare für etwa 15 Sekunden und plant das nächste, bis alle Kommentare hochgeladen sind.

#### Prüfen des Sync-Ereignisses

Mit VIP-CLI können Sie das Sync-Ereignis und seine nächste Ausführungszeit auflisten oder es sofort ausführen:

[inline-code-attrs-start title = 'FastComments-Sync-Ereignis prüfen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

Fügen Sie in einem Multisite-Netzwerk `--url=<site-url>` hinzu, um die Website auszuwählen.

Ein Sync kann auch über die FastComments-Plugin-Seite mit `Manually Sync` gestartet werden. Das Ereignis wird in einer Umgebung, in der FastComments pausiert ist, ohne Synchronisierung beendet, wie unter [Environments and Data Sync](#wordpress-vip-environments) beschrieben.