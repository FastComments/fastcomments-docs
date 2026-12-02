PressCACHE е кешът на страници на Pagely, базиран на NGINX. Уиджетът FastComments се рендерира в браузъра на посетителя: кешираният HTML съдържа елемент `<div id="fastcomments-widget">` и скрипт, който се зарежда от `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` за EU акаунти). За посетители, които не са влезли в WordPress, конфигурацията на уиджета в страницата идентифицира само публикацията, така че една и съща кеширана страница може да се сервира на всички тях. Новите коментари се появяват без изчистване на кеша.

#### Изчистване на кеша след активиране

Страниците, кеширани преди активирането на плъгина, все още съдържат предишната секция за коментари на темата. PressCACHE [изчиства съответните страници автоматично](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) при промяна или публикуване на публикация, но активирането на плъгин не променя нито една публикация. Изчистете всички кеширани страници веднъж, след като настройката на FastComments приключи, като използвате един от методите в [инструкциите за изчистване](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site) на Pagely:

- Административна панел на WordPress: щракнете `Pagely`, след това `App Dashboard`, и натиснете `Purge All Caches + CDN`.
- Atomic контролен панел: щракнете `Apps` в лявото меню, изберете приложението, щракнете върху иконата CDN под името на приложението, и щракнете `Purge Cache`. Датата `Last Purged` се обновява до текущото време.
- WP-CLI през SSH, от домашната директория на сайта ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Изчистване на кеша на страници и CDN на Pagely'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Влезли потребители и SSO

Когато опцията SSO на плъгина е активирана, всяка страница включва SSO payload за влезлия WordPress потребител. PressCACHE не сервира кеширани страници на посетители, които са влезли в WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), така че страница, съдържаща SSO payload на един потребител, не се сервира на друг посетител.

Pagely може да настрои [персонализирани кеш ключове](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), включително ключ, който сервира кеширани страници на влезли потребители. Не използвайте правило, което кешира страници за влезли потребители, докато FastComments SSO е активирано.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) доставя статичните ресурси на сайта, като CSS, JavaScript, изображения и шрифтове. Скриптът FastComments и API заявките на уиджета отиват към сървърите на FastComments, а не към домейна на сайта, така че PressCDN не ги кешира.