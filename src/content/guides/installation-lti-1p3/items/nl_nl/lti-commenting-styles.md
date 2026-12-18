Wanneer een docent FastComments toevoegt via de LMS-editor of content picker (een LTI Deep Linking placement), vraagt FastComments welke commenting style gebruikt moet worden. Dit zijn dezelfde drie stijlen als onze Moodle, Open LMS, Chamilo en Open edX plugins.

<div class="screenshot white-bg">
    <div class="title">De Commenting Style Picker</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="De FastComments commenting style picker met de opties Comments, Collab Chat en Collab Chat + Comments" />
</div>

#### Comments

Een gethreadde discussie. Gebruikers plaatsen reacties, reageren, stemmen en gebruiken mentions. **Comments** is standaard geselecteerd en voegt dezelfde comment thread toe als eerdere versies van de integratie.

Launches die niet via de picker gaan, zoals een FastComments activity die vanuit Moodle's activity chooser is toegevoegd, gebruiken altijd deze stijl.

#### Collab Chat

Voor sociale annotatie van een leestekst. De docent geeft de leestekst een titel en plakt de tekst erin. Koppen, lijsten, links, tabellen en opmaak worden behouden, en afbeeldingen worden behouden wanneer ze via `https` laden.

Studenten openen de leestekst in de LMS, markeren een willekeurig fragment en bespreken dat fragment in een chat die direct ernaast opent. Iedereen in de cursus ziet de gemarkeerde fragmenten en kan aan elke discussie deelnemen. Studenten zijn aangemeld via de LTI launch, net zoals bij reacties.

#### Collab Chat + Comments

Dezelfde leestekst met inline discussies, plus een gethreadde commentsectie eronder voor discussie over de leestekst als geheel.

#### Opmerkingen over Leesteksten

- **Elke placement heeft zijn eigen discussies.** Een leestekst die naar een andere cursus wordt gekopieerd, of naar de cursus van volgend semester, begint daar met frisse discussies. De tekst van de leestekst wordt gedeeld.
- **Voeg een nieuwe leestekst toe voor wijzigingen.** Markeringen zijn verankerd aan de exacte tekst van de leestekst. Zodra studenten zijn begonnen met discussiëren, voeg je een nieuwe leestekst toe voor een herziene versie.
- **Geplakte content wordt opgeschoond.** Scripts, styles, embedded frames en al het andere dat geen platte documentopmaak is, worden verwijderd wanneer de leestekst wordt opgeslagen. Leesteksten kunnen na opschoning tot ongeveer 500 KB aan tekst bevatten.
- **Afbeeldingen laden vanaf hun originele host.** Een afbeelding die in een leestekst is geplakt, wordt geladen vanaf waar deze wordt gehost, zonder het pagina-adres van de LMS te versturen, maar die host ziet wel het IP-adres van de student.