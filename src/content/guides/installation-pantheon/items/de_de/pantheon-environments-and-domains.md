#### Plattform-Domains

Jede Pantheon-Umgebung wird über eine Plattform-Domain bereitgestellt:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastComments wird nur auf Domains geladen, die auf der [Domain-Konfigurationsseite](https://fastcomments.com/auth/my-account/configure-domains) Ihres Kontos aufgelistet sind. Fügen Sie die benutzerdefinierte Domain der Live-Site sowie jede Plattform-Domain hinzu, auf der Sie die Site mit aktiviertem FastComments betrachten.

#### Code und Inhalte zwischen Umgebungen

Code wird von Dev über Test nach Live durch Deployments befördert. Inhalte werden nach unten weitergegeben: Jede Umgebung hat ihre eigene Datenbank und eigene Dateien, und Test und Dev können mit einer Kopie der Live-Datenbank aktualisiert werden. Das FastComments-Plugin oder -Modul muss daher in jeder Umgebung aktiviert werden, und seine Einstellungen werden pro Umgebung gespeichert.

Wenn Test oder Dev eine Kopie der Live-Datenbank erhält, enthält die Kopie auch die auf Live gespeicherten FastComments-Einstellungen.

#### Kommentar-Threads auf Dev und Test

Der Kommentar-Thread einer Seite wird über die Content-ID identifiziert, nicht über die Domain. Das WordPress-Plugin verwendet die Post-ID, und das Drupal-Modul verwendet `drupal-<entity type>-<entity ID>`, sofern das Feld keinen benutzerdefinierten Bezeichner festlegt. Wenn Dev oder Test eine Kopie der Live-Datenbank hat und dasselbe FastComments-Konto verwendet, zeigt ein Beitrag auf Dev oder Test denselben Kommentar-Thread wie auf Live, und dort gepostete Kommentare erscheinen auf Live. Löschen Sie Testkommentare im FastComments-Moderations-Dashboard.

Bei WordPress enthält die kopierte Datenbank auch das Token, das das Plugin mit FastComments verbindet, sodass die Dev- oder Test-Site ihren eigenen Kommentar-Sync mit demselben Konto ausführt. Deaktivieren Sie das Plugin auf Dev und Test, wenn es nicht getestet wird. Durch die Deaktivierung wird das Token aus der Datenbank dieser Umgebung entfernt und der Sync dort gestoppt. Live bleibt davon unberührt.

#### Schlafende Umgebungen

Pantheon Cron läuft nicht in Umgebungen, die inaktiv sind und heruntergefahren wurden. Bei WordPress wird der Sync des Plugins in einer Umgebung nicht ausgeführt, solange sie heruntergefahren ist. Das Widget ist nicht von cron abhängig.