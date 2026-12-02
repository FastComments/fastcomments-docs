I WordPress-administrationspanelen, gå til `Plugins > Add Plugin`, søg efter `FastComments`, klik på `Install Now` og derefter `Activate`. Pluginet kan også downloades fra [wordpress.org](https://wordpress.org/plugins/fastcomments/) og uploades med `Plugins > Add Plugin > Upload Plugin`.

Efter aktivering, klik på `FastComments` i admin-menuen. Opsætningen spørger, om din konto er i EU, forbinder sitet med en FastComments-konto og kan uploade sitets eksisterende WordPress-kommentarer. Lad opsætningssiden være åben, indtil uploaden er færdig. Hvert opsætningstrin samt moderation, notifikationer og SSO er beskrevet i [WordPress-guiden](/guide-installation-wordpress.html).

#### Pagely Plugin-politikker

FastComments er ikke på Pagelys [liste over ikke-tilladte plugins](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed).

Pagely [opdaterer WordPress-plugins automatisk](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), så nye udgivelser af FastComments-pluginet installeres uden manuelle opdateringer.

#### Netværkskrav

Al kommunikation mellem pluginet og FastComments er udgående HTTPS fra WordPress-serveren til `fastcomments.com`, eller `eu.fastcomments.com` for EU-konti. Kommentarer synkroniseres tilbage til WordPress ved, at WordPress-serveren poller FastComments, så FastComments åbner ikke indgående forbindelser til sitet. Pagely kræver kun en support-billet og en IP-allowlist-post i sin WAF for [indgående forbindelser fra eksterne systemer](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), så der er ikke behov for en henvendelse til Pagely-support for FastComments.