Стиловање и опције виџета описане су у [документацији за прилагођавање](/guide-customizations-and-configuration.html).

Опције које се постављају у коду иду у објекат унутар `window.fcConfigs` у Smart Snippet-у, поред `tenantId`. Опције које не захтевају код могу се поставити у [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget), без уређивања snippet-а.

## Тамне позадине

Виџет детектује тамну позадину странице и прелази на светли текст. Ако детекција не одговара дизајну блога, поставите `hasDarkBackground` у коду. Погледајте [Подршка за тамне позадине](/guide-customizations-and-configuration.html#has-dark-background).

## Прилагођени CSS

Виџет се приказује унутар iframe-а, тако да подешавања дизајна блога у DropInBlog-у и CSS вашег веб-сајта не важе за њега. Додајте стилове за виџет под `Custom CSS` у Widget Customization UI, или их проследите путем опције `customCSS`. Погледајте [Прилагођено стиловање](/guide-customizations-and-configuration.html#custom-css).