HubSpot blogreacties worden per blog in- of uitgeschakeld in de bloginstellingen. Schakel ze uit voordat je FastComments toevoegt, zodat berichten niet twee commentaarformulieren tonen.

1. Klik in je HubSpot-account op het instellingenpictogram in de bovenste navigatiebalk.
2. Ga in de linkerzijbalk naar `Content` > `Blog`.
3. Als het account meer dan één blog heeft, selecteer dan de blog in het vervolgkeuzemenu `Current view`.
4. Klik op het tabblad `Comments`.
5. Zet de schakelaar `Turn on commenting` uit.
6. Klik op `Save`.

Het bewerken van bloginstellingen vereist de Website settings-machtiging in HubSpot.

HubSpot-blogberichtsjablonen geven de native commentaarmodule weer binnen een `{% if group.allow_comments %}`-blok, dus het native commentaarformulier wordt niet langer weergegeven zodra commentaren zijn uitgeschakeld voor de blog.