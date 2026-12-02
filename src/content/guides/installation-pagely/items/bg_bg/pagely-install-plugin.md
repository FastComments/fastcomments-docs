В WordPress админ панела отидете на `Plugins > Add Plugin`, потърсете `FastComments`, кликнете `Install Now`, а след това `Activate`. Плъгинът може също да бъде изтеглен от [wordpress.org](https://wordpress.org/plugins/fastcomments/) и качен чрез `Plugins > Add Plugin > Upload Plugin`.

След активирането кликнете `FastComments` в менюто на админ панела. Настройката пита дали акаунтът ви е в ЕС, свързва сайта с FastComments акаунт и може да качва съществуващите WordPress коментари на сайта. Дръжте страницата за настройка отворена, докато качването приключи. Всяка стъпка от настройката, както и модерацията, известията и SSO, са описани в [ръководството за WordPress](/guide-installation-wordpress.html).

#### Правила на Pagely за плъгини

FastComments не е в [списъка на забранените плъгини](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed) на Pagely.

Pagely [обновява WordPress плъгините автоматично](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), така че новите версии на плъгина FastComments се инсталират без ръчни обновления.

#### Мрежови изисквания

Цялата комуникация между плъгина и FastComments е изходящ HTTPS от WordPress сървъра към `fastcomments.com`, или `eu.fastcomments.com` за акаунти в ЕС. Коментарите се синхронизират обратно към WordPress чрез анкетиране на FastComments от WordPress сървъра, така че FastComments не отваря входящи връзки към сайта. Pagely изисква тикет към поддръжката и запис в IP allowlist в своя WAF само за [входящи връзки от външни системи](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), така че не е необходима заявка към поддръжката на Pagely за FastComments.