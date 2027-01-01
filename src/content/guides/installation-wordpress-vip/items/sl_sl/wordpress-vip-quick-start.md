1. Dodajte vtičnik FastComments v mapo `/plugins` repozitorija wpcomvip aplikacije, kot je opisano v [Dodajanje vtičnika v repozitorij](#wordpress-vip-add-plugin).
2. Aktivirajte ga z dodajanjem `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );` v `/client-mu-plugins/plugin-loader.php`.
3. Da preprečite, da bi kopije produkcijske podatkovne zbirke objavljale v produkcijske niti komentarjev, definirajte `FASTCOMMENTS_SAFE_MODE` za ne-produkcijska okolja v `/vip-config/vip-config.php`, kot je opisano v [Okolja in sinhronizacija podatkov](#wordpress-vip-environments).
4. Združite spremembe v vejo, ki se namesti v ne-produkcijsko okolje, jih preizkusite, nato pa jih združite v vejo, ki se namesti v produkcijsko okolje.
5. V WordPress skrbniškem vmesniku produkcijskega okolja kliknite `FastComments` v meniju in dokončajte nastavitev.
6. Dodajte domene spletnega mesta na [strani za konfiguracijo domen](https://fastcomments.com/auth/my-account/configure-domains).
7. Počistite predpomnilnik strani objav, ki naj takoj prikažejo nov razdelek s komentarji. Druge strani se posodobijo, ko njihov vnos v predpomnilniku poteče, privzeto po 30 minutah.