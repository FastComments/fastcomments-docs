Disse trin gælder for Softr Classic apps.

1. Åbn appen i Softr Studio og gå til den side, der skal have kommentarer.
2. Tilføj en blok, og vælg `Static`, derefter `Custom code`.
3. Åbn blokkens indstillinger og indsæt følgende kode:

[code-example-start config = {}; title = 'FastComments Softr Kode'; code-example-end]

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant ID. Hvis tenant ID'et i kodestykket er `demo`, så log ind og genindlæs denne side, eller erstat `demo` med dit tenant ID.

Klik på `Preview` for at tjekke siden, og udgiv derefter appen.

Widgetten identificerer kommentartråden via sidens URL, så den samme kode kan tilføjes til flere statiske sider, og hver side har sin egen tråd. For en side, der indeholder en Item Details-blok, skal du i stedet bruge koden til [item details](#softr-item-details).