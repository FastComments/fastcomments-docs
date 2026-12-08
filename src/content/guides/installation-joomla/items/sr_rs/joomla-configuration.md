Подешавања додатка налазе се на `System > Manage > Plugins > Content - FastComments`. Модули користе Tenant ID додатка, регион и SSO подешавања, тако да је ово једино место где их треба унети.

<div class="screenshot white-bg">
    <div class="title">Подешавања додатка</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Подешавања додатка" />
</div>

## Картица Plugin

| Подешавање | Опис |
|---|---|
| **Tenant ID** | Ваш FastComments Tenant ID, са странице [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Обавезно. |
| **API Secret** | Са исте странице. Потребно за Secure SSO, синхронизацију страница и имејле аутора. |
| **Data Region** | **United States** за налоге на fastcomments.com, **European Union** за налоге на eu.fastcomments.com. **Custom** приказује поља CDN URL и Site URL за посебан deployment. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments или Image Chat. Погледајте Commenting Styles. |
| **Comment Counts in Listings** | Приказује број коментара сваког чланка у прегледима категорија, блога, истакнутих и архиве. |

## Картица Where to Show

| Подешавање | Опис |
|---|---|
| **Who Sees Comments** | Ниво приступа за преглед који посетилац треба да има да би видео коментаре и бројаче. Подразумевано Public. |
| **Categories** | Све категорије, само изабране категорије или све осим изабраних категорија. Подкатегорије се не укључују аутоматски. |

Користите **Who Sees Comments** да ограничите коментаре на корисничку групу. Сопствено подешавање **Access** додатка, у десној колони, мора остати Public, јер FastComments вебхукови долазе на сајт као гост.

Сваки чланак може да премости ова правила преко своје FastComments картице у уреднику чланака. Погледајте Per-Article Settings.

## Идентификатори тема

Коментарска тема сваког чланка идентификује се као `joomla-article-<id>`, користећи нумерички ID чланка, тако да тема остаје иста када се наслов, алиас или категорија чланка промене. URL странице који се шаље уз тему је канонски URL чланка, без параметара за праћење као што је `utm_source`.

<sup>Напомена!</sup> Виџет за коментаре приказује се само на прегледу појединачног чланка. Прегледи категорија, блога, истакнутих и архиве приказују бројач коментара када је **Comment Counts in Listings** укључен.