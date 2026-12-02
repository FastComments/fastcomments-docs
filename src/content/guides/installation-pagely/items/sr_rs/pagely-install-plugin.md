У WordPress админ панелу идите на `Plugins > Add Plugin`, претражите `FastComments`, кликните `Install Now`, а затим `Activate`. Прикључак се такође може преузети са [wordpress.org](https://wordpress.org/plugins/fastcomments/) и отпремити преко `Plugins > Add Plugin > Upload Plugin`.

Након активације, кликните на `FastComments` у менију админ панела. Подешавање пита да ли је ваш налог у ЕУ, повезује сајт са FastComments налогом и може да отпреми постојеће WordPress коментаре сајта. Оставите страницу подешавања отвореном док се отпремање не заврши. Сваки корак подешавања, као и модерација, обавештења и SSO, описани су у [WordPress водичу](/guide-installation-wordpress.html).

#### Pagely политике за прикључке

FastComments није на Pagely-јевој [листи забрањених прикључака](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed).

Pagely [аутоматски ажурира WordPress прикључке](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), тако да се нова издања FastComments прикључка инсталирају без ручних ажурирања.

#### Мрежни захтеви

Сва комуникација између прикључка и FastComments је одлазећи HTTPS са WordPress сервера ка `fastcomments.com`, односно `eu.fastcomments.com` за ЕУ налоге. Коментари се синхронизују назад у WordPress тако што WordPress сервер анкетира FastComments, тако да FastComments не отвара долазне везе ка сајту. Pagely захтева тикет за подршку и унос IP адресе у allowlist у свом WAF само за [долазне везе из спољних система](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), тако да није потребан захтев Pagely подршци за FastComments.