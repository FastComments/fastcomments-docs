Відкрийте шаблон запису та додайте наступний код там, де мають з'являтися коментарі, зазвичай після тіла запису.

[inline-code-attrs-start title = 'Фрагмент шаблону запису Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

Замініть `demo` на ваш ідентифікатор орендаря (tenant ID), який показано у [фрагменті коду у вашому акаунті FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Якщо шаблон розширює макет за допомогою `{% extends %}`, розмістіть код усередині `{% block %}`, який виводить вміст сторінки. Twig не дозволяє шаблону, який розширює інший шаблон, виводити вміст поза блоками.

Фрагмент використовує такі властивості запису:

- `entry.id`: ідентифікатор елемента запису. Він використовується як [urlId](/guide-customizations-and-configuration.html#url-id), тому гілка коментарів залишається прив'язаною до запису, коли змінюється його slug або `Entry URI Format` розділу.
- `entry.url`: повна URL-адреса запису. FastComments використовує її для посилання на запис з листів-сповіщень та сторінки модерації.
- `entry.title`: назва запису, яка зберігається разом із гілкою для використання в інструментах модерації.

Фільтр `e('js')` екранує значення, щоб лапки в назві або URL не порушили рядок JavaScript.

Збережіть шаблон і завантажте запис із розділу. Віджет коментарів з'явиться там, де було додано код.