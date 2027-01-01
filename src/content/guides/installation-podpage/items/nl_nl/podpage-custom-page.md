1. Ga in het Podpage dashboard naar `Pages` en open de aangepaste pagina die reacties moet krijgen. Om een nieuwe pagina aan te maken, ga naar `Pages` > `Add Custom Page` en voer een `Page Title` in.
2. Klik in de pagina-inhoudeditor op de `<>` knop om te schakelen naar de HTML-bronweergave.
3. Plak de volgende code op de plek waar de reacties moeten verschijnen, bijvoorbeeld na de laatste alinea van de pagina:

[code-example-start config = {}; title = 'FastComments Podpage Code'; code-example-end]

4. Klik op `Save`.
5. Bekijk de pagina op je website om te bevestigen dat de reactiewidget verschijnt.

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant ID. Als het tenant ID in het fragment `demo` is, log dan in en herlaad deze pagina, of vervang `demo` door je tenant ID.

Als `Draft Mode` aan staat in de pagina-editor, worden wijzigingen aan een bestaande pagina opgeslagen als concept. Klik op `Publish` om ze zichtbaar te maken voor bezoekers.

Het fragment bevat zowel het element waarin de widget rendert als het script dat deze laadt. Er hoeft niets toegevoegd te worden aan het veld `Custom Javascript Code` van de pagina, of aan het sitewide `Custom Code` paneel in `Design` > `Advanced Design`.