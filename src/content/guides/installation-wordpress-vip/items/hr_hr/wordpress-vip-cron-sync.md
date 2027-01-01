Dodatak kopira nove komentare, izmjene i brisanja iz FastComments-a u WordPress bazu podataka putem WP-Cron događaja, `fastcomments_cron_hook`. Kopija se čuva za sigurnosne kopije i za dodatke koji čitaju WordPress komentare. Komentari se posjetiteljima prikazuju iz FastComments-a, pa raspored sinkronizacije ne utječe na ono što posjetitelji vide.

#### Kako WordPress VIP pokreće Cron

WordPress VIP pokreće WP-Cron događaje pomoću dodatka Cron Control. Pokretač provjerava dospjele događaje svakih 30 sekundi i izvršava ih u kontejnerima odvojenim od onih koji opslužuju web zahtjeve. Pregledi stranica ne pokreću cron, a `wp-cron.php` je onemogućen ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

FastComments sinkronizacija koristi standardne WP-Cron funkcije i ne zahtijeva konfiguraciju Cron Control-a. Izvršava se prema rasporedu bez obzira na promet stranice ili predmemoriranje stranica.

#### Interval sinkronizacije

Interval se postavlja opcijom `Sync Interval` pod `Advanced Settings` na stranici FastComments dodatka:

- Svaka 24 sata (zadano)
- Svaki sat
- Svakih 15 minuta
- Svakih 5 minuta

Dokumentacija WordPress VIP-a navodi da cron događaji koji se izvršavaju češće od svakih 15 minuta [mogu značajno utjecati na performanse stranice](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). Koristite interval od 15 minuta ili duži.

#### Početno učitavanje komentara

Ako se stranica za postavljanje zatvori dok se postojeći komentari učitavaju, učitavanje se nastavlja putem jednokratnih događaja na hook-u `fastcomments_send_comments_continue_hook`. Svaki događaj šalje komentare otprilike 15 sekundi i zakazuje sljedeći, dok se svi komentari ne učitaju.

#### Provjera događaja sinkronizacije

Pomoću VIP-CLI-ja, prikažite popis događaja sinkronizacije i vrijeme sljedećeg izvršavanja ili ga odmah pokrenite:

[inline-code-attrs-start title = 'Provjera FastComments događaja sinkronizacije'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

Na multisite mreži dodajte `--url=<site-url>` za odabir stranice.

Sinkronizacija se također može pokrenuti sa stranice FastComments dodatka opcijom `Manually Sync`. Događaj završava bez sinkronizacije u okruženju gdje je FastComments pauziran, kako je opisano u [Environments and Data Sync](#wordpress-vip-environments).