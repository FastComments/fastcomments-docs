PressCACHE is Pagely's op NGINX gebaseerde pagina-cache. De FastComments widget wordt weergegeven in de browser van de bezoeker: de gecachte HTML bevat een `<div id="fastcomments-widget">` element en een script dat wordt geladen vanaf `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` voor EU-accounts). Voor bezoekers die niet zijn ingelogd op WordPress identificeert de widgetconfiguratie op de pagina alleen de post, dus dezelfde gecachte pagina kan aan allemaal worden geleverd. Nieuwe reacties verschijnen zonder dat de cache hoeft te worden geleegd.

#### De cache legen na activering

Pagina's die zijn gecached vóórdat de plugin werd geactiveerd bevatten nog steeds de vorige reactiesectie van het thema. PressCACHE [leegt relevante pagina's automatisch](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) wanneer een post wordt gewijzigd of gepubliceerd, maar het activeren van een plugin wijzigt geen enkele post. Leeg alle gecachte pagina's één keer nadat de FastComments-installatie is voltooid, met een van de methoden in Pagely's [instructies voor het legen van de cache](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site):

- WordPress admin: klik op `Pagely`, vervolgens op `App Dashboard`, en druk op `Purge All Caches + CDN`.
- Atomic controlepaneel: klik op `Apps` in het linkermenu, selecteer de app, klik op het CDN-pictogram onder de naam van de app, en klik op `Purge Cache`. De datum `Last Purged` wordt bijgewerkt naar de huidige tijd.
- WP-CLI via SSH, vanuit de home directory van de site ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Leeg de Pagely pagina-cache en CDN'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Ingelogde gebruikers en SSO

Wanneer de SSO-optie van de plugin is ingeschakeld, bevat elke pagina een SSO-payload voor de WordPress-gebruiker die is ingelogd. PressCACHE levert geen gecachte pagina's aan bezoekers die zijn ingelogd op WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), dus een pagina die de SSO-payload van één gebruiker bevat wordt niet aan een andere bezoeker geleverd.

Pagely kan [aangepaste cache-sleutels](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules) instellen, inclusief een sleutel die gecachte pagina's levert aan ingelogde gebruikers. Gebruik geen regel die pagina's cached voor ingelogde gebruikers terwijl FastComments SSO is ingeschakeld.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) levert de statische bestanden van de site, zoals CSS, JavaScript, afbeeldingen en fonts. Het FastComments-script en de API-verzoeken van de widget gaan naar de servers van FastComments, niet naar het domein van de site, dus PressCDN cached ze niet.