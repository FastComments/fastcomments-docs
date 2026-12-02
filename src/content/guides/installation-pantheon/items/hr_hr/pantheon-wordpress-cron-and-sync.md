Plugin kopira komentare iz FastComments natrag u WordPress bazu podataka putem WP-Cron događaja, `fastcomments_cron_hook`. Kopija se čuva radi sigurnosnih kopija i za pluginove koji čitaju WordPress komentare. Komentari se posjetiteljima prikazuju iz FastComments, pa raspored sinkronizacije ne utječe na ono što posjetitelji vide.

#### Interval sinkronizacije

Odaberite koliko često se sinkronizacija izvršava pomoću postavke `Sync Interval` na stranici `Advanced Settings` plugina:

- Svakih 24 sata (zadano)
- Svaki sat
- Svakih 15 minuta
- Svakih 5 minuta

#### Kako Pantheon izvršava WP-Cron

Pantheonov WordPress upstream onemogućuje WP-Cron pri zahtjevima na stranice. Pantheon Cron umjesto toga izvršava `wp cron event run --due-now` jednom na sat na svakom okruženju. Ne izvršava se na okruženjima koja su neaktivna i ugašena, a jedno cron izvršavanje može trajati najviše 180 sekundi ([Pantheon Docs: Cron for WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Intervali `Every 24 hours` i `Every hour` izvršavaju se prema rasporedu s Pantheon Cronom. Intervali `Every 15 minutes` i `Every 5 minutes` izvršavaju se najviše jednom na sat, osim ako vanjski servis poziva cron stranice. Da bi se cron izvršavao češće, Pantheonova dokumentacija opisuje onemogućavanje WP-Crona u `wp-config.php` iznad `require_once` retka za `wp-config-pantheon.php`, te pozivanje `https://example.com/wp-cron.php?doing_wp_cron` iz vanjskog cron servisa, na primjer svakih 15 minuta.

Na WordPress Multisiteu, Pantheon Cron je zadano onemogućen i standardni WP-Cron izvršava se pri zahtjevima na stranice.

#### Početno učitavanje komentara

Tijekom postavljanja, plugin učitava postojeće WordPress komentare u FastComments dok je stranica postavljanja otvorena. Ako se stranica postavljanja zatvori prije nego što učitavanje završi, učitavanje se nastavlja putem jednokratnih WP-Cron događaja, koji se na Pantheonu izvršavaju s Pantheon Cronom jednom na sat. Držite stranicu postavljanja otvorenom dok učitavanje ne završi.

#### Ručno pokretanje sinkronizacije

Sinkronizaciju je moguće pokrenuti u bilo kojem trenutku s nadzorne ploče plugina pomoću `Manually Sync`, kako je opisano u [WordPress vodiču](/guide-installation-wordpress.html). S Terminusom, izvršite zakazane WP-Cron događaje okruženja:

[inline-code-attrs-start title = 'Izvršavanje zakazanih cron događaja s Terminusom'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]