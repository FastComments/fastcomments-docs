В Pantheon кодът може да бъде добавян или променян само в средата Dev (и в Multidev средите). Test и Live получават код чрез деплойвания, а техният код е само за четене. Инсталирането на плъгин от WordPress таблото работи само в Dev при режим на връзка SFTP. Ако WordPress поиска FTP данни, средата или режимът на връзка са грешни.

#### Инсталиране в Dev

1. В Pantheon Site Dashboard отворете раздела `Dev`, изберете `Code` и задайте режима на връзка на `SFTP`.
2. Кликнете `Site Admin`, за да отворите WordPress таблото на Dev.
3. Отидете на `Plugins > Add New`, потърсете `FastComments` и кликнете `Install Now`.
4. Върнете се в Site Dashboard, прегледайте предстоящите промени, въведете съобщение за commit и кликнете `Commit`.

Плъгинът е достъпен и от [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Сайтове, базирани на upstream-а `wordpress-composer-managed` на Pantheon, добавят плъгини с Composer вместо това, от огледалото на WordPress.org, конфигурирано в `composer.json` на сайта (WPackagist или WP Packages).

#### Деплойване към Test и Live

1. Отворете раздела `Test`, изберете `Deploys` и кликнете `Deploy Code from Development to Test Environment`.
2. Отворете раздела `Live`, изберете `Deploys` и кликнете `Deploy Code from Test to Live Environment`.

Активацията на плъгина се съхранява в базата данни, а всяка среда има собствена база данни. Активирайте плъгина във всяка среда, в която искате FastComments, от `Plugins` в WordPress таблото на съответната среда.

Същите стъпки с Terminus:

[inline-code-attrs-start title = 'Инсталиране и деплойване с Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Стартиране на настройката в Live

Кликнете `FastComments` в лявата навигация на WordPress на Live сайта и следвайте стъпките за настройка. Базата данни на Live съдържа текущите коментари на сайта, затова стартирайте настройката там, за да ги качите в FastComments. Настройката е описана в [ръководството за WordPress](/guide-installation-wordpress.html).

#### Мрежови изисквания

Всички заявки, правени от плъгина, са изходящи HTTPS заявки от Pantheon към `fastcomments.com`, или към `eu.fastcomments.com` за EU акаунти. REST маршрутите на плъгина под `/wp-json/fastcomments/v1/api/` се използват от административните страници на плъгина и изискват администратор.