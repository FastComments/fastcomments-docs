Neocities šalje `Content-Security-Policy` zaglavlje sa svakom stranom. Ovo zaglavlje ograničava koje eksterne resurse stranica može da učita i sa kojima može da komunicira.

Do 31. oktobra 2026. politika za besplatne naloge je blokirala skripte da zahtevaju podatke sa drugih veb-sajtova i blokirala forme da šalju podatke drugim veb-sajtovima. Vidžeti za komentare koji zavise od bilo čega od ovoga nisu radili na besplatnim nalozima.

Od tog datuma, besplatni nalozi koriste opušteniju politiku:

[inline-code-attrs-start title = 'Neocities Content-Security-Policy za besplatne naloge'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

FastComments kod učitava jednu skriptu sa `cdn.fastcomments.com` i prikazuje sekciju za komentare u iframe-u koji se servira sa `fastcomments.com`. Ova politika dozvoljava oboje. Nije potreban Supporter plan ni bilo kakva izmena sajta.

Ako se sekcija za komentare ne pojavi, otvorite konzolu za razvoj u pregledaču na stranici i proverite da li postoje poruke koje pominju `Content-Security-Policy`.