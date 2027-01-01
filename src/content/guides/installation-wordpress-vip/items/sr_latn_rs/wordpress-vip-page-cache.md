WordPress VIP keš stranice čuva `200` odgovore 30 minuta podrazumevano ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). FastComments vidžet se renderuje u pregledaču posetioca: keširani HTML sadrži element `<div id="fastcomments-widget">` i skriptu koja se učitava sa `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` za EU naloge). Za posetioce koji nisu prijavljeni na WordPress, konfiguracija vidžeta na stranici identifikuje samo objavu, tako da se ista keširana stranica može servisirati svima njima. Novi komentari se pojavljuju bez čišćenja keša.

#### Prijavljeni korisnici i SSO

Kada je SSO opcija dodatka omogućena, svaka stranica sadrži SSO payload za WordPress korisnika koji je prijavljen. Zahtevi prijavljenih WordPress korisnika zaobilaze keš stranica, tako da stranica koja sadrži SSO payload jednog korisnika neće biti servisirana drugom posetiocu.

Isto pravilo važi za stranicu za podešavanje dodatka i njene REST API zahteve, koji se šalju sa kolačićem za prijavu administratora.

#### Čišćenje keša nakon podešavanja

Stranice keširane pre nego što je FastComments podešavanje završeno sadrže prethodnu sekciju komentara teme dok im keš unos ne istekne. Da biste odmah ažurirali određene stranice, koristite jedan od [alata za čišćenje keša stranica](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- WordPress admin traka: otvorite objavu dok ste prijavljeni i kliknite `Purge Page Cache`.
- WordPress admin: idite na `VIP > Purge Cache`, izaberite `Purge a specific URL` i unesite pun URL.
- VIP Dashboard: izaberite okruženje, idite na `Performance > Cache`, unesite do 4.000 URL-ova, jedan po liniji, i izaberite `Purge`.
- VIP-CLI: prosledite URL-ove komandi `cache purge-url`:

[inline-code-attrs-start title = 'Čišćenje objava pomoću VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` takođe ima opciju za čišćenje keša celog sajta. WordPress VIP upozorava da potpuno čišćenje može izazvati privremenu nestabilnost i probleme sa performansama. Keširane stranice se ažuriraju u roku od 30 minuta i bez toga.