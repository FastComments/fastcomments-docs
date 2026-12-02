I WordPress-administrationen, gå til `Plugins > Add Plugin`, søg efter `FastComments`, klik på `Install Now` og derefter `Activate`. Pluginet kan også downloades fra [wordpress.org](https://wordpress.org/plugins/fastcomments/) og uploades med `Plugins > Add Plugin > Upload Plugin`.

Efter aktivering, klik på `FastComments` i admin-menuen. Opsætningen spørger, om din konto er i EU, forbinder sitet til en FastComments-konto og kan uploade sitets eksisterende WordPress-kommentarer. Lad opsætningssiden være åben, indtil uploaden er færdig. Hvert opsætningstrin samt moderation, notifikationer og SSO er beskrevet i [WordPress-guiden](/guide-installation-wordpress.html).

#### WP Engine Plugin-politikker

FastComments er ikke på WP Engines [liste over ikke-tilladte plugins](https://wpengine.com/support/disallowed-plugins/). WP Engine oplyser, at denne liste er den eneste sandhedskilde for ikke-tilladte plugins.

#### Netværkskrav

Al kommunikation mellem pluginet og FastComments er udgående HTTPS fra WordPress-serveren til `fastcomments.com`, eller `eu.fastcomments.com` for EU-konti. Kommentarer synkroniseres tilbage til WordPress ved, at WordPress-serveren poller FastComments, så FastComments åbner ikke indgående forbindelser til sitet.

Pluginets opsætningsside kalder admin-only REST API-ruter på sitet under `/wp-json/fastcomments/v1/api/`, anmodet som `/index.php?rest_route=/fastcomments/v1/api/...`. Disse ruter accepterer kun anmodninger fra loggede administratorer.