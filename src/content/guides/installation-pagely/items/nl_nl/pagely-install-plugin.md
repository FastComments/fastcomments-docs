Ga in het WordPress-beheerpaneel naar `Plugins > Add Plugin`, zoek naar `FastComments`, klik op `Install Now` en vervolgens op `Activate`. De plugin kan ook worden gedownload van [wordpress.org](https://wordpress.org/plugins/fastcomments/) en worden geüpload via `Plugins > Add Plugin > Upload Plugin`.

Na activering klik je op `FastComments` in het beheermenu. De installatie vraagt of je account in de EU is, verbindt de site met een FastComments-account en kan de bestaande WordPress-reacties van de site uploaden. Houd de installatiepagina open totdat de upload is voltooid. Elke installatiestap, evenals moderatie, meldingen en SSO, wordt beschreven in de [WordPress-gids](/guide-installation-wordpress.html).

#### Pagely Plugin-beleid

FastComments staat niet op Pagely's [lijst van niet-toegestane plugins](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed).

Pagely [werkt WordPress-plugins automatisch bij](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), dus nieuwe versies van de FastComments-plugin worden geïnstalleerd zonder handmatige updates.

#### Netwerkvereisten

Alle communicatie tussen de plugin en FastComments verloopt via uitgaande HTTPS van de WordPress-server naar `fastcomments.com`, of `eu.fastcomments.com` voor EU-accounts. Reacties worden terug gesynchroniseerd naar WordPress doordat de WordPress-server FastComments pollt, dus FastComments opent geen inkomende verbindingen naar de site. Pagely vereist alleen een supportticket en een IP-allowlist-vermelding in de WAF voor [inkomende verbindingen van externe systemen](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), dus er is geen verzoek aan Pagely support nodig voor FastComments.