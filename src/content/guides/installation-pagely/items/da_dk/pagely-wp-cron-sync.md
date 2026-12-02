Pluginet kopierer nye kommentarer, redigeringer og sletninger fra FastComments til WordPress-databasen med en WP-Cron-hændelse, `fastcomments_cron_hook`. Intervallet indstilles med `Sync Interval` under `Advanced Settings` på FastComments-plugin-siden: hver 24. time (standard), hver time, hvert 15. minut eller hvert 5. minut. En stor indledende kommentarimport fortsætter også i baggrunden gennem engangs-WP-Cron-hændelser.

#### Sådan kører Pagely WP-Cron

På Pagely kører WP-Cron ikke ved sideindlæsninger. En cron på serverniveau kører grundet WordPress-planlagte opgaver hvert tredje minut som standard på VPS-planer, og intervallet kan justeres ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). FastComments-synkroniseringen kører efter planen, uanset om sider serveres fra cachen, op til ca. tre minutter efter, at den er forfalden. Ingen konfigurationsændring er nødvendig.

WordPress-dashboardet kan vise en meddelelse om, at `DISABLE_WP_CRON` er sat til true, og at planlagte opgaver ikke kører. Pagely dokumenterer denne meddelelse som forventet adfærd: planlagte opgaver køres i stedet af server-cronen ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Tjek af synkroniseringshændelsen

Via SSH kan du liste synkroniseringshændelsen og dens næste kørselstidspunkt med WP-CLI eller køre den med det samme:

[inline-code-attrs-start title = 'Tjek FastComments-synkroniseringshændelsen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

En synkronisering kan også startes fra FastComments-plugin-siden med `Manually Sync`.