Deze gids behandelt het toevoegen van FastComments aan een Moodle 4.x cursus nadat een sitebeheerder de tool heeft geregistreerd en ingesteld om te verschijnen in de activiteitenkiezer. Als FastComments nog niet is geregistreerd, raadpleeg dan eerst de Moodle registratiegids.

#### Open de Cursus in Bewerkmodus

1. Log in op Moodle als een Bewerkende Docent (of hoger) voor de cursus.
2. Open de cursus.
3. Zet **Bewerkmodus** aan met de schakelaar in de rechterbovenhoek van de cursuskop.

Moodle 4.x verving de verouderde "Voeg een activiteit of hulpbron toe" dropdown die 3.x gebruikte door een volledig-scherm activiteitenkiezerdialoog. Moodle 4.5 behoudt dezelfde kiezer maar voegt een rij met sterren/favorieten bovenaan toe, dus FastComments eenmaal vastpinnen maakt het sneller bereikbaar in latere secties.

#### Voeg de FastComments Activiteit Toe

1. Scroll naar de cursussectie (onderwerp of week) waar de discussie thuishoort.
2. Klik op **Voeg een activiteit of hulpbron toe** onderaan die sectie.
3. Selecteer in de kiezerdialoog **FastComments**. Als je het niet ziet, ga dan naar de valkuilensectie hieronder.

Het instellingenformulier van de activiteit opent. De velden die ertoe doen:

- **Activiteitsnaam** (verplicht). Getoond op de cursuspagina en in het cijferoverzicht. Voorbeeld: `Week 3 Discussion`.
- **Activiteitsomschrijving**. Optionele introductietekst die boven de commentaardraad wordt weergegeven.
- **Toon omschrijving op cursuspagina**. Vink dit aan als je de omschrijving zichtbaar wilt hebben zonder in de activiteit te klikken.
- **Voorgeconfigureerde tool**. Ingesteld op `FastComments` (automatisch geselecteerd wanneer gestart vanuit de kiezer). Niet wijzigen.
- **Startvenster**. Ingesteld op **Nieuw venster**. Zie de valkuilensectie voor waarom "Zelfde venster" in sommige Moodle-implementaties problemen geeft.
- **Tool URL**, **Openbare sleutel**, **Gedeeld geheim**, **Aangepaste parameters**. Laat leeg. Dynamische Registratie heeft deze op siteniveau afgehandeld.

Scroll naar beneden en klik op **Opslaan en terugkeren naar cursus** (of **Opslaan en weergeven** om de activiteit meteen te openen).

De activiteit verschijnt als een rij in de sectie met het FastComments-pictogram. Studenten klikken op de rij om de commentaardraad te openen.

#### Embed FastComments Inline met de Editor

Voor een draad binnen een Pagina, Boekhoofdstuk, Les, of elke andere hulpbron die de Atto of TinyMCE editor gebruikt:

