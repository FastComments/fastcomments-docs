Plugin kopira nove komentare, izmjene i brisanja iz FastComments u WordPress bazu podataka putem WP-Cron događaja, `fastcomments_cron_hook`. Interval se postavlja s `Sync Interval` pod `Advanced Settings` na stranici FastComments plugina: svaka 24 sata (zadano), svaki sat, svakih 15 minuta ili svakih 5 minuta. Veliki početni uvoz komentara također se nastavlja u pozadini kroz jednokratne WP-Cron događaje.

#### Kako Pagely izvršava WP-Cron

Na Pagelyju, WP-Cron se ne izvršava pri učitavanju stranica. Cron na razini poslužitelja izvršava zakazane WordPress zadatke svake tri minute po defaultu na VPS planovima, a interval se može prilagoditi ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). FastComments sinkronizacija izvršava se prema rasporedu bez obzira na to whether stranice poslužuju se iz predmemorije, do otprilike tri minute nakon što je dospjela. Nije potrebna nikakva promjena konfiguracije.

WordPress nadzorna ploča može prikazati obavijest da je `DISABLE_WP_CRON` postavljen na true i da zakazani zadaci ne izvršavaju se. Pagely dokumentira ovu obavijest kao očekivano ponašanje: zakazane zadatke umjesto toga izvršava poslužiteljski cron ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Provjera događaja sinkronizacije

Putem SSH-a, izlistajte događaj sinkronizacije i vrijeme njegovog sljedećeg izvršavanja s WP-CLI-jem, ili ga pokrenite odmah:

[inline-code-attrs-start title = 'Provjeri FastComments događaj sinkronizacije'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Sinkronizacija se također može pokrenuti sa stranice FastComments plugina s `Manually Sync`.