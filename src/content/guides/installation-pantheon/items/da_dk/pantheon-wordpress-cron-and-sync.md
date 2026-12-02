Pluginet kopierer kommentarer fra FastComments tilbage til WordPress-databasen med en WP-Cron-hændelse, `fastcomments_cron_hook`. Kopien gemmes til sikkerhedskopier og til plugins, der læser WordPress-kommentarer. Kommentarer vises til besøgende fra FastComments, så synkroniseringsplanen påvirker ikke, hvad besøgende ser.

#### Synkroniseringsinterval

Vælg, hvor ofte synkroniseringen kører, med indstillingen `Sync Interval` på pluginets `Advanced Settings`-side:

- Hver 24. time (standard)
- Hver time
- Hvert 15. minut
- Hvert 5. minut

#### Sådan kører Pantheon WP-Cron

Pantheons WordPress-upstream deaktiverer WP-Cron ved sideanmodninger. I stedet kører Pantheon Cron `wp cron event run --due-now` én gang i timen på hvert miljø. Det kører ikke på miljøer, der er inaktive og er lukket ned, og en cron-kørsel kan tage højst 180 sekunder ([Pantheon Docs: Cron for WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Intervallerne `Every 24 hours` og `Every hour` kører efter planen med Pantheon Cron. Intervallerne `Every 15 minutes` og `Every 5 minutes` kører højst én gang i timen, medmindre en ekstern tjeneste kalder sitens cron. For at køre cron oftere beskriver Pantheons dokumentation, hvordan man deaktiverer WP-Cron i `wp-config.php` over `require_once` for `wp-config-pantheon.php` og kalder `https://example.com/wp-cron.php?doing_wp_cron` fra en ekstern cron-tjeneste, f.eks. hvert 15. minut.

På WordPress Multisite er Pantheon Cron deaktiveret som standard, og standard WP-Cron kører ved sideanmodninger.

#### Indledende kommentar-upload

Under opsætningen uploader pluginet eksisterende WordPress-kommentarer til FastComments, mens opsætningssiden er åben. Hvis opsætningssiden lukkes, før uploaden er færdig, fortsætter uploaden gennem engangs-WP-Cron-hændelser, som på Pantheon kører med Pantheon Cron én gang i timen. Hold opsætningssiden åben, indtil uploaden er fuldført.

#### Kørsel af synkronisering manuelt

Synkroniseringen kan startes når som helst fra plugin-dashboardet med `Manually Sync`, som beskrevet i [WordPress-guiden](/guide-installation-wordpress.html). Med Terminus kan du køre de planlagte WP-Cron-hændelser for et miljø:

[inline-code-attrs-start title = 'Kør planlagte cron-hændelser med Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]