Kod postavlja `urlId`, koji identifikuje nit komentara, na putanju članka. Na primer, članak na `https://docs.example.com/docs/set-up-billing` ima `urlId` `/docs/set-up-billing`. Query parametri, hash URL-a i domen nisu deo vrednosti.

- Promena slug-a članka menja njegovu putanju, i članak tada prikazuje novu, praznu nit. Pravilo preusmeravanja u Document360 ne premešta komentare. Promena samo naslova ne menja slug.
- Članak u podrazumevanom jeziku može biti dostupan i sa i bez koda jezika u URL-u, na primer `/docs/en/set-up-billing` i `/docs/set-up-billing`. Kod uklanja kod podrazumevanog jezika iz putanje tako da oba URL-a prikazuju istu nit.
- Prevodi na druge jezike zadržavaju kod jezika u putanji, tako da svaki prevod ima svoju nit.

Promena `DEFAULT_LANGUAGE` nakon što su komentari ostavljeni menja `urlId` nekih članaka, koji tada prikazuju drugu nit.

Pogledajte [urlId dokumentaciju](/guide-customizations-and-configuration.html#url-id) za više informacija.