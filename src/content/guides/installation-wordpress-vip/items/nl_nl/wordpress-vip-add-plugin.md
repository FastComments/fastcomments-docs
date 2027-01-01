Op WordPress VIP kunnen plugins niet worden geïnstalleerd, bijgewerkt of verwijderd via de WordPress admin. Ze worden toegevoegd door hun bestanden te committen aan de `/plugins` directory van de wpcomvip GitHub-repository van de applicatie ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP vraagt om een aparte pull request per plugin.

Elke omgeving deployt vanaf één branch van de repository. De branch wordt weergegeven in het VIP Dashboard onder `Code > Repository Management` voor de geselecteerde omgeving. Vervang in de volgende commando's `<repository>` door de repositorynaam en `<non-production-branch>` door de branch die deployt naar een non-productieomgeving:

[inline-code-attrs-start title = 'Voeg de FastComments Plugin toe'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

Het archief is de huidige release van [wordpress.org](https://wordpress.org/plugins/fastcomments/). Het wordt uitgepakt naar `plugins/fastcomments`, en het hoofdbestand van de plugin is `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Open een pull request vanaf `add/fastcomments` richting de non-productiebranch. Het mergen ervan deployt de code naar die omgeving. Na het testen opent u een tweede pull request vanaf `add/fastcomments` richting de branch die deployt naar productie.

Deze stappen gelden voor omgevingen die Default Deployment gebruiken. Een omgeving die Custom Deployment gebruikt, deployt code vanuit een andere repository. Voeg in dat geval de plugin toe aan de `/plugins` directory daar.

#### Bestandssysteem

Applicatiecontainers op WordPress VIP zijn read-only, en plugins die bestanden schrijven naar het lokale bestandssysteem werken niet zonder aanpassingen ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)). De FastComments plugin schrijft geen bestanden. Het slaat zijn instellingen op als WordPress options en zijn sync-status in twee databasetabellen, `fastcomments_comment_ids` en `fastcomments_event_ids`, met het tabelprefix van de site.

#### Uitgaande verzoeken

Alle communicatie tussen de plugin en FastComments is uitgaande HTTPS van de WordPress-server naar `fastcomments.com`, of `eu.fastcomments.com` voor EU-accounts, via de WordPress HTTP API. FastComments opent geen inkomende verbindingen naar de site.

De plugin verstuurt deze verzoeken tijdens de installatie, wanneer de sync draait, wanneer een beheerder de sync- en SSO-instellingen van de plugin gebruikt, en, met SSO ingeschakeld, wanneer een WordPress-gebruiker wordt aangemaakt of gewijzigd. Het verstuurt geen verzoeken naar FastComments tijdens het renderen van een post. De browser van de bezoeker laadt de reacties.