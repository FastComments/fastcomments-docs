Koda nastavi `urlId`, ki identificira niti komentarjev, na pot članka. Članek na `https://docs.example.com/docs/set-up-billing` ima na primer `urlId` `/docs/set-up-billing`. Parametri poizvedbe, hash URL-ja in domena niso del vrednosti.

- Sprememba slug-a članka spremeni njegovo pot, nato pa članek prikaže nov, prazen niti. Pravilo preusmeritve v Document360 ne premakne komentarjev. Sama sprememba naslova ne spremeni slug-a.
- Članek v privzetem jeziku je lahko na voljo tako s kot brez jezikovne kode v URL-ju, na primer `/docs/en/set-up-billing` in `/docs/set-up-billing`. Koda odstrani kodo privzetega jezika iz poti, tako da oba URL-ja prikazujeta isti niti.
- Prevodi v drugih jezikih obdržijo svojo jezikovno kodo v poti, zato ima vsak prevod svoj niti.

Sprememba `DEFAULT_LANGUAGE` po tem, ko so bili že pustljeni komentarji, spremeni `urlId` nekaterih člankov, ki nato prikazujejo drugačen niti.

Za več informacij glejte [dokumentacijo urlId](/guide-customizations-and-configuration.html#url-id).