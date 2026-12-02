FastComments модулът е публикуван на [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Той поддържа Drupal 10 и 11 и изисква PHP 8.1 или по-нова версия. Composer пакетът е `drupal/fcom`, а машинното име на модула е `fastcomments`. Той зависи само от основните модули `user` и `field`.

#### Добавяне на модула с Integrated Composer

Drupal сайтове на Pantheon с `drupal-composer-managed` upstream използват Integrated Composer. Pantheon изпълнява `composer install` при качване на код, използвайки качения `composer.lock`, така че само `composer.json` и `composer.lock` се качват. Инсталирането на модули от административния интерфейс на Drupal не обновява `composer.json`, а модулите, добавени по този начин, се премахват при следващото build.

1. В Pantheon Site Dashboard отворете таба `Dev`, изберете `Code` и задайте режима на свързване на `Git`.
2. Кликнете `Clone with Git` и изпълнете командата за клониране в терминал.
3. В клонирания проект добавете модула и качете промяната:

[inline-code-attrs-start title = 'Добавяне на модула FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Dev средата следи клона `master`. Pantheon изпълнява Composer и разполага промяната в Dev.

#### Активиране и конфигуриране в Dev

Активирайте модула с Terminus или от `Extend` (`/admin/modules`) на Dev сайта:

[inline-code-attrs-start title = 'Активиране на модула в Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Конфигурирайте Tenant ID, API Secret и SSO режим на `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`) и добавете полето `FastComments` към типовете съдържание. Тези стъпки, както и опциите за съхранение на API Secret извън базата данни, са описани в [Drupal ръководството](/guide-installation-drupal.html).

#### Разполагане в Test и Live

1. Отворете таба `Test`, изберете `Deploys` и кликнете `Deploy Code from Development to Test Environment`.
2. Отворете таба `Live`, изберете `Deploys` и кликнете `Deploy Code from Test to Live Environment`.

Разполагането премества само кода. Статусът на модула и конфигурацията на модула се съхраняват в базата данни на всяка среда. Активирайте и конфигурирайте модула в Test и Live, или разположете конфигурацията чрез вашия работен процес за управление на конфигурация:

[inline-code-attrs-start title = 'Активиране на модула в Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Модулът не използва Drupal cron, така че почасовият cron на Pantheon не го засяга. Уиджетът зарежда коментарите от FastComments в браузъра при преглед на страница.

#### Webhook URL

Страницата с настройки на модула показва webhook URL (`/fastcomments/webhook`), който да конфигурирате в [страницата за webhooks на FastComments](https://fastcomments.com/auth/my-account/manage-data/webhooks) за имейли за уведомяване при коментари. URL адресът се изгражда от домейна на средата, в която е отворена страницата с настройки. Отворете страницата с настройки в Live с персонализирания домейн на сайта, така че webhook да сочи към Live, а не към домейн `pantheonsite.io`.