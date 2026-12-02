De plugin kopieert opmerkingen van FastComments terug naar de WordPress-database met een WP-Cron-event, `fastcomments_cron_hook`. De kopie wordt bewaard voor back-ups en voor plugins die WordPress-opmerkingen lezen. Opmerkingen worden aan bezoekers getoond vanuit FastComments, dus het synchronisatieschema heeft geen invloed op wat bezoekers zien.

#### Synchronisatie-interval

Kies hoe vaak de synchronisatie draait met de instelling `Sync Interval` op de pagina `Advanced Settings` van de plugin:

- Elke 24 uur (standaard)
- Elk uur
- Elke 15 minuten
- Elke 5 minuten

#### Hoe Pantheon WP-Cron uitvoert

De WordPress-upstream van Pantheon schakelt WP-Cron uit bij paginaverzoeken. Pantheon Cron voert in plaats daarvan `wp cron event run --due-now` één keer per uur uit op elke omgeving. Het wordt niet uitgevoerd op omgevingen die inactief zijn en zijn afgeschaald, en een cron-run kan maximaal 180 seconden duren ([Pantheon Docs: Cron for WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

De intervallen `Every 24 hours` en `Every hour` volgen het schema met Pantheon Cron. De intervallen `Every 15 minutes` en `Every 5 minutes` worden maximaal één keer per uur uitgevoerd, tenzij een externe service de cron van de site aanroept. Om cron vaker uit te voeren, beschrijft de documentatie van Pantheon hoe je WP-Cron uitschakelt in `wp-config.php` boven de `require_once` voor `wp-config-pantheon.php`, en `https://example.com/wp-cron.php?doing_wp_cron` aanroept vanaf een externe cron-service, bijvoorbeeld elke 15 minuten.

Op WordPress Multisite is Pantheon Cron standaard uitgeschakeld en wordt standaard WP-Cron uitgevoerd bij paginaverzoeken.

#### Eerste upload van opmerkingen

Tijdens de installatie uploadt de plugin bestaande WordPress-opmerkingen naar FastComments zolang de installatiepagina open is. Als de installatiepagina wordt gesloten voordat de upload klaar is, gaat de upload verder via eenmalige WP-Cron-events, die op Pantheon met Pantheon Cron één keer per uur worden uitgevoerd. Houd de installatiepagina open totdat de upload is voltooid.

#### De synchronisatie handmatig uitvoeren

De synchronisatie kan op elk moment worden gestart vanaf het plugin-dashboard met `Manually Sync`, zoals beschreven in de [WordPress-gids](/guide-installation-wordpress.html). Met Terminus voer je de geplande WP-Cron-events van een omgeving uit:

[inline-code-attrs-start title = 'Geplande cron-events uitvoeren met Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]