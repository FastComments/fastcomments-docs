Mnoge Hexo teme uključuju postavke za komentarske sustave trećih strana. Ako vaša tema već prikazuje odjeljak za komentare, onemogućite ga u konfiguraciji teme kako objave ne bi prikazivale dva odjeljka za komentare.

Zadana tema, `landscape`, prikazuje odjeljak za komentare na objavama kada je `disqus_shortname` postavljen, ili kada je `valine.enable` `true` te su Valine `appId` i `appKey` postavljeni. Da biste to onemogućili, uklonite vrijednost `disqus_shortname` i postavite `valine.enable` na `false` u konfiguraciji teme (`_config.landscape.yml` u korijenu stranice, ili vlastita `_config.yml` datoteka teme).

Za ostale teme, pogledajte dokumentaciju teme za naziv njezinih postavki komentara.