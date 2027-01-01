1. I Podpage-dashboardet, gå til `Pages` og åbn den brugerdefinerede side, der skal have kommentarer. For at oprette en ny side, gå til `Pages` > `Add Custom Page` og indtast en `Page Title`.
2. I sideindholdseditoren, klik på `<>`-knappen for at skifte til HTML-kildevisningen.
3. Indsæt følgende kode, der hvor kommentarerne skal vises, for eksempel efter sidste afsnit på siden:

[code-example-start config = {}; title = 'FastComments Podpage-kode'; code-example-end]

4. Klik på `Save`.
5. Se siden på dit websted for at bekræfte, at kommentar-widgetten vises.

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant-ID. Hvis tenant-ID'et i kodestykket er `demo`, så log ind og genindlæs denne side, eller erstat `demo` med dit tenant-ID.

Hvis `Draft Mode` er aktiveret i sideeditoren, gemmes ændringer af en eksisterende side i et udkast. Klik på `Publish` for at gøre dem synlige for besøgende.

Kodestykket indeholder både det element, som widgetten renderes i, og scriptet, der indlæser den. Der behøver ikke tilføjes noget til sidens `Custom Javascript Code`-felt eller til det webstedsomfattende `Custom Code`-panel under `Design` > `Advanced Design`.