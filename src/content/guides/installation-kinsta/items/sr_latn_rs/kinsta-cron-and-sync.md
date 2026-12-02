Plugin kopira komentare iz FastComments nazad u WordPress bazu podataka putem WP-Cron događaja, `fastcomments_cron_hook`. Kopija se čuva radi rezervnih kopija i za pluginove koji čitaju WordPress komentare. Komentari se posetiocima prikazuju iz FastComments, tako da raspored sinhronizacije ne utiče na to šta posetioci vide.

#### Interval sinhronizacije

Izaberite koliko često se sinhronizacija pokreće pomoću podešavanja `Sync Interval` na stranici `Advanced Settings` plugina:

- Na svakih 24 sata (podrazumevano)
- Na svaki sat
- Na svakih 15 minuta
- Na svakih 5 minuta

#### Kako Kinsta pokreće WP-Cron

Kinsta pokreće server cron posao na svakom sajtu koji pokreće WP-Cron na svakih 15 minuta ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress takođe pokreće WP-Cron tokom zahteva za stranicama koji dolaze do WordPressa, osim ako `DISABLE_WP_CRON` nije postavljeno na `true` u `wp-config.php`. Stranice poslužene iz Kinsta keša stranica ne dolaze do WordPressa.

Sa server cron poslom, dnevni, satni i 15-minutni intervali rade po rasporedu bez dodatne konfiguracije. 5-minutni interval radi samo onoliko često koliko WP-Cron radi. Kinsta podrška može smanjiti interval server cron posla za sajt, a minimalni interval koji Kinsta dozvoljava za server cron poslove je 5 minuta ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### Inicijalno otpremanje komentara

Tokom podešavanja, plugin otprema postojeće WordPress komentare u FastComments dok je stranica za podešavanje otvorena. Ako se stranica za podešavanje zatvori pre nego što otpremanje završi, otpremanje se nastavlja kroz jednokratne WP-Cron događaje, tako da napreduje svaki put kada se WP-Cron pokrene: na svakih 15 minuta putem Kinsta server cron posla, ili ranije na zahtevima koji dolaze do WordPressa. Držite stranicu za podešavanje otvorenom dok otpremanje ne završi.

#### Ručno pokretanje sinhronizacije

Sinhronizacija se može pokrenuti u bilo kom trenutku sa kontrolne table plugina pomoću `Manually Sync`, kako je opisano u [WordPress vodiču](/guide-installation-wordpress.html). Preko SSH-a, WP-CLI može pokrenuti događaj direktno:

[inline-code-attrs-start title = 'Pokreni FastComments sinhronizaciju sa WP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]