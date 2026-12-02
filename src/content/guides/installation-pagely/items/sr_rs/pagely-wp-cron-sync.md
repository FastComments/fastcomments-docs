Додатак копира нове коментаре, измене и брисања из FastComments у WordPress базу података помоћу WP-Cron догађаја `fastcomments_cron_hook`. Интервал се подешава преко `Sync Interval` у оквиру `Advanced Settings` на страници FastComments додатка: сваких 24 сата (подразумевано), сваки сат, сваких 15 минута или сваких 5 минута. Велики почетни увоз коментара такође се наставља у позадини путем једнократних WP-Cron догађаја.

#### Како Pagely извршава WP-Cron

На Pagely-ју, WP-Cron се не извршава при учитавању страница. Cron на нивоу сервера извршава заказане WordPress задатке сваке три минуте подразумевано на VPS плановима, а интервал се може прилагодити ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). FastComments синхронизација се извршава по распореду без обзира да ли се странице сервирају из кеша, до око три минута након заказаног времена. Није потребна никаква измена конфигурације.

WordPress контролна табла може приказати обавештење да је `DISABLE_WP_CRON` постављено на true и да заказани задаци не раде. Pagely документује ово обавештење као очекивано понашање: заказане задатке извршава серверски cron уместо тога ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Провера догађаја синхронизације

Преко SSH-а, наведите догађај синхронизације и време његовог следећег извршавања помоћу WP-CLI-ја, или га покрените одмах:

[inline-code-attrs-start title = 'Провера FastComments догађаја синхронизације'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Синхронизација се такође може покренути са странице FastComments додатка помоћу `Manually Sync`.