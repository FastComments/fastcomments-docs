Стили и параметры виджета описаны в [документации по кастомизации](/guide-customizations-and-configuration.html).

Параметры, задаваемые в коде, передаются в объект `window.FastCommentsUI`. Параметры, не требующие кода, можно настроить в [интерфейсе кастомизации виджета](https://fastcomments.com/auth/my-account/customize-widget).

## Тёмный фон

Виджет определяет тёмный фон страницы и переключается на светлый текст. Если автоопределение не соответствует дизайну сайта, задайте `hasDarkBackground` в коде. См. [Поддержка тёмного фона](/guide-customizations-and-configuration.html#has-dark-background).

## Пользовательский CSS

Виджет отображается внутри iframe, поэтому CSS-файлы сайта Neocities к нему не применяются. Добавьте стили для виджета в разделе `Custom CSS` в интерфейсе кастомизации виджета или передайте их через параметр `customCSS`. См. [Пользовательские стили](/guide-customizations-and-configuration.html#custom-css).

Чтобы убрать стандартные стили виджета и стилизовать его с нуля, см. [Отключение всех стандартных стилей](/guide-customizations-and-configuration.html#no-styles).