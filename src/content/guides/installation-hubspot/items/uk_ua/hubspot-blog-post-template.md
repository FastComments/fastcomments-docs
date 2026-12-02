Шаблон блог-посту з кодом (файл шаблону, анотований `templateType: blog_post`) може відображати віджет за допомогою HubL. Цей метод встановлює `urlId` як ID посту, який залишається незмінним при зміні URL-слагу посту.

Створення та редагування шаблонів у дизайн-менеджері вимагає дозволу Design tools у HubSpot.

1. У вашому обліковому записі HubSpot перейдіть до `Content` > `Design Manager`. Якщо у вашому обліковому записі є меню `More`, перейдіть до `More` > `Content` > `Design Manager`.
2. У провіднику клацніть шаблон блог-посту, який використовується вашим блогом. Шаблон буде показано в редакторі коду.
3. Знайдіть блок, який виводить модуль коментарів HubSpot. У базовій темі HubSpot він виглядає так:

[inline-code-attrs-start title = 'Модуль коментарів HubSpot у шаблоні блог-посту'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. Замініть цей блок на фрагмент нижче. Якщо шаблон не має блоку коментарів, додайте фрагмент після елемента, який виводить `content.post_body`.

[inline-code-attrs-start title = 'Фрагмент шаблону блог-посту HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. Використайте випадаючий список `Preview`, щоб перевірити шаблон, а потім натисніть `Publish changes`.

Замініть `demo` на ваш ID орендаря, який показано у [фрагменті коду у вашому обліковому записі FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Фрагмент використовує такі змінні HubL:

- `content.id`: унікальний ID блог-посту. Він використовується як [urlId](/guide-customizations-and-configuration.html#url-id), тому кожен пост має власну гілку.
- `content.absolute_url`: повна URL-адреса посту. FastComments використовує її для посилання на пост з листів-сповіщень та сторінки модерації.
- `content.name`: назва посту, яка зберігається разом із гілкою для використання в інструментах модерації.

Фільтр `escape_js` екранує значення, щоб лапки в назві або URL не порушили рядок JavaScript.

Якщо шаблон блог-посту належить до теми, яку не можна редагувати безпосередньо, наприклад теми, встановленої з маркетплейсу HubSpot, документація HubSpot щодо [дочірніх тем](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) описує, як створити дочірню тему та перевизначити шаблони батьківської теми. Кількість дочірніх тем, які може мати обліковий запис, залежить від підписки HubSpot.