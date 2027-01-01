Plugin kopira nove komentare, izmene i brisanja iz FastComments-a u WordPress bazu podataka putem WP-Cron događaja, `fastcomments_cron_hook`. Kopija se čuva radi rezervnih kopija i za pluginove koji čitaju WordPress komentare. Komentari se posetiocima prikazuju iz FastComments-a, pa raspored sinhronizacije ne utiče na ono što posetioci vide.

#### Kako WordPress VIP izvršava Cron

WordPress VIP izvršava WP-Cron događaje pomoću Cron Control plugina. Runner proverava dospèle događaje na svakih 30 sekundi i izvršava ih u kontejnerima odvojenim od onih koji opslužuju web zahteve. Prikazi stranica ne okidaju cron, a `wp-cron.php` je onemogućen ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

FastComments sinhronizacija koristi standardne WP-Cron funkcije i ne zahteva Cron Control konfiguraciju. Izvršava se po rasporedu bez obzira na saobraćaj sajta ili keširanje stranica.

#### Interval sinhronizacije

Interval se podešava opcijom `Sync Interval` u okviru `Advanced Settings` na stranici FastComments plugina:

- Na svakih 24 sata (podrazumevano)
- Na svaki sat
- Na svakih 15 minuta
- Na svakih 5 minuta

WordPress VIP dokumentacija navodi da cron događaji koji se izvršavaju češće od svakih 15 minuta [mogu značajno uticati na performanse sajta](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). Koristite interval od 15 minuta ili duži.

#### Početno otpremanje komentara

Ako se stranica za podešavanje zatvori dok se postojeći komentari otpremaju, otpremanje se nastavlja kroz jednokratne događaje na hook-u `fastcomments_send_comments_continue_hook`. Svaki događaj šalje komentare oko 15 sekundi i zakazuje sledeći, dok se svi komentari ne otpreme.

#### Provera događaja sinhronizacije

Pomoću VIP-CLI, izlistajte događaj sinhronizacije i vreme njegovog sledećeg izvršavanja, ili ga odmah izvršite:

[inline-code-attrs-start title = 'Provera FastComments događaja sinhronizacije'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

Na multisite mreži, dodajte `--url=<site-url>` da izaberete sajt.

Sinhronizacija se može pokrenuti i sa stranice FastComments plugina opcijom `Manually Sync`. Događaj se završava bez sinhronizacije u okruženju gde je FastComments pauziran, kako je opisano u [Environments and Data Sync](#wordpress-vip-environments).