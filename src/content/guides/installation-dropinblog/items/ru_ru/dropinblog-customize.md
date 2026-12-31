Стили и параметры виджета описаны в [документации по кастомизации](/guide-customizations-and-configuration.html).

Параметры, задаваемые в коде, указываются в объекте внутри `window.fcConfigs` в Smart Snippet, рядом с `tenantId`. Параметры, не требующие кода, можно настроить в [интерфейсе кастомизации виджета](https://fastcomments.com/auth/my-account/customize-widget), не редактируя сниппет.

## Тёмный фон

Виджет определяет тёмный фон страницы и переключается на светлый текст. Если определение не соответствует дизайну блога, задайте `hasDarkBackground` в коде. См. [Поддержка тёмного фона](/guide-customizations-and-configuration.html#has-dark-background).

## Пользовательский CSS

Виджет отображается внутри iframe, поэтому настройки дизайна блога в DropInBlog и CSS вашего сайта на него не действуют. Добавьте стили для виджета в разделе `Custom CSS` в интерфейсе кастомизации виджета или передайте их с помощью параметра `customCSS`. См. [Пользовательские стили](/guide-customizations-and-configuration.html#custom-css).