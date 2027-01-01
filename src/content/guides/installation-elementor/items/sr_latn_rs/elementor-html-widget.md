HTML vidžet u Elementoru prihvata HTML, CSS i JavaScript, i uključen je u besplatni Elementor dodatak ([HTML widget](https://elementor.com/help/html-widget/)). Koristite ga za dodavanje komentara na pojedinačnu stranicu, kao što je landing stranica, bez FastComments dodatka.

Podrazumevano, samo administratori mogu koristiti HTML vidžet. Ovo se može promeniti u Elementor Role Manager-u.

1. Otvorite stranicu u Elementor editoru.
2. Prevucite `HTML` vidžet iz panela vidžeta na poziciju gde bi komentari trebalo da se pojave.
3. Nalepite sledeći kod u polje `HTML Code`:

[code-example-start config = {}; title = 'FastComments Elementor kod'; code-example-end]

Objavite stranicu, ili je ažurirajte ako je već objavljena.

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. Ako je tenant ID u isečku `demo`, prijavite se i ponovo učitajte ovu stranicu, ili zamenite `demo` sa [vašim tenant ID-om](https://fastcomments.com/auth/my-account/get-acct-code).

#### Niti komentara

Isečak identifikuje nit komentara po URL-u stranice, tako da se isti kod može nalepiti na više stranica i svaka stranica ima svoju nit. Da biste zadržali nit kada se URL promeni, postavite [URL ID](/guide-customizations-and-configuration.html#url-id) u konfiguraciji, sa različitom vrednošću na svakoj stranici.

#### Koristite jednu metodu po stranici

HTML vidžet ne uklanja WordPress sekciju za komentare. Ako stranica takođe prikazuje WordPress sekciju za komentare, isključite `Allow Comments` u podešavanjima stranice.

Ne dodavajte isečak na objave koje prikazuju komentare putem FastComments dodatka. Dodatak identifikuje nite po WordPress ID-u objave, a isečak po URL-u stranice, tako da bi dve metode prikazale različite nite. Zakazana sinhronizacija dodatka ne kopira komentare objavljene putem isečka u WordPress bazu podataka.