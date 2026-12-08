Розширення FastComments для Joomla додає до статей Joomla коментарі в реальному часі, живий чат, колаборативний чат та чат із зображеннями. Воно працює з Joomla 5 та Joomla 6.

Розширення є єдиним пакетом, який встановлює:

- **Content - FastComments** — плагін, який додає віджет коментарів до статей і кількість коментарів до списків статей
- **FastComments - Widget** — модуль, який розміщує коментарі, живий чат, колаборативний чат або чат із зображеннями на будь-якій сторінці
- модулі **FastComments - Recent Comments**, **Recent Discussions** та **Top Pages**
- спільну бібліотеку, яку використовують плагін і модулі

<div class="screenshot white-bg">
    <div class="title">Коментарі під статтею Joomla</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Коментарі під статтею Joomla" />
</div>

## Встановлення пакета

1. Завантажте `pkg_fastcomments-<version>.zip` з [останнього релізу](https://github.com/FastComments/fastcomments-joomla/releases/latest). Використовуйте ZIP пакета, а не архіви «Source code», які не можна встановити.
2. В адміністраторі Joomla перейдіть до `System > Install > Extensions`.
3. На вкладці `Upload Package File` перетягніть ZIP-файл.

Інсталятор перевіряє версії Joomla та PHP, встановлює всі частини пакета та вмикає плагін. Повідомлення про підтвердження містить посилання на налаштування плагіна.

## Оновлення

Пакет реєструє сервер оновлень FastComments. Нові версії з'являються в розділі `System > Update > Extensions` і встановлюються як будь-яке інше оновлення Joomla. Налаштування зберігаються між оновленнями.

<sup>Зверніть увагу!</sup> Розширення залежить лише від ядра Joomla. Інших розширень або бібліотек для встановлення немає.