1. Dodajte FastComments dodatak u `/plugins` direktorijum wpcomvip GitHub repozitorijuma aplikacije, kako je opisano u [Add the Plugin to the Repository](#wordpress-vip-add-plugin).
2. Aktivirajte ga dodavanjem `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );` u `/client-mu-plugins/plugin-loader.php`.
3. Da biste sprečili da kopije produkcione baze podataka objavljuju na produkcijske niti komentara, definišite `FASTCOMMENTS_SAFE_MODE` za neprodukciona okruženja u `/vip-config/vip-config.php`, kako je opisano u [Environments and Data Sync](#wordpress-vip-environments).
4. Objedinite promene u granu koja se primenjuje na neprodukciono okruženje, testirajte ih, a zatim ih objedinite u granu koja se primenjuje na produkciju.
5. U WordPress administraciji produkcionog okruženja kliknite na `FastComments` u meniju i završite podešavanje.
6. Dodajte domene sajta na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains).
7. Očistite keš stranica koje bi odmah trebalo da prikazuju novu sekciju komentara. Ostale stranice se ažuriraju kada im istekne keš unos, podrazumevano nakon 30 minuta.