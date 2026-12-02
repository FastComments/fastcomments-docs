Плъгинът копира нови коментари, редакции и изтривания от FastComments в базата данни на WordPress чрез WP-Cron събитие, `fastcomments_cron_hook`. Интервалът се задава с `Sync Interval` под `Advanced Settings` на страницата на FastComments плъгина: на всеки 24 часа (по подразбиране), на всеки час, на всеки 15 минути или на всеки 5 минути. Голямо първоначално импортиране на коментари също продължава във фонов режим чрез еднократни WP-Cron събития.

#### Стандартно поведение на WP-Cron

По подразбиране WP-Cron проверява за предстоящи събития при зареждане на страница, така че събитията се изпълняват само когато сайтът получава трафик. WP Engine посочва ниския трафик като най-честата причина събитие да пропусне планираното си време ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Прегледите на страници, сервиирани от кеша на страниците, не се обработват от PHP и не задействат WP-Cron, така че на сайт, където повечето анонимни трафик е кеширан, синхронизацията на FastComments може да се изпълни по-късно от избрания интервал.

#### Активиране на Alternate Cron

Alternate Cron на WP Engine е услуга на сървъра, която заявява `wp-cron.php` всяка минута и изпълнява предстоящите събития. Активирайте я за всяка среда, в която плъгинът е активен:

1. В WP Engine User Portal отидете на страницата `Sites` и изберете средата.
2. Кликнете `Utilities` в лявото меню. Може да се наложи да разгънете падащото меню `Advanced`.
3. Включете превключвателя `Alternate cron`.

Alternate Cron задава `define( 'DISABLE_WP_CRON', true );` в `wp-config.php` на средата. Ръчното добавяне на този ред не активира Alternate Cron.

Alternate Cron работи с защитата с парола на WP Engine. Тя не работи в среди, защитени с други методи, като basic authentication, защото `wp-cron.php` трябва да остане публично достъпен. WP-Cron също не работи на сайтове зад basic authentication.

#### Проверка на събитието за синхронизация

Чрез SSH избройте събитието за синхронизация и времето за следващото му изпълнение с WP-CLI, или го изпълнете веднага:

[inline-code-attrs-start title = 'Проверка на събитието за синхронизация на FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Синхронизация може да бъде стартирана и от страницата на FastComments плъгина с `Manually Sync`.