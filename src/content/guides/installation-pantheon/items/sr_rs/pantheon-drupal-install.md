FastComments модул је објављен на [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Подржава Drupal 10 и 11 и захтева PHP 8.1 или новији. Composer пакет је `drupal/fcom`, а машинско име модула је `fastcomments`. Зависи само од основних модула `user` и `field`.

#### Додавање модула помоћу Integrated Composer

Drupal сајтови на Pantheon-овом `drupal-composer-managed` upstream-у користе Integrated Composer. Pantheon покреће `composer install` када се код гура, користећи комитовани `composer.lock`, тако да се комитују само `composer.json` и `composer.lock`. Инсталирање модула из Drupal админ интерфејса не ажурира `composer.json`, а модули додати на тај начин уклањају се при следећем build-у.

1. У Pantheon Site Dashboard-у отворите `Dev` таб, изаберите `Code` и поставите режим повезивања на `Git`.
2. Кликните `Clone with Git` и покрените clone команду у терминалу.
3. У клону додајте модул и гурните измену:

[inline-code-attrs-start title = 'Додавање FastComments модула'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Dev окружење прати `master` грану. Pantheon покреће Composer и деплојује измену на Dev.

#### Омогућавање и конфигурисање на Dev

Омогућите модул помоћу Terminus-а или са `Extend` (`/admin/modules`) на Dev сајту:

[inline-code-attrs-start title = 'Омогућавање модула на Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Конфигуришите Tenant ID, API Secret и SSO режим на `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`) и додајте `FastComments` поље типовима садржаја. Ови кораци, као и опције за чување API Secret-а изван базе података, описани су у [Drupal водичу](/guide-installation-drupal.html).

#### Деплој на Test и Live

1. Отворите `Test` таб, изаберите `Deploys` и кликните `Deploy Code from Development to Test Environment`.
2. Отворите `Live` таб, изаберите `Deploys` и кликните `Deploy Code from Test to Live Environment`.

Деплој премешта само код. Статус модула и конфигурација модула чувају се у бази података сваког окружења. Омогућите и конфигуришите модул на Test и Live, или деплојујте конфигурацију својим конфигурационим токеном рада:

[inline-code-attrs-start title = 'Омогућавање модула на Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Модул не користи Drupal cron, тако да Pantheon-ов сатни cron не утиче на њега. Виџет учитава коментаре из FastComments-а у прегледачу када се страница прикаже.

#### Webhook URL

Страница подешавања модула приказује webhook URL (`/fastcomments/webhook`) за конфигурисање на [FastComments webhooks страници](https://fastcomments.com/auth/my-account/manage-data/webhooks) за имејл нотификације о коментарима. URL се гради од домена окружења на којем је отворена страница подешавања. Отворите страницу подешавања на Live са прилагођеним доменом сајта, тако да webhook показује на Live, а не на `pantheonsite.io` домен.