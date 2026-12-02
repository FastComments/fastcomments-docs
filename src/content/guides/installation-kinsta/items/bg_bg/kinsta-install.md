Сайтовете на Kinsta използват стандартния инсталатор за плъгини на WordPress. MyKinsta може да обновява, активира и деактивира вече инсталирани плъгини, но нови плъгини се инсталират от WordPress.

#### Инсталиране от WordPress

1. Влезте в WordPress таблото на сайта.
2. Отидете на `Plugins > Add New` и потърсете `FastComments`.
3. Кликнете `Install Now`, след това `Activate`.

Плъгинът може също да бъде изтеглен от [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) и качен чрез `Plugins > Add New > Upload Plugin`.

FastComments не е в [списъка на Kinsta със забранени и несъвместими плъгини](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/), така че Kinsta не блокира инсталацията.

#### Стартиране на настройката

Кликнете `FastComments` в лявата навигация на WordPress и следвайте стъпките за настройка. Настройката създава или свързва вашия FastComments акаунт, пита дали акаунтът е хостван в ЕС и може да качва съществуващи WordPress коментари. Стъпките са описани в [ръководството за WordPress](/guide-installation-wordpress.html).

Стартирайте настройката на живата среда, която съдържа текущите коментари на сайта. Вижте `Staging Environments and Domains`, преди да тествате на staging среда на Kinsta.

#### Мрежови изисквания

Всички заявки, направени от плъгина, са изходящи HTTPS заявки от сървъра на Kinsta към `fastcomments.com`, или към `eu.fastcomments.com` за акаунти в ЕС. REST маршрутите на плъгина под `/wp-json/fastcomments/v1/api/` се използват от административните страници на плъгина и изискват администратор. Не са необходими входящи firewall правила или промени в конфигурацията на Kinsta.