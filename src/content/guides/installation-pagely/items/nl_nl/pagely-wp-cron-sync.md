De plugin kopieert nieuwe reacties, bewerkingen en verwijderingen van FastComments naar de WordPress-database met een WP-Cron-event, `fastcomments_cron_hook`. Het interval wordt ingesteld met `Sync Interval` onder `Advanced Settings` op de FastComments-pluginpagina: elke 24 uur (de standaardinstelling), elk uur, elke 15 minuten of elke 5 minuten. Een grote initiële reactie-import wordt ook op de achtergrond voortgezet via eenmalige WP-Cron-events.

#### Hoe Pagely WP-Cron Uitvoert

Op Pagely wordt WP-Cron niet uitgevoerd bij pageloads. Een cron op serverniveau voert de geplande WordPress-taken standaard elke drie minuten uit op VPS-plannen, en het interval kan worden aangepast ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). De FastComments-sync wordt op schema uitgevoerd, ongeacht of pagina's uit de cache worden geserveerd, tot ongeveer drie minuten nadat deze gepland stond. Er is geen configuratiewijziging nodig.

Het WordPress-dashboard kan een melding tonen dat `DISABLE_WP_CRON` op true staat en dat geplande taken niet worden uitgevoerd. Pagely documenteert deze melding als verwacht gedrag: geplande taken worden in plaats daarvan door de server-cron uitgevoerd ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Het Sync-Event Controleren

Via SSH kun je het sync-event en de eerstvolgende uitvoeringstijd opvragen met WP-CLI, of het direct uitvoeren:

[inline-code-attrs-start title = 'Controleer het FastComments Sync-Event'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Een sync kan ook worden gestart vanaf de FastComments-pluginpagina met `Manually Sync`.