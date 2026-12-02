WP Engine cacherer sider i 600 sekunder (10 minutter) som standard ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). FastComments-widgetten renderes i besøgendes browser: den cachede HTML indeholder et `<div id="fastcomments-widget">`-element og et script, der indlæses fra `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` for EU-konti). For besøgende, der ikke er logget ind på WordPress, identificerer widget-konfigurationen på siden kun indlægget, så den samme cachede side kan serveres til alle. Nye kommentarer vises uden at cache'en skal ryddes.

#### Rydning af cache efter aktivering

Sider, der blev cachet, før pluginet blev aktiveret, indeholder stadig temaets tidligere kommentarsektion, indtil deres cache-post udløber. For at opdatere dem med det samme skal du rydde cache'en én gang, efter FastComments-opsætningen er afsluttet, med en af metoderne fra [Manage Server and Browser Caching](https://wpengine.com/support/cache/):

- WordPress-admin: klik på `WP Engine`-fanen i hovedmenuen, vælg `Caching`, og klik på `Clear All Caches`.
- User Portal: på `Sites`-siden skal du klikke på miljøets navn, vælge `Cache` i venstre menu (under `Manage`) og vælge `Clear all caches`.

`Clear All Caches` fjerner også Edge Full Page Cache, når den er aktiveret.

#### Loggede brugere og SSO

Når pluginets SSO-indstilling er aktiveret, indeholder hver side en SSO-payload for den WordPress-bruger, der er logget ind. WP Engines standard cache-eksklusioner omfatter enhver forespørgsel med en cookie, hvis navn indeholder `wordpress_` og har en værdi sat, hvilket dækker `wordpress_logged_in_`-cookien, og WP Engine oplyser, at [loggede brugersessioner omgår side-cache'en](https://wpengine.com/support/cookies-and-php-sessions/). En side, der indeholder én brugers SSO-payload, serveres derfor ikke til en anden besøgende.

Den samme eksklusion gælder for pluginets REST API-forespørgsler fra opsætningssiden, som sendes med administratorens login-cookie.

#### Edge Full Page Cache og CDN'en

Edge Full Page Cache (EFPC) cacher side-HTML på WP Engines netværk for domæner på Global Edge Security eller Advanced Network. WP Engines dokumentation oplyser, at EFPC ikke respekterer brugerdefinerede cookie-eksklusioner, og at sider, der genererer personaliseret indhold i PHP, f.eks. sider fra medlemskabs- og LMS-plugins, muligvis ikke fungerer korrekt med den. Hvis EFPC er aktiveret for domænet, og FastComments SSO er slået til, skal du kontrollere, at loggede sider ikke deles: log ind på WordPress og åbn et indlæg, og åbn derefter det samme indlæg i et privat browservindue. Widgetten i det private vindue må ikke vise dig som logget ind.

WP Engine CDN-serveren leverer sitets statiske aktiver. FastComments-scriptet og widgettens API-forespørgsler går til FastComments-servere, ikke til sitets domæne, så WP Engine CDN cacher dem ikke.