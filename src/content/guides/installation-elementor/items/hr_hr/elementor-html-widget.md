Elementor HTML widget prihvaća HTML, CSS i JavaScript te je uključen u besplatni Elementor plugin ([HTML widget](https://elementor.com/help/html-widget/)). Koristite ga za dodavanje komentara na pojedinačnu stranicu, poput landing stranice, bez FastComments plugina.

Prema zadanim postavkama, samo administratori mogu koristiti HTML widget. To se može promijeniti u Elementorovom Role Manageru.

1. Otvorite stranicu u Elementor uređivaču.
2. Povucite `HTML` widget iz panela widgeta na poziciju gdje bi se komentari trebali pojaviti.
3. Zalijepite sljedeći kod u polje `HTML Code`:

[code-example-start config = {}; title = 'FastComments Elementor kod'; code-example-end]

Objavite stranicu ili je ažurirajte ako je već objavljena.

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. Ako je tenant ID u isječku `demo`, prijavite se i ponovno učitajte ovu stranicu, ili zamijenite `demo` s [vašim tenant ID-om](https://fastcomments.com/auth/my-account/get-acct-code).

#### Niti komentara

Isječak identificira nit komentara prema URL-u stranice, pa isti kod može biti zalijepljen na nekoliko stranica i svaka stranica ima svoju nit. Da biste zadržali nit kada se URL promijeni, postavite [URL ID](/guide-customizations-and-configuration.html#url-id) u konfiguraciji, s različitom vrijednošću na svakoj stranici.

#### Koristite jednu metodu po stranici

HTML widget ne uklanja WordPress odjeljak za komentare. Ako stranica također prikazuje WordPress odjeljak za komentare, isključite `Allow Comments` u postavkama stranice.

Nemojte dodavati isječak na objave koje prikazuju komentare putem FastComments plugina. Plugin identificira niti prema WordPress ID-u objave, a isječak prema URL-u stranice, pa bi ta dva prikazivala različite niti. Zakazana sinkronizacija plugina ne kopira komentare objavljene putem isječka u WordPress bazu podataka.