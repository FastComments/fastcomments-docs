Een WordPress VIP-applicatie heeft één productieomgeving en kan niet-productieomgevingen hebben. Elke nieuwe omgeving heeft een handigheidsdomein, een subdomein van `go-vip.net` of `go-vip.co`. Een niet-productieomgeving kan zijn handigheidsdomein behouden of een aangepast domein gebruiken. Een productieomgeving moet een aangepast domein hebben om te worden gelanceerd ([Convenience domain](https://docs.wpvip.com/domains/convenience-domains/)).

#### Data Sync

Een data sync kopieert de volledige database van de ene omgeving naar de andere en vervangt de domeinen van de bronomgeving door die van de bestemming ([Data sync between environments](https://docs.wpvip.com/databases/data-sync-between-environments/)). De database bevat de FastComments plugin-instellingen en de token die de plugin verbindt met je FastComments-account. Een omgeving die gesynchroniseerd is vanuit productie laadt dezelfde commentaarthreads als productie, omdat de plugin elke thread identificeert via de WordPress post ID.

Sinds versie 3.20.0 detecteert de plugin dat de site op een ander adres draait dan waarop deze was verbonden. Deze detectie wordt niet beïnvloed door de domeinvervanging. De plugin stopt met het synchroniseren van comments en gebruikers in die omgeving en toont een melding in de WordPress admin met drie keuzes:

- `This is a copy`: sync blijft uit en comments zijn alleen-lezen in deze omgeving. Gebruik dit voor niet-productieomgevingen.
- `The site moved`: de verbinding verplaatst naar dit adres en de sync wordt hier hervat. De site op het oude adres stopt met synchroniseren.
- `This is a new site`: de site wordt losgekoppeld van FastComments en de installatie begint opnieuw. Comments in WordPress worden bewaard.

Voordat er een keuze is gemaakt, zijn comments alleen-lezen op niet-productieomgevingen. `wp_get_environment_type()` geeft daar `development`, `staging`, of `local` terug, en de plugin maakt comments alleen-lezen op een gewijzigd adres in elk omgevingstype anders dan `production`.

De keuze wordt opgeslagen in de database van de omgeving. De volgende data sync vanuit productie overschrijft deze, en de melding verschijnt opnieuw.

#### Houd Niet-Productieomgevingen Alleen-Lezen

Om FastComments op alle niet-productieomgevingen te pauzeren zonder na elke data sync een keuze te maken, definieer `FASTCOMMENTS_SAFE_MODE` in `/vip-config/vip-config.php`:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

Met deze constante op `true` staat de sync uit, worden bestaande comments alleen-lezen weergegeven, en is de melding niet nodig. De FastComments-installatie kan niet worden voltooid in een omgeving waar de constante `true` is.

#### Testen van Posten op een Niet-Productieomgeving

Om het posten van comments te testen, laat `FASTCOMMENTS_SAFE_MODE` ongedefinieerd in die omgeving. Als de database is gekopieerd van een verbonden productieomgeving, kies dan `This is a new site`. Voer vervolgens de installatie uit en verbind de omgeving met een apart FastComments-account, zodat testcomments niet worden toegevoegd aan productie-commentaarthreads.

#### Een Site Lancering

Het instellen van een aangepast domein als primaire domein in het VIP Dashboard vervangt het handigheidsdomein in de database. Als de plugin was verbonden terwijl de productieomgeving zijn handigheidsdomein gebruikte, is dit een adreswijziging. Bezoekers kunnen nog steeds comments posten op de productieomgeving, maar de sync is gepauzeerd. Kies `The site moved` in de WordPress admin om deze te hervatten.