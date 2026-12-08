FastComments Joomla екстензија додаје коментаре у реалном времену, ћаскање уживо, колаборативно ћаскање и ћаскање путем слика на Joomla чланке. Ради са Joomla 4.4, 5 и 6. За Joomla 3 сајтове, укључујући коментаре на K2 ставкама, погледајте [Joomla 3 и K2](#joomla-3-and-k2).

Екстензија је један пакет који инсталира:

- **Content - FastComments**, додатак (plugin) који додаје виџет за коментаре чланцима и бројеве коментара листама чланака
- **FastComments - Widget**, модул који поставља коментаре, ћаскање уживо, колаборативно ћаскање или ћаскање путем слика на било коју страницу
- **FastComments - Recent Comments**, **Recent Discussions** и **Top Pages** модуле
- заједничку библиотеку коју додатак и модули користе

<div class="screenshot white-bg">
    <div class="title">Коментари испод Joomla чланка</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Коментари испод Joomla чланка" />
</div>

## Инсталација пакета

1. Преузмите `pkg_fastcomments-<version>.zip` са [најновијег издања](https://github.com/FastComments/fastcomments-joomla/releases/latest). Користите ZIP пакета, а не архиве „Source code", које нису инсталирајуће.
2. У Joomla администраторском панелу идите на `System > Install > Extensions`.
3. На картици `Upload Package File` убацийте ZIP фајл.

Инсталатор проверава Joomla и PHP верзије, инсталира све делове пакета и омогућава додатак. Порука о потврди садржи везу ка подешавањима додатка.

## Ажурирања

Пакет региструје FastComments сервер за ажурирања. Нове верзије се појављују под `System > Update > Extensions` и инсталирају се као било које друго Joomla ажурирање. Подешавања се чувају између ажурирања.

<sup>Напомена!</sup> Екстензија зависи само од Joomla језгра. Нема других екстензија или библиотека за инсталирање.