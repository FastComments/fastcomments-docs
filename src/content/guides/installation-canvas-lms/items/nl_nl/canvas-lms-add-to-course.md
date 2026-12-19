#### Hoe reacties verschijnen in je cursussen

Zodra de LTI-integratie is ingeschakeld en de External App is geïnstalleerd, werkt FastComments automatisch op basis van de placements die je hebt geconfigureerd:

#### Opdrachtweergave

Als de **Assignment View** placement is ingeschakeld, verschijnen reacties automatisch onder elke opdracht in de cursus. Studenten en docenten zien een geneste reactiesectie wanneer ze een opdracht bekijken. Er is geen extra instelling per opdracht nodig.

Elke opdracht krijgt zijn eigen aparte reactiethread.

#### Rich Content Editor-knop

Als de **Editor Button** placement is ingeschakeld, kunnen docenten FastComments toevoegen aan alle content die de Rich Content Editor gebruikt:

1. Bewerk een **Page**, **Quiz** of **Announcement**.
2. Klik in de werkbalk van de Rich Content Editor op de knop **FastComments**.
3. Kies een commentaarstijl: **Comments**, **Collab Chat** of **Collab Chat + Comments**. Geef bij de Collab Chat-stijlen de leestekst een titel en plak de tekst. Zie [Commentaarstijlen](#canvas-lms-commenting-styles).
4. Klik op **Add**. FastComments wordt in de content ingebed.
5. Sla de pagina op.

Wanneer studenten de pagina bekijken, wordt de ingebedde FastComments geladen met een thread die uniek is voor die pagina.

**Zie je in plaats daarvan een FastComments-link?** Vóór december 2026 voegde de editor-knop een link naar de discussie in in plaats van deze in te bedden. Die links werken nog steeds: studenten kunnen de discussie er via openen. Om deze in de pagina in te bedden, voeg je FastComments opnieuw toe met de editor-knop. De ingebedde thread is een nieuwe, dus bewaar de oude link als daar al een discussie staat die studenten nog moeten kunnen vinden.

#### Modules

Docenten kunnen FastComments ook toevoegen als module-item, wat de gebruikelijke manier is om een Collab Chat-leestekst toe te wijzen:

1. Open de pagina **Modules** van de cursus.
2. Klik op **+** bij een module om een item toe te voegen en kies **External Tool**.
3. Klik op **FastComments** in de lijst.
4. Kies een commentaarstijl en geef bij Collab Chat de leestekst een titel en plak de tekst. Klik op **Add**.
5. Klik op **Add Item**. Publiceer het item wanneer studenten het moeten kunnen zien.

Canvas toont de paginatitel van het module-item op basis van de titel van de leestekst. Studenten openen het item en zien de leestekst, met Collab Chat eraan gekoppeld.

**Staat FastComments niet onder External Tool?** De module-item placement is toegevoegd in december 2026. Canvas leest de placements van een tool wanneer de Developer Key wordt opgeslagen, dus sleutels die daarvoor zijn aangemaakt bieden alleen de placements Assignment View en Editor Button. Een Canvas-beheerder kan dit toevoegen door **Admin > Developer Keys** te openen, de FastComments-sleutel te bewerken en opnieuw op te slaan, zodat Canvas de configuratie opnieuw laadt vanaf je Configuration URL. Als FastComments daarvoor via Dynamic Registration is geïnstalleerd, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">neem contact met ons op</a> en we helpen je de placement toe te voegen. De Editor Button biedt in de tussentijd al elke commentaarstijl.

#### Automatische SSO

Bij elke placement worden studenten automatisch aangemeld via hun Canvas-account. Namen, e-mailadressen en avatars worden gesynchroniseerd via de LTI-launch; een aparte login is niet nodig.

#### Openbare toegang blokkeren (aanbevolen)

Standaard zijn FastComments-reactiegegevens openbaar leesbaar. Iedereen die de URL van een thread of het API-endpoint kan raden, kan de reacties bekijken, ook buiten Canvas. Voor cursusdiscussies wil je het bekijken vrijwel zeker beperken tot alleen ingeschreven studenten.

Open je <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget-aanpassingspagina</a> en maak een regel aan met **Require SSO To View Comments** ingeschakeld, en stel vervolgens het beveiligingsniveau in op **Secure SSO**, zodat threads alleen via de ondertekende LTI-launch kunnen worden geladen.

Zie [Reactiethreads beveiligen met Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) voor de volledige uitleg, inclusief hoe je de regel tot één domein of pagina beperkt.