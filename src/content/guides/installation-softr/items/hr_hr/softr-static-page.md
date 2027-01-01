Ovi se koraci primjenjuju na Softr Classic aplikacije.

1. Otvorite aplikaciju u Softr Studiju i idite na stranicu koja treba imati komentare.
2. Dodajte blok i odaberite `Static`, a zatim `Custom code`.
3. Otvorite postavke bloka i zalijepite sljedeći kod:

[code-example-start config = {}; title = 'FastComments Softr kod'; code-example-end]

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. Ako je tenant ID u isječku `demo`, prijavite se i ponovno učitajte ovu stranicu, ili zamijenite `demo` svojim tenant ID-om.

Kliknite `Preview` za provjeru stranice, a zatim objavite aplikaciju.

Widget identificira nit komentara prema URL-u stranice, pa se isti kod može dodati na nekoliko statičkih stranica i svaka stranica ima svoju nit. Za stranicu koja sadrži blok Item Details, umjesto toga koristite kod za [item details](#softr-item-details).