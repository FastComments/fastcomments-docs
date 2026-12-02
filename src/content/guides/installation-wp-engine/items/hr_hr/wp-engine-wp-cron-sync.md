Dodatak kopira nove komentare, izmjene i brisanja iz FastComments-a u WordPress bazu podataka putem WP-Cron događaja, `fastcomments_cron_hook`. Interval se postavlja s `Sync Interval` pod `Advanced Settings` na stranici FastComments dodatka: svaka 24 sata (zadano), svaki sat, svakih 15 minuta ili svakih 5 minuta. Veliki početni uvoz komentara također se nastavlja u pozadini kroz jednokratne WP-Cron događaje.

#### Zadano ponašanje WP-Cron-a

Prema zadanim postavkama, WP-Cron provjerava dospjele događaje pri učitavanju stranice, pa se događaji izvršavaju samo kada stranica prima promet. WP Engine dokumentira nizak promet kao najčešći razlog zbog kojeg događaj propušta zakazano vrijeme ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Pregledi stranica posluženi iz predmemorije stranice ne obrađuju se putem PHP-a i ne pokreću WP-Cron, pa na stranici gdje je većina anonimnog prometa predmemorirana FastComments sinkronizacija može kasniti od odabranog intervala.

#### Omogućavanje Alternate Cron-a

WP Engine-ov Alternate Cron je usluga na poslužitelju koja svaku minutu zahtijeva `wp-cron.php` i izvršava dospjele događaje. Omogućite je za svako okruženje u kojem je dodatak aktivan:

1. U WP Engine User Portalu idite na stranicu `Sites` i odaberite okruženje.
2. Kliknite `Utilities` u lijevom izborniku. Možda ćete trebati proširiti padajući izbornik `Advanced`.
3. Uključite prekidač `Alternate cron`.

Alternate Cron postavlja `define( 'DISABLE_WP_CRON', true );` u `wp-config.php` okruženja. Ručno dodavanje tog retka ne omogućava Alternate Cron.

Alternate Cron radi s WP Engine-ovom zaštitom lozinkom. Ne radi na okruženjima zaštićenim drugim metodama, poput osnovne autentifikacije, jer `wp-cron.php` mora ostati javno dostupan. WP-Cron također ne radi na stranicama iza osnovne autentifikacije.

#### Provjera događaja sinkronizacije

Putem SSH-a, s WP-CLI-om izlistajte događaj sinkronizacije i vrijeme njegovog sljedećeg izvođenja, ili ga pokrenite odmah:

[inline-code-attrs-start title = 'Provjeri FastComments događaj sinkronizacije'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Sinkronizacija se također može pokrenuti sa stranice FastComments dodatka pomoću `Manually Sync`.