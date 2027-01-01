Са Secure SSO-ом, посетиоци који су пријављени на ваш Django сајт коментаришу са налогом сајта. [FastComments Django пакет](/guide-lib-django.html) креира потписане SSO податке на серверу и приказује виџет помоћу template тага.

Пакет подржава Django 4.2, 5.0, 5.1 и 5.2, и захтева Python 3.10 или новији. Wagtail 8.1 подржава Django 5.2, 6.0 и 6.1, тако да са Wagtail 8.1 пакет важи за пројекте који користе Django 5.2. На другим верзијама Django-а, генеришите SSO податке у сопственом серверском коду како је описано у [Secure SSO документацији](/guide-customizations-and-configuration.html#sso-secure).

#### Коришћење пакета у шаблону за коментаре

Инсталирајте пакет и додајте `fastcomments_django` у `INSTALLED_APPS` како је описано у [документацији пакета](/guide-lib-django.html). Затим додајте конфигурацију у фајл подешавања:

[inline-code-attrs-start title = 'FastComments подешавања'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

`API_KEY` је ваш [FastComments API тајни кључ](https://fastcomments.com/auth/my-account/api-secret). Не приказујте га у шаблону нити у JavaScript-у.

Замените садржај фајла `includes/fastcomments.html` template тагом:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Линкови за пријаву и одјаву виџета користе Django URL обрасце назване `login` и `logout`. Ако ваш пројекат користи друге URL адресе, подесите `LOGIN_URL` и `LOGOUT_URL` у `SSO` подешавањима.

Таг чита пријављеног корисника из захтева. Wagtail админ налози су Django корисници, тако да уредник који је пријављен у админ део коментарише и са тим налогом на јавном сајту.

Подразумевано, пакет користи примарни кључ Django корисника као FastComments ID корисника. Документација пакета описује како да мапирате ID, име и аватар на друга поља. Изаберите ID пре лансирања, јер га каснија промена одваја кориснике од њихових постојећих коментара.

Излаз овог шаблона садржи податке о пријављеном кориснику. Не постављајте га унутар кешираног фрагмента шаблона нити га сервирајте из кеша странице који је дељен између корисника.