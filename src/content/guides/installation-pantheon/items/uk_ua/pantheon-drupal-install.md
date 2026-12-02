Модуль FastComments опубліковано на [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Він підтримує Drupal 10 та 11 і вимагає PHP 8.1 або новішої версії. Composer-пакет — `drupal/fcom`, машинна назва модуля — `fastcomments`. Він залежить лише від основних модулів `user` та `field`.

#### Додавання модуля за допомогою Integrated Composer

Сайти Drupal на upstream `drupal-composer-managed` платформи Pantheon використовують Integrated Composer. Pantheon виконує `composer install` при надсиланні коду, використовуючи закомічений `composer.lock`, тому комітяться лише `composer.json` та `composer.lock`. Встановлення модулів через адміністративний інтерфейс Drupal не оновлює `composer.json`, а модулі, додані таким чином, видаляються наступною збіркою.

1. У панелі керування сайтом Pantheon відкрийте вкладку `Dev`, виберіть `Code` і встановіть режим підключення `Git`.
2. Натисніть `Clone with Git` і виконайте команду клонування в терміналі.
3. У клоні додайте модуль і надішліть зміни:

[inline-code-attrs-start title = 'Додавання модуля FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Середовище Dev відстежує гілку `master`. Pantheon запускає Composer і розгортає зміни в Dev.

#### Увімкнення та налаштування в Dev

Увімкніть модуль за допомогою Terminus або через `Extend` (`/admin/modules`) на сайті Dev:

[inline-code-attrs-start title = 'Увімкнення модуля в Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Налаштуйте Tenant ID, API Secret та режим SSO в `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`) і додайте поле `FastComments` до типів вмісту. Ці кроки, а також варіанти зберігання API Secret поза базою даних, описані в [посібнику з Drupal](/guide-installation-drupal.html).

#### Розгортання в Test та Live

1. Відкрийте вкладку `Test`, виберіть `Deploys` і натисніть `Deploy Code from Development to Test Environment`.
2. Відкрийте вкладку `Live`, виберіть `Deploys` і натисніть `Deploy Code from Test to Live Environment`.

Розгортання переміщує лише код. Статус модуля та його конфігурація зберігаються в базі даних кожного середовища. Увімкніть і налаштуйте модуль у Test та Live або розгорніть конфігурацію за допомогою вашого процесу керування конфігураціями:

[inline-code-attrs-start title = 'Увімкнення модуля в Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Модуль не використовує Drupal cron, тому погодинний cron Pantheon на нього не впливає. Віджет завантажує коментарі з FastComments у браузері під час перегляду сторінки.

#### URL вебхуука

Сторінка налаштувань модуля показує URL вебхуука (`/fastcomments/webhook`), який потрібно налаштувати на [сторінці вебхуків FastComments](https://fastcomments.com/auth/my-account/manage-data/webhooks) для email-сповіщень про коментарі. URL формується з домену середовища, на якому відкрито сторінку налаштувань. Відкрийте сторінку налаштувань у Live з власним доменом сайту, щоб вебхук вказував на Live, а не на домен `pantheonsite.io`.