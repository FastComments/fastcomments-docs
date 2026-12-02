Kinsta-sites gebruiken de standaard WordPress plugin-installatieprocedure. MyKinsta kan plugins die al geïnstalleerd zijn bijwerken, activeren en deactiveren, maar nieuwe plugins worden geïnstalleerd vanuit WordPress.

#### Installeren vanuit WordPress

1. Log in op het WordPress-dashboard van de site.
2. Ga naar `Plugins > Add New` en zoek naar `FastComments`.
3. Klik op `Install Now` en vervolgens op `Activate`.

De plugin kan ook worden gedownload van [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) en worden geüpload via `Plugins > Add New > Upload Plugin`.

FastComments staat niet op Kinsta's [lijst van verboden en incompatibele plugins](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/), dus Kinsta blokkeert de installatie niet.

#### De installatie uitvoeren

Klik op `FastComments` in de linkernavigatie van WordPress en volg de installatiestappen. De installatie maakt een FastComments-account aan of verbindt met je bestaande account, vraagt of het account in de EU wordt gehost en kan bestaande WordPress-reacties uploaden. De stappen worden beschreven in de [WordPress-gids](/guide-installation-wordpress.html).

Voer de installatie uit op de live-omgeving, waar de huidige reacties van de site staan. Zie `Staging Environments and Domains` voordat je test op een Kinsta-stagingomgeving.

#### Netwerkvereisten

Alle verzoeken die de plugin doet zijn uitgaande HTTPS-verzoeken van de Kinsta-server naar `fastcomments.com`, of naar `eu.fastcomments.com` voor EU-accounts. De REST-routes van de plugin onder `/wp-json/fastcomments/v1/api/` worden gebruikt door de beheerpagina's van de plugin en vereisen een beheerder. Er zijn geen inkomende firewallregels of wijzigingen in de Kinsta-configuratie nodig.