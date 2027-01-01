Кеш страница WordPress VIP-а подразумевано чува `200` одговоре 30 минута ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). FastComments виџет се приказује у прегледачу посетиоца: кеширани HTML садржи елемент `<div id="fastcomments-widget">` и скрипту која се учитава са `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` за EU налоге). За посетиоце који нису пријављени на WordPress, конфигурација виџета на страници идентификује само пост, тако да се иста кеширана страница може приказати свима. Нови коментари се појављују без пражњења кеша.

#### Пријављени корисници и SSO

Када је SSO опција додатка омогућена, свака страница садржи SSO payload за WordPress корисника који је пријављен. Захтеви пријављених WordPress корисника заобилазе кеш страница, тако да страница која садржи SSO payload једног корисника неће бити приказана другом посетиоцу.

Исто правило важи за страницу подешавања додатка и њене REST API захтеве, који се шаљу са колачићем пријаве администратора.

#### Пражњење кеша након подешавања

Странице кеширане пре него што је FastComments подешавање завршено садрже претходни одељак за коментаре теме док им кеш унос не истекне. Да бисте одмах ажурирали одређене странице, користите један од [алата за пражњење кеша страница](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- Админ трака WordPress-а: отворите пост док сте пријављени и кликните `Purge Page Cache`.
- WordPress админ: идите на `VIP > Purge Cache`, изаберите `Purge a specific URL` и унесите пун URL.
- VIP Dashboard: изаберите окружење, идите на `Performance > Cache`, унесите до 4.000 URL-ова, по један у реду, и изаберите `Purge`.
- VIP-CLI: проследите URL-ове команди `cache purge-url`:

[inline-code-attrs-start title = 'Пражњење постова помоћу VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` такође има опцију за пражњење кеша целог сајта. WordPress VIP упозорава да потпуно пражњење може изазвати привремену нестабилност и проблеме са перформансама. Кеширане странице се ажурирају у року од 30 минута и без тога.