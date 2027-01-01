Auf WordPress VIP können Plugins nicht über das WordPress-Admin installiert, aktualisiert oder gelöscht werden. Sie werden hinzugefügt, indem ihre Dateien in das `/plugins`-Verzeichnis des wpcomvip GitHub-Repositorys der Anwendung committet werden ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP verlangt einen separaten Pull Request für jedes Plugin.

Jede Umgebung wird von einem Branch des Repositorys deployed. Der Branch wird im VIP Dashboard unter `Code > Repository Management` für die ausgewählte Umgebung angezeigt. Ersetzen Sie in den folgenden Befehlen `<repository>` durch den Repository-Namen und `<non-production-branch>` durch den Branch, der in eine Nicht-Produktionsumgebung deployed:

[inline-code-attrs-start title = 'FastComments-Plugin hinzufügen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

Das Archiv ist die aktuelle Version von [wordpress.org](https://wordpress.org/plugins/fastcomments/). Es entpackt sich nach `plugins/fastcomments`, und die Hauptdatei des Plugins ist `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Öffnen Sie einen Pull Request von `add/fastcomments` gegen den Nicht-Produktions-Branch. Das Mergen deployt den Code in diese Umgebung. Nach dem Testen öffnen Sie einen zweiten Pull Request von `add/fastcomments` gegen den Branch, der in die Produktion deployed.

Diese Schritte gelten für Umgebungen, die Default Deployment verwenden. Eine Umgebung, die Custom Deployment verwendet, deployt Code aus einem anderen Repository. In diesem Fall fügen Sie das Plugin dort in das `/plugins`-Verzeichnis ein.

#### Dateisystem

Anwendungscontainer auf WordPress VIP sind schreibgeschützt, und Plugins, die Dateien in das lokale Dateisystem schreiben, funktionieren ohne Änderungen nicht ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)). Das FastComments-Plugin schreibt keine Dateien. Es speichert seine Einstellungen als WordPress-Optionen und seinen Synchronisierungsstatus in zwei Datenbanktabellen, `fastcomments_comment_ids` und `fastcomments_event_ids`, mit dem Tabellenpräfix der Website.

#### Ausgehende Anfragen

Die gesamte Kommunikation zwischen dem Plugin und FastComments erfolgt über ausgehende HTTPS-Anfragen vom WordPress-Server zu `fastcomments.com` oder `eu.fastcomments.com` für EU-Konten, über die WordPress HTTP API. FastComments öffnet keine eingehenden Verbindungen zur Website.

Das Plugin sendet diese Anfragen während der Einrichtung, wenn die Synchronisierung läuft, wenn ein Administrator die Synchronisierungs- und SSO-Einstellungen des Plugins verwendet und, wenn SSO aktiviert ist, wenn ein WordPress-Benutzer erstellt oder geändert wird. Beim Rendern eines Beitrags sendet es keine Anfragen an FastComments. Der Browser des Besuchers lädt die Kommentare.