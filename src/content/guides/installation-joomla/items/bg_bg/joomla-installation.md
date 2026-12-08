Разширението FastComments за Joomla добавя коментари в реално време, live чат, колаборативен чат и чат с изображения към статии в Joomla. Работи с Joomla 5 и Joomla 6.

Разширението е един пакет, който инсталира:

- **Content - FastComments**, плъгин, който добавя уиджета за коментари към статиите и броячи на коментари към списъците със статии
- **FastComments - Widget**, модул, който поставя коментари, live чат, колаборативен чат или чат с изображения на всяка страница
- модулите **FastComments - Recent Comments**, **Recent Discussions** и **Top Pages**
- споделена библиотека, която плъгинът и модулите използват

<div class="screenshot white-bg">
    <div class="title">Коментари под статия в Joomla</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Коментари под статия в Joomla" />
</div>

## Инсталиране на пакета

1. Изтеглете `pkg_fastcomments-<version>.zip` от [последното издание](https://github.com/FastComments/fastcomments-joomla/releases/latest). Използвайте ZIP пакета, а не архивите „Source code", които не могат да бъдат инсталирани.
2. В административната панел на Joomla отидете на `System > Install > Extensions`.
3. В раздела `Upload Package File` пуснете ZIP файла.

Инсталаторът проверява версиите на Joomla и PHP, инсталира всички части на пакета и активира плъгина. Съобщението за потвърждение съдържа връзка към настройките на плъгина.

## Актуализации

Пакетът регистрира сървъра за актуализации на FastComments. Новите версии се появяват под `System > Update > Extensions` и се инсталират като всяка друга актуализация на Joomla. Настройките се запазват при актуализациите.

<sup>Забележка!</sup> Разширението зависи само от ядрото на Joomla. Няма други разширения или библиотеки за инсталиране.