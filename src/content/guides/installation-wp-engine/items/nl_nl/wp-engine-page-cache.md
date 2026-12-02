WP Engine cachet pagina's standaard gedurende 600 seconden (10 minuten) ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). De FastComments widget wordt gerenderd in de browser van de bezoeker: de gecachte HTML bevat een `<div id="fastcomments-widget">` element en een script dat laadt vanaf `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` voor EU-accounts). Voor bezoekers die niet zijn ingelogd op WordPress identificeert de widgetconfiguratie op de pagina alleen de post, dus dezelfde gecachte pagina kan aan allemaal worden geserveerd. Nieuwe reacties verschijnen zonder dat de cache hoeft te worden gewist.

#### De Cache Wissen Na Activering

Pagina's die zijn gecacht voordat de plugin werd geactiveerd bevatten nog steeds de vorige reactiesectie van het thema totdat hun cache-vermelding verloopt. Om ze onmiddellijk bij te werken, wis de cache één keer nadat de FastComments-installatie is voltooid, met een van de methoden uit [Manage Server and Browser Caching](https://wpengine.com/support/cache/):

- WordPress admin: klik op het `WP Engine` tabblad in het hoofdmenu, selecteer `Caching`, en klik op `Clear All Caches`.
- User Portal: klik op de `Sites` pagina op de naam van de omgeving, selecteer `Cache` in het linkermenu (onder `Manage`), en kies `Clear all caches`.

`Clear All Caches` wist ook de Edge Full Page Cache wanneer deze is ingeschakeld.

#### Ingelogde Gebruikers en SSO

Wanneer de SSO-optie van de plugin is ingeschakeld, bevat elke pagina een SSO-payload voor de WordPress-gebruiker die is ingelogd. De standaard cache-uitsluitingen van WP Engine omvatten elk verzoek met een cookie waarvan de naam `wordpress_` bevat en een waarde heeft ingesteld, wat het `wordpress_logged_in_` cookie dekt, en WP Engine stelt dat [sessies van ingelogde gebruikers de pagina-cache omzeilen](https://wpengine.com/support/cookies-and-php-sessions/). Een pagina die de SSO-payload van één gebruiker bevat, wordt daarom niet aan een andere bezoeker geserveerd.

Dezelfde uitsluiting geldt voor de REST API-verzoeken van de plugin vanaf de installatiepagina, die worden verzonden met het inlogcookie van de beheerder.

#### Edge Full Page Cache en de CDN

Edge Full Page Cache (EFPC) cachet de HTML van pagina's op het netwerk van WP Engine voor domeinen op Global Edge Security of het Advanced Network. De documentatie van WP Engine stelt dat EFPC geen rekening houdt met aangepaste cookie-uitsluitingen, en dat pagina's die gepersonaliseerde content in PHP genereren, zoals pagina's van membership- en LMS-plugins, mogelijk niet correct werken ermee. Als EFPC is ingeschakeld voor het domein en FastComments SSO is aangezet, controleer dan dat ingelogde pagina's niet worden gedeeld: log in op WordPress en open een post, open daarna dezelfde post in een privé-browservenster. De widget in het privévenster mag jou niet als ingelogd tonen.

De WP Engine CDN serveert de statische assets van de site. Het FastComments script en de API-verzoeken van de widget gaan naar de servers van FastComments, niet naar het domein van de site, dus de WP Engine CDN cachet ze niet.