Plugin kopira komentare iz FastComments natrag u WordPress bazu podataka putem WP-Cron događaja, `fastcomments_cron_hook`. Kopija se čuva za sigurnosne kopije i za pluginove koji čitaju WordPress komentare. Komentari se posjetiteljima prikazuju iz FastComments, pa raspored sinkronizacije ne utječe na ono što posjetitelji vide.

#### Interval sinkronizacije

Odaberite koliko često se sinkronizacija izvršava postavkom `Sync Interval` na stranici `Advanced Settings` plugina:

- Svaka 24 sata (zadano)
- Svaki sat
- Svakih 15 minuta
- Svakih 5 minuta

#### Kako Kinsta izvršava WP-Cron

Kinsta izvršava server cron posao na svakoj stranici koja pokreće WP-Cron svakih 15 minuta ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress također izvršava WP-Cron tijekom zahtjeva za stranicama koji dosežu WordPress, osim ako je `DISABLE_WP_CRON` postavljen na `true` u `wp-config.php`. Stranice poslužene iz Kinsta predmemorije stranica ne dosežu WordPress.

Sa server cronom, dnevni, satni i 15-minutni intervali izvršavaju se prema rasporedu bez dodatne konfiguracije. 5-minutni interval izvršava se samo onoliko često koliko WP-Cron. Kinsta podrška može smanjiti interval server crona za stranicu, a minimalni interval koji Kinsta dopušta za server cron poslove je 5 minuta ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### Početno učitavanje komentara

Tijekom postavljanja, plugin učitava postojeće WordPress komentare u FastComments dok je stranica postavljanja otvorena. Ako se stranica postavljanja zatvori prije nego što učitavanje završi, učitavanje se nastavlja putem jednokratnih WP-Cron događaja, pa napreduje svaki put kada se WP-Cron izvršava: svakih 15 minuta putem Kinsta server crona, ili ranije kod zahtjeva koji dosežu WordPress. Držite stranicu postavljanja otvorenom dok učitavanje ne završi.

#### Ručno pokretanje sinkronizacije

Sinkronizacija se može pokrenuti u bilo kojem trenutku s nadzorne ploče plugina putem `Manually Sync`, kako je opisano u [WordPress vodiču](/guide-installation-wordpress.html). Putem SSH-a, WP-CLI može izravno pokrenuti događaj:

[inline-code-attrs-start title = 'Pokrenite FastComments sinkronizaciju s WP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]