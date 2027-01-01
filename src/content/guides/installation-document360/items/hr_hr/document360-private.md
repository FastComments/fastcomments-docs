Postavke čitačkog pristupa `Private` i `Mixed` u Document360-u kontroliraju tko može otvoriti članak. One ne kontroliraju pristup komentarima članka, koji se pohranjuju u FastComments. Prema zadanim postavkama, podaci o komentarima u FastComments su javno dostupni.

Kôd u ovom vodiču ne prosljeđuje prijavljenog Document360 čitača u FastComments. Čitači privatne baze znanja komentiraju na isti način kao čitači javne baze znanja.

FastComments može autentificirati komentatore putem Single Sign-On (SSO) te može ograničiti čitanje i pisanje komentara na SSO korisnike. Siguran SSO zahtijeva poslužitelj koji za svakog korisnika stvara potpisani payload. FastComments ne nudi gotovu SSO integraciju za Document360.

Pogledajte [SSO dokumentaciju](/guide-customizations-and-configuration.html#sso) i [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments).