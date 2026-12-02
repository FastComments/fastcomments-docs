Spletna mesta in vstopne strani Kajabi podpirajo blok Custom Code. Kajabi izvaja JavaScript v tem bloku, kadar je ta ovit v oznake `<script>`, kar vključuje FastComments izrezek.

1. Na nadzorni plošči odprite zavihek `Website` in odprite stran v urejevalniku strani. Vstopne strani so navedene pod `Website` > `Landing Pages`.
2. Odprite razdelek, kjer naj se komentarji prikažejo, in kliknite `Add block`.
3. Izberite `Custom Code`.
4. Prilepite naslednjo kodo v polje `Code`.
5. Shranite stran.

[code-example-start config = {}; title = 'Koda za komentarje na strani Kajabi'; isFunctional = false; code-example-end]

Vsaka stran prejme svojo nit komentarjev, ki jo določa naslov strani.

Izrezka ne prilepite v območje `Custom Code` na zavihku `Settings` strani. Kajabi v tem polju ne sprejme oznak `<script>`.