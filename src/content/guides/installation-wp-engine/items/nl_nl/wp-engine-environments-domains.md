De FastComments widget wordt alleen geladen op domeinen die vermeld staan op de [domeinconfiguratiepagina](https://fastcomments.com/auth/my-account/configure-domains) van je account. Voeg elk domein toe waarop de site wordt geopend.

#### Omgevingsdomeinen

Een WP Engine site kan Productie-, Staging- en Development-omgevingen hebben. Elke omgeving heeft een standaarddomein in het formaat `environmentname.wpenginepowered.com` ([Sites en omgevingen beheren](https://wpengine.com/support/environments/)). Voeg het volgende toe op de domeinconfiguratiepagina:

- De aangepaste domeinen van de productieomgeving, zoals `example.com` en `www.example.com`.
- Het `environmentname.wpenginepowered.com` domein van elke staging- of developmentomgeving waar de plugin actief is.
- Het `environmentname.wpenginepowered.com` domein van productie, als de site op dat domein wordt geopend voordat er een aangepast domein aan is gekoppeld.

#### Omgevingen kopiëren

Een kopie gemaakt met `Push to` of `Pull from` in het User Portal bevat de database wanneer je `Full` kiest, of `Custom` met geselecteerde databasetabellen ([Een omgeving kopiëren](https://wpengine.com/support/copy-site/)). De database bevat de instellingen van de FastComments plugin en de token die de plugin verbindt met je FastComments account. Een stagingomgeving die van productie is gekopieerd, laadt dezelfde commentaarthreads als productie, omdat de plugin elke thread identificeert via de WordPress post ID.

Sinds versie 3.20.0 detecteert de plugin dat de site op een ander adres draait dan waarop deze was verbonden. Het stopt met het synchroniseren van comments en gebruikers in die omgeving en toont een melding in de WordPress admin met drie keuzes:

- `This is a copy`: synchronisatie blijft uit en comments zijn alleen-lezen in deze omgeving. Gebruik dit voor staging- en developmentomgevingen.
- `The site moved`: de verbinding verplaatst naar dit adres en de synchronisatie wordt hier hervat. De site op het oude adres stopt met synchroniseren.
- `This is a new site`: de site wordt losgekoppeld van FastComments en de installatie begint opnieuw. Comments in WordPress worden bewaard.

Totdat een beheerder kiest, kunnen bezoekers van de kopie nog steeds comments plaatsen, en die comments verschijnen op de productiesite. De uitzondering is een omgeving waarin WordPress een omgevingstype anders dan `production` rapporteert. Comments zijn daar alleen-lezen voordat er een keuze is gemaakt. Kies `This is a copy` na het voor het eerst kopiëren van productie naar een omgeving.

Het wijzigen van het WordPress-adres van de productieomgeving van zijn `environmentname.wpenginepowered.com` domein naar een aangepast domein nadat de plugin was verbonden, is ook een adreswijziging. Comments blijven ondertussen werken op een productieomgeving. Kies `The site moved` om de synchronisatie te hervatten.

Om een omgeving gepauzeerd te houden ongeacht zijn adres, voeg `define('FASTCOMMENTS_SAFE_MODE', true);` toe aan zijn `wp-config.php`. Synchronisatie blijft uit en comments zijn alleen-lezen totdat de regel wordt verwijderd.

WP Engine configuraties zoals cache-uitsluitingen worden niet gekopieerd tussen omgevingen. Controleer de `Alternate cron` schakelaar op elke omgeving afzonderlijk.