Створіть шаблон, який містить лише код віджета, щоб кілька типів сторінок могли його використовувати. У проєкті, створеному за допомогою `wagtail start mysite`, загальні для проєкту шаблони знаходяться в `mysite/templates/`. Створіть `mysite/templates/includes/fastcomments.html` з наступним вмістом:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

Замініть `demo` на ваш ID орендаря, який показано у [фрагменті коду у вашому акаунті FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Якщо ваш акаунт FastComments знаходиться в регіоні ЄС, завантажуйте скрипт з `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` і додайте `region: 'eu'` до об'єкта конфігурації.

#### Значення в шаблоні

- `page.pk` — це ID сторінки. Він використовується як [urlId](/guide-customizations-and-configuration.html#url-id), який ідентифікує гілку коментарів. Гілка залишається прив'язаною до сторінки, коли змінюється її slug.
- `fullpageurl` виводить абсолютну URL-адресу сторінки. FastComments використовує її в листах сповіщень та посиланнях для модерації.
- `page.title` зберігається разом із гілкою для використання в інструментах модерації.

Фільтр `stringformat:"s"` виводить ID без форматування чисел. Якщо в Django увімкнено налаштування `USE_THOUSAND_SEPARATOR`, `{{ page.pk }}` може відображатися як `1,234`, що змінило б ідентичність гілки. Фільтр `escapejs` екранує лапки та інші символи, щоб заголовок або URL не могли порушити рядок JavaScript.

#### Ім'я хоста сайту

Wagtail будує абсолютну URL-адресу з полів `Hostname` та `Port` запису сайту, який редагується в адмінці Wagtail у розділі `Settings` → `Sites`. Новий проєкт Wagtail має запис сайту з ім'ям хоста `localhost`. Встановіть ім'я хоста на ваш домен, а порт — на `443`, якщо сайт використовує HTTPS. З будь-яким іншим портом Wagtail генерує URL-адреси, що починаються з `http://`.

Wagtail не повертає URL для сторінки, яка не належить жодному запису сайту. У такому випадку шаблон пропускає `url`.

#### Попередні перегляди

Wagtail встановлює `request.is_preview` у значення true, коли редактор переглядає сторінку, і шаблон не виводить віджет у попередніх переглядах. Нова сторінка, яка ще не була збережена, не має ID, тому її попередній перегляд не має гілки для завантаження. Використовуйте опубліковану сторінку, щоб перевірити віджет.