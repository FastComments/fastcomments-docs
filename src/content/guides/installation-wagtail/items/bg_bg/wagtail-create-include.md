Създайте шаблон, който съдържа само кода на уиджета, така че няколко типа страници да могат да го използват. В проект, създаден с `wagtail start mysite`, шаблоните за целия проект се намират в `mysite/templates/`. Създайте `mysite/templates/includes/fastcomments.html` със следното съдържание:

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

Заменете `demo` с вашия tenant ID, който е показан в [кодовия фрагмент във вашия FastComments акаунт](https://fastcomments.com/auth/my-account/get-acct-code).

Ако вашият FastComments акаунт е в EU региона, заредете скрипта от `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавете `region: 'eu'` към конфигурационния обект.

#### Стойности в шаблона

- `page.pk` е ID-то на страницата. То се използва като [urlId](/guide-customizations-and-configuration.html#url-id), който идентифицира нишката с коментари. Нишката остава свързана към страницата, когато нейният slug се промени.
- `fullpageurl` извежда абсолютния URL на страницата. FastComments го използва в имейли за известия и линкове за модерация.
- `page.title` се съхранява заедно с нишката за използване в инструментите за модерация.

Филтърът `stringformat:"s"` извежда ID-то без форматиране на числа. Когато настройката `USE_THOUSAND_SEPARATOR` на Django е активирана, `{{ page.pk }}` може да се изобрази като `1,234`, което би променило идентичността на нишката. Филтърът `escapejs` екранира кавички и други символи, така че заглавие или URL да не могат да нарушат JavaScript низа.

#### Хостнейм на сайта

Wagtail изгражда абсолютния URL от `Hostname` и `Port` на записа на сайта, който се редактира в админ панела на Wagtail под `Settings` → `Sites`. Нов Wagtail проект има запис на сайт с хостнейм `localhost`. Задайте хостнейма на вашия домейн и задайте порта на `443`, ако сайтът използва HTTPS. С всеки друг порт Wagtail генерира URL адреси, започващи с `http://`.

Wagtail не връща URL за страница, която не принадлежи към нито един запис на сайт. В този случай шаблонът пропуска `url`.

#### Прегледи

Wagtail задава `request.is_preview` на true, когато редактор преглежда страница, и шаблонът не извежда уиджета в прегледите. Нова страница, която не е запазена, няма ID още, така че нейният преглед няма нишка за зареждане. Използвайте публикуваната страница, за да проверите уиджета.