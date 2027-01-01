Tema `notmyidea` prikazuje Disqus sekciju za komentare na člancima kada su postavljeni i `DISQUS_SITENAME` i `SITEURL`. Pošto je `SITEURL` obično prazan tokom razvoja, Disqus sekcija može biti odsutna u lokalnom pregledu, a prisutna na objavljenom sajtu.

Da bi se prikazivao samo FastComments, uklonite liniju `DISQUS_SITENAME` iz `pelicanconf.py` i `publishconf.py`, a zatim ponovo generišite sajt. Ovo takođe uklanja skriptu teme za broj Disqus komentara i linkove na komentare u listama članaka.

Tema `simple` ne uključuje sekciju za komentare.

Druge teme mogu imati sopstvene postavke za komentare. Pogledajte dokumentaciju teme za njihova imena i onemogućite ih kako članci ne bi prikazivali dve sekcije za komentare.