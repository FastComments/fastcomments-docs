Das HTML-Widget von Elementor akzeptiert HTML, CSS und JavaScript und ist im kostenlosen Elementor-Plugin enthalten ([HTML widget](https://elementor.com/help/html-widget/)). Verwenden Sie es, um Kommentare zu einer einzelnen Seite hinzuzufügen, z. B. einer Landingpage, ohne das FastComments-Plugin.

Standardmäßig können nur Administratoren das HTML-Widget verwenden. Dies kann im Role Manager von Elementor geändert werden.

1. Öffnen Sie die Seite im Elementor-Editor.
2. Ziehen Sie das `HTML`-Widget aus dem Widget-Panel an die Position, an der die Kommentare erscheinen sollen.
3. Fügen Sie den folgenden Code in das Feld `HTML Code` ein:

[code-example-start config = {}; title = 'FastComments Elementor Code'; code-example-end]

Veröffentlichen Sie die Seite oder aktualisieren Sie sie, falls sie bereits veröffentlicht ist.

Wenn Sie bei FastComments angemeldet sind, enthält der obige Snippet Ihre Tenant-ID. Wenn die Tenant-ID im Snippet `demo` lautet, melden Sie sich an und laden Sie diese Seite neu, oder ersetzen Sie `demo` durch [Ihre Tenant-ID](https://fastcomments.com/auth/my-account/get-acct-code).

#### Kommentar-Threads

Der Snippet identifiziert den Kommentar-Thread anhand der Seiten-URL, sodass derselbe Code in mehrere Seiten eingefügt werden kann und jede Seite einen eigenen Thread hat. Um den Thread bei einer URL-Änderung beizubehalten, legen Sie eine [URL ID](/guide-customizations-and-configuration.html#url-id) in der Konfiguration fest, mit einem unterschiedlichen Wert auf jeder Seite.

#### Eine Methode pro Seite verwenden

Das HTML-Widget entfernt den WordPress-Kommentarbereich nicht. Wenn die Seite auch den WordPress-Kommentarbereich anzeigt, deaktivieren Sie `Allow Comments` in den Seiteneinstellungen.

Fügen Sie den Snippet nicht zu Beiträgen hinzu, die Kommentare über das FastComments-Plugin anzeigen. Das Plugin identifiziert Threads anhand der WordPress-Post-ID und der Snippet anhand der Seiten-URL, sodass beide unterschiedliche Threads anzeigen würden. Die geplante Synchronisierung des Plugins kopiert keine über den Snippet geposteten Kommentare in die WordPress-Datenbank.