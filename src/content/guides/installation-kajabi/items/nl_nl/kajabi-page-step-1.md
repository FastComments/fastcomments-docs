Kajabi websitepagina's en landingspagina's ondersteunen een Custom Code-blok. Kajabi voert JavaScript uit in dit blok wanneer het is verpakt in `<script>`-tags, wat het FastComments-snippet bevat.

1. Open vanuit het Dashboard het tabblad `Website` en open de pagina in de pagina-editor. Landingspagina's worden vermeld onder `Website` > `Landing Pages`.
2. Open de sectie waar de reacties moeten verschijnen en klik op `Add block`.
3. Selecteer `Custom Code`.
4. Plak de volgende code in het veld `Code`.
5. Sla de pagina op.

[code-example-start config = {}; title = 'Kajabi Pagina Reacties Code'; isFunctional = false; code-example-end]

Elke pagina krijgt zijn eigen reactiethread, geïdentificeerd aan de hand van het pagina-adres.

Plak het snippet niet in het gedeelte `Custom Code` van het tabblad `Settings` van de pagina. Kajabi accepteert geen `<script>`-tags in dat veld.