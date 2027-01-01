Создайте шаблон, содержащий только код виджета, чтобы несколько типов страниц могли его использовать. В проекте, созданном с помощью `wagtail start mysite`, общие шаблоны проекта находятся в `mysite/templates/`. Создайте файл `mysite/templates/includes/fastcomments.html` со следующим содержимым:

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

Замените `demo` на ID вашего тенанта, который показан в [фрагменте кода в вашем аккаунте FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Если ваш аккаунт FastComments находится в регионе ЕС, загружайте скрипт с `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавьте `region: 'eu'` в объект конфигурации.

#### Значения в шаблоне

- `page.pk` — это ID страницы. Он используется как [urlId](/guide-customizations-and-configuration.html#url-id), который идентифицирует ветку комментариев. Ветка остаётся привязанной к странице при изменении её слага.
- `fullpageurl` выводит абсолютный URL страницы. FastComments использует его в письмах с уведомлениями и ссылках для модерации.
- `page.title` сохраняется вместе с веткой для использования в инструментах модерации.

Фильтр `stringformat:"s"` выводит ID без числового форматирования. При включённой настройке Django `USE_THOUSAND_SEPARATOR` конструкция `{{ page.pk }}` может отобразиться как `1,234`, что изменило бы идентичность ветки. Фильтр `escapejs` экранирует кавычки и другие символы, чтобы заголовок или URL не могли нарушить строку JavaScript.

#### Имя хоста сайта

Wagtail строит абсолютный URL из полей `Hostname` и `Port` записи сайта, которая редактируется в админ-панели Wagtail в разделе `Settings` → `Sites`. Новый проект Wagtail имеет запись сайта с именем хоста `localhost`. Укажите в качестве имени хоста ваш домен, а порт установите на `443`, если сайт использует HTTPS. При любом другом порте Wagtail генерирует URL, начинающиеся с `http://`.

Wagtail не возвращает URL для страницы, не принадлежащей ни одной записи сайта. В этом случае шаблон опускает `url`.

#### Предварительный просмотр

Wagtail устанавливает `request.is_preview` в true, когда редактор просматривает страницу в режиме предпросмотра, и шаблон не выводит виджет в предпросмотре. Новая страница, которая ещё не была сохранена, не имеет ID, поэтому в её предпросмотре нет ветки для загрузки. Для проверки виджета используйте опубликованную страницу.