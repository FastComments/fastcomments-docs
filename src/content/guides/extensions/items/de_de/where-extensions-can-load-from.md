Das Kommentar-Widget lädt eine Erweiterung nur, wenn ihr Skript von einer Stelle stammt, die Ihr Konto erlaubt. Andernfalls wird die Erweiterung übersprungen und der
Rest des Widgets lädt normal.

Eine Erweiterung wird geladen, wenn ihr `path` eines der folgenden ist:

- Auf einer für Ihr Konto konfigurierten Domain, auf der Seite <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a>.
- Ein Skript, das Sie zu Ihren erlaubten Skripten hinzugefügt haben.
- Auf einer Domain, die Sie zu Ihren erlaubten Domains hinzugefügt haben, oder einer Subdomain davon.
- Auf `localhost`, für die Entwicklung.

#### Skripte und Domains erlauben

Wenn Sie Ihre Erweiterungen an einem anderen Ort als Ihrer eigenen Website hosten, z. B. auf einem CDN, fügen Sie diesen Ort auf der Seite
<a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a> hinzu. Diese Seite ist nicht im
Dashboard-Menü enthalten. Sie finden sie auch, indem Sie `extension` in das Suchfeld oben im Dashboard eingeben. Sie müssen Kontoadministrator
sein, um sie zu öffnen.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Seite Extension Sources mit einer Liste erlaubter Skripte und einer Liste erlaubter Domains, jeweils mit einem Feld zum Hinzufügen weiterer'; title='Extension Sources' app-screenshot-end]

Es gibt zwei Listen:

- **Allowed Scripts** erlaubt ein Skript über seine vollständige `https`-Adresse, z. B. `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  Der Query-String wird ignoriert, sodass Sie z. B. `?v=2` an den `path` anhängen können, um Caches zu umgehen.
- **Allowed Domains** erlaubt jedes Skript auf einer Domain und deren Subdomains, z. B. `static.example.com`.

Jede Liste kann bis zu 100 Einträge enthalten. Sie werden nicht als Domains abgerechnet, und das Kommentar-Widget kann auf ihnen nicht verwendet werden, es sei denn, sie sind
auch unter My Domains konfiguriert.

Änderungen können bis zu einer Minute dauern, bis sie wirksam werden.

#### Öffentliche CDNs

Erweiterungen können alles im Kommentar-Widget lesen und ändern, erlauben Sie also nur Orte, denen Sie vertrauen.

Öffentliche CDNs und File-Hoster wie `cdn.jsdelivr.net`, `unpkg.com` und `raw.githubusercontent.com` können nicht als Domain hinzugefügt werden, da jeder
dort ein Skript veröffentlichen kann. Fügen Sie stattdessen die Adresse Ihres Skripts zu Allowed Scripts hinzu, und geben Sie eine Version an, wenn das CDN das unterstützt.

#### Verwendung der API

Beide Listen sind Teil des `Tenant`-Objekts, als `allowedExtensionScripts` und `allowedExtensionDomains`. Sie können sie festlegen, wenn Sie
einen Tenant <a href="/guide-api.html#tenant-post">erstellen</a> oder <a href="/guide-api.html#tenant-patch">aktualisieren</a>.

#### Meine Erweiterung wird nicht geladen

Prüfen Sie, ob:

- Der `path` mit `https://` beginnt.
- Die Domain im `path` für Ihr Konto konfiguriert ist oder das Skript bzw. seine Domain auf der Seite Extension Sources aufgeführt ist.
- Die `tenantId` in der Widget-Konfiguration dem Konto entspricht, zu dem Sie sie hinzugefügt haben.
- Die Adresse in Allowed Scripts denselben Pfad wie die von Ihnen verwendete hat, einschließlich Groß- und Kleinschreibung.