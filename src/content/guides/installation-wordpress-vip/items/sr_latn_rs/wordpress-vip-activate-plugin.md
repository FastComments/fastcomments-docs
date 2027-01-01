WordPress VIP preporučuje aktiviranje pluginova u kodu. Plugin koji nije aktiviran u kodu može se aktivirati na `Plugins` ekranu WordPress admina.

#### Aktiviraj u kodu

Dodajte sledeću liniju u `/client-mu-plugins/plugin-loader.php` i komitujte je na istom branchu kao plugin:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Putanja do glavnog fajla je obavezna. `wpcom_vip_load_plugin( 'fastcomments' )` traži `fastcomments/fastcomments.php` ili `fastcomments/plugin.php`, a plugin nema nijedan od tih fajlova.

Nakon deploymenta, `Plugins` ekran prikazuje FastComments kao omogućen putem koda, bez `Activate` i `Deactivate` linkova.

Activation hookovi se ne izvršavaju za pluginove aktivirane u kodu ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). FastComments plugin ne zavisi od svog activation hooka. On kreira svoje database tabele i zakazuje sync event na prvom WordPress requestu nakon što se učita, tako da ne mora prvo biti aktiviran na `Plugins` ekranu.

#### Aktiviraj na Plugins ekranu

Bez linije u `plugin-loader.php`, idite na `Plugins` u WordPress adminu svakog okruženja i kliknite `Activate` ispod FastComments. Ova aktivacija se čuva u bazi podataka okruženja, tako da data sync iz drugog okruženja prepisuje nju.

#### Multisite

Plugin učitan sa `wpcom_vip_load_plugin()` je aktivan na svakom sajtu multisite mreže. Svaki sajt je povezan sa FastComments odvojeno, i sajt ne kontaktira FastComments dok administrator ne otvori FastComments podešavanja na njemu. Sajtovi koji nisu povezani zadržavaju WordPress sistem komentara.

Da učitate plugin samo na odabranim sajtovima, proverite site ID:

[inline-code-attrs-start title = 'Učitaj Plugin na Odabranim Sajtovima Mreže'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]