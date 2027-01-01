Tema `notmyidea` prikazuje Disqus odjeljak za komentare na člancima kada su postavljeni i `DISQUS_SITENAME` i `SITEURL`. Budući da je `SITEURL` obično prazan tijekom razvoja, Disqus odjeljak može biti odsutan iz lokalnog pregleda, a prisutan na objavljenoj stranici.

Za prikaz samo FastComments-a, uklonite red `DISQUS_SITENAME` iz `pelicanconf.py` i `publishconf.py`, a zatim ponovno generirajte stranicu. Time se također uklanja Disqus skripta za brojanje komentara iz teme i poveznice na komentare na popisima članaka.

Tema `simple` ne uključuje odjeljak za komentare.

Ostale teme mogu imati vlastite postavke za komentare. Pogledajte dokumentaciju teme za njihove nazive i onemogućite ih kako članci ne bi prikazivala dva odjeljka za komentare.