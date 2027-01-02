De comment-widget laadt een extensie alleen wanneer het script ervan afkomstig is van een plek die jouw account toestaat. Anders wordt de extensie overgeslagen en
laadt de rest van de widget normaal.

Een extensie wordt geladen wanneer zijn `path` een van de volgende is:

- Op een domein dat is geconfigureerd voor jouw account, op de <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a> pagina.
- Een script dat je hebt toegevoegd aan je toegestane scripts.
- Op een domein dat je hebt toegevoegd aan je toegestane domeinen, of een subdomein daarvan.
- Op `localhost`, voor ontwikkeling.

#### Scripts en Domeinen Toestaan

Als je je extensies ergens anders host dan op je eigen site, bijvoorbeeld op een CDN, voeg die plek dan toe op
de <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a> pagina. Deze pagina staat niet in het
dashboard-menu. Je kunt hem ook vinden door `extension` te typen in het zoekvak bovenaan het dashboard. Je moet een accountbeheerder zijn
om hem te openen.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Extension Sources pagina met een lijst met toegestane scripts en een lijst met toegestane domeinen, elk met een veld om er nog een toe te voegen'; title='Extension Sources' app-screenshot-end]

Er zijn twee lijsten:

- **Allowed Scripts** staat één script toe via zijn volledige `https` adres, zoals `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  De query string wordt genegeerd, dus je kunt nog steeds iets als `?v=2` toevoegen aan de `path` om caches te omzeilen.
- **Allowed Domains** staat elk script op een domein en zijn subdomeinen toe, zoals `static.example.com`.

Elke lijst kan tot 100 items bevatten. Ze worden niet gefactureerd als domeinen, en de comment-widget kan er niet op worden gebruikt tenzij ze ook
geconfigureerd zijn onder My Domains.

Wijzigingen kunnen tot een minuut duren om door te werken.

#### Publieke CDNs

Extensies kunnen alles in de comment-widget lezen en wijzigen, dus sta alleen plekken toe die je vertrouwt.

Publieke CDNs en file hosts zoals `cdn.jsdelivr.net`, `unpkg.com` en `raw.githubusercontent.com` kunnen niet als domein worden toegevoegd, omdat iedereen
daar een script kan publiceren. Voeg in plaats daarvan het adres van je script toe aan Allowed Scripts, en neem een versie eraan toe als het CDN dat ondersteunt.

#### De API Gebruiken

Beide lijsten maken deel uit van het `Tenant` object, als `allowedExtensionScripts` en `allowedExtensionDomains`. Je kunt ze instellen
bij het <a href="/guide-api.html#tenant-post">aanmaken</a> of <a href="/guide-api.html#tenant-patch">bijwerken</a> van een tenant.

#### Mijn Extensie Laadt Niet

Controleer of:

- De `path` begint met `https://`.
- Het domein in de `path` is geconfigureerd voor jouw account, of het script of zijn domein staat vermeld op de Extension Sources pagina.
- De `tenantId` in de widget-configuratie het account is waar je het aan hebt toegevoegd.
- Het adres in Allowed Scripts hetzelfde pad heeft als hetgeen je gebruikt, inclusief hoofd- en kleine letters.