Pluginet kopierer kommentarer fra FastComments tilbage til WordPress-databasen med en WP-Cron-event, `fastcomments_cron_hook`. Kopien gemmes som backup og til plugins, der læser WordPress-kommentarer. Kommentarer vises til besøgende fra FastComments, så synkroniseringsplanen påvirker ikke, hvad besøgende ser.

#### Synkroniseringsinterval

Vælg, hvor ofte synkroniseringen kører, med indstillingen `Sync Interval` på pluginets `Advanced Settings`-side:

- Hver 24. time (standard)
- Hver time
- Hvert 15. minut
- Hvert 5. minut

#### Sådan kører Kinsta WP-Cron

Kinsta kører et server-cron-job på hvert websted, der kører WP-Cron hvert 15. minut ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress kører også WP-Cron under sideanmodninger, der når WordPress, medmindre `DISABLE_WP_CRON` er sat til `true` i `wp-config.php`. Sider, der serveres fra Kinstas sidecache, når ikke WordPress.

Med server-cron-jobbet kører de daglige, hver time- og 15-minutters-intervaller efter planen uden yderligere konfiguration. 5-minutters-intervallet kører kun så ofte, som WP-Cron gør. Kinsta-support kan sænke server-cron-intervallet for et websted, og det mindste interval, Kinsta tillader for server-cron-jobs, er 5 minutter ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### Indledende kommentar-upload

Under opsætningen uploader pluginet eksisterende WordPress-kommentarer til FastComments, mens opsætningssiden er åben. Hvis opsætningssiden lukkes, før uploaden er færdig, fortsætter uploaden gennem engangs-WP-Cron-events, så den skrider frem, hver gang WP-Cron kører: hvert 15. minut fra Kinstas server-cron, eller hurtigere ved anmodninger, der når WordPress. Hold opsætningssiden åben, indtil uploaden er fuldført.

#### Kørsel af synkronisering manuelt

Synkroniseringen kan startes når som helst fra plugin-dashboardet med `Manually Sync`, som beskrevet i [WordPress-guiden](/guide-installation-wordpress.html). Over SSH kan WP-CLI køre eventen direkte:

[inline-code-attrs-start title = 'Kør FastComments-synkroniseringen med WP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]