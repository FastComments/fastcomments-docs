S otvorenom stranicom Lesson u uređivaču predložaka:

1. U liječnom bočnom izborniku odaberite odjeljak `Lesson Body`.
2. Kliknite `Add Content` i odaberite `Code` kao vrstu sadržaja.
3. Zalijepite sljedeći kod u Code blok.
4. Kliknite `Save`.

[code-example-start config = {}; title = 'Kajabi kod za komentare'; isFunctional = false; code-example-end]

Ako isječak sadrži `tenantId: 'demo'`, niste prijavljeni u FastComments. Prijavite se i ponovno kopirajte isječak ili zamijenite `demo` svojim ID-om klijenta (tenant ID).

Kod se prikazuje na svakoj stranici lekcije tečaja. Kada `urlId` nije postavljen, widget koristi adresu trenutne stranice kao identifikator niti, tako da svaka lekcija ima zasebnu nit komentara.