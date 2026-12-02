Plugin kopira komentare iz FastComments nazad u WordPress bazu podataka putem WP-Cron događaja, `fastcomments_cron_hook`. Kopija se čuva radi rezervnih kopija i za pluginove koji čitaju WordPress komentare. Komentari se posetiocima prikazuju iz FastComments, tako da raspored sinhronizacije ne utiče na to šta posetioci vide.

#### Interval sinhronizacije

Izaberite koliko često se sinhronizacija pokreće pomoću podešavanja `Sync Interval` na stranici `Advanced Settings` plugina:

- Svaka 24 sata (podrazumevano)
- Svaki sat
- Svakih 15 minuta
- Svakih 5 minuta

#### Kako Pantheon pokreće WP-Cron

Pantheonov WordPress upstream onemogućava WP-Cron pri zahtevima stranica. Pantheon Cron umesto toga pokreće `wp cron event run --due-now` jednom na sat na svakom okruženju. Ne pokreće se na okruženjima koja su neaktivna i ugašena, a jedan cron pokretanje može trajati najviše 180 sekundi ([Pantheon Docs: Cron for WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Intervali `Every 24 hours` i `Every hour` pokreću se po rasporedu sa Pantheon Cron-om. Intervali `Every 15 minutes` i `Every 5 minutes` pokreću se najviše jednom na sat, osim ako eksterni servis poziva cron sajta. Da bi se cron pokretao češće, Pantheonova dokumentacija opisuje onemogućavanje WP-Cron-a u `wp-config.php` iznad `require_once` za `wp-config-pantheon.php`, i pozivanje `https://example.com/wp-cron.php?doing_wp_cron` iz eksternog cron servisa, na primer svakih 15 minuta.

Na WordPress Multisite-u, Pantheon Cron je podrazumevano onemogućen i standardni WP-Cron se pokreće pri zahtevima stranica.

#### Početno otpremanje komentara

Tokom podešavanja, plugin otprema postojeće WordPress komentare u FastComments dok je stranica za podešavanje otvorena. Ako se stranica za podešavanje zatvori pre nego što otpremanje završi, otpremanje se nastavlja kroz jednokratne WP-Cron događaje, koji se na Pantheon-u pokreću sa Pantheon Cron-om jednom na sat. Držite stranicu za podešavanje otvorenom dok otpremanje ne završi.

#### Ručno pokretanje sinhronizacije

Sinhronizacija se može pokrenuti u bilo kom trenutku sa kontrolne table plugina pomoću `Manually Sync`, kako je opisano u [WordPress vodiču](/guide-installation-wordpress.html). Sa Terminus-om, pokrenite zakazane WP-Cron događaje okruženja:

[inline-code-attrs-start title = 'Pokretanje zakazanih cron događaja sa Terminus-om'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]