1. Open de hulpbron in bewerkmodus.
2. Plaats de cursor waar de draad moet verschijnen.
3. Klik in de werkbalk van de editor op de knop **LTI** / **Externe tool**. In Atto heet deze "LTI Advantage-inhoud invoegen". In TinyMCE (standaard in Moodle 4.3+) staat deze onder het **Meer** menu als **Externe tools**.
4. Kies **FastComments** uit de toollenlijst.
5. FastComments vraagt om een commentaarstijl. Houd **Comments** aan voor een commentaardraad, of kies **Collab Chat** (of **Collab Chat + Comments**) en plak een leestekst die studenten inline kunnen markeren en bespreken. Klik op **Toevoegen**. Zie [Commentaarstijlen](#lti-commenting-styles).
6. De editor voegt een LTI-placeholderblok in. Sla de hulpbron op.

Elke ingebedde instantie is een aparte draad gekoppeld aan de deep-link content item ID, dus een Pagina met drie FastComments-embeds krijgt drie onafhankelijke draden.

#### Toegangsbeperkingen en Groepsinstellingen

De standaard Moodle activiteitsinstellingen zijn van toepassing op FastComments-activiteiten:

- **Algemene module-instellingen** > **Groepsmodus**. Dit instellen op **Aparte groepen** of **Zichtbare groepen** splitst FastComments niet automatisch op in draden per groep. Moodle's groepsmodus filtert alleen het cijferoverzicht en de ledenlijst. Om een aparte draad per groep te draaien, voeg één FastComments-activiteit per groep toe en gebruik **Toegang beperken** om elke activiteit af te bakenen.
- **Toegang beperken** > **Beperking toevoegen**. Ondersteunt de standaard Moodle-voorwaarden: **Datum**, **Cijfer**, **Groep**, **Groepering**, **Gebruikersprofiel**, en geneste beperkingssets. Gebruik **Groep** om een FastComments-activiteit te koppelen aan één groep.
- **Activiteitenvoltooiing**. Stel in op **Studenten moeten deze activiteit bekijken om deze te voltooien** als je voltooiingsregistratie wilt. FastComments rapporteert momenteel geen voltooiingsgebeurtenis terug aan Moodle naast de launch.

#### Roltoewijzing

FastComments leest de LTI `roles` claim die Moodle bij elke launch meestuurt en wijst deze als volgt toe:

- Moodle **Manager** of **Sitebeheerder** -> FastComments **admin**
- Moodle **Bewerkende docent** of **Niet-bewerkende docent** -> FastComments **moderator**
- Moodle **Student** -> FastComments **commenter**
- Moodle **Gast** -> alleen-lezen

Admins kunnen elke reactie verwijderen, gebruikers verbannen en draadinstellingen bewerken. Moderators kunnen reacties binnen de draad waarin ze zijn gestart verwijderen en goedkeuren. Aangepaste Moodle-rollen erven de toewijzing van het archetype waarvan ze zijn gekloond.

#### Wat Studenten Zien

Studenten klikken op de FastComments-activiteit (of scrollen naar het ingebedde blok binnen een Pagina of Boek). Moodle stuurt hun identiteit via de LTI launch naar FastComments:

- Geen inlogscherm. FastComments logt ze in met het Moodle-account.
- Hun weergavenaam, e-mail en avatar komen van Moodle.
- De draad is afgebakend tot `(Moodle site, cursus, resource link ID)`, dus dezelfde activiteit gedupliceerd naar een andere cursus krijgt een nieuwe draad.
- Geneste reacties, stemmen en meldingen werken hetzelfde als in een standalone FastComments-draad.

#### Blokkeer Openbare Toegang (Aanbevolen)

Standaard zijn FastComments commentaargegevens publiek leesbaar. Iedereen die de URL van een draad of API-endpoint kan raden, kan de reacties bekijken, zelfs buiten Moodle. Voor cursusdiscussies wil je vrijwel zeker het bekijken beperken tot alleen ingeschreven studenten.

Open je <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget-aanpassingspagina</a> en maak een regel aan met **Require SSO To View Comments** ingeschakeld, en stel vervolgens het beveiligingsniveau in op **Secure SSO** zodat draden alleen via de ondertekende LTI launch kunnen worden geladen.

Zie [Commentaardraden Beschermen Met Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) voor de volledige uitleg, inclusief hoe je de regel afbakent tot één domein of pagina.

#### Moodle Valkuilen

**FastComments ontbreekt in de activiteitenkiezer.** De sitebeheerder heeft de tool geregistreerd maar **Tool configuration usage** niet ingesteld op **Show in activity chooser and as a preconfigured tool**. Los dit op onder **Sitebeheer** > **Plugins** > **Activiteitsmodules** > **Externe tool** > **Beheer tools** > tandwielpictogram op de FastComments-tegel.

**Launch mislukt of toont een leeg frame bij instelling "Zelfde venster".** Moodle's sessiecookies gebruiken standaard `SameSite=Lax`, en sommige browsers verwijderen deze bij de cross-site POST die LTI 1.3 gebruikt om terug te keren van FastComments. Stel **Startvenster** in op **Nieuw venster** voor de activiteit. Dit is een harde eis voor ingebedde FastComments binnen een Pagina of Boek, aangezien het editor-ingebedde launchpad altijd een nieuw venster opent.

**De `iss` claim is de Moodle site-URL, geen tenant-ID.** FastComments gebruikt de Moodle site-URL (de `wwwroot` configuratiewaarde) als de LTI issuer. Als je Moodle-instantie naar een nieuw domein verhuist of je wijzigt `wwwroot`, blijven bestaande FastComments-draden gekoppeld aan de oude issuer en komen ze niet overeen met nieuwe launches. Registreer de tool opnieuw tegen de nieuwe URL en migreer indien nodig draden via de FastComments-beheeromgeving.

**Activiteitsbackup en herstel.** Het maken van een backup van een cursus en deze herstellen in een nieuwe cursus creëert nieuwe resource link ID's, dus de herstelde FastComments-activiteiten beginnen met lege draden. De originele cursus behoudt de originele draden. Dit is bedoeld gedrag, geen bug.

**Moodle 4.5 TinyMCE standaard.** Moodle 4.5 wordt geleverd met TinyMCE als standaardeditor voor nieuwe installaties. De knop Externe tool bevindt zich onder het **Meer** (`...`) menu in plaats van in de hoofdbalk. Oudere sites die zijn geüpgraded vanaf 4.1 behouden Atto tenzij een beheerder de standaard heeft gewijzigd.