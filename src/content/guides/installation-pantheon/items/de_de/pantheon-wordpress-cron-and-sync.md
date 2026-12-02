Das Plugin kopiert Kommentare über ein WP-Cron-Ereignis, `fastcomments_cron_hook`, von FastComments zurück in die WordPress-Datenbank. Die Kopie wird für Backups und für Plugins, die WordPress-Kommentare lesen, vorgehalten. Die Besucher sehen die Kommentare von FastComments, daher hat der Sync-Zeitplan keinen Einfluss darauf, was Besucher sehen.

#### Sync-Intervall

Wählen Sie mit der Einstellung `Sync Interval` auf der Seite `Advanced Settings` des Plugins, wie oft der Sync ausgeführt wird:

- Alle 24 Stunden (Standard)
- Jede Stunde
- Alle 15 Minuten
- Alle 5 Minuten

#### Wie Pantheon WP-Cron ausführt

Das WordPress-Upstream von Pantheon deaktiviert WP-Cron bei Seitenaufrufen. Stattdessen führt Pantheon Cron `wp cron event run --due-now` einmal pro Stunde in jeder Umgebung aus. Es wird nicht in Umgebungen ausgeführt, die inaktiv sind und heruntergefahren wurden, und ein Cron-Lauf kann maximal 180 Sekunden dauern ([Pantheon-Dokumentation: Cron für WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Die Intervalle `Every 24 hours` und `Every hour` laufen planmäßig mit Pantheon Cron. Die Intervalle `Every 15 minutes` und `Every 5 minutes` laufen höchstens einmal pro Stunde, es sei denn, ein externer Dienst ruft den Cron der Seite auf. Um Cron häufiger auszuführen, beschreibt die Pantheon-Dokumentation, wie WP-Cron in der `wp-config.php` oberhalb des `require_once` für `wp-config-pantheon.php` deaktiviert und `https://example.com/wp-cron.php?doing_wp_cron` von einem externen Cron-Dienst aufgerufen wird, zum Beispiel alle 15 Minuten.

Bei WordPress Multisite ist Pantheon Cron standardmäßig deaktiviert und das Standard-WP-Cron läuft bei Seitenaufrufen.

#### Erster Kommentar-Upload

Während der Einrichtung lädt das Plugin vorhandene WordPress-Kommentare zu FastComments hoch, solange die Einrichtungsseite geöffnet ist. Wenn die Einrichtungsseite geschlossen wird, bevor der Upload abgeschlossen ist, wird der Upload über einmalige WP-Cron-Ereignisse fortgesetzt, die auf Pantheon mit Pantheon Cron einmal pro Stunde ausgeführt werden. Lassen Sie die Einrichtungsseite geöffnet, bis der Upload abgeschlossen ist.

#### Manuelles Ausführen des Syncs

Der Sync kann jederzeit über das Plugin-Dashboard mit `Manually Sync` gestartet werden, wie im [WordPress-Leitfaden](/guide-installation-wordpress.html) beschrieben. Mit Terminus führen Sie die fälligen WP-Cron-Ereignisse einer Umgebung aus:

[inline-code-attrs-start title = 'Fällige Cron-Ereignisse mit Terminus ausführen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]