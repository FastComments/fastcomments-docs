WordPress VIP empfiehlt, Plugins im Code zu aktivieren. Ein Plugin, das nicht im Code aktiviert ist, kann auf dem `Plugins`-Bildschirm der WordPress-Verwaltung aktiviert werden.

#### Im Code aktivieren

Fügen Sie die folgende Zeile zu `/client-mu-plugins/plugin-loader.php` hinzu und committen Sie sie auf demselben Branch wie das Plugin:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Der Pfad zur Hauptdatei ist erforderlich. `wpcom_vip_load_plugin( 'fastcomments' )` sucht nach `fastcomments/fastcomments.php` oder `fastcomments/plugin.php`, und das Plugin enthält keine dieser Dateien.

Nach dem Deployment zeigt der `Plugins`-Bildschirm FastComments als per Code aktiviert an, ohne `Activate`- und `Deactivate`-Links.

Aktivierungs-Hooks werden für im Code aktivierte Plugins nicht ausgeführt ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). Das FastComments-Plugin ist nicht von seinem Aktivierungs-Hook abhängig. Es erstellt seine Datenbanktabellen und plant sein Sync-Ereignis bei der ersten WordPress-Anfrage nach dem Laden, sodass es nicht zuerst auf dem `Plugins`-Bildschirm aktiviert werden muss.

#### Auf dem Plugins-Bildschirm aktivieren

Ohne die Zeile in `plugin-loader.php` gehen Sie zu `Plugins` in der WordPress-Verwaltung jeder Umgebung und klicken Sie unter FastComments auf `Activate`. Diese Aktivierung wird in der Datenbank der Umgebung gespeichert, sodass ein Datenabgleich von einer anderen Umgebung sie überschreibt.

#### Multisite

Ein Plugin, das mit `wpcom_vip_load_plugin()` geladen wird, ist auf jeder Website eines Multisite-Netzwerks aktiv. Jede Website wird separat mit FastComments verbunden, und eine Website kontaktiert FastComments erst, wenn ein Administrator das FastComments-Setup auf ihr öffnet. Websites, die nicht verbunden sind, behalten das WordPress-Kommentarsystem.

Um das Plugin nur auf ausgewählten Websites zu laden, prüfen Sie die Website-ID:

[inline-code-attrs-start title = 'Plugin auf ausgewählten Netzwerk-Websites laden'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]