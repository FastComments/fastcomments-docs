Modul FastComments objavljen je na [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Podržava Drupal 10 i 11 te zahtijeva PHP 8.1 ili noviji. Composer paket je `drupal/fcom`, a strojno ime modula je `fastcomments`. Ovisi samo o core modulima `user` i `field`.

#### Dodavanje modula s Integrated Composerom

Drupal stranice na Pantheonovom `drupal-composer-managed` upstreamu koriste Integrated Composer. Pantheon pokreće `composer install` kada se kod pusha, koristeći predani `composer.lock`, pa se predaju samo `composer.json` i `composer.lock`. Instaliranje modula iz Drupal administracijskog sučelja ne ažurira `composer.json`, a moduli dodani na taj način uklanjaju se pri sljedećem buildu.

1. U Pantheon Site Dashboardu otvorite karticu `Dev`, odaberite `Code` i postavite način povezivanja na `Git`.
2. Kliknite `Clone with Git` i pokrenite naredbu za kloniranje u terminalu.
3. U klonu dodajte modul i pošaljite promjenu:

[inline-code-attrs-start title = 'Dodavanje FastComments modula'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Dev okruženje prati `master` granu. Pantheon pokreće Composer i implementira promjenu u Dev.

#### Omogućavanje i konfiguracija na Devu

Omogućite modul pomoću Terminus-a ili s `Extend` (`/admin/modules`) na Dev stranici:

[inline-code-attrs-start title = 'Omogućavanje modula na Devu'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Konfigurirajte Tenant ID, API Secret i SSO način na `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`) i dodajte polje `FastComments` vrstama sadržaja. Ti koraci, te opcije za pohranu API Secreta izvan baze podataka, opisani su u [Drupal vodiču](/guide-installation-drupal.html).

#### Implementacija na Test i Live

1. Otvorite karticu `Test`, odaberite `Deploys` i kliknite `Deploy Code from Development to Test Environment`.
2. Otvorite karticu `Live`, odaberite `Deploys` i kliknite `Deploy Code from Test to Live Environment`.

Implementacija prenosi samo kod. Status modula i konfiguracija modula pohranjeni su u bazi podataka svakog okruženja. Omogućite i konfigurirajte modul na Testu i Liveu ili implementirajte konfiguraciju svojim workflowom za upravljanje konfiguracijom:

[inline-code-attrs-start title = 'Omogućavanje modula na Liveu'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Modul ne koristi Drupal cron, pa Pantheonov satni cron ne utječe na njega. Widget učitava komentare iz FastCommentsa u pregledniku kada se stranica prikaže.

#### Webhook URL

Stranica s postavkama modula prikazuje webhook URL (`/fastcomments/webhook`) koji treba konfigurirati na [FastComments webhooks stranici](https://fastcomments.com/auth/my-account/manage-data/webhooks) za e-poruke s obavijestima o komentarima. URL se gradi iz domene okruženja na kojem je otvorena stranica s postavkama. Otvorite stranicu s postavkama na Liveu s prilagođenom domenom stranice, tako da webhook pokazuje na Live, a ne na `pantheonsite.io` domenu.