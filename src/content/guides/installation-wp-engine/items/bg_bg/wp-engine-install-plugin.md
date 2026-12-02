В WordPress администрацията отидете на `Plugins > Add Plugin`, потърсете `FastComments`, щракнете `Install Now`, а след това `Activate`. Приставката може също да бъде изтеглена от [wordpress.org](https://wordpress.org/plugins/fastcomments/) и качена чрез `Plugins > Add Plugin > Upload Plugin`.

След активирането щракнете `FastComments` в менюто на администрацията. Настройката пита дали акаунтът ви е в ЕС, свързва сайта с FastComments акаунт и може да качва съществуващите WordPress коментари на сайта. Дръжте страницата за настройка отворена, докато качването приключи. Всяка стъпка от настройката, както и модерирането, известията и SSO, са описани в [ръководството за WordPress](/guide-installation-wordpress.html).

#### Политики на WP Engine за приставки

FastComments не е в [списъка на забранените приставки](https://wpengine.com/support/disallowed-plugins/) на WP Engine. WP Engine посочва, че този списък е единственият източник на истина за забранените приставки.

#### Мрежови изисквания

Цялата комуникация между приставката и FastComments е изходящ HTTPS от WordPress сървъра към `fastcomments.com`, или `eu.fastcomments.com` за акаунти в ЕС. Коментарите се синхронизират обратно към WordPress чрез анкетиране на FastComments от WordPress сървъра, така че FastComments не отваря входящи връзки към сайта.

Страницата за настройка на приставката извиква REST API маршрути, достъпни само за администратори, на сайта под `/wp-json/fastcomments/v1/api/`, заявявани като `/index.php?rest_route=/fastcomments/v1/api/...`. Тези маршрути приемат само заявки от влезли администратори.