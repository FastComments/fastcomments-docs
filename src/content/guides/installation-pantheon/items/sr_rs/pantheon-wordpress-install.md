На Pantheon-у, код се може додавати или мењати само на Dev окружењу (и Multidev окружењима). Test и Live примају код путем deploy-ова, а њихов код је read-only. Инсталирање додатка са WordPress контролне табле ради само на Dev-у у SFTP режиму повезивања. Ако WordPress тражи FTP акредитиве, окружење или режим повезивања су погрешни.

#### Инсталација на Dev

1. У Pantheon Site Dashboard-у, отворите `Dev` картицу, изаберите `Code`, и поставите режим повезивања на `SFTP`.
2. Кликните `Site Admin` да отворите WordPress контролну таблу Dev окружења.
3. Идите на `Plugins > Add New`, претражите `FastComments`, и кликните `Install Now`.
4. Вратите се на Site Dashboard, прегледајте најављене измене, унесите поруку commit-а, и кликните `Commit`.

Додатак је такође доступан на [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Сајтови засновани на Pantheon-овом `wordpress-composer-managed` upstream-у додају додатке помоћу Composer-а уместо тога, из WordPress.org огледала конфигурисаног у `composer.json` сајта (WPackagist или WP Packages).

#### Deploy на Test и Live

1. Отворите `Test` картицу, изаберите `Deploys`, и кликните `Deploy Code from Development to Test Environment`.
2. Отворите `Live` картицу, изаберите `Deploys`, и кликните `Deploy Code from Test to Live Environment`.

Активација додатка се чува у бази података, а свако окружење има своју базу података. Активирајте додатак на сваком окружењу на ком желите FastComments, из `Plugins` у WordPress контролној табли тог окружења.

Исти кораци помоћу Terminus-а:

[inline-code-attrs-start title = 'Инсталација и deploy помоћу Terminus-а'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Покретање подешавања на Live

Кликните `FastComments` у левој навигацији WordPress-а на Live сајту и пратите кораке подешавања. Live база података садржи тренутне коментаре сајта, тако да покрените подешавање тамо да бисте их отпремили у FastComments. Подешавање је описано у [WordPress водичу](/guide-installation-wordpress.html).

#### Мрежни захтеви

Сви захтеви које додатак шаље су одлазећи HTTPS захтеви са Pantheon-а ка `fastcomments.com`, или ка `eu.fastcomments.com` за EU налоге. REST руте додатка под `/wp-json/fastcomments/v1/api/` користе се од стране администраторских страница додатка и захтевају администратора.