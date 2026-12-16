Neocities šalje `Content-Security-Policy` zaglavlje sa svakom stranicom. To zaglavlje ograničava koje vanjske resurse stranica može učitavati i s kojima se može komunicirati.

Do 31. listopada 2026. politika za besplatne račune blokirala je skripte u zahtjevu podataka s drugih web stranica i blokirala obrasce u slanju na druge web stranice. Widgeti za komentare koji ovise o bilo čemu od toga nisu radili na besplatnim računima.

Od tog datuma besplatni računi koriste opuštenu politiku:

[inline-code-attrs-start title = 'Neocities Content-Security-Policy za besplatne račune'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

FastComments kod učitava jednu skriptu s `cdn.fastcomments.com` i prikazuje odjeljak s komentarima u iframe-u posluživanom s `fastcomments.com`. Ova politika dopušta oboje. Nije potreban Supporter plan ni ikakva promjena na stranici.

Ako se odjeljak s komentarima ne pojavljuje, otvorite konzolu za razvojne programere u pregledniku na toj stranici i provjerite poruke koje spominju `Content-Security-Policy`.