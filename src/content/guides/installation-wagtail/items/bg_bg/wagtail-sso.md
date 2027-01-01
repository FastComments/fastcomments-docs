С Secure SSO посетителите, влезли в акаунта си във вашия Django сайт, коментират с акаунта от сайта. Пакетът [FastComments Django](/guide-lib-django.html) създава подписаните SSO данни на сървъра и извежда уиджета чрез template таг.

Пакетът поддържа Django 4.2, 5.0, 5.1 и 5.2 и изисква Python 3.10 или по-нова версия. Wagtail 8.1 поддържа Django 5.2, 6.0 и 6.1, така че с Wagtail 8.1 пакетът се прилага за проекти, използващи Django 5.2. На други версии на Django генерирайте SSO данните в собствения си сървърен код, както е описано в [документацията за Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

#### Използване на пакета в шаблона за коментари

Инсталирайте пакета и добавете `fastcomments_django` към `INSTALLED_APPS`, както е описано в [документацията на пакета](/guide-lib-django.html). След това добавете конфигурацията към файла си с настройки:

[inline-code-attrs-start title = 'Настройки за FastComments'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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

`API_KEY` е вашият [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret). Не го извеждайте в шаблон или в JavaScript.

Заменете съдържанието на `includes/fastcomments.html` с template тага:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Връзките за вход и изход на уиджета използват Django URL шаблоните с имена `login` и `logout`. Ако вашият проект използва други URL адреси, задайте `LOGIN_URL` и `LOGOUT_URL` в настройките `SSO`.

Тагът прочита влезлия потребител от заявката. Акаунтите в администрацията на Wagtail са Django потребители, така че редактор, влязъл в администрацията, коментира и с този акаунт на публичния сайт.

По подразбиране пакетът използва първичния ключ на Django потребителя като FastComments потребителски идентификатор. Документацията на пакета описва как да съпоставите идентификатора, името и аватара с други полета. Изберете идентификатора преди старта, защото промяната му по-късно разделя потребителите от съществуващите им коментари.

Изходът от този шаблон съдържа данни за влезлия потребител. Не го поставяйте в кеширан фрагмент от шаблон и не го сервирайте от страничен кеш, споделен между потребители.