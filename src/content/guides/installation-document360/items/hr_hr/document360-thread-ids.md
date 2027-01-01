Kôd postavlja `urlId`, koji identificira nit komentara, na putanju članka. Na primjer, članak na `https://docs.example.com/docs/set-up-billing` ima `urlId` `/docs/set-up-billing`. Parametri upita, hash URL-a i domena nisu dio vrijednosti.

- Promjena sluga članka mijenja njegovu putanju, i članak tada prikazuje novu, praznu nit. Pravilo preusmjeravanja u Document360 ne premješta komentare. Promjena samo naslova ne mijenja slug.
- Članak u zadanom jeziku može biti dostupan i s i bez jezičnog koda u URL-u, npr. `/docs/en/set-up-billing` i `/docs/set-up-billing`. Kôd uklanja jezični kod zadanog jezika iz putanje tako da oba URL-a prikazuju istu nit.
- Prijevodi na druge jezike zadržavaju svoj jezični kod u putanji, tako da svaki prijevod ima svoju nit.

Promjena `DEFAULT_LANGUAGE` nakon što su komentari ostavljeni mijenja `urlId` nekih članaka, koji tada prikazuju drugu nit.

Pogledajte [urlId dokumentaciju](/guide-customizations-and-configuration.html#url-id) za više informacija.