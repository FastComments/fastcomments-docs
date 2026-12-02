#### Platformdomeinen

Elke Pantheon-omgeving wordt aangeboden op een platformdomein:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastComments wordt alleen geladen op domeinen die vermeld staan op de [domeinconfiguratiepagina](https://fastcomments.com/auth/my-account/configure-domains) van je account. Voeg het aangepaste domein van de Live-site toe, evenals elk platformdomein waarop je de site bekijkt met FastComments ingeschakeld.

#### Code en content tussen omgevingen

Code gaat omhoog van Dev naar Test naar Live via deploys. Content gaat omlaag: elke omgeving heeft zijn eigen database en bestanden, en Test en Dev kunnen worden ververst met een kopie van de database van Live. De FastComments-plugin of -module moet daarom op elke omgeving apart worden geactiveerd of ingeschakeld, en de instellingen worden per omgeving opgeslagen.

Wanneer Test of Dev een kopie van de database van Live ontvangt, bevat de kopie ook de FastComments-instellingen die op Live zijn opgeslagen.

#### Commentaarthreads op Dev en Test

De commentaarthread van een pagina wordt geïdentificeerd aan de hand van de content-ID, niet aan de hand van het domein. De WordPress-plugin gebruikt de post-ID, en de Drupal-module gebruikt `drupal-<entity type>-<entity ID>` tenzij het veld een aangepaste identificatie instelt. Wanneer Dev of Test een kopie van de database van Live heeft en hetzelfde FastComments-account gebruikt, toont een post op Dev of Test dezelfde commentaarthread als op Live, en commentaar dat daar wordt geplaatst, verschijnt op Live. Verwijder testcommentaar in het FastComments-moderatiedashboard.

Op WordPress bevat de gekopieerde database ook de token die de plugin verbindt met FastComments, dus de Dev- of Test-site voert zijn eigen commentsynchronisatie uit met hetzelfde account. Deactiveer de plugin op Dev en Test wanneer deze niet wordt getest. Door deactivering wordt de token verwijderd uit de database van die omgeving en stopt de synchronisatie daar. Live wordt niet gewijzigd.

#### Slapende omgevingen

Pantheon Cron wordt niet uitgevoerd op omgevingen die inactief zijn en zijn afgesloten (spun down). Op WordPress wordt de synchronisatie van de plugin niet uitgevoerd op een omgeving zolang deze is afgesloten. De widget is niet afhankelijk van cron.