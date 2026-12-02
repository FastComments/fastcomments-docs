Modul FastComments je objavljen na [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Podpira Drupal 10 in 11 ter zahteva PHP 8.1 ali novejši. Composer paket je `drupal/fcom`, strojno ime modula pa je `fastcomments`. Odvisen je samo od osnovnih modulov `user` in `field`.

#### Dodajanje modula z Integrated Composer

Spletne strani Drupal na Pantheonovem `drupal-composer-managed` upstream uporabljajo Integrated Composer. Pantheon zažene `composer install`, ko se koda pošlje, in uporablja shranjeni `composer.lock`, zato sta shranjena samo `composer.json` in `composer.lock`. Namestitev modulov prek skrbniškega vmesnika Drupal ne posodobi `composer.json`, moduli, dodani na ta način, pa se odstranijo ob naslednji izgradnji.

1. V Pantheon Site Dashboard odprite zavihek `Dev`, izberite `Code` in nastavite način povezave na `Git`.
2. Kliknite `Clone with Git` in zaženite ukaz za kloniranje v terminalu.
3. V klonu dodajte modul in pošljite spremembo:

[inline-code-attrs-start title = 'Dodajanje modula FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Okolje Dev sledi veji `master`. Pantheon zažene Composer in uvozi spremembo v Dev.

#### Omogočanje in nastavitev v Dev

Modul omogočite s Terminusom ali prek `Extend` (`/admin/modules`) na spletni strani Dev:

[inline-code-attrs-start title = 'Omogočanje modula v Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Tenant ID, API Secret in način SSO nastavite na `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`) in dodajte polje `FastComments` vrstam vsebin. Ti koraki in možnosti za shranjevanje API Secret izven podatkovne zbirke so opisani v [vodniku za Drupal](/guide-installation-drupal.html).

#### Uvedba v Test in Live

1. Odprite zavihek `Test`, izberite `Deploys` in kliknite `Deploy Code from Development to Test Environment`.
2. Odprite zavihek `Live`, izberite `Deploys` in kliknite `Deploy Code from Test to Live Environment`.

Uvedba prenese samo kodo. Stanje modula in nastavitve modula so shranjene v podatkovni zbirki vsakega okolja. Modul omogočite in nastavite v Test in Live ali pa uvedite nastavitve s svojim delovnim tokom upravljanja konfiguracije:

[inline-code-attrs-start title = 'Omogočanje modula v Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Modul ne uporablja Drupal cron, zato Pantheonova urna opravila cron nanj ne vplivajo. Widget nalaga komentarje iz FastComments v brskalniku, ko si uporabnik ogleda stran.

#### Webhook URL

Nastavitvena stran modula prikazuje webhook URL (`/fastcomments/webhook`) za nastavitev na [strani FastComments webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks) za e-poštna obvestila o komentarjih. URL je zgrajen iz domene okolja, v katerem je odprta nastavitvena stran. Nastavitveno stran odprite v Live s prilagojeno domeno spletnega mesta, da webhook kaže na Live in ne na domeno `pantheonsite.io`.