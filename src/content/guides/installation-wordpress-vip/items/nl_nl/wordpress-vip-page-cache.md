De WordPress VIP page cache slaat `200`-antwoorden standaard 30 minuten op ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). De FastComments-widget wordt weergegeven in de browser van de bezoeker: de gecachte HTML bevat een `<div id="fastcomments-widget">`-element en een script dat laadt vanaf `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` voor EU-accounts). Voor bezoekers die niet zijn ingelogd op WordPress identificeert de widgetconfiguratie op de pagina alleen de post, zodat dezelfde gecachte pagina aan al deze bezoekers kan worden geleverd. Nieuwe reacties verschijnen zonder dat de cache hoeft te worden gewist.

#### Ingelogde Gebruikers en SSO

Wanneer de SSO-optie van de plugin is ingeschakeld, bevat elke pagina een SSO-payload voor de WordPress-gebruiker die is ingelogd. Verzoeken van ingelogde WordPress-gebruikers omzeilen de page cache, dus een pagina die de SSO-payload van één gebruiker bevat, wordt niet aan een andere bezoeker geleverd.

Dezelfde regel geldt voor de installatiepagina van de plugin en de REST API-verzoeken, die worden verzonden met de login-cookie van de beheerder.

#### De Cache Wissen Na Installatie

Pagina's die zijn gecached voordat de FastComments-installatie was voltooid, bevatten de vorige reactiesectie van het thema totdat hun cache-item verloopt. Om specifieke pagina's onmiddellijk bij te werken, gebruik je een van de [page cache purge tools](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- WordPress admin-werkbalk: open de post terwijl je bent ingelogd en klik op `Purge Page Cache`.
- WordPress admin: ga naar `VIP > Purge Cache`, selecteer `Purge a specific URL` en voer de volledige URL in.
- VIP Dashboard: selecteer de omgeving, ga naar `Performance > Cache`, voer maximaal 4.000 URL's in, één per regel, en selecteer `Purge`.
- VIP-CLI: geef de URL's door aan `cache purge-url`:

[inline-code-attrs-start title = 'Posts wissen met VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` heeft ook een optie om de cache van de hele site te wissen. WordPress VIP waarschuwt dat een volledige purge tijdelijke instabiliteit en prestatieproblemen kan veroorzaken. Gecachte pagina's worden binnen 30 minuten bijgewerkt zonder deze optie.