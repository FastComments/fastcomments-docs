FastComments modul je objavljen na [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Podržava Drupal 10 i 11 i zahteva PHP 8.1 ili noviji. Composer paket je `drupal/fcom`, a mašinsko ime modula je `fastcomments`. Zavisi samo od core modula `user` i `field`.

#### Dodavanje modula pomoću Integrated Composer-a

Drupal sajtovi na Pantheon-ovom `drupal-composer-managed` upstream-u koriste Integrated Composer. Pantheon pokreće `composer install` kada se kod pošalje (push), koristeći poslati `composer.lock`, tako da se samo `composer.json` i `composer.lock` šalju u repozitorijum. Instaliranje modula kroz Drupal admin interfejs ne ažurira `composer.json`, a moduli dodati na taj način se uklanjaju pri sledećem build-u.

1. U Pantheon Site Dashboard-u otvorite tab `Dev`, izaberite `Code` i postavite režim konekcije na `Git`.
2. Kliknite `Clone with Git` i pokrenite clone komandu u terminalu.
3. U kloniranom repozitorijumu dodajte modul i pošaljite promenu:

[inline-code-attrs-start title = 'Dodavanje FastComments modula'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Dev okruženje prati `master` granu. Pantheon pokreće Composer i primenjuje promenu na Dev.

#### Omogućavanje i konfiguracija na Dev-u

Omogućite modul pomoću Terminus-a ili sa stranice `Extend` (`/admin/modules`) na Dev sajtu:

[inline-code-attrs-start title = 'Omogućavanje modula na Dev-u'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Konfigurišite Tenant ID, API Secret i SSO režim na stranici `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`), i dodajte polje `FastComments` tipovima sadržaja. Ovi koraci, kao i opcije za čuvanje API Secret-a van baze podataka, opisani su u [Drupal vodiču](/guide-installation-drupal.html).

#### Primena na Test i Live

1. Otvorite tab `Test`, izaberite `Deploys` i kliknite `Deploy Code from Development to Test Environment`.
2. Otvorite tab `Live`, izaberite `Deploys` i kliknite `Deploy Code from Test to Live Environment`.

Primena (deploy) prenosi samo kod. Status modula i konfiguracija modula čuvaju se u bazi podataka svakog okruženja. Omogućite i konfigurišite modul na Test i Live, ili primenite konfiguraciju kroz svoj workflow za upravljanje konfiguracijom:

[inline-code-attrs-start title = 'Omogućavanje modula na Live-u'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Modul ne koristi Drupal cron, tako da Pantheon-ov hourly cron ne utiče na njega. Vidžet učitava komentare iz FastComments-a u pregledaču kada se stranica prikaže.

#### Webhook URL

Stranica sa podešavanjima modula prikazuje webhook URL (`/fastcomments/webhook`) koji treba konfigurisati na [FastComments webhooks stranici](https://fastcomments.com/auth/my-account/manage-data/webhooks) za email obaveštenja o komentarima. URL se gradi od domena okruženja na kome je otvorena stranica sa podešavanjima. Otvorite stranicu sa podešavanjima na Live-u sa prilagođenim domenom sajta, tako da webhook ukazuje na Live, a ne na `pantheonsite.io` domen.