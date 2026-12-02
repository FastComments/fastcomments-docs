Pantheon-ов Global CDN кешира целе странице. FastComments ради с њим без правила кеширања или искључења, и на WordPress-у и на Drupal-у.

#### Анонимни посетиоци

WordPress додатак и Drupal модул исписују контејнер елемент и скрипту која се учитава са `cdn.fastcomments.com` и позива `FastCommentsUI`. Коментари се учитавају у прегледачу посетиоца, а не рендерују у HTML. Конфигурација виџета на страници је иста за све анонимне посетиоце странице, тако да су кеширане странице тачне за све анонимне посетиоце, а нови коментари се појављују без чишћења кеша.

Drupal модул такође додаје `user` cache context и `config:fastcomments.settings` cache tag у свој излаз, тако да Drupal-ов сопствени render cache варијира виџет по кориснику и поништава га када се подешавања модула сачувају.

#### Пријављени корисници и SSO

Када је SSO омогућен, HTML странице садржи SSO payload пријављеног корисника. Global CDN не кешира захтеве који носе session cookie. Pantheon-ова листа шаблона колачића који поништавају кеш укључује ([Pantheon документација: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, који одговара Drupal-овим `SESS` и `SSESS` session колачићима.
- `wordpress[A-Za-z0-9_]*`, који одговара WordPress-овом `wordpress_logged_in_` колачићу.

Захтеви пријављених корисника заобилазе кеш, тако да SSO payload никада није сачуван у кешираној страници нити послат другом посетиоцу. Листу колачића поставља Pantheon за целу платформу и не може се мењати по сајту.

#### Чишћење кеша

Очистите кеш окружења након омогућавања, конфигурисања или уклањања FastComments на њему:

- у Site Dashboard-у, отворите окружење и кликните `Clear Caches`. Ово чисти кешеве окружења и Global CDN.
- Помоћу Terminus-а:

[inline-code-attrs-start title = 'Очистите кеш Live окружења'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Када се деплојује на Live са dashboard-а, опција `Clear Caches` чисти кеш као део деплоја. Прилагођавања виџета направљена у FastComments dashboard-у не захтевају чишћење кеша, јер виџет учитава их у прегледачу.