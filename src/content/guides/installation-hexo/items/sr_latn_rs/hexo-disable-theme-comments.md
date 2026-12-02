Mnoge Hexo teme uključuju podešavanja za komentare trećih strana. Ako vaša tema već prikazuje sekciju za komentare, onemogućite je u konfiguraciji teme kako postovi ne bi prikazivali dve sekcije za komentare.

Podrazumevana tema, `landscape`, prikazuje sekciju za komentare na postovima kada je `disqus_shortname` postavljen, ili kada je `valine.enable` `true` i kada su Valine `appId` i `appKey` postavljeni. Da biste ovo onemogućili, uklonite vrednost `disqus_shortname` i postavite `valine.enable` na `false` u konfiguraciji teme (`_config.landscape.yml` u korenom direktorijumu sajta, ili u samoj temi `_config.yml`).

Za druge teme, pogledajte dokumentaciju teme za naziv njenih podešavanja za komentare.