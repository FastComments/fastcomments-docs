Plugin kopira nove komentare, izmene i brisanja iz FastComments-a u WordPress bazu podataka pomoću WP-Cron događaja, `fastcomments_cron_hook`. Interval se podešava opcijom `Sync Interval` pod `Advanced Settings` na stranici FastComments plugin-a: svakih 24 sata (podrazumevano), svakog sata, svakih 15 minuta ili svakih 5 minuta. Veliki početni uvoz komentara takođe se nastavlja u pozadini kroz jednokratne WP-Cron događaje.

#### Podrazumevano ponašanje WP-Cron-a

Podrazumevano, WP-Cron proverava dospèle događaje prilikom učitavanja stranice, tako da se događaji izvršavaju samo kada sajt prima saobraćaj. WP Engine navodi mali saobraćaj kao najčešći razlog zašto događaj propušta zakazano vreme ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Prikazi stranica posluženi iz keša stranica ne obrađuju se kroz PHP i ne okidaju WP-Cron, pa na sajtu gde je većina anonimnog saobraćaja keširana, FastComments sinhronizacija može da se izvrši kasnije od izabranog intervala.

#### Omogućavanje Alternate Cron-a

WP Engine-ov Alternate Cron je servis na serveru koji svakog minuta zahteva `wp-cron.php` i izvršava dospèle događaje. Omogućite ga za svako okruženje u kome je plugin aktivan:

1. U WP Engine User Portal-u, idite na stranicu `Sites` i izaberite okruženje.
2. Kliknite na `Utilities` u levom meniju. Možda ćete morati da proširite padajući meni `Advanced`.
3. Uključite prekidač `Alternate cron`.

Alternate Cron postavlja `define( 'DISABLE_WP_CRON', true );` u `wp-config.php` datoteci okruženja. Ručno dodavanje te linije ne omogućava Alternate Cron.

Alternate Cron radi sa WP Engine-ovom zaštitom lozinkom. Ne radi na okruženjima zaštićenim drugim metodama, kao što je basic authentication, jer `wp-cron.php` mora da ostane javno dostupan. WP-Cron takođe ne radi na sajtovima iza basic authentication-a.

#### Provera događaja sinhronizacije

Preko SSH-a, izlistajte događaj sinhronizacije i vreme njegovog sledećeg izvršavanja pomoću WP-CLI, ili ga pokrenite odmah:

[inline-code-attrs-start title = 'Provera FastComments događaja sinhronizacije'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Sinhronizacija se može pokrenuti i sa stranice FastComments plugin-a opcijom `Manually Sync`.