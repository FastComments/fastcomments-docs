PressCACHE er Pagelys NGINX-baserede sidecache. FastComments-widgetten renderes i besøgendes browser: den cachede HTML indeholder et `<div id="fastcomments-widget">`-element og et script, der indlæses fra `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` for EU-konti). For besøgende, der ikke er logget ind på WordPress, identificerer widget-konfigurationen på siden kun indlægget, så den samme cachede side kan serveres til alle af dem. Nye kommentarer vises uden en cache-udrensning.

#### Rydning af cachen efter aktivering

Sider, der blev cachet, før pluginet blev aktiveret, indeholder stadig temaets tidligere kommentarsektion. PressCACHE [renser relevante sider automatisk](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work), når et indlæg ændres eller publiceres, men aktivering af et plugin ændrer ikke noget indlæg. Ryd alle cachede sider én gang, når FastComments-opsætningen er færdig, ved at bruge en af metoderne i Pagelys [instruktioner til udrensning](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site):

- WordPress-admin: klik på `Pagely`, derefter `App Dashboard`, og tryk på `Purge All Caches + CDN`.
- Atomic kontrolpanel: klik på `Apps` i venstre menu, vælg appen, klik på CDN-ikonet under appens navn, og klik på `Purge Cache`. Datoen `Last Purged` opdateres til det aktuelle tidspunkt.
- WP-CLI over SSH, fra sitets hjemmemappe ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Ryd Pagelys sidecache og CDN'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Loggede brugere og SSO

Når pluginets SSO-indstilling er aktiveret, indeholder hver side en SSO-payload for den WordPress-bruger, der er logget ind. PressCACHE serverer ikke cachede sider til besøgende, der er logget ind på WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), så en side, der indeholder én brugers SSO-payload, serveres ikke til en anden besøgende.

Pagely kan opsætte [brugerdefinerede cache-nøgler](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), herunder en nøgle, der serverer cachede sider til loggede brugere. Brug ikke en regel, der cacher sider for loggede brugere, mens FastComments SSO er aktiveret.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) leverer sitets statiske aktiver, såsom CSS, JavaScript, billeder og skrifttyper. FastComments-scriptet og widgettens API-anmodninger går til FastComments-servere, ikke til sitets domæne, så PressCDN cacher dem ikke.