Document360 ima neobaveznu postavku Content Security Policy (CSP) koja ograničava koje vanjske resurse stranica baze znanja može učitati. Ako je omogućena, dodajte FastComments domene u politiku. Ako nije omogućena, nisu potrebne nikakve izmjene.

1. U portalu baze znanja idite na `Settings` > `Knowledge base site` > `Security`.
2. Dodajte `https://cdn.fastcomments.com` u polje `Script source`.
3. Dodajte `https://fastcomments.com` u polje `Frame source`.
4. Kliknite `Save`.

Više domena u jednom polju odvojite zarezima.

Za FastComments račune u EU regiji, umjesto toga koristite `https://cdn-eu.fastcomments.com` i `https://eu.fastcomments.com`.

Ako se widget ne pojavi, otvorite konzolu za razvojne programere u pregledniku na stranici članka i provjerite postoje li poruke koje spominju `Content-Security-Policy`.