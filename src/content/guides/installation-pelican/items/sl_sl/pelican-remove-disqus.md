Tema `notmyidea` prikaže Disqus odsek za komentarje na člankih, ko sta nastavljena tako `DISQUS_SITENAME` kot `SITEURL`. Ker je `SITEURL` med razvojem običajno prazen, Disqus odsek morda manjka v lokalnem predogledu, prisoten pa je na objavljenem spletnem mestu.

Če želite prikazati samo FastComments, odstranite vrstico `DISQUS_SITENAME` iz obeh datotek `pelicanconf.py` in `publishconf.py`, nato pa ponovno ustvarite spletno mesto. To odstrani tudi temino skripto za števec Disqus komentarjev in povezave na komentarje v seznamih člankov.

Tema `simple` ne vključuje odseka za komentarje.

Druge teme imajo lahko svoje nastavitve komentarjev. Poiščite njihova imena v dokumentaciji teme in jih onemogočite, da članki ne prikazujejo dveh odsekov za komentarje.