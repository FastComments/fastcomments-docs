Kod se dodaje na Dev okruženju i primenjuje na Test i Live. Svako okruženje ima svoju bazu podataka, tako da se dodatak ili modul aktivira i konfiguriše na svakom okruženju.

#### WordPress

1. Postavite Dev okruženje na SFTP režim konekcije, instalirajte FastComments dodatak preko `Plugins > Add New` u WordPress kontrolnoj tabli Dev sajta, i sačuvajte promenu u Pantheon Site Dashboard-u.
2. Primenite kod na Test i Live, i aktivirajte dodatak na Live.
3. Pokrenite FastComments podešavanje na Live.
4. Opciono, izaberite `Every hour` kao `Sync Interval` u `Advanced Settings` dodatka. Pantheon Cron pokreće WP-Cron jednom na sat.

#### Drupal

1. U lokalnoj kopiji repozitorijuma sajta, pokrenite `composer require drupal/fcom`, sačuvajte `composer.json` i `composer.lock`, i pošaljite na Dev.
2. Omogućite modul sa `terminus drush <site>.dev -- en fastcomments -y`, i konfigurišite ga na `/admin/config/content/fastcomments`.
3. Primenite kod na Test i Live, zatim omogućite i konfigurišite modul na svakom okruženju.

#### Oba

Dodajte prilagođeni domen sajta i `pantheonsite.io` domene koje koristite na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains). Nije potrebno menjati Global CDN podešavanja.