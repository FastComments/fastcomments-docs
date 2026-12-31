Стилизирането и опциите на уиджета са описани в [Документация за персонализиране](/guide-customizations-and-configuration.html).

Опциите, зададени в кода, се поставят в обекта вътре в `window.fcConfigs` в Smart Snippet, до `tenantId`. Опциите, които не изискват код, могат да бъдат зададени в [UI за персонализиране на уиджета](https://fastcomments.com/auth/my-account/customize-widget), без да редактирате snippet-а.

## Тъмни фонове

Уиджетът разпознава тъмен фон на страницата и превключва към светъл текст. Ако разпознаването не съответства на дизайна на блога, задайте `hasDarkBackground` в кода. Вижте [Поддръжка на тъмни фонове](/guide-customizations-and-configuration.html#has-dark-background).

## Персонализиран CSS

Уиджетът се изобразява в iframe, така че настройките за дизайн на блога в DropInBlog и CSS на вашия уебсайт не се прилагат за него. Добавете стилове за уиджета под `Custom CSS` в UI за персонализиране на уиджета, или ги подайте чрез опцията `customCSS`. Вижте [Персонализирано стилизиране](/guide-customizations-and-configuration.html#custom-css).