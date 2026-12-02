Das Plugin kopiert Kommentare über ein WP-Cron-Ereignis, `fastcomments_cron_hook`, aus FastComments zurück in die WordPress-Datenbank. Die Kopie wird für Backups und für Plugins, die WordPress-Kommentare lesen, vorgehalten. Die Besucher sehen die Kommentare aus FastComments, daher hat der Sync-Zeitplan keinen Einfluss darauf, was Besucher sehen.

#### Sync-Intervall

Wählen Sie mit der Einstellung `Sync Interval` auf der Seite `Advanced Settings` des Plugins, wie oft der Sync ausgeführt wird:

- Alle 24 Stunden (Standard)
- Jede Stunde
- Alle 15 Minuten
- Alle 5 Minuten

#### Wie Kinsta WP-Cron ausführt

Kinsta führt auf jeder Website einen Server-Cron-Job aus, der WP-Cron alle 15 Minuten auslöst ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress führt WP-Cron auch bei Seitenanfragen aus, die WordPress erreichen, sofern `DISABLE_WP_CRON` nicht in `wp-config.php` auf `true` gesetzt ist. Seiten, die aus Kinstas Seiten-Cache ausgeliefert werden, erreichen WordPress nicht.

Mit dem Server-Cron laufen die täglichen, stündlichen und 15-Minuten-Intervalle ohne weitere Konfiguration planmäßig. Das 5-Minuten-Intervall läuft nur so oft, wie WP-Cron ausgeführt wird. Der Kinsta-Support kann das Server-Cron-Intervall für eine Website verkürzen; das minimale Intervall, das Kinsta für Server-Cron-Jobs erlaubt, beträgt 5 Minuten ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### Erster Kommentar-Upload

Während der Einrichtung lädt das Plugin vorhandene WordPress-Kommentare zu FastComments hoch, solange die Einrichtungsseite geöffnet ist. Wird die Einrichtungsseite geschlossen, bevor der Upload abgeschlossen ist, läuft der Upload über einmalige WP-Cron-Ereignisse weiter und schreitet jedes Mal voran, wenn WP-Cron ausgeführt wird: alle 15 Minuten durch Kinstas Server-Cron oder früher bei Anfragen, die WordPress erreichen. Lassen Sie die Einrichtungsseite geöffnet, bis der Upload abgeschlossen ist.

#### Sync manuell ausführen

Der Sync kann jederzeit über das Plugin-Dashboard mit `Manually Sync` gestartet werden, wie im [WordPress-Leitfaden](/guide-installation-wordpress.html) beschrieben. Über SSH kann WP-CLI das Ereignis direkt ausführen:

[inline-code-attrs-start title = 'FastComments-Sync mit WP-CLI ausführen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]