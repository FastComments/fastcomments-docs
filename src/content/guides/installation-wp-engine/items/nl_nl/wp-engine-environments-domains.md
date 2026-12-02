De FastComments-widget wordt alleen geladen op domeinen die vermeld staan op de [domeinconfiguratiepagina](https://fastcomments.com/auth/my-account/configure-domains) van je account. Voeg elk domein toe waarop de site wordt geopend.

#### Omgevingsdomeinen

Een WP Engine-site kan Productie-, Staging- en Development-omgevingen hebben. Elke omgeving heeft een standaarddomein in het formaat `environmentname.wpenginepowered.com` ([Sites en omgevingen beheren](https://wpengine.com/support/environments/)). Voeg het volgende toe op de domeinconfiguratiepagina:

- De aangepaste domeinen van de productieomgeving, zoals `example.com` en `www.example.com`.
- Het `environmentname.wpenginepowered.com`-domein van elke staging- of developmentomgeving waar de plugin actief is.
- Het `environmentname.wpenginepowered.com`-domein van productie, als de site op dat domein wordt geopend voordat er een aangepast domein aan is gekoppeld.

#### Omgevingen kopiëren

Een kopie gemaakt met `Push to` of `Pull from` in het User Portal bevat de database wanneer je `Full` kiest, of `Custom` met geselecteerde databasetabellen ([Een omgeving kopiëren](https://wpengine.com/support/copy-site/)). De database bevat de instellingen van de FastComments-plugin, dus een stagingomgeving die van productie is gekopieerd gebruikt hetzelfde FastComments-account en laadt dezelfde commentaarthreads als productie, omdat de plugin elke thread identificeert via de WordPress-post-ID. Reacties die op staging worden geplaatst, verschijnen op de productiesite. Verwijder testreacties na het testen van de FastComments-moderatiepagina.

De gekopieerde database bevat ook de token die de plugin met FastComments verbindt, dus de kopie voert zijn eigen commentsynchronisatie uit met hetzelfde account. Deactiveer de plugin op staging- en developmentomgevingen wanneer deze niet wordt getest. Deactiveren verwijdert de token uit de database van die omgeving en stopt de synchronisatie daar. Het wijzigt niets aan de productiesite.

WP Engine-configuraties zoals cache-uitzonderingen worden niet gekopieerd tussen omgevingen. Controleer de `Alternate cron`-schakelaar op elke omgeving afzonderlijk.