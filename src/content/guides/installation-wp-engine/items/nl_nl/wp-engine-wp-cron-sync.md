De plugin kopieert nieuwe reacties, bewerkingen en verwijderingen van FastComments naar de WordPress-database met een WP-Cron-event, `fastcomments_cron_hook`. Het interval wordt ingesteld met `Sync Interval` onder `Advanced Settings` op de FastComments-pluginpagina: elke 24 uur (de standaardinstelling), elk uur, elke 15 minuten of elke 5 minuten. Een grote initiële reactie-import wordt ook op de achtergrond voortgezet via eenmalige WP-Cron-events.

#### Standaard WP-Cron-gedrag

Standaard controleert WP-Cron op vervallen events wanneer een pagina wordt geladen, dus events worden alleen uitgevoerd wanneer de site verkeer ontvangt. WP Engine documenteert laag verkeer als de meest voorkomende reden dat een event zijn geplande tijd mist ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Paginaweergaven die vanuit de page cache worden geleverd, worden niet door PHP verwerkt en triggeren WP-Cron niet, dus op een site waar het meeste anonieme verkeer wordt gecached, kan de FastComments-sync later worden uitgevoerd dan het geselecteerde interval.

#### Alternate Cron inschakelen

De Alternate Cron van WP Engine is een service op de server die elke minuut `wp-cron.php` opvraagt en vervallen events uitvoert. Schakel dit in voor elke omgeving waar de plugin actief is:

1. Ga in het WP Engine User Portal naar de pagina `Sites` en selecteer de omgeving.
2. Klik op `Utilities` in het linkermenu. Mogelijk moet je de dropdown `Advanced` uitklappen.
3. Zet de schakelaar `Alternate cron` aan.

Alternate Cron stelt `define( 'DISABLE_WP_CRON', true );` in het `wp-config.php`-bestand van de omgeving in. Die regel handmatig toevoegen schakelt Alternate Cron niet in.

Alternate Cron werkt met de wachtwoordbeveiliging van WP Engine. Het werkt niet op omgevingen die met andere methoden zijn beveiligd, zoals basic authentication, omdat `wp-cron.php` publiek toegankelijk moet blijven. WP-Cron werkt ook niet op sites achter basic authentication.

#### Het sync-event controleren

Via SSH kun je het sync-event en de eerstvolgende uitvoeringstijd opvragen met WP-CLI, of het direct uitvoeren:

[inline-code-attrs-start title = 'Controleer het FastComments Sync Event'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Een sync kan ook worden gestart vanaf de FastComments-pluginpagina met `Manually Sync`.