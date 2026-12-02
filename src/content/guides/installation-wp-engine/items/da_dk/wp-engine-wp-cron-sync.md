Pluginet kopierer nye kommentarer, redigeringer og sletninger fra FastComments til WordPress-databasen med en WP-Cron-hændelse, `fastcomments_cron_hook`. Intervallet indstilles med `Sync Interval` under `Advanced Settings` på FastComments-plugin-siden: hver 24. time (standard), hver time, hvert 15. minut eller hvert 5. minut. En stor indledende kommentarimport fortsætter også i baggrunden gennem engangs-WP-Cron-hændelser.

#### Standard WP-Cron-adfærd

Som standard kontrollerer WP-Cron for forfaldne hændelser, når en side indlæses, så hændelser køres kun, når siden modtager trafik. WP Engine dokumenterer lav trafik som den mest almindelige årsag til, at en hændelse går glip af sit planlagte tidspunkt ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Sidevisninger, der serveres fra side-cachen, behandles ikke af PHP og udløser ikke WP-Cron, så på et websted, hvor det meste af anonym trafik er cachet, kan FastComments-synkroniseringen køre senere end det valgte interval.

#### Aktivering af Alternate Cron

WP Engines Alternate Cron er en tjeneste på serveren, der anmoder om `wp-cron.php` hvert minut og kører hændelser, der er forfaldne. Aktivér den for hvert miljø, hvor pluginet er aktivt:

1. I WP Engine User Portal skal du gå til `Sites`-siden og vælge miljøet.
2. Klik på `Utilities` i menuen til venstre. Du skal muligvis udvide `Advanced`-dropdownen.
3. Slå `Alternate cron`-kontakten til.

Alternate Cron sætter `define( 'DISABLE_WP_CRON', true );` i miljøets `wp-config.php`. At tilføje den linje manuelt aktiverer ikke Alternate Cron.

Alternate Cron fungerer med WP Engines adgangskodebeskyttelse. Det fungerer ikke på miljøer, der er beskyttet med andre metoder, såsom basic authentication, fordi `wp-cron.php` skal forblive offentligt tilgængelig. WP-Cron fungerer heller ikke på websteder bag basic authentication.

#### Tjek af synkroniseringshændelsen

Over SSH kan du liste synkroniseringshændelsen og dens næste kørselstidspunkt med WP-CLI eller køre den med det samme:

[inline-code-attrs-start title = 'Tjek FastComments-synkroniseringshændelsen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

En synkronisering kan også startes fra FastComments-plugin-siden med `Manually Sync`.