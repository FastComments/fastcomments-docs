Das Widget sendet seine Anfragen an die FastComments-Server, daher erscheint die Kommentaraktivität weder in den Traffic-Statistiken noch in den Zugriffsprotokollen der Pagely-Website. Sie wird in Ihrem FastComments-Konto erfasst.

#### Messung der Kommentaraktivität

Die [Analytics-Seite](https://fastcomments.com/auth/my-account/analytics) meldet für das Konto Folgendes:

- `Users Online`: die Anzahl der Besucher, die sich derzeit Seiten mit dem Widget ansehen. Dieser Wert ist live.
- `Top Pages`: die Seiten mit den meisten Kommentaren. `Sort by users online` sortiert die Liste stattdessen nach aktuellen Besuchern.
- `Page Loads`: wie oft eine Seite mit dem Widget geöffnet wurde, pro Tag.
- `Comments Left`: alle geposteten Kommentare, pro Tag, einschließlich nicht freigegebener Kommentare und Spam.
- `Votes Left`: Abstimmungen zu Kommentaren, pro Tag.
- `Accounts Created`: Kommentatoren, die zum ersten Mal auf der Website kommentiert haben, und neue SSO-Benutzer, pro Tag.

Die täglichen Metriken sind um bis zu eine Minute verzögert. Siehe [Site Analytics](/guide-analytics.html#analytics-site).

Der Vergleich von `Comments Left` mit `Page Loads` ergibt den Anteil der Beitragsaufrufe, die zu einem Kommentar führen.

Die Digest-E-Mail an Administratoren und Moderatoren enthält ebenfalls die Anzahl der neuen Kommentare, freigegebenen Kommentare, Spam-Kommentare und neuen Benutzer für den Zeitraum.

#### Anzeige von Aktivität auf der Website

Das Plugin ersetzt die WordPress-Kommentaranzahl, die neben jedem Beitrag in Beitragslisten angezeigt wird, durch eine Zählung von FastComments. Die Zählungen werden mit einer Anfrage pro Seite nach dem Laden der Seite geladen, sodass eine gecachte Archivseite aktuelle Zählungen zeigt.

Drei Widgets listen Aktivitäten aus der gesamten Website auf. Jedes ist als Shortcode und als Widget unter `Appearance > Widgets` verfügbar:

- `[fastcomments_recent_comments]` listet die neuesten Kommentare auf. Siehe [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` listet die Beiträge mit der neuesten Kommentaraktivität auf. Siehe [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` listet die am meisten kommentierten Beiträge auf. Siehe [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Diese Widgets laden ihren Inhalt im Browser, sodass sie aktuelle Daten auf Seiten zeigen, die aus dem Pagely-Seitencache bereitgestellt werden.

#### Kommentatoren zurückholen

FastComments benachrichtigt Kommentatoren per E-Mail, wenn jemand auf ihren Kommentar antwortet oder sie erwähnt. Kommentatoren können einen Beitrag auch abonnieren und neue Kommentare sofort, als stündlichen Digest oder als täglichen Digest erhalten. Eingeloggte Kommentatoren sehen Benachrichtigungen unter dem Glockensymbol im Widget. Siehe [Benachrichtigungen](/guide-notifications.html).

Benachrichtigungs-E-Mails werden von FastComments gesendet und verwenden nicht die E-Mail-Konfiguration der WordPress-Website.

Neue Kommentare, Abstimmungen und Antworten erscheinen live für Besucher, die den Beitrag geöffnet haben, ohne dass die Seite neu geladen werden muss.

#### Verringerung der Schritte zum Kommentieren

Wenn die SSO-Option des Plugins aktiviert ist, können Besucher, die bei WordPress eingeloggt sind, mit ihrem WordPress-Konto kommentieren und erstellen kein separates Konto. SSO wird unter `SSO Settings` auf der FastComments-Plugin-Seite aktiviert. Siehe [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) und die Hinweise zu eingeloggten Benutzern im Abschnitt Page Cache dieses Leitfadens.

#### Umfragen

Wenn `Enable Polls` in den Widget-Anpassungseinstellungen aktiviert ist, wird eine Umfrage-Schaltfläche zur Kommentar-Symbolleiste hinzugefügt. Die Ergebnisse werden für alle, die den Beitrag ansehen, live aktualisiert. Siehe die [Umfrage-Dokumentation](/guide-polls.html).