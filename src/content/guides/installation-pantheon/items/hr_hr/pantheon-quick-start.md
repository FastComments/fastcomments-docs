Kod se dodaje na Dev okruženju i implementira na Test i Live. Svako okruženje ima svoju bazu podataka, pa se dodatak ili modul aktivira i konfigurira na svakom okruženju.

#### WordPress

1. Postavite Dev okruženje na SFTP način povezivanja, instalirajte FastComments dodatak putem `Plugins > Add New` u WordPress nadzornoj ploči Dev stranice, i spremite promjenu u Pantheon Site Dashboardu.
2. Implementirajte kod na Test i Live, te aktivirajte dodatak na Live.
3. Pokrenite FastComments postavljanje na Live.
4. Po želji odaberite `Every hour` kao `Sync Interval` u `Advanced Settings` dodatka. Pantheon Cron pokreće WP-Cron jednom na sat.

#### Drupal

1. U lokalnom klonu repozitorija stranice pokrenite `composer require drupal/fcom`, spremite `composer.json` i `composer.lock`, te pošaljite na Dev.
2. Omogućite modul s `terminus drush <site>.dev -- en fastcomments -y`, i konfigurirajte ga na `/admin/config/content/fastcomments`.
3. Implementirajte kod na Test i Live, zatim omogućite i konfigurirajte modul na svakom okruženju.

#### Oba

Dodajte prilagođenu domenu stranice i `pantheonsite.io` domene koje koristite na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains). Nije potrebno mijenjati Global CDN postavke.