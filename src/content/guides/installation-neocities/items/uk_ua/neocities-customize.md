Стилізація та параметри віджету описані в [Документації з кастомізації](/guide-customizations-and-configuration.html).

Параметри, що встановлюються в коді, розміщуються в об'єкті, який передається до `window.FastCommentsUI`. Параметри, що не потребують коду, можна налаштувати в [Інтерфейсі кастомізації віджету](https://fastcomments.com/auth/my-account/customize-widget).

## Темний фон

Віджет визначає темний фон сторінки та перемикається на світлий текст. Якщо визначення не відповідає дизайну сайту, встановіть `hasDarkBackground` у коді. Дивіться [Підтримка темного фону](/guide-customizations-and-configuration.html#has-dark-background).

## Власний CSS

Віджет відображається всередині iframe, тому CSS-файли сайту Neocities до нього не застосовуються. Додайте стилі для віджету в розділі `Custom CSS` в Інтерфейсі кастомізації віджету або передайте їх через параметр `customCSS`. Дивіться [Власна стилізація](/guide-customizations-and-configuration.html#custom-css).

Щоб видалити стандартні стилі віджету та стилізувати його з нуля, дивіться [Вимкнення всіх стандартних стилів](/guide-customizations-and-configuration.html#no-styles).