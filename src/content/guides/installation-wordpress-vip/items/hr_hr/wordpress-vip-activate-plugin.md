WordPress VIP preporučuje aktivaciju dodataka u kodu. Dodatak koji nije aktiviran u kodu može se aktivirati na zaslonu `Plugins` u WordPress administraciji.

#### Aktivacija u kodu

Dodajte sljedeći redak u `/client-mu-plugins/plugin-loader.php` i commitajte ga na istoj grani kao dodatak:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Putanja do glavne datoteke je obavezna. `wpcom_vip_load_plugin( 'fastcomments' )` traži `fastcomments/fastcomments.php` ili `fastcomments/plugin.php`, a dodatak nema nijednu od tih datoteka.

Nakon deploymenta, zaslon `Plugins` prikazuje FastComments kao omogućen putem koda, bez poveznica `Activate` i `Deactivate`.

Activation hooks se ne izvode za dodatke aktivirane u kodu ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). FastComments dodatak ne ovisi o svom activation hooku. Stvara svoje tablice baze podataka i zakazuje svoj sync event na prvom WordPress zahtjevu nakon što se učita, pa ga ne treba prvo aktivirati na zaslonu `Plugins`.

#### Aktivacija na zaslonu Plugins

Bez retka u `plugin-loader.php`, idite na `Plugins` u WordPress administraciji svakog okruženja i kliknite `Activate` pod FastComments. Ova aktivacija pohranjuje se u bazu podataka okruženja, pa je data sync iz drugog okruženja prepisuje.

#### Multisite

Dodatak učitan s `wpcom_vip_load_plugin()` aktivan je na svakom web-mjestu multisite mreže. Svako se web-mjesto povezuje s FastComments odvojeno, i web-mjesto ne kontaktira FastComments dok administrator ne otvori FastComments postavke na njemu. Web-mjesta koja nisu povezana zadržavaju WordPress sustav komentara.

Za učitavanje dodatka samo na odabranim web-mjestima, provjerite ID web-mjesta:

[inline-code-attrs-start title = 'Učitavanje dodatka na odabranim web-mjestima mreže'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]