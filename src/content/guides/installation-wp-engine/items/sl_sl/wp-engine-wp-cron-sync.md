Vtičnik kopira nove komentarje, urejanja in izbriše iz FastComments v podatkovno bazo WordPress z WP-Cron dogodkom, `fastcomments_cron_hook`. Interval je nastavljen z `Sync Interval` pod `Advanced Settings` na strani vtičnika FastComments: vsakih 24 ur (privzeto), vsako uro, vsakih 15 minut ali vsakih 5 minut. Velik začetni uvoz komentarjev se nadaljuje v ozadju tudi z enkratnimi WP-Cron dogodki.

#### Privzeto vedenje WP-Cron

Privzeto WP-Cron preverja zapadle dogodke ob nalaganju strani, zato se dogodki izvedejo le, ko stran prejema promet. WP Engine navaja nizek promet kot najpogostejši razlog, da dogodek zamudi svoj načrtovani čas ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Ogledi strani, ki jih streže predpomnilnik strani, niso obdelani s PHP in ne sprožijo WP-Cron, zato se na strani, kjer je večina anonimnega prometa predpomnjena, sinhronizacija FastComments lahko izvede pozneje kot izbrani interval.

#### Omogočanje Alternate Cron

Alternate Cron od WP Engine je storitev na strežniku, ki vsako minuto zahteva `wp-cron.php` in izvede zapadle dogodke. Omogočite jo za vsako okolje, kjer je vtičnik aktiven:

1. V WP Engine User Portal pojdite na stran `Sites` in izberite okolje.
2. Kliknite `Utilities` v levem meniju. Morda boste morali razširiti spustni meni `Advanced`.
3. Vklopite stikalo `Alternate cron`.

Alternate Cron nastavi `define( 'DISABLE_WP_CRON', true );` v datoteki `wp-config.php` okolja. Ročno dodajanje te vrstice ne omogoči Alternate Cron.

Alternate Cron deluje z zaščito z geslom WP Engine. Ne deluje na okoljih, zaščitenih z drugimi metodami, kot je osnovna avtentikacija, ker mora `wp-cron.php` ostati javno dostopen. WP-Cron prav tako ne deluje na straneh za osnovno avtentikacijo.

#### Preverjanje dogodka sinhronizacije

Prek SSH izpišite dogodek sinhronizacije in njegov naslednji čas izvedbe z WP-CLI, ali pa ga zaženite takoj:

[inline-code-attrs-start title = 'Preverjanje dogodka sinhronizacije FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Sinhronizacijo lahko zaženete tudi s strani vtičnika FastComments z `Manually Sync`.