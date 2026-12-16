Стилизирането и опциите на уиджета са описани в [Документация за персонализиране](/guide-customizations-and-configuration.html).

Опциите, зададени в код, се поставят в обекта, подаден на `window.FastCommentsUI`. Опциите, които не изискват код, могат да се зададат в [UI за персонализиране на уиджета](https://fastcomments.com/auth/my-account/customize-widget).

## Тъмен фон

Уиджетът разпознава тъмен фон на страницата и превключва към светъл текст. Ако разпознаването не съответства на дизайна на сайта, задайте `hasDarkBackground` в кода. Вижте [Поддръжка на тъмен фон](/guide-customizations-and-configuration.html#has-dark-background).

## Персонализиран CSS

Уиджетът се изобразява в iframe, така че CSS файловете на Neocities сайта не се прилагат към него. Добавете стилове за уиджета под `Custom CSS` в UI за персонализиране на уиджета, или ги подайте чрез опцията `customCSS`. Вижте [Персонализирано стилизиране](/guide-customizations-and-configuration.html#custom-css).

За да премахнете стандартните стилове на уиджета и да го стилизирате от празна основа, вижте [Изключване на всички стандартни стилове](/guide-customizations-and-configuration.html#no-styles).