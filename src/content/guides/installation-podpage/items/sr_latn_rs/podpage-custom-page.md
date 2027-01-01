1. U Podpage kontrolnom panelu, idite na `Pages` i otvorite prilagođenu stranicu koja treba da ima komentare. Da biste napravili novu stranicu, idite na `Pages` > `Add Custom Page` i unesite `Page Title`.
2. U editoru sadržaja stranice kliknite na dugme `<>` da biste prešli na HTML prikaz izvornog koda.
3. Nalepite sledeći kod na mestu gde komentari treba da se pojave, na primer nakon poslednjeg paragrafa stranice:

[code-example-start config = {}; title = 'FastComments Podpage kod'; code-example-end]

4. Kliknite na `Save`.
5. Pogledajte stranicu na svom sajtu da biste potvrdili da se vidžet za komentare pojavljuje.

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. Ako je tenant ID u isečku `demo`, prijavite se i ponovo učitajte ovu stranicu, ili zamenite `demo` svojim tenant ID-om.

Ako je `Draft Mode` uključen u editoru stranice, izmene postojeće stranice se čuvaju u nacrt. Kliknite na `Publish` da bi bile vidljive posetiocima.

Isečak sadrži i element u koji se vidžet renderuje i skriptu koja ga učitava. Ništa ne treba dodavati u polje `Custom Javascript Code` stranice, niti u panel `Custom Code` na nivou sajta u `Design` > `Advanced Design`.