Når en underviser tilføjer FastComments gennem LMS-editoren eller indholdsvælgeren (en LTI Deep Linking-placering), spørger FastComments, hvilken kommentarstil der skal bruges. Dette er de samme tre stilarter som vores Moodle-, Open LMS-, Chamilo- og Open edX-plugins.

<div class="screenshot white-bg">
    <div class="title">Vælgeren til kommentarstil</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="FastComments-vælgeren til kommentarstil med mulighederne Comments, Collab Chat og Collab Chat + Comments" />
</div>

#### Comments

En trådet diskussion. Brugere opretter kommentarer, svarer, stemmer og bruger omtaler. **Comments** er valgt som standard og tilføjer den samme kommentartråd som tidligere versioner af integrationen.

Opslag, der ikke går gennem vælgeren, f.eks. en FastComments-aktivitet tilføjet fra Moodles aktivitetsvælger, bruger altid denne stil.

#### Collab Chat

Til social annotering af en tekst. Underviseren giver teksten en titel og indsætter dens indhold. Overskrifter, lister, links, tabeller og formatering bevares, og billeder bevares, når de indlæses over `https`.

Studerende åbner teksten i LMS'en, markerer et vilkårligt afsnit og diskuterer det afsnit i en chat, der åbner lige ved siden af. Alle på kurset ser de markerede afsnit og kan deltage i hver diskussion. Studerende er logget ind via LTI-opslaget, ligesom ved kommentarer.

#### Collab Chat + Comments

Den samme tekst med indlejrede diskussioner samt en trådet kommentarsektion under den til diskussion af teksten som helhed.

#### Bemærkninger om tekster

- **Hver placering har sine egne diskussioner.** En tekst, der kopieres til et andet kursus eller til næste termins kursus, starter med friske diskussioner der. Tekstens indhold deles.
- **Tilføj en ny tekst ved ændringer.** Markeringer er forankret i tekstens præcise indhold. Når studerende er begyndt at diskutere den, skal du tilføje en ny tekst for en revideret version.
- **Indsat indhold renses.** Scripts, styles, indlejrede frames og alt andet, der ikke er almindelig dokumentformatering, fjernes, når teksten gemmes. Tekster kan være på op til ca. 500 KB tekst efter rensning.
- **Billeder indlæses fra deres oprindelige vært.** Et billede, der indsættes i en tekst, indlæses fra der, hvor det hostes, uden at sende LMS-sidens adresse, men værten ser den studerendes IP-adresse.