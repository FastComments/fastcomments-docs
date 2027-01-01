WordPress VIP sidens cache gemmer `200`-svar i 30 minutter som standard ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). FastComments-widgetten renderes i besøgendeens browser: den cachede HTML indeholder et `<div id="fastcomments-widget">`-element og et script, der indlæses fra `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` for EU-konti). For besøgende, der ikke er logget ind på WordPress, identificerer widget-konfigurationen på siden kun indlægget, så den samme cachede side kan serveres til alle af dem. Nye kommentarer vises uden at tømme cachen.

#### Loggede-ind brugere og SSO

Når pluginets SSO-indstilling er aktiveret, indeholder hver side en SSO-payload for den WordPress-bruger, der er logget ind. Anmodninger fra loggede-ind WordPress-brugere omgår sidens cache, så en side, der indeholder én brugers SSO-payload, serveres ikke til en anden besøgende.

Den samme regel gælder for pluginets opsætningsside og dens REST API-anmodninger, som sendes med administratorens login-cookie.

#### Tømning af cachen efter opsætning

Sider, der blev cachet, før FastComments-opsætningen blev fuldført, indeholder temaets tidligere kommentarsektion, indtil deres cache-post udløber. For at opdatere specifikke sider med det samme kan du bruge et af [page cache purge tools](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- WordPress admin-værktøjslinje: åbn indlægget, mens du er logget ind, og klik på `Purge Page Cache`.
- WordPress admin: gå til `VIP > Purge Cache`, vælg `Purge a specific URL`, og indtast den fulde URL.
- VIP Dashboard: vælg miljøet, gå til `Performance > Cache`, indtast op til 4.000 URL'er, én pr. linje, og vælg `Purge`.
- VIP-CLI: send URL'erne til `cache purge-url`:

[inline-code-attrs-start title = 'Tøm indlæg med VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` har også en mulighed for at tømme cachen for hele webstedet. WordPress VIP advarer om, at en fuld tømning kan forårsage midlertidig ustabilitet og ydeevneproblemer. Cachede sider opdateres inden for 30 minutter uden den.