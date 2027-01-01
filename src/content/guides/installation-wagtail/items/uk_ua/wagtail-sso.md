З Secure SSO відвідувачі, які увійшли на ваш сайт Django, коментують за допомогою облікового запису сайту. [Пакет FastComments для Django](/guide-lib-django.html) створює підписані SSO-дані на сервері та виводить віджет за допомогою тега шаблону.

Пакет підтримує Django 4.2, 5.0, 5.1 та 5.2 і вимагає Python 3.10 або новішої версії. Wagtail 8.1 підтримує Django 5.2, 6.0 та 6.1, тому з Wagtail 8.1 пакет застосовується до проєктів, що використовують Django 5.2. На інших версіях Django генеруйте SSO-дані у власному серверному коді, як описано в [документації Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

#### Використання пакета в шаблоні коментарів

Встановіть пакет і додайте `fastcomments_django` до `INSTALLED_APPS`, як описано в [документації пакета](/guide-lib-django.html). Потім додайте конфігурацію до файлу налаштувань:

[inline-code-attrs-start title = 'Налаштування FastComments'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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

`API_KEY` — це ваш [API-секрет FastComments](https://fastcomments.com/auth/my-account/api-secret). Не виводьте його в шаблоні чи в JavaScript.

Замініть вміст `includes/fastcomments.html` на тег шаблону:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Посилання входу та виходу віджета використовують URL-шаблони Django з іменами `login` та `logout`. Якщо ваш проєкт використовує інші URL, встановіть `LOGIN_URL` і `LOGOUT_URL` у налаштуваннях `SSO`.

Тег зчитує користувача, який увійшов, із запиту. Облікові записи адмінки Wagtail є користувачами Django, тому редактор, який увійшов до адмінки, також коментує з цим обліковим записом на публічному сайті.

За замовчуванням пакет використовує первинний ключ користувача Django як ідентифікатор користувача FastComments. Документація пакета описує, як зіставити ідентифікатор, ім'я та аватар з іншими полями. Виберіть ідентифікатор до запуску, оскільки його зміна пізніше відокремить користувачів від їхніх наявних коментарів.

Вивід цього шаблону містить дані користувача, який увійшов. Не розміщуйте його всередині кешованого фрагмента шаблону і не подавайте зі сторінкового кешу, спільного для різних користувачів.