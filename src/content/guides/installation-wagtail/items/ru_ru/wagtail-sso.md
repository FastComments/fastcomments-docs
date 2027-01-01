С Secure SSO посетители, вошедшие на ваш сайт Django, комментируют под своей учётной записью сайта. Пакет [FastComments для Django](/guide-lib-django.html) создаёт подписанные SSO-данные на сервере и выводит виджет с помощью тега шаблона.

Пакет поддерживает Django 4.2, 5.0, 5.1 и 5.2 и требует Python 3.10 или новее. Wagtail 8.1 поддерживает Django 5.2, 6.0 и 6.1, поэтому с Wagtail 8.1 пакет применим к проектам, использующим Django 5.2. На других версиях Django генерируйте SSO-данные в собственном серверном коде, как описано в [документации Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

#### Использование пакета в шаблоне комментариев

Установите пакет и добавьте `fastcomments_django` в `INSTALLED_APPS`, как описано в [документации пакета](/guide-lib-django.html). Затем добавьте конфигурацию в файл настроек:

[inline-code-attrs-start title = 'Настройки FastComments'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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

`API_KEY` — это ваш [API-секрет FastComments](https://fastcomments.com/auth/my-account/api-secret). Не выводите его в шаблоне или в JavaScript.

Замените содержимое `includes/fastcomments.html` на тег шаблона:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Ссылки входа и выхода виджета используют URL-шаблоны Django с именами `login` и `logout`. Если ваш проект использует другие URL, задайте `LOGIN_URL` и `LOGOUT_URL` в настройках `SSO`.

Тег читает вошедшего пользователя из запроса. Учётные записи администратора Wagtail являются пользователями Django, поэтому редактор, вошедший в админку, также комментирует под этой учётной записью на публичном сайте.

По умолчанию пакет использует первичный ключ пользователя Django в качестве ID пользователя FastComments. В документации пакета описано, как сопоставить ID, имя и аватар с другими полями. Выберите ID до запуска, потому что его последующее изменение отделит пользователей от их существующих комментариев.

Вывод этого шаблона содержит данные вошедшего пользователя. Не размещайте его внутри кэшируемого фрагмента шаблона и не отдавайте его со страницы из кэша, общего для всех пользователей.