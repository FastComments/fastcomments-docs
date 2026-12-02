Kinsta-sider bruger standard WordPress-plugin-installationsprogrammet. MyKinsta kan opdatere, aktivere og deaktivere plugins, der allerede er installeret, men nye plugins installeres fra WordPress.

#### Installér fra WordPress

1. Log ind på WordPress-dashboardet for siden.
2. Gå til `Plugins > Add New` og søg efter `FastComments`.
3. Klik på `Install Now` og derefter `Activate`.

Pluginet kan også downloades fra [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) og uploades med `Plugins > Add New > Upload Plugin`.

FastComments er ikke på Kinstas [liste over forbudte og inkompatible plugins](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/), så Kinsta blokerer ikke installationen.

#### Kør opsætningen

Klik på `FastComments` i WordPress' venstre navigation og følg opsætningstrinnene. Opsætningen opretter eller forbinder din FastComments-konto, spørger, om kontoen er hostet i EU, og kan uploade eksisterende WordPress-kommentarer. Trinnene er beskrevet i [WordPress-guiden](/guide-installation-wordpress.html).

Kør opsætningen i live-miljøet, som indeholder sidens aktuelle kommentarer. Se `Staging Environments and Domains`, før du tester på et Kinsta staging-miljø.

#### Netværkskrav

Alle anmodninger fra pluginet er udgående HTTPS-anmodninger fra Kinsta-serveren til `fastcomments.com`, eller til `eu.fastcomments.com` for EU-konti. Pluginets REST-ruter under `/wp-json/fastcomments/v1/api/` bruges af pluginets admin-sider og kræver en administrator. Der er ikke behov for indgående firewall-regler eller ændringer i Kinsta-konfigurationen.