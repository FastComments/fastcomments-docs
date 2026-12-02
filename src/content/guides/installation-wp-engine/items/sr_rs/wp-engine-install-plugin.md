У WordPress админ панелу идите на `Plugins > Add Plugin`, претражите `FastComments`, кликните `Install Now`, а затим `Activate`. Прикључак се такође може преузети са [wordpress.org](https://wordpress.org/plugins/fastcomments/) и отпремити преко `Plugins > Add Plugin > Upload Plugin`.

Након активације, кликните на `FastComments` у менију админ панела. Подешавање пита да ли је ваш налог у ЕУ, повезује сајт са FastComments налогом и може да отпреми постојеће WordPress коментаре сајта. Оставите страницу подешавања отвореном док се отпремање не заврши. Сваки корак подешавања, као и модерација, обавештења и SSO, описани су у [WordPress водичу](/guide-installation-wordpress.html).

#### WP Engine политике за прикључке

FastComments није на WP Engine листи [забрањених прикључака](https://wpengine.com/support/disallowed-plugins/). WP Engine наводи да је ова листа једини поуздани извор за забрањене прикључке.

#### Мрежни захтеви

Сва комуникација између прикључка и FastComments је одлазећи HTTPS са WordPress сервера ка `fastcomments.com`, или `eu.fastcomments.com` за ЕУ налоге. Коментари се синхронизују назад у WordPress тако што WordPress сервер анкетира FastComments, тако да FastComments не отвара долазне везе ка сајту.

Страница подешавања прикључка позива REST API руте доступне само администраторима на сајту под `/wp-json/fastcomments/v1/api/`, захтеване као `/index.php?rest_route=/fastcomments/v1/api/...`. Ове руте прихватају само захтеве од пријављених администратора.