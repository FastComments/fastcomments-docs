Kinsta cachet volledige pagina's op serverniveau en, wanneer Edge Caching is ingeschakeld, ook op het netwerk van Cloudflare. FastComments werkt met beide caches zonder uitzonderingen of cacheregels.

#### Anonieme bezoekers

De plugin voert een `<div id="fastcomments-widget">`-element uit en een script dat wordt geladen vanaf `cdn.fastcomments.com` en `FastCommentsUI` aanroept. Reacties worden geladen in de browser van de bezoeker en niet in de HTML gerenderd. Voor bezoekers die niet zijn ingelogd op WordPress identificeert de widgetconfiguratie op de pagina alleen de post, zodat dezelfde gecachete pagina aan al deze bezoekers kan worden geleverd. Nieuwe reacties verschijnen zonder dat de cache hoeft te worden gewist.

#### Ingelogde gebruikers en SSO

Wanneer SSO is ingeschakeld in de plugin, bevat de HTML van de pagina de SSO-payload van de ingelogde WordPress-gebruiker. Kinsta levert geen gecachete pagina's aan ingelogde gebruikers:

- De servercache van Kinsta detecteert de WordPress-cookies voor ingelogde gebruikers en omzeilt de cache voor die verzoeken ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching omzeilt de cache wanneer een gebruiker is ingelogd ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

De SSO-payload van een gebruiker wordt daarom nooit opgeslagen in een gecachete pagina of aan een andere bezoeker geleverd. Het instellen van SSO wordt beschreven in de [WordPress-gids](/guide-installation-wordpress.html).

#### De cache wissen

Wis de cache na het installeren, configureren of verwijderen van de plugin, zodat gecachete pagina's de wijziging overnemen. Gecachete pagina's verlopen standaard na 24 uur.

- Ga in MyKinsta naar `Sites > sitename > Caching > Server Caching` en klik op `Clear cache`. Als Edge Caching is ingeschakeld, wis deze dan ook onder `Caching > Edge Caching`, waarmee alleen de edge-cache wordt gewist.
- Klik in het WordPress-dashboard op `Clear Caches` in de admin-werkbalk, of gebruik de pagina `Kinsta Cache` in de linkernavigatie. Beide worden geleverd door de Kinsta MU-plugin, die Kinsta op zijn sites installeert.
- Voer met WP-CLI via SSH `wp kinsta cache purge --all` uit.

Widgetaanpassingen die in het FastComments-dashboard worden gedaan, vereisen geen cache-wissing, omdat de widget deze in de browser laadt.