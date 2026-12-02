Vtičnik kopira komentarje iz FastComments nazaj v podatkovno bazo WordPress z WP-Cron dogodkom `fastcomments_cron_hook`. Kopija se hrani za varnostne kopije in za vtičnike, ki berejo WordPress komentarje. Obiskovalcem se komentarji prikazujejo iz FastComments, zato urnik sinhronizacije ne vpliva na to, kaj obiskovalci vidijo.

#### Interval sinhronizacije

Izberite, kako pogosto se sinhronizacija izvaja, z nastavitvijo `Sync Interval` na strani `Advanced Settings` vtičnika:

- Vsakih 24 ur (privzeto)
- Vsako uro
- Vsakih 15 minut
- Vsakih 5 minut

#### Kako Kinsta izvaja WP-Cron

Kinsta izvaja strežniški cron job na vsakem spletnem mestu, ki izvaja WP-Cron, vsakih 15 minut ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress izvaja WP-Cron tudi med zahtevami strani, ki dosežejo WordPress, razen če je `DISABLE_WP_CRON` nastavljen na `true` v `wp-config.php`. Strani, ki se strežejo iz Kinstine predpomnilnika strani, ne dosežejo WordPress.

S strežniškim cron jobom se intervali dnevnega, urnega in 15-minutnega izvajajo po urniku brez dodatne konfiguracije. 5-minutni interval se izvaja le tako pogosto, kot se izvaja WP-Cron. Kinsta podpora lahko zniža interval strežniškega cron joba za spletno mesto, najmanjši interval, ki ga Kinsta dovoljuje za strežniške cron jobe, pa je 5 minut ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### Začetni prenos komentarjev

Med nastavitvijo vtičnik naloži obstoječe WordPress komentarje v FastComments, medtem ko je stran nastavitev odprta. Če je stran nastavitev zaprta, preden se prenos zaključi, se prenos nadaljuje prek enkratnih WP-Cron dogodkov, zato napreduje vsakič, ko se izvede WP-Cron: vsakih 15 minut iz Kinstinega strežniškega cron joba ali prej pri zahtevah, ki dosežejo WordPress. Stran nastavitev pustite odprto, dokler se prenos ne zaključi.

#### Ročno zagon sinhronizacije

Sinhronizacijo lahko kadar koli zaženete z nadzorne plošče vtičnika z `Manually Sync`, kot je opisano v [vodniku za WordPress](/guide-installation-wordpress.html). Prek SSH lahko WP-CLI zažene dogodek neposredno:

[inline-code-attrs-start title = 'Zaženi FastComments sinhronizacijo z WP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]