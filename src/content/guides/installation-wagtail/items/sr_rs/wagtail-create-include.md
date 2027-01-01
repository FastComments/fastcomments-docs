Направите шаблон који садржи само код виџета, тако да га више типова страница може користити. У пројекту направљеном са `wagtail start mysite`, шаблони за цео пројекат налазе се у `mysite/templates/`. Направите `mysite/templates/includes/fastcomments.html` са следећим садржајем:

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

Замените `demo` са вашим ID-јем тенанта, који је приказан у [исечку кода у вашем FastComments налогу](https://fastcomments.com/auth/my-account/get-acct-code).

Ако је ваш FastComments налог у ЕУ региону, учитајте скрипту са `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и додајте `region: 'eu'` у конфигурациони објекат.

#### Вредности у шаблону

- `page.pk` је ID странице. Користи се као [urlId](/guide-customizations-and-configuration.html#url-id), који идентификује нит коментара. Нит остаје везана за страницу када се њен slug промени.
- `fullpageurl` приказује апсолутни URL странице. FastComments га користи у и-мејловима са обавештењима и линковима за модерирање.
- `page.title` се чува са нитком за употребу у алатима за модерирање.

Филтер `stringformat:"s"` приказује ID без форматирања бројева. Када је Django подешавање `USE_THOUSAND_SEPARATOR` омогућено, `{{ page.pk }}` може бити приказан као `1,234`, што би променило идентитет нити. Филтер `escapejs` избегава наводнике и друге знакове тако да наслов или URL не могу покварити JavaScript стринг.

#### Хостнаме сајта

Wagtail гради апсолутни URL од `Hostname` и `Port` записа сајта, који се уређује у Wagtail администрацији под `Settings` → `Sites`. Нови Wagtail пројекат има запис сајта са хостнејмом `localhost`. Поставите хостнејм на ваш домен, а порт на `443` ако сајт користи HTTPS. Са било којим другим портом, Wagtail генерише URL-ове који почињу са `http://`.

Wagtail не враћа URL за страницу која не припада ниједном запису сајта. Шаблон у том случају изоставља `url`.

#### Прегледи

Wagtail поставља `request.is_preview` на true када уредник прегледа страницу, а шаблон не приказује виџет у прегледима. Нова страница која није сачувана још нема ID, тако да њен преглед нема нит за учитавање. Користите објављену страницу да проверите виџет.