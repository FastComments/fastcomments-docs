FastComments Joomla екстензија додаје коментаре у реалном времену, live chat, collab chat и image chat Јоомла чланцима. Ради са Јоомла 5 и Јоомла 6.

Екстензија је један пакет који инсталира:

- **Content - FastComments**, додатак који додаје виџет за коментаре чланцима и бројаче коментара листама чланака
- **FastComments - Widget**, модул који поставља коментаре, live chat, collab chat или image chat на било коју страницу
- **FastComments - Recent Comments**, **Recent Discussions** и **Top Pages** модуле
- заједничку библиотеку коју додатак и модули користе

<div class="screenshot white-bg">
    <div class="title">Коментари испод Јоомла чланка</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Коментари испод Јоомла чланка" />
</div>

## Инсталација пакета

1. Преузмите `pkg_fastcomments-<version>.zip` са [најновијег издања](https://github.com/FastComments/fastcomments-joomla/releases/latest). Користите ZIP пакета, а не „Source code" архиве, које нису инсталирајуће.
2. У Јоомла администраторском делу, идите на `System > Install > Extensions`.
3. На картици `Upload Package File`, убацивајте ZIP.

Инсталатер проверава Јоомла и PHP верзије, инсталира све делове пакета и омогућава додатак. Потврдна порука садржи везу ка подешавањима додатка.

## Ажурирања

Пакет региструје FastComments сервер за ажурирања. Нове верзије се појављују под `System > Update > Extensions` и инсталирају се као било које друго Јоомла ажурирање. Подешавања се чувају између ажурирања.

<sup>Напомена!</sup> Екстензија зависи само од Јоомла језгра. Нема других екстензија или библиотека за инсталирање.