WP Engine cached Seiten standardmäßig für 600 Sekunden (10 Minuten) ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). Das FastComments-Widget wird im Browser des Besuchers gerendert: das gecachte HTML enthält ein `<div id="fastcomments-widget">`-Element und ein Skript, das von `cdn.fastcomments.com` geladen wird (`cdn-eu.fastcomments.com` für EU-Konten). Für Besucher, die nicht bei WordPress angemeldet sind, identifiziert die Widget-Konfiguration auf der Seite nur den Beitrag, sodass dieselbe gecachte Seite an alle ausgeliefert werden kann. Neue Kommentare erscheinen, ohne den Cache zu leeren.

#### Cache nach der Aktivierung leeren

Seiten, die vor der Aktivierung des Plugins gecacht wurden, enthalten weiterhin den vorherigen Kommentarbereich des Themes, bis ihr Cache-Eintrag abläuft. Um sie sofort zu aktualisieren, leeren Sie den Cache einmal nach Abschluss des FastComments-Setups, mit einer der beiden Methoden aus [Manage Server and Browser Caching](https://wpengine.com/support/cache/):

- WordPress-Admin: Klicken Sie im Hauptmenü auf den Tab `WP Engine`, wählen Sie `Caching` und klicken Sie auf `Clear All Caches`.
- User Portal: Klicken Sie auf der Seite `Sites` auf den Namen der Umgebung, wählen Sie im linken Menü (unter `Manage`) `Cache` und wählen Sie `Clear all caches`.

`Clear All Caches` leert auch den Edge Full Page Cache, wenn dieser aktiviert ist.

#### Angemeldete Benutzer und SSO

Wenn die SSO-Option des Plugins aktiviert ist, enthält jede Seite eine SSO-Payload für den angemeldeten WordPress-Benutzer. Die standardmäßigen Cache-Ausschlüsse von WP Engine umfassen jede Anfrage mit einem Cookie, dessen Name `wordpress_` enthält und einen gesetzten Wert hat, was das `wordpress_logged_in_`-Cookie abdeckt, und WP Engine gibt an, dass [Sitzungen angemeldeter Benutzer den Seiten-Cache umgehen](https://wpengine.com/support/cookies-and-php-sessions/). Eine Seite, die die SSO-Payload eines Benutzers enthält, wird daher nicht an einen anderen Besucher ausgeliefert.

Derselbe Ausschluss gilt für die REST-API-Anfragen des Plugins von der Setup-Seite, die mit dem Login-Cookie des Administrators gesendet werden.

#### Edge Full Page Cache und das CDN

Der Edge Full Page Cache (EFPC) cached das Seiten-HTML im Netzwerk von WP Engine für Domains mit Global Edge Security oder dem Advanced Network. Die Dokumentation von WP Engine gibt an, dass EFPC benutzerdefinierte Cookie-Ausschlüsse nicht berücksichtigt und dass Seiten, die personalisierte Inhalte in PHP generieren, wie Seiten von Membership- und LMS-Plugins, damit möglicherweise nicht korrekt funktionieren. Wenn EFPC für die Domain aktiviert ist und FastComments SSO eingeschaltet ist, prüfen Sie, ob Seiten für angemeldete Benutzer nicht geteilt werden: Melden Sie sich bei WordPress an und öffnen Sie einen Beitrag, und öffnen Sie denselben Beitrag dann in einem privaten Browserfenster. Das Widget im privaten Fenster darf Sie nicht als angemeldet anzeigen.

Das WP Engine CDN liefert die statischen Assets der Website aus. Das FastComments-Skript und die API-Anfragen des Widgets gehen an die FastComments-Server, nicht an die Domain der Website, daher cached das WP Engine CDN sie nicht.