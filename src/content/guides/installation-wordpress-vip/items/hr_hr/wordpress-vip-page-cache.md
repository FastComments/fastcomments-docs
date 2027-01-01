WordPress VIP predmemorija stranice pohranjuje `200` odgovore 30 minuta prema zadanim postavkama ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). FastComments widget se renderira u pregledniku posjetitelja: predmemorirani HTML sadrži element `<div id="fastcomments-widget">` i skriptu koja se učitava s `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` za EU račune). Za posjetitelje koji nisu prijavljeni na WordPress, konfiguracija widgeta na stranici identificira samo objavu, pa se ista predmemorirana stranica može poslužiti svima. Novi komentari pojavljuju se bez čišćenja predmemorije.

#### Prijavljeni korisnici i SSO

Kada je SSO opcija dodatka omogućena, svaka stranica sadrži SSO payload za WordPress korisnika koji je prijavljen. Zahtjevi prijavljenih WordPress korisnika zaobilaze predmemoriju stranice, pa stranica koja sadrži SSO payload jednog korisnika ne poslužuje se drugom posjetitelju.

Isto pravilo vrijedi za stranicu postavki dodatka i njezine REST API zahtjeve, koji se šalju s kolačićem prijave administratora.

#### Čišćenje predmemorije nakon postavljanja

Stranice predmemorirane prije završetka postavljanja FastComments sadrže prethodni odjeljak komentara teme dok ne istekne njihov unos u predmemoriji. Za trenutno ažuriranje određenih stranica koristite jedan od [alata za čišćenje predmemorije stranica](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- WordPress administracijska alatna traka: otvorite objavu dok ste prijavljeni i kliknite `Purge Page Cache`.
- WordPress administracija: idite na `VIP > Purge Cache`, odaberite `Purge a specific URL` i unesite cijeli URL.
- VIP Dashboard: odaberite okruženje, idite na `Performance > Cache`, unesite do 4.000 URL-ova, jedan po retku, i odaberite `Purge`.
- VIP-CLI: proslijedite URL-ove naredbi `cache purge-url`:

[inline-code-attrs-start title = 'Brisanje objava pomoću VIP-CLI-ja'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` također ima opciju čišćenja predmemorije cijele stranice. WordPress VIP upozorava da potpuno čišćenje može uzrokovati privremenu nestabilnost i probleme s performansama. Predmemorirane stranice ažuriraju se u roku od 30 minuta i bez toga.