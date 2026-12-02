Модуль FastComments опубликован на [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Он поддерживает Drupal 10 и 11 и требует PHP 8.1 или новее. Composer-пакет — `drupal/fcom`, машинное имя модуля — `fastcomments`. Он зависит только от модулей ядра `user` и `field`.

#### Добавление модуля с помощью Integrated Composer

Сайты Drupal на апстриме Pantheon `drupal-composer-managed` используют Integrated Composer. Pantheon выполняет `composer install` при отправке кода, используя закоммиченный `composer.lock`, поэтому коммитятся только `composer.json` и `composer.lock`. Установка модулей через административный интерфейс Drupal не обновляет `composer.json`, и добавленные таким образом модули удаляются при следующей сборке.

1. В панели управления сайтом Pantheon откройте вкладку `Dev`, выберите `Code` и установите режим подключения `Git`.
2. Нажмите `Clone with Git` и выполните команду клонирования в терминале.
3. В клоне добавьте модуль и отправьте изменения:

[inline-code-attrs-start title = 'Добавление модуля FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Окружение Dev отслеживает ветку `master`. Pantheon запускает Composer и развертывает изменения в Dev.

#### Включение и настройка в Dev

Включите модуль с помощью Terminus или на сайте Dev через `Extend` (`/admin/modules`):

[inline-code-attrs-start title = 'Включение модуля в Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Настройте Tenant ID, API Secret и режим SSO в разделе `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`) и добавьте поле `FastComments` к типам материалов. Эти шаги, а также варианты хранения API Secret вне базы данных описаны в [руководстве по Drupal](/guide-installation-drupal.html).

#### Развертывание в Test и Live

1. Откройте вкладку `Test`, выберите `Deploys` и нажмите `Deploy Code from Development to Test Environment`.
2. Откройте вкладку `Live`, выберите `Deploys` и нажмите `Deploy Code from Test to Live Environment`.

Развертывание переносит только код. Статус модуля и его конфигурация хранятся в базе данных каждого окружения. Включите и настройте модуль в Test и Live или разверните конфигурацию с помощью вашего процесса управления конфигурацией:

[inline-code-attrs-start title = 'Включение модуля в Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Модуль не использует Drupal cron, поэтому ежечасный cron Pantheon на него не влияет. Виджет загружает комментарии из FastComments в браузере при просмотре страницы.

#### URL вебхука

Страница настроек модуля показывает URL вебхука (`/fastcomments/webhook`), который нужно настроить на [странице вебхуков FastComments](https://fastcomments.com/auth/my-account/manage-data/webhooks) для писем уведомлений о комментариях. URL формируется на основе домена окружения, на котором открыта страница настроек. Откройте страницу настроек в Live с пользовательским доменом сайта, чтобы вебхук указывал на Live, а не на домен `pantheonsite.io`.