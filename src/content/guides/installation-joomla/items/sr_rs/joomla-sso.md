Уз SSO, односно јединствену пријаву (single sign-on), корисници који су пријављени на ваш Joomla сајт коментаришу под свог Joomla налога. Нема засебних налога за креирање и нема синхронизације корисника. Подешавања се налазе на картици **Single Sign-On** додатка.

<div class="screenshot white-bg">
    <div class="title">Подешавања јединствене пријаве</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Подешавања јединствене пријаве" />
</div>

## SSO режими

### None (Ниједан)

Подразумевано. Посетиоци коментаришу као гости или са FastComments налогом.

### Secure (Сигуран)

Потписује идентитет сваког корисника вашим API Secret помоћу [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), тако да FastComments може да га верификује. Ово је једини режим који спречава посетиоца да објављује као други корисник, и то је препоручени режим када је API Secret постављен. Док API Secret није унет, Secure ради као None, тако да виџет никада не тражи од пријављених корисника да се поново пријаве.

### Simple (Једноставан)

Преноси име, имејл и аватар корисника FastComments-у без потписа. API Secret није потребан.

## Остала подешавања

| Подешавање | Опис |
|---|---|
| **Commenter Name** | Приказује Joomla **Name** или **Username** на коментарима. |
| **Gravatar Avatars** | Користи Gravatar сваког корисника као његов аватар. Gravatar URL садржи хеш имејл адресе корисника. |

Joomla Super Users се прослеђују FastComments-у као администратори, тако да могу да модеришу из виџета за коментаре. Линкови за пријаву и одјаву у виџету воде на Joomla страницу за пријаву и задатак за одјаву и враћају корисника на чланак.

<sup>(Опционо)</sup> Додајте своје администраторе у [Users & Administrators](https://fastcomments.com/auth/my-account/users) и модераторе у [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) да бисте им омогућили праћење статистике.

## Измена података корисника

Пре него што се подаци корисника потпишу, додатак покреће догађај `onFastCommentsUserData`. Додатак може да измени податке, на пример да дода `displayLabel` или постави `isModerator` за корисничку групу. Аргументи догађаја су `subject` (Joomla корисник), `userData` и `mode` (`secure` или `simple`). [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) садржи пример додатка.

За опште информације о томе како SSO функционише, погледајте [SSO одељак](/guide-customizations-and-configuration.html#sso) документације за прилагођавања.