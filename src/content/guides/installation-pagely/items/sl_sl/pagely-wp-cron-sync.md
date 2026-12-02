Vtičnik kopira nove komentarje, urejanja in izbriše iz FastComments v podatkovno bazo WordPress z dogodkom WP-Cron, `fastcomments_cron_hook`. Interval je nastavljen z `Sync Interval` pod `Advanced Settings` na strani vtičnika FastComments: vsakih 24 ur (privzeto), vsako uro, vsakih 15 minut ali vsakih 5 minut. Velik začetni uvoz komentarjev se nadaljuje v ozadju tudi z enkratnimi dogodki WP-Cron.

#### Kako Pagely izvaja WP-Cron

Na Pagely se WP-Cron ne izvaja ob nalaganju strani. Cron na ravni strežnika izvaja načrtovana opravila WordPress vsake tri minute privzeto na VPS paketih, interval pa je mogoče prilagoditi ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). Sinhronizacija FastComments se izvede po urniku ne glede na to, ali so strani strežene iz predpomnilnika, do približno treh minut po predvidenem času. Ni treba nobene spremembe konfiguracije.

Nadzorna plošča WordPress lahko prikaže obvestilo, da je `DISABLE_WP_CRON` nastavljen na true in da načrtovana opravila ne tečejo. Pagely to obvestilo dokumentira kot pričakovano vedenje: načrtovana opravila izvaja strežniški cron ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Preverjanje dogodka sinhronizacije

Prek SSH lahko z WP-CLI izpišete dogodek sinhronizacije in njegov naslednji čas izvedbe, ali pa ga zaženete takoj:

[inline-code-attrs-start title = 'Preverjanje dogodka sinhronizacije FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Sinhronizacijo lahko zaženete tudi s strani vtičnika FastComments z `Manually Sync`.