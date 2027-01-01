Pluginet kopierer nye kommentarer, redigeringer og sletninger fra FastComments til WordPress-databasen med en WP-Cron-hændelse, `fastcomments_cron_hook`. Kopien gemmes til sikkerhedskopier og til plugins, der læser WordPress-kommentarer. Kommentarer vises til besøgende fra FastComments, så synkroniseringsplanen påvirker ikke, hvad besøgende ser.

#### Sådan kører WordPress VIP Cron

WordPress VIP kører WP-Cron-hændelser med Cron Control-pluginet. En runner tjekker for hændelser, der skal køres, hvert 30. sekund og kører dem i containere adskilt fra dem, der betjener webanmodninger. Sidevisninger udløser ikke cron, og `wp-cron.php` er deaktiveret ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

FastComments-synkroniseringen bruger standard WP-Cron-funktionerne og kræver ingen Cron Control-konfiguration. Den kører efter planen uanset webstedstrafik eller sidecaching.

#### Synkroniseringsinterval

Intervallet indstilles med `Sync Interval` under `Advanced Settings` på FastComments-pluginsiden:

- Hvert 24. time (standard)
- Hver time
- Hvert 15. minut
- Hvert 5. minut

WordPress VIPs dokumentation angiver, at cron-hændelser, der kører oftere end hvert 15. minut, [kan påvirke webstedets ydeevne betydeligt](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). Brug et interval på 15 minutter eller længere.

#### Indledende kommentar-upload

Hvis opsætningssiden lukkes, mens eksisterende kommentarer uploades, fortsætter uploaden gennem engangs-hændelser på `fastcomments_send_comments_continue_hook`-hooken. Hver hændelse sender kommentarer i ca. 15 sekunder og planlægger den næste, indtil alle kommentarer er uploadet.

#### Tjek af synkroniseringshændelsen

Med VIP-CLI kan du liste synkroniseringshændelsen og dens næste kørselstidspunkt eller køre den med det samme:

[inline-code-attrs-start title = 'Tjek FastComments-synkroniseringshændelsen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

På et multisite-netværk skal du tilføje `--url=<site-url>` for at vælge webstedet.

En synkronisering kan også startes fra FastComments-pluginsiden med `Manually Sync`. Hændelsen afsluttes uden at synkronisere i et miljø, hvor FastComments er sat på pause, som beskrevet i [Environments and Data Sync](#wordpress-vip-environments).