Kinsta cacher hele sider på serverniveau og, når Edge Caching er aktiveret, på Cloudflares netværk. FastComments fungerer med begge caches uden eksklusioner eller cacheregler.

#### Anonyme besøgende

Pluginnet udsender et `<div id="fastcomments-widget">`-element og et script, der indlæses fra `cdn.fastcomments.com` og kalder `FastCommentsUI`. Kommentarer indlæses i den besøgendes browser og renderes ikke ind i HTML'en. For besøgende, der ikke er logget ind på WordPress, identificerer widget-konfigurationen på siden kun indlægget, så den samme cachede side kan serveres til alle. Nye kommentarer vises uden at rydde cachen.

#### Loggede brugere og SSO

Når SSO er aktiveret i pluginnet, indeholder sidens HTML SSO-payloaden for den loggede WordPress-bruger. Kinsta serverer ikke cachede sider til loggede brugere:

- Kinstas servercache registrerer WordPress' login-cookies og omgår cachen for disse anmodninger ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching omgår cachen, hvor en bruger er logget ind ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

En brugers SSO-payload gemmes derfor aldrig i en cached side eller serveres til en anden besøgende. SSO-opsætning er beskrevet i [WordPress-guiden](/guide-installation-wordpress.html).

#### Rydning af cachen

Ryd cachen efter installation, konfiguration eller fjernelse af pluginnet, så cachede sider henter ændringen. Cachede sider udløber som standard efter 24 timer.

- I MyKinsta skal du gå til `Sites > sitename > Caching > Server Caching` og klikke på `Clear cache`. Hvis Edge Caching er aktiveret, skal du også rydde den under `Caching > Edge Caching`, hvilket kun rykker edge-cachen.
- I WordPress-dashboardet skal du klikke på `Clear Caches` i admin-værktøjslinjen eller bruge `Kinsta Cache`-siden i venstre navigation. Begge leveres af Kinsta MU-pluginnet, som Kinsta installerer på sine sider.
- Med WP-CLI over SSH skal du køre `wp kinsta cache purge --all`.

Widget-tilpasninger foretaget i FastComments-dashboardet kræver ikke rydning af cachen, da widgetten indlæser dem i browseren.