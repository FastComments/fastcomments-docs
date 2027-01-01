Ovi koraci važe za Softr Classic aplikacije.

1. Otvorite aplikaciju u Softr Studio i idite na stranicu koja treba da ima komentare.
2. Dodajte blok i izaberite `Static`, a zatim `Custom code`.
3. Otvorite podešavanja bloka i nalepite sledeći kod:

[code-example-start config = {}; title = 'FastComments Softr kod'; code-example-end]

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. Ako je tenant ID u isečku `demo`, prijavite se i ponovo učitajte ovu stranicu, ili zamenite `demo` svojim tenant ID-jem.

Kliknite na `Preview` da proverite stranicu, a zatim objavite aplikaciju.

Vidžet identifikuje nit komentara preko URL-a stranice, tako da isti kod može biti dodat na više statičkih stranica i svaka stranica ima svoju nit. Za stranicu koja sadrži Item Details blok, koristite umesto toga [item details](#softr-item-details) kod.