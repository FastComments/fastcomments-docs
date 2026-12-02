Плъгинът копира нови коментари, редакции и изтривания от FastComments в базата данни на WordPress чрез WP-Cron събитие, `fastcomments_cron_hook`. Интервалът се задава с `Sync Interval` под `Advanced Settings` на страницата на плъгина FastComments: на всеки 24 часа (по подразбиране), всеки час, на всеки 15 минути или на всеки 5 минути. Голям първоначален импорт на коментари също продължава във фонов режим чрез еднократни WP-Cron събития.

#### Как Pagely изпълнява WP-Cron

При Pagely WP-Cron не се изпълнява при зареждане на страници. Cron на ниво сървър изпълнява планираните задачи на WordPress на всеки три минути по подразбиране при VPS планове, а интервалът може да се коригира ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). Синхронизацията на FastComments се изпълнява по график независимо дали страниците се сервират от кеша, до около три минути след планирания час. Не е необходима промяна в конфигурацията.

Таблото за управление на WordPress може да покаже известие, че `DISABLE_WP_CRON` е зададено на true и че планираните задачи не се изпълняват. Pagely документира това известие като очаквано поведение: планираните задачи се изпълняват от сървърния cron вместо това ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Проверка на събитието за синхронизация

Чрез SSH избройте събитието за синхронизация и времето за следващото му изпълнение с WP-CLI, или го изпълнете веднага:

[inline-code-attrs-start title = 'Проверка на събитието за синхронизация на FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Синхронизация може да се стартира и от страницата на плъгина FastComments с `Manually Sync`.