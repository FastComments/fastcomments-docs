Document360 ima opcionu postavku Content Security Policy (CSP) koja ograničava koje eksterne resursi sajt baze znanja može da učita. Ako je omogućena, dodajte FastComments domene u politiku. Ako nije omogućena, nije potrebna nikakva izmena.

1. U portalu baze znanja, idite na `Settings` > `Knowledge base site` > `Security`.
2. Dodajte `https://cdn.fastcomments.com` u polje `Script source`.
3. Dodajte `https://fastcomments.com` u polje `Frame source`.
4. Kliknite na `Save`.

Razdvojite više domena u polju zarezima.

Za FastComments naloge u EU regionu, koristite `https://cdn-eu.fastcomments.com` i `https://eu.fastcomments.com` umesto toga.

Ako se vidžet ne pojavljuje, otvorite developersku konzolu pregledača na stranici članka i proverite da li postoje poruke koje pominju `Content-Security-Policy`.