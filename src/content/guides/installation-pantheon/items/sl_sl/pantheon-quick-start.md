Koda se doda v okolje Dev in namesti v Test ter Live. Vsako okolje ima svojo podatkovno bazo, zato se vtičnik ali modul aktivira in konfigurira v vsakem okolju.

#### WordPress

1. Nastavite okolje Dev na način povezave SFTP, namestite vtičnik FastComments prek `Plugins > Add New` v WordPress nadzorni plošči spletnega mesta Dev in shranite spremembo v Pantheon Site Dashboard.
2. Namestite kodo v Test in Live ter aktivirajte vtičnik na Live.
3. Zaženite nastavitev FastComments na Live.
4. Po želji izberite `Every hour` kot `Sync Interval` v `Advanced Settings` vtičnika. Pantheon Cron izvaja WP-Cron enkrat na uro.

#### Drupal

1. V lokalnem klonu repozitorija spletnega mesta zaženite `composer require drupal/fcom`, shranite `composer.json` in `composer.lock` ter potisnite v Dev.
2. Omogočite modul z `terminus drush <site>.dev -- en fastcomments -y` in ga konfigurirajte na `/admin/config/content/fastcomments`.
3. Namestite kodo v Test in Live, nato pa omogočite in konfigurirajte modul v vsakem okolju.

#### Oboje

Dodajte domeno po meri spletnega mesta in domene `pantheonsite.io`, ki jih uporabljate, na [strani za konfiguracijo domen](https://fastcomments.com/auth/my-account/configure-domains). Nastavitve Global CDN ni treba spreminjati.