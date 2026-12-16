Стиловање и опције виџета описане су у [документацији за прилагођавање](/guide-customizations-and-configuration.html).

Опције које се постављају у коду иду у објекат који се прослеђује `window.FastCommentsUI`. Опције које не захтевају код могу се поставити у [корисничком интерфејсу за прилагођавање виџета](https://fastcomments.com/auth/my-account/customize-widget).

## Тамне позадине

Виџет детектује тамну позадину странице и пребацује се на светли текст. Ако детекција не одговара дизајну сајта, поставите `hasDarkBackground` у коду. Погледајте [Подршка за тамне позадине](/guide-customizations-and-configuration.html#has-dark-background).

## Прилагођени CSS

Виџет се приказује унутар iframe-а, тако да CSS датотеке Neocities сајта не важе за њега. Додајте стилове за виџет под `Custom CSS` у корисничком интерфејсу за прилагођавање виџета, или их проследите путем опције `customCSS`. Погледајте [Прилагођено стиловање](/guide-customizations-and-configuration.html#custom-css).

Да бисте уклонили подразумеване стилове виџета и стилизовали га од нуле, погледајте [Онемогућавање свих подразумеваних стилова](/guide-customizations-and-configuration.html#no-styles).