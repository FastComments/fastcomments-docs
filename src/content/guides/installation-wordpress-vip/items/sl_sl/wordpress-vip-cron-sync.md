Vtičnik kopira nove komentarje, urejanja in brisanja iz FastComments v podatkovno bazo WordPress z dogodkom WP-Cron, `fastcomments_cron_hook`. Kopija se ohranja za varnostne kopije in za vtičnike, ki berejo komentarje WordPress. Obiskovalcem se komentarji prikazujejo iz FastComments, zato urnik sinhronizacije ne vpliva na to, kaj vidijo obiskovalci.

#### Kako WordPress VIP izvaja Cron

WordPress VIP izvaja dogodke WP-Cron z vtičnikom Cron Control. Izvajalnik preverja zapadle dogodke vsakih 30 sekund in jih izvaja v vsebnikih, ločenih od tistih, ki strežejo spletnim zahtevam. Ogledi strani ne sprožijo cron, `wp-cron.php` pa je onemogočen ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

Sinhronizacija FastComments uporablja standardne funkcije WP-Cron in ne zahteva nobene konfiguracije Cron Control. Izvaja se po urniku ne glede na promet na spletnem mestu ali predpomnjenje strani.

#### Interval sinhronizacije

Interval je nastavljen z `Sync Interval` pod `Advanced Settings` na strani vtičnika FastComments:

- Vsakih 24 ur (privzeto)
- Vsako uro
- Vsakih 15 minut
- Vsakih 5 minut

Dokumentacija WordPress VIP navaja, da lahko cron dogodki, ki se izvajajo pogosteje kot vsakih 15 minut, [znatno vplivajo na zmogljivost spletnega mesta](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). Uporabite interval 15 minut ali dlje.

#### Začetni prenos komentarjev

Če je stran za nastavitev zaprta, medtem ko se obstoječi komentarji prenašajo, se prenos nadaljuje prek enkratnih dogodkov na kljuku `fastcomments_send_comments_continue_hook`. Vsak dogodek pošlje komentarje približno 15 sekund in razporedi naslednjega, dokler niso vsi komentarji preneseni.

#### Preverjanje dogodka sinhronizacije

Z VIP-CLI izpišite dogodek sinhronizacije in njegov naslednji čas izvedbe ali pa ga zaženite takoj:

[inline-code-attrs-start title = 'Preverjanje dogodka sinhronizacije FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

V omrežju multisite dodajte `--url=<site-url>` za izbiro spletnega mesta.

Sinhronizacijo lahko zaženete tudi s strani vtičnika FastComments z `Manually Sync`. Dogodek se konča brez sinhronizacije v okolju, kjer je FastComments začasno ustavljen, kot je opisano v [Okolja in sinhronizacija podatkov](#wordpress-vip-environments).