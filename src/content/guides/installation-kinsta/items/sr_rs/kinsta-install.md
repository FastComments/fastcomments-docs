Kinsta сајтови користе стандардни WordPress инсталер додатака. MyKinsta може да ажурира, активира и деактивира већ инсталиране додатке, али се нови додаци инсталирају из WordPress-а.

#### Инсталација из WordPress-а

1. Пријавите се на WordPress контролну таблу сајта.
2. Идите на `Plugins > Add New` и претражите `FastComments`.
3. Кликните `Install Now`, а затим `Activate`.

Додатак се такође може преузети са [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) и отпремити преко `Plugins > Add New > Upload Plugin`.

FastComments се не налази на Kinsta-иној [листи забрањених и некомпатибилних додатака](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/), тако да Kinsta не блокира инсталацију.

#### Покретање подешавања

Кликните `FastComments` у левој навигацији WordPress-а и пратите кораке подешавања. Подешавање креира или повезује ваш FastComments налог, пита да ли је налог хостован у ЕУ и може да отпреми постојеће WordPress коментаре. Кораци су описани у [WordPress водичу](/guide-installation-wordpress.html).

Покрените подешавање на продукцијском окружењу, које садржи тренутне коментаре сајта. Погледајте `Staging Environments and Domains` пре тестирања на Kinsta пробном окружењу.

#### Мрежни захтеви

Сви захтеви које додатак упућују су одлазећи HTTPS захтеви са Kinsta сервера ка `fastcomments.com`, односно ка `eu.fastcomments.com` за ЕУ налоге. REST руте додатка под `/wp-json/fastcomments/v1/api/` користе се од стране администраторских страница додатка и захтевају администратора. Нису потребна никаква долазна правила заштитног зида ни измене Kinsta конфигурације.