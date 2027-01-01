1. U Podpage nadzornoj ploči idite na `Pages` i otvorite prilagođenu stranicu koja treba imati komentare. Za stvaranje nove stranice idite na `Pages` > `Add Custom Page` i unesite `Page Title`.
2. U uređivaču sadržaja stranice kliknite gumb `<>` za prebacivanje na prikaz HTML izvora.
3. Zalijepite sljedeći kod na mjesto gdje bi se komentari trebali pojaviti, na primjer nakon posljednjeg odlomka stranice:

[code-example-start config = {}; title = 'FastComments Podpage kod'; code-example-end]

4. Kliknite `Save`.
5. Pogledajte stranicu na svojoj web lokaciji kako biste potvrdili da se widget za komentare pojavljuje.

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš ID stanara (tenant ID). Ako je ID stanara u isječku `demo`, prijavite se i ponovno učitajte ovu stranicu, ili zamijenite `demo` svojim ID-om stanara.

Ako je `Draft Mode` uključen u uređivaču stranice, promjene na postojećoj stranici spremaju se u nacrt. Kliknite `Publish` kako bi bile vidljive posjetiteljima.

Isječak sadrži i element u koji se widget renderira te skriptu koja ga učitava. Ništa ne treba dodavati u polje `Custom Javascript Code` stranice niti u panel `Custom Code` za cijelu lokaciju u `Design` > `Advanced Design`.