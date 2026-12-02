Ga in de WordPress-admin naar `Plugins > Add Plugin`, zoek naar `FastComments`, klik op `Install Now` en daarna op `Activate`. De plugin kan ook worden gedownload van [wordpress.org](https://wordpress.org/plugins/fastcomments/) en worden geüpload via `Plugins > Add Plugin > Upload Plugin`.

Na activering klik je op `FastComments` in het adminmenu. De installatie vraagt of je account in de EU zit, verbindt de site met een FastComments-account en kan de bestaande WordPress-reacties van de site uploaden. Houd de installatiepagina open totdat de upload is voltooid. Elke installatiestap, evenals moderatie, notificaties en SSO, wordt beschreven in de [WordPress-gids](/guide-installation-wordpress.html).

#### WP Engine Pluginbeleid

FastComments staat niet op de [lijst met niet-toegestane plugins](https://wpengine.com/support/disallowed-plugins/) van WP Engine. WP Engine geeft aan dat deze lijst de enige bron van waarheid is voor niet-toegestane plugins.

#### Netwerkvereisten

Alle communicatie tussen de plugin en FastComments verloopt via uitgaande HTTPS van de WordPress-server naar `fastcomments.com`, of `eu.fastcomments.com` voor EU-accounts. Reacties worden teruggesynchroniseerd naar WordPress doordat de WordPress-server FastComments pollt, dus FastComments opent geen inkomende verbindingen naar de site.

De installatiepagina van de plugin roept admin-only REST API-routes aan op de site onder `/wp-json/fastcomments/v1/api/`, aangevraagd als `/index.php?rest_route=/fastcomments/v1/api/...`. Deze routes accepteren alleen verzoeken van ingelogde beheerders.