De plugin kopieert opmerkingen van FastComments terug naar de WordPress-database met een WP-Cron-event, `fastcomments_cron_hook`. De kopie wordt bewaard voor back-ups en voor plugins die WordPress-opmerkingen lezen. Opmerkingen worden aan bezoekers getoond vanuit FastComments, dus het sync-schema heeft geen invloed op wat bezoekers zien.

#### Sync-interval

Kies hoe vaak de sync draait met de instelling `Sync Interval` op de pagina `Advanced Settings` van de plugin:

- Elke 24 uur (standaard)
- Elk uur
- Elke 15 minuten
- Elke 5 minuten

#### Hoe Kinsta WP-Cron uitvoert

Kinsta voert op elke site een server-cronjob uit die WP-Cron elke 15 minuten laat draaien ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress voert WP-Cron ook uit tijdens paginaverzoeken die WordPress bereiken, tenzij `DISABLE_WP_CRON` op `true` is gezet in `wp-config.php`. Pagina's die vanuit Kinsta's page cache worden geleverd, bereiken WordPress niet.

Met de server-cronjob draaien de dagelijkse, uurlijkse en 15-minuten-intervallen volgens schema zonder verdere configuratie. Het interval van 5 minuten draait alleen zo vaak als WP-Cron draait. Kinsta-support kan het interval van de server-cronjob voor een site verlagen, en het minimale interval dat Kinsta toestaat voor server-cronjobs is 5 minuten ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### Initiële upload van opmerkingen

Tijdens de installatie uploadt de plugin bestaande WordPress-opmerkingen naar FastComments terwijl de installatiepagina open is. Als de installatiepagina wordt gesloten voordat de upload klaar is, gaat de upload verder via eenmalige WP-Cron-events, zodat deze telkens vordert wanneer WP-Cron draait: elke 15 minuten via Kinsta's server-cronjob, of eerder bij verzoeken die WordPress bereiken. Houd de installatiepagina open totdat de upload is voltooid.

#### De sync handmatig uitvoeren

De sync kan op elk moment worden gestart vanuit het plugin-dashboard met `Manually Sync`, zoals beschreven in de [WordPress-gids](/guide-installation-wordpress.html). Via SSH kan WP-CLI het event direct uitvoeren:

[inline-code-attrs-start title = 'Voer de FastComments-sync uit met WP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]