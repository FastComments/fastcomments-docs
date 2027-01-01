De plugin kopieert nieuwe reacties, bewerkingen en verwijderingen van FastComments naar de WordPress-database met een WP-Cron-event, `fastcomments_cron_hook`. De kopie wordt bewaard als back-up en voor plugins die WordPress-reacties lezen. Reacties worden aan bezoekers getoond vanuit FastComments, dus het synchronisatieschema heeft geen invloed op wat bezoekers zien.

#### Hoe WordPress VIP Cron Uitvoert

WordPress VIP voert WP-Cron-events uit met de Cron Control-plugin. Een runner controleert elke 30 seconden op due events en voert ze uit in containers die gescheiden zijn van de containers die webverzoeken afhandelen. Paginaweergaven triggeren cron niet, en `wp-cron.php` is uitgeschakeld ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

De FastComments-synchronisatie gebruikt de standaard WP-Cron-functies en vereist geen Cron Control-configuratie. Het wordt volgens schema uitgevoerd, ongeacht het verkeer op de site of paginacaching.

#### Synchronisatie-interval

Het interval wordt ingesteld met `Sync Interval` onder `Advanced Settings` op de FastComments-pluginpagina:

- Elke 24 uur (standaard)
- Elk uur
- Elke 15 minuten
- Elke 5 minuten

De documentatie van WordPress VIP vermeldt dat cron-events die vaker dan elke 15 minuten draaien [de prestaties van de site aanzienlijk kunnen beïnvloeden](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). Gebruik een interval van 15 minuten of langer.

#### Initiële Reactie-upload

Als de instellingspagina wordt gesloten terwijl bestaande reacties worden geüpload, gaat de upload verder via eenmalige events op de hook `fastcomments_send_comments_continue_hook`. Elk event verstuurt reacties gedurende ongeveer 15 seconden en plant het volgende event, totdat alle reacties zijn geüpload.

#### Het Sync-event Controleren

Met VIP-CLI kunt u het sync-event en de eerstvolgende uitvoeringstijd opvragen, of het direct uitvoeren:

[inline-code-attrs-start title = 'Controleer het FastComments Sync-event'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

Voeg op een multisite-netwerk `--url=<site-url>` toe om de site te selecteren.

Een synchronisatie kan ook worden gestart vanaf de FastComments-pluginpagina met `Manually Sync`. Het event wordt afgesloten zonder te synchroniseren in een omgeving waarin FastComments is gepauzeerd, zoals beschreven in [Environments and Data Sync](#wordpress-vip-environments).