#### Bijwerken

De plugin wordt bijgewerkt door de map ervan in de repository te vervangen. In een nieuwe branch:

[inline-code-attrs-start title = 'Werk de FastComments Plugin bij'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Push de branch en open pull requests zoals bij de eerste installatie. De plugin detecteert de nieuwe versie bij het eerste WordPress-verzoek na de deployment en werkt indien nodig de databasetabellen bij. De verbinding met FastComments en de plugin-instellingen blijven behouden.

Het `Plugins`-paneel van het VIP Dashboard toont beschikbare updates voor gedeployde plugins ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Verwijderen

Het deactiveren van de plugin verwijdert de verbindingstoken uit de WordPress-database en schrapt het sync-event uit de planning. Deze code wordt alleen uitgevoerd wanneer de plugin wordt gedeactiveerd op het `Plugins`-scherm. Het verwijderen van de regel uit `plugin-loader.php` voert deze code niet uit, en de token en het geplande event blijven in de database staan.

Om een plugin te verwijderen die in code was geactiveerd:

1. Verwijder de regel `wpcom_vip_load_plugin()` uit `/client-mu-plugins/plugin-loader.php` en deploy. Behoud de map `plugins/fastcomments`.
2. Klik op het `Plugins`-scherm op `Activate` onder FastComments als de plugin inactief is, en klik vervolgens op `Deactivate`.
3. Verwijder de map `plugins/fastcomments` uit de repository en deploy.

Reacties die naar WordPress zijn gesynchroniseerd, blijven in de WordPress-database staan, en het reactiegedeelte van het thema wordt weer getoond. Reacties in je FastComments-account worden niet verwijderd. Om eerst recente reacties naar WordPress te kopiëren, voer je `Manually Sync` uit voordat je de plugin verwijdert.