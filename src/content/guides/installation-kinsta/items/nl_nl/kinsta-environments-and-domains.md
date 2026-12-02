#### Kinsta Domeinen

FastComments wordt alleen geladen op domeinen die vermeld staan op de [domeinconfiguratiepagina](https://fastcomments.com/auth/my-account/configure-domains) van je account. Voeg elk domein toe waarvandaan de site wordt geserveerd:

- Het aangepaste domein van de site, bijvoorbeeld `example.com`.
- Het tijdelijke domein, `sitename.kinsta.cloud`, als bezoekers of testers dit gebruiken. Het staat vermeld in MyKinsta op de `Domains`-pagina van de site.
- Domeinen van staging-omgevingen, als je FastComments op staging test. Standaard staging-omgevingen gebruiken `stg-sitename-environmentname.kinsta.cloud` en premium staging-omgevingen gebruiken `env-sitename-environmentname.kinsta.cloud`. Oudere staging-omgevingen kunnen `staging-sitename.kinsta.cloud` gebruiken.

#### Staging-omgevingen

Een Kinsta staging-omgeving is een kopie van de live site. De full-page cache van Kinsta is standaard uitgeschakeld op staging, en server-cronjobs van de live omgeving zijn niet actief op staging ([Kinsta Docs: Staging Environments](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

Wanneer een staging-omgeving wordt aangemaakt vanaf een live site waarop FastComments al draait, bevat de gekopieerde database de instellingen van de plugin en de token die deze verbindt met je FastComments-account.

De plugin identificeert de commentaardraad van een post aan de hand van de post-ID, niet op basis van het domein. Een post op een staging-kopie van de site toont dezelfde commentaardraad als de post op live, en reacties die op staging worden geplaatst verschijnen op live. Verwijder testreacties in het FastComments-moderatiedashboard.

De gekopieerde token zorgt ervoor dat de staging-site zijn eigen commentsynchronisatie kan uitvoeren met hetzelfde account. Deactiveer de plugin op staging wanneer deze niet wordt getest. Door de plugin te deactiveren wordt de token verwijderd uit de staging-database en stopt de synchronisatie daar. Dit verandert niets aan de live site.

#### Staging naar live pushen

Kinsta kan bestanden, de database, of beide van staging naar live pushen. Het pushen van de database vervangt de live database, en reacties en andere wijzigingen die op de live site zijn gemaakt sinds de staging-omgeving werd aangemaakt gaan verloren.

Om de FastComments-plugin van staging naar live te verplaatsen, push je alleen `Files`, activeer je de plugin en voer je de FastComments-setup uit op de live site. Door de setup op live uit te voeren worden de huidige reacties van de live site geüpload.