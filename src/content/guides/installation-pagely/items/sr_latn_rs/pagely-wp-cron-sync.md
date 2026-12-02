Plugin kopira nove komentare, izmene i brisanja iz FastComments-a u WordPress bazu podataka putem WP-Cron događaja, `fastcomments_cron_hook`. Interval se podešava opcijom `Sync Interval` u okviru `Advanced Settings` na stranici FastComments plugina: svakih 24 sata (podrazumevano), svakog sata, svakih 15 minuta ili svakih 5 minuta. Veliki početni uvoz komentara takođe se nastavlja u pozadini kroz jednokratne WP-Cron događaje.

#### Kako Pagely izvršava WP-Cron

Na Pagely-ju, WP-Cron se ne izvršava pri učitavanju stranica. Cron na nivou servera pokazuje zakazane WordPress zadatke svaka tri minuta po podrazumevanim podešavanjima na VPS planovima, a interval se može prilagoditi ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). FastComments sinhronizacija se izvršava po rasporedu bez obzira na to da li se stranice serviraju iz keša, do oko tri minuta nakon zakazanog vremena. Nije potrebna nikakva izmena konfiguracije.

WordPress kontrolna tabla može prikazati obaveštenje da je `DISABLE_WP_CRON` postavljen na true i da zakazani zadaci ne rade. Pagely dokumentuje ovo obaveštenje kao očekivano ponašanje: zakazane zadatke umesto toga izvršava server cron ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Provera događaja sinhronizacije

Preko SSH-a, izlistajte događaj sinhronizacije i vreme njegovog sledećeg izvršavanja pomoću WP-CLI-ja, ili ga pokrenite odmah:

[inline-code-attrs-start title = 'Provera FastComments događaja sinhronizacije'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Sinhronizacija se takođe može pokrenuti sa stranice FastComments plugina opcijom `Manually Sync`.