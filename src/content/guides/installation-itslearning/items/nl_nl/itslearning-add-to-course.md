itslearning-apps breiden het **Toevoegen**-menu van een cursus uit, en bronnen die met een app zijn gemaakt kunnen aan een plan worden toegevoegd.

#### FastComments toevoegen aan een plan

1. Open de cursus en klik op de titel van het plan. Als het plan niet op de voorpagina van de cursus staat, zoek het dan onder het tabblad **Plannen**.
2. Klik in de sectie **Bronnen en activiteiten** op **Toevoegen**.
3. Klik op **Alles weergeven** om elk beschikbaar brontype te tonen.
4. Selecteer **FastComments**.
5. Zet in de instelling **Zichtbaarheid** van het plan en in de instellingen van de bron **Zichtbaar voor studenten** aan.

Bronnen die vanuit het tabblad **Bronnen** van de cursus worden toegevoegd in plaats van via een plan, worden niet aan een plan toegevoegd.

#### Thread-identiteit

Elke FastComments-bron heeft zijn eigen commentaardraad, gekoppeld aan de LTI resource link ID.
#### Openbare toegang blokkeren (aanbevolen)

Standaard zijn FastComments-commentaargegevens openbaar leesbaar. Iedereen die de URL van een thread of het API-endpoint kan raden, kan de reacties bekijken, zelfs buiten itslearning. Beperk voor cursusdiscussies het bekijken tot gebruikers die FastComments vanuit itslearning starten.

Open je <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget-aanpassingspagina</a> en maak een regel aan met **Require SSO To View Comments** ingeschakeld, en stel vervolgens het beveiligingsniveau in op **Secure SSO**, zodat threads alleen via de ondertekende LTI-launch kunnen worden geladen.

Zie [Commentaarthreads beveiligen met Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) voor de volledige uitleg, inclusief hoe je de regel beperkt tot een enkel domein of pagina.