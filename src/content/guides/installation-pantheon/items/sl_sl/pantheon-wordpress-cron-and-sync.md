Vtičnik kopira komentarje iz FastComments nazaj v zbirko podatkov WordPress z dogodkom WP-Cron, `fastcomments_cron_hook`. Kopija se ohranja za varnostne kopije in za vtičnike, ki berejo komentarje WordPress. Obiskovalcem se komentarji prikazujejo iz FastComments, zato urnik sinhronizacije ne vpliva na to, kaj vidijo obiskovalci.

#### Interval sinhronizacije

Izberite, kako pogosto se sinhronizacija izvaja, z nastavitvijo `Sync Interval` na strani `Advanced Settings` vtičnika:

- Vsakih 24 ur (privzeto)
- Vsako uro
- Vsakih 15 minut
- Vsakih 5 minut

#### Kako Pantheon izvaja WP-Cron

Pantheonova nadgradnja WordPress onemogoči WP-Cron ob zahtevkah strani. Namesto tega Pantheon Cron enkrat na uro izvede `wp cron event run --due-now` v vsakem okolju. Ne izvaja se v okoljih, ki so nedejavna in so se zaustavila, izvedba cron pa lahko traja največ 180 sekund ([Pantheon Docs: Cron for WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Intervala `Every 24 hours` in `Every hour` se izvajata po urniku s Pantheon Cron. Intervala `Every 15 minutes` in `Every 5 minutes` se izvajata največ enkrat na uro, razen če zunanja storitev pokliče cron spletnega mesta. Za pogostejše izvajanje cron dokumentacija Pantheon opisuje onemogočanje WP-Cron v `wp-config.php` nad `require_once` za `wp-config-pantheon.php` in klicanje `https://example.com/wp-cron.php?doing_wp_cron` iz zunanje storitve cron, na primer vsakih 15 minut.

Na WordPress Multisite je Pantheon Cron privzeto onemogočen, standardni WP-Cron pa se izvaja ob zahtevkah strani.

#### Začetni prenos komentarjev

Med nastavitvijo vtičnik prenese obstoječe komentarje WordPress v FastComments, medtem ko je stran nastavitev odprta. Če je stran nastavitev zaprta, preden se prenos zaključi, se prenos nadaljuje prek enkratnih dogodkov WP-Cron, ki se v Pantheonu izvajajo s Pantheon Cron enkrat na uro. Stran nastavitev pustite odprto, dokler se prenos ne zaključi.

#### Ročno zagon sinhronizacije

Sinhronizacijo lahko kadar koli zaženete z nadzorne plošče vtičnika z `Manually Sync`, kot je opisano v [vodniku za WordPress](/guide-installation-wordpress.html). S Terminus zaženite zapadle dogodke WP-Cron okolja:

[inline-code-attrs-start title = 'Zagon zapadlih dogodkov cron s Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]