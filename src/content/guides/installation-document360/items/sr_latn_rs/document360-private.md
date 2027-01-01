Podešavanja pristupa čitaocima u Document360, `Private` i `Mixed`, kontrolišu ko može da otvori članak. Ona ne kontrolišu pristup komentarima tog članka, koji se čuvaju u FastComments. Podrazumevano, podaci o komentarima u FastComments su javno dostupni.

Kod u ovom vodiču ne prosleđuje prijavljenog čitaoca Document360 platforme u FastComments. Čitaoci privatne baze znanja komentarišu na isti način kao čitaoci javne.

FastComments može da autentifikuje komentatore pomoću Single Sign-On (SSO) i može da ograniči čitanje i pisanje komentara na SSO korisnike. Bezbedan SSO zahteva server koji kreira potpisan payload za svakog korisnika. FastComments ne nudi gotovu SSO integraciju za Document360.

Pogledajte [SSO dokumentaciju](/guide-customizations-and-configuration.html#sso) i [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments).