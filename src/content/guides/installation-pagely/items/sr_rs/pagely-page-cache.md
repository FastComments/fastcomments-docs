PressCACHE је Pagely-јев кеш страница заснован на NGINX-у. FastComments виџет се приказује у прегледачу посетиоца: кеширани HTML садржи елемент `<div id="fastcomments-widget">` и скрипту која се учитава са `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` за EU налоге). За посетиоце који нису пријављени на WordPress, конфигурација виџета на страници идентификује само чланак, тако да се иста кеширана страница може послужити свима. Нови коментари се појављују без чишћења кеша.

#### Чишћење кеша након активације

Странице кеширане пре активирања додатка још увек садрже претходну секцију коментара теме. PressCACHE [аутоматски чисти релевантне странице](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) када се чланак измени или објави, али активирање додатка не мења ниједан чланак. Очистите све кеширане странице једном након што се подешавање FastComments заврши, користећи један од метода у Pagely-јевим [упутствима за чишћење](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site):

- WordPress админ: кликните `Pagely`, затим `App Dashboard`, и притисните `Purge All Caches + CDN`.
- Atomic контролна табла: кликните `Apps` у левом менију, изаберите апликацију, кликните на CDN икону испод имена апликације, и кликните `Purge Cache`. Датум `Last Purged` се ажурира на тренутно време.
- WP-CLI преко SSH, из почетног директоријума сајта ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Чишћење Pagely кеша страница и CDN-а'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Пријављени корисници и SSO

Када је SSO опција додатка омогућена, свака страница садржи SSO payload за WordPress корисника који је пријављен. PressCACHE не служи кеширане странице посетиоцима који су пријављени на WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), тако да страница која садржи SSO payload једног корисника неће бити послужена другом посетиоцу.

Pagely може подесити [прилагођене кеш кључеве](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), укључујући кључ који служи кеширане странице пријављеним корисницима. Не користите правило које кешира странице за пријављене кориснике док је FastComments SSO омогућен.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) доставља статичке ресурсе сајта, као што су CSS, JavaScript, слике и фонтови. FastComments скрипта и API захтеви виџета иду на FastComments сервере, а не на домен сајта, тако да PressCDN их не кешира.